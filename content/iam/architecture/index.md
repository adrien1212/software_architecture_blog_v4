+++
title = "Client OAuth (BFF vs BBOC)"
weight = 30
+++

> [!ressource] Ressources
> - [The Backend for Frontend Pattern (Auth0)](https://auth0.com/blog/the-backend-for-frontend-pattern-bff)
> - [React + Spring Boot OAuth2 Authentication: SPA or BFF?](https://www.itechguides.com/react-spring-boot-authentication-choose-and-build-an-oauth2-flow)
> - [BFF vs SPA OAuth: Which Architecture Is Safer?](https://namoid.in/blog/bff-vs-spa-oauth-security)
> - [Browser-Based OAuth Client: The architecture you shouldn't be using](https://fusionauth.io/blog/browser-based-oauth-client-security-architecture)
> - [Best way to handle OAuth2 login when frontend is React and backend is Spring Boot](https://www.reddit.com/r/SpringBoot/comments/1o24pin/best_way_to_handle_oauth2_login_when_frontend_is/)

> [!warning] Prérequis
> Avant de lire ces pages dédiées à l'architecture d'une application avec OAuth2/OIDC, vous devez comprendre le protocole [OAuth2]({{< relref "iam/oauth2/index" >}}) et la couche d'authentification [OpenID Connect]({{< relref "iam/oidc/index" >}}). 

## La question - Qui est le *Client OAuth* : le backend ou le navigateur ?

> [!definition] Définition Client OAuth (rappel)
> Le *Client OAuth* réprésente l'application effectuant des requêtes sur des ressources protégées (*Resource Server*)

Dans le flux [Authorization Code]({{< relref "iam/oauth2/authorization_code/index" >}}), le Client Oauth était "notre application" (au sens large). Mais "notre application" est composée d'un frontend (ReactJS) et d'un backend (Spring). **Lequel des deux est réellement le Client OAuth**, celui qui échange le code et reçoit les jetons ?

La [RFC 10017 - section 6](https://www.rfc-editor.org/info/rfc10017/#section-6) présente trois architectures que nous pouvons mettre en place pour construire une application web protégée par OAuth2
> There are three main architectural patterns available when building browser-based applications that rely on OAuth for accessing protected resources:
> - A browser-based application that relies on a backend component for handling OAuth responsibilities and forwards all requests through the backend component ("Backend for Frontend" or "BFF")
> - A browser-based application that relies on a backend component for handling OAuth responsibilities but calls resource servers directly using the access token (token-mediating backend)
> - A browser-based application acting as the client, handling all OAuth responsibilities in the browser (browser-based OAuth client)
>
> Each of these architectural patterns offers a different trade-off between security and simplicity. The patterns in this section are presented in decreasing order of security.

Dans les pages suivantes nous présenterons Backend For Frontend (BFF) et Browser-based OAuth client (BBOC) pour répondre à la question **Lequel des deux est réellement le Client OAuth?**
- **Le backend gère l'ensemble du flux** : le frontend n'a jamais connaissance du jeton d'accès (BFF).
- ou **Le frontend authentifie l'utilisateur** : il transmet ensuite le jeton d'accès au backend, qui en vérifie seulement la validité (SPA/Browser-based OAuth).

## BFF et BBOC définition

- **Backend For Frontend** (*BFF*) : un backend dédié à un frontend (un pour le web, un pour le mobile) [^1]. Il gère la connexion et garde le jeton, le navigateur n'a qu'un cookie de session.
- **Browser-based OAuth client** (*BBOC* ou également *Single Page Application*) : une application qui s'exécute exclusivement dans le navigateur, et dont le backend ne contient pas les secrets

> Par abus de language, on parle de *SPA* au lieu de *BBOC*, c'est pour cette raison que vous retrouver des articles expliquant ces deux architectures sous le title *BFF vs SPA*

Suivant l'architecture utilisée, nos composants (Frontend/Backend) n'auront pas le même [rôle au sens OAuth]({{< relref "roles_flux" >}}).


## Est-ce au backend de gérer l'authentification, et le frontend n'est que consommateur ? (BFF)

```mermaid
sequenceDiagram
    participant A as Alice<br/>(navigateur)
    participant C as Client<br/>(notre application Spring)
    participant G as Authorization Server<br/>(GitHub)
    participant R as Resource Server<br/>(API GitHub)

    Note over A: Alice n'intervient pas

    rect rgba(52, 168, 83, 0.15)
        Note over C,R: Tout se passe entre serveurs
        C->>G: 3. code + client_id + client_secret
        G-->>C: Jeton d'accès
        C->>R: 4. Jeton d'accès
        R-->>C: Projets d'Alice
    end
```

## Est-ce au frontend de gérer l'authentification, et le backend vérifie seulement si c'est valide ? (BBOC)

> [!ressource] Ressource
> - [OAuth 2.0 for Browser-Based Apps](https://oauth.net/2/browser-based-apps/)

```mermaid
sequenceDiagram
    participant C as Client<br/>(ReactJS, dans le navigateur d'Alice)
    participant G as Authorization Server
    participant R as Resource Server

    rect rgba(234, 67, 53, 0.15)
        Note over C,R: Le jeton est dans le navigateur
        C->>G: 3. code + client_id + PKCE
        G-->>C: Jeton d'accès
        C->>R: 4. Jeton d'accès
        R-->>C: Ressource protégée
    end
```

### Rappel

Pour assurer la sécurité et obtenir un *jeton d'accès*, nous utilisons le triplet `<code, client_id, client_secret>` (voir [Echanger le code contre un jeton]({{< relref "iam/oauth2/authorization_code/#3-échanger-le-code-contre-un-jeton" >}})). Mais, lorsque notre application est exlusivement exécuté dans un navigateur le `client_secret` pourrait être lu par tout le monde. Ainsi nous devons utiliser [PKCE]({{< relref "iam/oauth2/authorization_code/PKCE" >}}) pour sécuriser l'échange





[^1]: https://samnewman.io/patterns/architectural/bff/
