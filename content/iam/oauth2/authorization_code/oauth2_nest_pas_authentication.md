+++
title = "Oauth2 != Authentification"
weight = 99
+++

> [!ressource] Ressource
> [User Authentication with OAuth 2.0](https://oauth.net/articles/authentication/)

Nous l'avions évoqué dans l'introduction : *OAuth 2.0 est un framework **d'autorisation** qui permet à une application d'obtenir un accès limité à une ressource, au nom de son propriétaire, sans connaître son mot de passe.*

L'authentification cherche à savoir **qui est l'utilisateur**, alors que l'autorisation dit **ce que l'application a le droit de faire**. OAuth 2.0 répond seulement à la deuxième question.

> A full authentication protocol will probably also tell you a number of attributes about this user, such as a unique identifier, an email address [...] OAuth says absolutely nothing about the user, nor does it say how the user proved their presence or even if they're still there.

## Alice se connecte bien chez GitHub

Dans le flux [Authorization Code]({{< relref "iam/oauth2/authorization_code/index" >}}), Alice saisit bien son login et son mot de passe, mais elle le fait chez GitHub et pas dans notre application. GitHub est donc à la fois l'**Identity Provider**, parce qu'il gère le compte d'Alice et vérifie son identité, et l'**Authorization Server**, parce qu'il recueille son accord et délivre ensuite le jeton d'accès.

OAuth 2.0 demande à GitHub de vérifier l'identité d'Alice sans préciser comment (mot de passe, passkey, Continue with Google, etc.), et il ne prévoit rien pour transmettre cette identité à notre application.

> [!definition] On ne sait pas qui est connecté
> **À la fin, on reçoit seulement un jeton d'accès.** Il signifie « le porteur de ce jeton peut lire les projets », mais il ne dit ni qui est l'utilisateur ni s'il est encore là, et ceci peut conduire à une faille de sécurité (voir plus bas).

### Deux rôles qui peuvent être séparés

Petite parenthèse en dehors du cours OAuth2 : Alice peut aussi cliquer sur « Continue with Google » quand elle arrive sur la page de connexion de GitHub.

![Page de connexion à GitHub, avec le bouton Continue with Google](githubauthorize0.png)

L'Identity Provider devient alors Google, qui confirme à GitHub qu'il s'agit bien d'Alice, tandis que GitHub reste l'Authorization Server et délivre toujours le jeton d'accès à notre application.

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

Pour notre application, rien ne change. Elle n'échange jamais avec Google et reçoit un jeton de GitHub sans savoir comment Alice s'est connectée. De son côté, GitHub ne voit jamais le mot de passe Google d'Alice.

## La faille : un access token n'est pas une preuve d'identité

> [!definition] On ne sait pas qui utilise le jeton
> **Un jeton d'accès ne dit pas qui nous l'envoie : Alice, ou quelqu'un qui a récupéré son jeton ?**

### 1. L'attaquant récupère un jeton d'Alice

Un jeu malveillant propose « Se connecter avec GitHub ». Alice accepte, et le jeu obtient un jeton d'accès à son nom, `gho_xxx`. Jusque-là c'est le fonctionnement prévu par OAuth 2.0, sauf que l'attaquant qui a créé le jeu possède maintenant un jeton valide d'Alice, et qu'il va essayer de l'utiliser sur notre application.

### 2. Notre application est mal codée

Notre application expose un endpoint `GET /commandes`, qui renvoie les commandes de l'utilisateur connecté. Nous l'avons codé pour qu'il accepte n'importe quel jeton d'accès GitHub ([c'est la stratégie SPA]({{< relref "spa_oauth" >}})). Comme le jeton ne dit pas qui est l'utilisateur, nous appelons l'API GitHub (`GET api.github.com/user`) avec ce jeton, GitHub répond « alice », et nous renvoyons les commandes d'Alice.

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

### Notre erreur

Quand GitHub répond « alice », il dit seulement que ce jeton donne accès au compte d'Alice. Nous, nous avons compris que c'était Alice qui nous appelait. Nous n'avons pas vu non plus que le jeton avait été délivré pour le jeu, et pas pour notre application.


> [!important] Les deux règles à respecter
> Avec un [BFF]({{< relref "iam/oauth2/bff_spa_oauth/bff_oauth" >}}), le jeton d'accès reste entre Spring et GitHub :
> - **Ne jamais envoyer le jeton au navigateur** : personne ne peut l'y voler.
> - **Ne jamais accepter un jeton GitHub reçu dans une requête** : un jeton volé ailleurs, comme ici par le jeu, ne sert à rien sur notre application.

## La solution : OpenID Connect

[OpenID Connect]({{< relref "iam/oidc/index" >}}) (OIDC) ajoute à OAuth 2.0 ce qui lui manque : un **ID token**, une preuve d'identité signée et destinée à l'application. On y trouve l'identifiant de l'utilisateur (`sub`), l'application pour laquelle le jeton a été créé (`aud`), celui qui l'a délivré (`iss`) et sa date d'expiration (`exp`).

Dans notre attaque, l'ID token obtenu par le jeu contient le `client_id` du jeu dans le champ `aud`, donc notre application le refuse.

## À retenir

| | Alice s'authentifie ? | Ce que reçoit l'application |
| --- | --- | --- |
| **OAuth 2.0** | Oui, mais cela reste entre elle et GitHub | Une autorisation (*access token*) |
| **OpenID Connect** | Oui, et l'application en reçoit la preuve | Une preuve d'identité (*ID token*), en plus de l'*access token* |
