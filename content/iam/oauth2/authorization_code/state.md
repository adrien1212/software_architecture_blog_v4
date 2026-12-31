+++
title = "A quoi sert state ?"
weight = 3
+++

> [!ressource] Ressource
> - [What is the purpose of the 'state' parameter in OAuth authorization request](https://stackoverflow.com/questions/26132066/what-is-the-purpose-of-the-state-parameter-in-oauth-authorization-request)

`state` est une valeur aléatoire. Notre application l'enregistre dans la session quand la connexion démarre et la compare à celle qui revient de Google, ce qui permet de savoir si c'est bien ce navigateur qui avait démarré la connexion.

Imaginons que nous développons MonApp (le Client), une application qui enregistre les documents de ses utilisateurs dans leur Google Drive, avec un bouton « Se connecter avec Google » qui demande en même temps l'accès au Drive (Google est donc l'Authorization Server, et l'API Google Drive le Resource Server). Alice ne s'est pas encore connectée.

## Sans state : l'attaque

L'attaquant ne vole pas le code d'Alice, il lui fait utiliser le sien.

### 1. L'attaquant prépare le piège

Il clique sur « Se connecter avec Google » dans MonApp et donne son accord avec son propre compte Google. Mais il bloque la dernière redirection et garde l'URL, avec son code non utilisé :

```text
https://monapp.com/callback?code=CODE_ATTAQUANT
```

### 2. Alice ouvre l'URL

Il suffit d'un lien dans un mail, ou d'une page qui ouvre cette URL toute seule. MonApp reçoit un code valide, l'échange contre un jeton et connecte la personne qui est devant l'écran, donc Alice, sauf que le code vient du compte de l'attaquant et que c'est dans ce compte-là qu'elle vient d'entrer.

```mermaid
sequenceDiagram
    participant X as Attaquant
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(MonApp)
    participant G as Authorization Server<br/>(Google)

    rect rgba(251, 188, 5, 0.15)
        Note over X,G: Étape 1 : l'attaquant prépare le piège
        X->>G: Login / mot de passe de l'attaquant + accord
        G-->>X: Redirection avec CODE_ATTAQUANT
        Note over X: Bloque la redirection et garde l'URL
    end

    rect rgba(66, 133, 244, 0.15)
        Note over X,C: Étape 2 : Alice transmet le code sans le savoir
        X->>A: Lien piégé
        A->>C: /callback?code=CODE_ATTAQUANT
    end

    rect rgba(52, 168, 83, 0.15)
        Note over C,G: Étape 2 (suite) : MonApp échange le code
        C->>G: CODE_ATTAQUANT + client_id + client_secret
        G-->>C: Jeton d'accès de l'attaquant
        C-->>A: Connectée au compte de l'attaquant
    end
```

MonApp n'y voit que du feu. Le code est valide, et rien ne lui dit que la personne qui ouvre l'URL n'est pas celle qui a démarré la connexion.

### 3. Alice dépose un document

Alice se croit dans son compte. Elle dépose `passeport.pdf`, MonApp l'envoie à Google Drive avec le jeton qu'elle a, celui de l'attaquant, et le passeport d'Alice arrive dans un Drive qui n'est pas le sien.

```mermaid
sequenceDiagram
    participant X as Attaquant
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(MonApp)
    participant G as Authorization Server<br/>(Google)
    participant D as Resource Server<br/>(API Google Drive)

    rect rgba(251, 188, 5, 0.15)
        Note over X,G: 1. L'attaquant prépare le piège
        X->>G: Donne son accord avec son propre compte
        G-->>X: Redirection avec CODE_ATTAQUANT
        Note over X: Bloque la redirection et garde l'URL
    end

    rect rgba(234, 67, 53, 0.15)
        Note over X,G: 2. Alice ouvre l'URL
        X->>A: Lien piégé
        A->>C: /callback?code=CODE_ATTAQUANT
        C->>G: CODE_ATTAQUANT + client_id + client_secret
        G-->>C: Jeton de l'attaquant
        C-->>A: Connectée au compte de l'attaquant
    end

    rect rgba(234, 67, 53, 0.15)
        Note over X,D: 3. Alice dépose un document
        A->>C: Dépose passeport.pdf
        C->>D: passeport.pdf + jeton de l'attaquant
        C-->>A: « Document enregistré »
        X->>D: Ouvre passeport.pdf dans son Drive
    end
```


> [!note] Une attaque CSRF
> L'attaquant pousse le navigateur d'Alice à envoyer une requête qu'elle n'a pas voulue. C'est le principe d'une attaque CSRF (*Cross-Site Request Forgery*), et la RFC recommande `state` pour s'en protéger [^1].

## Avec state : l'attaque est bloquée

### Le cas normal

Quand Alice clique elle-même sur « Se connecter avec Google », MonApp ouvre une session pour son navigateur, avant même qu'elle soit connectée, et y enregistre un `state` aléatoire. Ce `state` part chez Google, qui le renvoie tel quel avec le code :

```text
Départ : la session d'Alice contient state=xK92fP
         → Google reçoit  ...&state=xK92fP

Retour : /callback?code=CODE_ALICE&state=xK92fP
         → identique à la session ✅
```

### Le cas du lien piégé

Cette fois Alice n'a cliqué sur aucun bouton, elle a juste ouvert un lien, donc sa session ne contient pas le `state` qui est dans l'URL. MonApp s'en rend compte avant d'échanger le code et s'arrête là :

```mermaid
sequenceDiagram
    participant X as Attaquant
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(MonApp)
    participant G as Authorization Server<br/>(Google)

    rect rgba(251, 188, 5, 0.15)
        Note over X,G: 1. L'attaquant prépare le piège
        X->>C: Se connecter avec Google
        Note over C: Session de l'attaquant : state = aB37zQ
        C-->>X: Redirige vers Google avec state = aB37zQ
        X->>G: Donne son accord avec son propre compte
        G-->>X: Redirection avec CODE_ATTAQUANT + state = aB37zQ
    end

    rect rgba(52, 168, 83, 0.15)
        Note over X,G: 2. Alice ouvre l'URL, MonApp refuse
        X->>A: Lien piégé
        A->>C: /callback?code=CODE_ATTAQUANT&state=aB37zQ
        Note over C: Session d'Alice : aucun state,<br/>ou un state différent
        C--xA: Refusé, le code n'est pas échangé
    end
```

L'attaquant peut obtenir un `state` valide pour sa session, mais il ne peut ni lire ni modifier celui de la session d'Alice :

| `state` dans l'URL piégée | `state` dans la session d'Alice | Résultat |
| --- | --- | --- |
| Absent | Aucun, ou `xK92fP` | Refusé ❌ |
| `aB37zQ` (celui de l'attaquant) | Aucun, ou `xK92fP` | Refusé ❌ |

## C'est le client OAuth qui doit vérifier state !

Google ne vérifie rien. Il renvoie le `state` tel quel, sans savoir lequel nous avons enregistré pour ce navigateur, donc si MonApp oublie de faire la comparaison au retour, le `state` ne sert à rien.

Avec Spring, Alice n'a pas encore de session au moment du clic, donc Spring en crée une pour y enregistrer le `state` :

```text
1. Alice clique sur « Se connecter avec Google »
   GET /oauth2/authorization/google          (pas encore de cookie)

2. Spring crée la session 123, y met state=xK92fP, et répond :
   HTTP/1.1 302 Found
   Set-Cookie: JSESSIONID=123
   Location: https://accounts.google.com/...&state=xK92fP

3. Le navigateur garde le cookie, puis va chez Google

4. Retour chez MonApp :
   GET /login/oauth2/code/google?code=...&state=xK92fP
   Cookie: JSESSIONID=123

5. Spring ouvre la session 123 et compare les deux state :
   identiques → il échange le code, et Alice est connectée
   Set-Cookie: JSESSIONID=456                (nouvel identifiant)
```

Tout se joue à l'étape 4, où MonApp reçoit d'un côté le `state` de l'URL et de l'autre le cookie qui permet de retrouver celui de la session. L'attaquant peut écrire ce qu'il veut dans l'URL, mais il ne peut pas mettre son cookie dans le navigateur d'Alice.

> [!note] Avoir un JSESSIONID ne veut pas dire être connecté
> Entre les étapes 2 et 4, Alice a une session, mais elle est encore anonyme. Une fois Alice connectée, à l'étape 5, Spring change l'identifiant de la session pour que quelqu'un qui connaissait l'ancien ne puisse pas profiter de sa connexion.

> [!important] Un bon state
> Il doit être aléatoire, à usage unique et lié à la session. Une valeur fixe ne protège de rien, car l'attaquant la connaîtrait.
>
> Avec `oauth2Login()`, Spring le génère et le vérifie automatiquement.

## Ne pas confondre avec PKCE

On les mélange facilement, parce que les deux servent au moment où le code revient. Mais avec [PKCE]({{< relref "iam/oauth2/authorization_code/PKCE" >}}), c'est l'attaquant qui a volé le code d'Alice, alors qu'ici c'est Alice qui utilise le sien :

| | Vérifié par | Protège surtout contre |
| --- | --- | --- |
| `state` | Notre application | Le code de l'attaquant utilisé chez Alice |
| PKCE | L'*authorization server* | Le code d'Alice utilisé par l'attaquant |



[^1]: https://www.rfc-editor.org/rfc/rfc6749#section-10.12
