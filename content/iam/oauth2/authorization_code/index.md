+++
title = "Authorization Code"
weight = 40
+++

Dans l'étape précédente, nous avons enregistré notre application auprès de GitHub. En retour, nous avons obtenu un `client_id` et un `client_secret`.

Notre application souhaite maintenant récupérer les projets GitHub d'Alice (les tableaux de suivi *GitHub Projects*) ainsi que ses dépôts. Reprenons nos 4 rôles :

- **Resource owner** : Alice, qui possède les projets et les dépôts
- **Client** : notre application
- **Authorization server** : GitHub (`github.com/login/oauth`), auprès duquel nous avons enregistré notre application
- **Resource server** : l'API GitHub (`api.github.com`), qui permet de récupérer les projets et les dépôts d'Alice

Voici ce qu'il va se passer :

```mermaid
sequenceDiagram
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(notre application)
    participant G as Authorization Server<br/>(GitHub)
    participant R as Resource Server<br/>(API GitHub)

    rect rgba(66, 133, 244, 0.15)
        Note over A,G: Étapes 1 et 2 : entre Alice et GitHub
        C->>A: 1. Redirige Alice vers GitHub
        A->>G: Login / mot de passe + accord
        G-->>A: 2. Redirige vers la redirect_uri avec un code
        A->>C: Transmet le code
    end

    rect rgba(52, 168, 83, 0.15)
        Note over C,G: Étape 3 : entre notre application et GitHub
        C->>G: 3. code + client_id + client_secret
        G-->>C: Jeton d'accès
    end

    C->>R: 4. Jeton d'accès
    R-->>C: Projets et dépôts d'Alice
```

Deux échanges bien distincts permettent d'obtenir le jeton :

- **Étapes 1 et 2 (en bleu) : entre Alice et GitHub.** Alice saisit son login et son mot de passe directement chez GitHub. Notre application ne les voit jamais : elle se contente de rediriger Alice, puis de recevoir un code.
- **Étape 3 (en vert) : entre notre application et GitHub.** Alice n'intervient plus. Notre application n'a pas besoin de son login ni de son mot de passe, car le code prouve déjà qu'elle a donné son accord.

> [!important] À retenir
> Alice prouve son identité avec **son mot de passe**, notre application prouve la sienne avec **son `client_secret`**. Le **code** fait le lien entre les deux.

Nous détaillons ci-dessous ces 3 étapes

## 1. Demander l'autorisation à Alice

```mermaid
sequenceDiagram
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(notre application)
    participant G as Authorization Server<br/>(GitHub)

    rect rgba(66, 133, 244, 0.15)
        Note over A,G: Étape 1 : entre Alice et GitHub
        C->>A: 1. Redirige Alice vers GitHub
        A->>G: Login / mot de passe + accord
    end
```

Notre application doit d'abord obtenir l'accord d'Alice. Pour cela, elle la redirige vers GitHub avec cette URL :

```text
https://github.com/login/oauth/authorize
    ?response_type=code
    &client_id=VOTRE_CLIENT_ID
    &redirect_uri=http://localhost:8080/callback
    &scope=read:project
    &state=abc123
```

- `response_type=code` : nous voulons utiliser le flux *Authorization Code*
- `client_id` : indique à GitHub quelle application fait la demande
- `redirect_uri` : l'adresse où GitHub renverra Alice (elle doit correspondre à celle enregistrée)
- `scope` : les permissions demandées, ici `read:project`
- `state` : une valeur aléatoire générée par notre application, dont nous verrons l'utilité à l'étape 2

Pour tester, vous pouvez coller cette URL dans votre navigateur et jouer le rôle d'Alice. Dans une vraie application, Spring la construit pour vous à partir de la configuration (`application.properties`).

Alice se connecte d'abord **chez GitHub**. Regardez l'adresse dans le navigateur : nous sommes sur `github.com`, et non sur notre application :

![Page de connexion à GitHub](githubauthorize0.png)

Puis GitHub lui demande si elle accepte de donner l'accès à notre application :

![Page d'autorisation de GitHub pour MonApplication](githubauthorize.png)


## 2. Recevoir le code

```mermaid
sequenceDiagram
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(notre application)
    participant G as Authorization Server<br/>(GitHub)

    rect rgba(66, 133, 244, 0.15)
        Note over A,G: Étapes 1 et 2 : entre Alice et GitHub
        C->>A: 1. Redirige Alice vers GitHub
        A->>G: Login / mot de passe + accord
        G-->>A: 2. Redirige vers la redirect_uri avec un code
        A->>C: Transmet le code
    end
```

Une fois l'accord donné, GitHub renvoie Alice vers notre `redirect_uri`, en ajoutant un `code` dans l'URL :

```text
http://localhost:8080/callback?code=366700347ee7b18d431d&state=abc123
```

Ce code prouve qu'Alice a donné son accord, mais **ce n'est pas encore le jeton d'accès**. Il est temporaire (10 minutes chez GitHub) et sert uniquement à obtenir le jeton.

Notre application vérifie aussi que le `state` reçu est bien celui qu'elle a envoyé. Si ce n'est pas le cas, la réponse ne correspond pas à sa demande et elle doit l'ignorer.

> [!question] Pourquoi ne pas donner directement le jeton ?
> Le code passe par le navigateur : il est visible dans l'URL et reste dans l'historique. Si quelqu'un le vole, il ne peut pas l'échanger sans le `client_secret`. Le jeton, lui, est envoyé directement de GitHub à notre serveur, sans passer par le navigateur.

## 3. Échanger le code contre un jeton

```mermaid
sequenceDiagram
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(notre application)
    participant G as Authorization Server<br/>(GitHub)

    rect rgba(66, 133, 244, 0.15)
        Note over A,G: Étapes 1 et 2 : entre Alice et GitHub
        C->>A: 1. Redirige Alice vers GitHub
        A->>G: Login / mot de passe + accord
        G-->>A: 2. Redirige vers la redirect_uri avec un code
        A->>C: Transmet le code
    end

    rect rgba(52, 168, 83, 0.15)
        Note over C,G: Étape 3 : entre notre application et GitHub
        C->>G: 3. code + client_id + client_secret
        G-->>C: Jeton d'accès
    end
```

À partir d'ici, tout se passe entre notre application et GitHub, sans Alice. C'est aussi là que le `client_secret` entre en jeu. Le `client_id` est public, donc n'importe qui peut l'utiliser. GitHub veut la preuve que la demande vient bien de notre application.

Notre serveur envoie donc le `client_id`, le `client_secret` et le `code` :

```bash
curl -X POST https://github.com/login/oauth/access_token \
  -H "Accept: application/json" \
  -d "client_id=VOTRE_CLIENT_ID" \
  -d "client_secret=VOTRE_CLIENT_SECRET" \
  -d "code=LE_CODE" \
  -d "redirect_uri=http://localhost:8080/callback"
```

GitHub vérifie que le code est valide, qu'il a bien été créé pour cette application et que le secret est le bon. Si tout est correct, il renvoie le jeton d'accès :

```json
{
  "access_token": "gho_xxxxxxxxxxxxxxxx",
  "token_type": "bearer",
  "scope": "read:project,repo",
  "expires_in": 28800,
  "refresh_token": "ghr_xxxxxxxxxxxxxxxx"
}
```

Le `scope` rappelle les permissions accordées par Alice. Le jeton expire au bout de 8 heures (28 800 secondes). Le `refresh_token` permet ensuite d'en obtenir un nouveau sans redemander l'accord d'Alice.

## 4. Appeler l'API

```mermaid
sequenceDiagram
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(notre application)
    participant G as Authorization Server<br/>(GitHub)
    participant R as Resource Server<br/>(API GitHub)

    rect rgba(66, 133, 244, 0.15)
        Note over A,G: Étapes 1 et 2 : entre Alice et GitHub
        C->>A: 1. Redirige Alice vers GitHub
        A->>G: Login / mot de passe + accord
        G-->>A: 2. Redirige vers la redirect_uri avec un code
        A->>C: Transmet le code
    end

    rect rgba(52, 168, 83, 0.15)
        Note over C,G: Étape 3 : entre notre application et GitHub
        C->>G: 3. code + client_id + client_secret
        G-->>C: Jeton d'accès
    end

    C->>R: 4. Jeton d'accès
    R-->>C: Projets et dépôts d'Alice
```

Notre application peut maintenant appeler l'API GitHub au nom d'Alice, en présentant le jeton :

```bash
# Les projets d'Alice (scope read:project)
curl https://api.github.com/users/LOGIN_ALICE/projectsV2 \
  -H "Authorization: Bearer LE_JETON"
```

En revanche, si nous essayons de supprimer un dépôt, GitHub refuse : il faudrait le *scope* `delete_repo`, que nous n'avons pas demandé à Alice.

> [!definition] Attention sécurité
> A cette étape, les échange avec le Resource Server ne se font qu'avec le jeton d'accès (sans `client_id`). L'API GitHub vérifie que le jeton est valide et ce qu'il autorise, pas qui l'envoie.
> Donc une personne mal intentionné qui récupère ce jeton pourrait également faire les appels au Resource Server [voir la faille]({{< relref "iam/oauth2/oauth2_nest_pas_authentication#la-faille--un-access-token-nest-pas-une-preuve-didentité" >}}). 
> 
> **=> Oauth2 ne permet pas l'authentification mais seulement l'authorisation**

## À retenir

| Étape | Ce que l'on envoie | Ce que l'on obtient |
| --- | --- | --- |
| 1 et 2. Demander l'accord d'Alice | `client_id`, `redirect_uri`, `scope`, `state` | Un code temporaire |
| 3. Échanger le code | `code`, `client_id`, `client_secret` | Un jeton d'accès |
| 4. Appeler l'API | Le jeton d'accès | Les projets et les dépôts d'Alice |

> [!tip] Pour aller plus loin : PKCE
> Une application mobile ou ReactJS sans backend ne peut pas garder de `client_secret`. Elle protège alors l'échange du code avec **PKCE** [^2], un mécanisme aujourd'hui recommandé pour toutes les applications, même celles qui ont un secret.

[^1]: https://www.rfc-editor.org/rfc/rfc6749#section-4.1.3
[^2]: https://www.rfc-editor.org/rfc/rfc7636
