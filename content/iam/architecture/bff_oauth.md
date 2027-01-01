+++
title = "BFF"
weight = 10
+++

> [!ressource] Ressources
> - [RFC 10017 - 6.1 Backend for Frontend (BFF)](https://www.rfc-editor.org/info/rfc10017/#name-backend-for-frontend-bff)

> BFF becomes the OAuth client for the frontend application.

Cette architecture s'appelle *Backend For Frontend* (BFF). Spring gère toute la connexion et garde le jeton. ReactJS affiche les pages et appelle Spring, ReactJS ne sait même pas qu'OAuth2 existe.

## Les rôles

- **Resource Owner** : Alice
- **Client** : Spring (le BFF), c'est lui qui demande le jeton et qui le garde
- **Authorization Server** : Google, Auth0 ou Keycloak
- **Resource Server** : aucun. Un Resource Server est un serveur qui accepte un jeton d'accès pour donner une ressource, et ici tout est contenu dans une même application Spring

Une fois Alice connectée, OAuth2 a terminé son travail. Spring sait qui elle est grâce à l'ID token (OIDC), la session s'en souvient, et `GET /commandes` est une requête classique. **Le jeton d'accès n'est même pas utilisé, la session suffit à Spring pour savoir qui est Alice.**

> [!definition] Session + OAuth2/OICD
> Ici, nous allons combiner la notion de Session Tomcat (JSESSIONID) avec OAuth2
> - OAuth 2.0 et OpenID Connect servent à se connecter avec Google
> - La session sert à rester connecté à notre application
>
> => On dit que **Spring est Client OAuth2**

## Le flux

```mermaid
sequenceDiagram
    participant R as ReactJS<br/>(navigateur d'Alice)
    participant S as Spring<br/>(Client)
    participant G as Authorization Server<br/>(Google)
    participant B as Base de données

    rect rgba(66, 133, 244, 0.15)
        Note over R,G: Connexion : OAuth2 + OIDC
        R->>S: Clique sur « Se connecter »
        Note over S: Crée une session anonyme<br/>et y met le state
        S-->>R: Cookie JSESSIONID + redirection vers Google avec le state
        R->>G: Login / mot de passe
        G-->>R: Redirection avec le code + state
        R->>S: code + state + JSESSIONID
        Note over S: Compare le state<br/>avec celui de la session
        S->>G: code + client_id + client_secret
        G-->>S: ID token + jeton d'accès
        Note over S: Enregistre Alice dans la session
        S-->>R: Nouveau cookie JSESSIONID
    end

    rect rgba(52, 168, 83, 0.15)
        Note over R,B: Ensuite : la session suffit
        R->>S: GET /commandes + JSESSIONID
        Note over S: Retrouve Alice dans la session
        S->>B: Cherche les commandes d'Alice
        B-->>S: Commandes
        S-->>R: Commandes d'Alice
    end
```

### 1. Alice clique sur « Se connecter »

ReactJS affiche le bouton, mais ce n'est qu'un lien vers Spring :

```html
<a href="/oauth2/authorization/google">Se connecter</a>
```

Spring crée une session pour y garder le `state`, puis redirige Alice vers Google :

```http
HTTP/1.1 302 Found
Set-Cookie: JSESSIONID=123
Location: https://accounts.google.com/...&state=xK92fP
```

Contenu de la session côté Spring :

```text
session 123 → state = xK92fP
```

Alice a un cookie, mais elle n'est pas encore connectée.

### 2. Alice se connecte chez Google

Alice saisit son login et son mot de passe chez Google, donc ni ReactJS ni Spring ne les voient. Google la renvoie ensuite vers Spring, et non vers ReactJS :

```http
GET /login/oauth2/code/google?code=CODE_ALICE&state=xK92fP HTTP/1.1
Host: monapp.com
Cookie: JSESSIONID=123
```

Spring compare le `state` de l'URL avec celui de la session 123, puis échange le code contre les jetons. Seul l'`id_token` nous intéresse ici, car il dit qui est Alice, alors que l'`access_token` servirait à appeler une API de Google, ce que nous ne faisons pas.

### 3. La session devient celle d'Alice

Spring enregistre Alice dans la session, change son identifiant et la renvoie vers la page d'accueil de ReactJS :

```http
HTTP/1.1 302 Found
Set-Cookie: JSESSIONID=456
Location: /
```

```text
Avant : session 123 → state = xK92fP          (anonyme)
Après : session 456 → utilisateur = Alice     (connectée)
```

### 4. ReactJS affiche les commandes

ReactJS appelle Spring sans s'occuper de la connexion :

```js
const response = await fetch("/commandes");
```

Le navigateur ajoute le cookie tout seul :

```http
GET /commandes HTTP/1.1
Host: monapp.com
Cookie: JSESSIONID=456
```

Spring ouvre la session 456, y trouve Alice et cherche ses commandes en base. Aucun jeton d'accès n'est utilisé.

