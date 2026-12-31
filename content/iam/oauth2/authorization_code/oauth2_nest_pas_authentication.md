+++
title = "Oauth2 != Authentification"
weight = 99
+++

Nous l'avions évoqué dans l'introduction : *OAuth 2.0 est un framework **d'autorisation** qui permet à une application d'obtenir un accès limité à une ressource, au nom de son propriétaire, sans connaître son mot de passe.*

- Authentification : **qui est cet utilisateur ?**
- Autorisation : **qu'est-ce que cette application a le droit de faire ?**

OAuth 2.0 répond seulement à la deuxième question.

## Pourtant, Alice se connecte bien chez GitHub ?

Oui, mais **auprès de GitHub, pas auprès de notre application**. Dans le flux [Authorization Code]({{< relref "authorization_code" >}}), GitHub joue en fait deux rôles :

- **Identity Provider** : il gère le compte d'Alice et vérifie son identité (login / mot de passe).
- **Authorization Server** : il recueille l'accord d'Alice, puis délivre le jeton d'accès.

OAuth 2.0 demande à GitHub de vérifier l'identité d'Alice, mais ne précise pas comment : mot de passe, passkey, Continue with Google, etc. **Surtout, il ne prévoit rien pour transmettre cette identité à notre application.**

> [!definition] On ne sait pas qui est client connecté
> **À la fin, on ne sait pas que c'est Alice qui est connecté, on ne reçoit seulement un jeton d'accès,** qui signifie « le porteur de ce jeton peut lire les projets ». Il ne dit ni qui est l'utilisateur, ni s'il est encore là. Et ceci peut conduire à une faille de sécurité (voir plus bas)

### Deux rôles qui peuvent être séparés
On fait une brève parenthèse en dehors du cours Oauth2. Sur la page de connexion de GitHub, Alice peut aussi cliquer sur « Continue with Google » :

![Page de connexion à GitHub, avec le bouton Continue with Google](githubauthorize0.png)

Dans ce cas :

- **Google** est l'Identity Provider : il confirme à GitHub qu'il s'agit bien d'Alice.
- **GitHub** reste l'Authorization Server : il délivre le jeton d'accès à notre application.

```mermaid
sequenceDiagram
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(notre application)
    participant G as Authorization Server<br/>(GitHub)
    participant I as Identity Provider<br/>(Google)

    C->>A: Redirige Alice vers GitHub
    A->>G: Clique sur « Continue with Google »

    rect rgba(251, 188, 5, 0.15)
        Note over A,I: Authentification : qui est cet utilisateur ?
        G-->>A: Redirige Alice vers Google
        A->>I: Login / mot de passe Google
        I-->>G: C'est bien Alice
    end

    rect rgba(66, 133, 244, 0.15)
        Note over A,G: Autorisation : que peut faire l'application ?
        A->>G: Donne son accord
        G-->>C: Code (via le navigateur d'Alice)
        C->>G: code + client_id + client_secret
        G-->>C: Jeton d'accès GitHub
    end
```

Google n'échange jamais avec notre application, et GitHub ne voit jamais le mot de passe Google d'Alice.

Pour notre application, rien ne change : elle reçoit un jeton de GitHub, sans savoir comment Alice s'est connectée.

## La faille : un access token n'est pas une preuve d'identité

> [!definition] On ne sait pas qui utilise le jeton
> **Un jeton d'accès ne dit pas qui nous l'envoie : Alice, ou quelqu'un qui a récupéré son jeton ?**

### 1. L'attaquant récupère un jeton d'Alice

Un jeu malveillant propose « Se connecter avec GitHub ». Alice accepte, et le jeu obtient un jeton d'accès à son nom : `gho_xxx`.

Rien d'anormal jusqu'ici : c'est le fonctionnement prévu par OAuth 2.0. Mais l'attaquant, qui a créé le jeu, possède maintenant un jeton **valide** d'Alice. Il va essayer de l'utiliser sur notre application.

### 2. Notre application est mal codée

Notre application expose un endpoint `GET /commandes`, qui renvoie les commandes de l'utilisateur connecté. Voici comment nous l'avons codé :

1. L'endpoint accepte n'importe quel jeton d'accès GitHub.
2. Comme le jeton ne dit pas qui est l'utilisateur, nous appelons l'API GitHub (`GET api.github.com/user`) avec ce jeton.
3. GitHub répond « alice ».
4. Nous renvoyons les commandes d'Alice.

### 3. L'attaquant se fait passer pour Alice

Il lui suffit d'envoyer le jeton récupéré par le jeu :

```bash
curl https://notre-application.com/commandes \
  -H "Authorization: Bearer gho_xxx"
```

```mermaid
sequenceDiagram
    participant A as Alice
    participant J as Attaquant<br/>(jeu malveillant)
    participant V as Notre application
    participant G as GitHub

    rect rgba(66, 133, 244, 0.15)
        Note over A,G: Alice se connecte au jeu
        A->>G: Accepte « Se connecter avec GitHub »
        G-->>J: Jeton d'accès gho_xxx
    end

    rect rgba(234, 67, 53, 0.15)
        Note over J,G: L'attaquant réutilise le jeton
        J->>V: GET /commandes avec gho_xxx
        V->>G: GET /user avec gho_xxx
        G-->>V: « alice »
        V-->>J: Commandes d'Alice
    end
```

L'attaquant a obtenu les commandes d'Alice, sans connaître son mot de passe.

### Où est l'erreur ?

GitHub n'a pas menti : le jeton est bien lié au compte d'Alice. C'est notre conclusion qui est fausse. Nous avons compris « c'est Alice qui nous appelle », alors que GitHub disait seulement « ce jeton donne accès au compte d'Alice ».

Nous n'avons pas vu non plus que le jeton avait été délivré **pour le jeu**, et pas pour notre application.


> [!important] Les deux règles à respecter
> Avec un [BFF]({{< relref "iam/oauth2/bff_spa_oauth/bff_oauth" >}}), le jeton d'accès reste entre Spring et GitHub :
> - **Ne jamais envoyer le jeton au navigateur** : personne ne peut l'y voler.
> - **Ne jamais accepter un jeton GitHub reçu dans une requête** : un jeton volé ailleurs, comme ici par le jeu, ne sert à rien sur notre application.

## La solution : OpenID Connect

[OpenID Connect]({{< relref "iam/oicd/index" >}}) (OIDC) ajoute à OAuth 2.0 ce qui lui manque : un **ID token**, une preuve d'identité signée et destinée à l'application. Il contient notamment :

- `sub` : **qui** est l'utilisateur
- `aud` : **pour quelle application** le jeton a été créé
- `iss` : **par qui** il a été délivré
- `exp` : **jusqu'à quand** il est valide

C'est `aud` qui bloque l'attaque précédente : l'ID token obtenu par le jeu contient le `client_id` du jeu. Notre application voit que ce n'est pas le sien et le refuse.

## À retenir

| | Alice s'authentifie ? | Ce que reçoit l'application |
| --- | --- | --- |
| **OAuth 2.0** | Oui, mais cela reste entre elle et GitHub | Une autorisation (*access token*) |
| **OpenID Connect** | Oui, et l'application en reçoit la preuve | Une preuve d'identité (*ID token*), en plus de l'*access token* |
