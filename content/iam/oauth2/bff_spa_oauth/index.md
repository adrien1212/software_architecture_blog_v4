+++
title = "BFF vs SPA Oauth2"
weight = 70
+++

> [!ressource] Ressources
> - [The Backend for Frontend Pattern (Auth0)](https://auth0.com/blog/the-backend-for-frontend-pattern-bff)
> - [React + Spring Boot OAuth2 Authentication: SPA or BFF?](https://www.itechguides.com/react-spring-boot-authentication-choose-and-build-an-oauth2-flow)
> - [BFF vs SPA OAuth: Which Architecture Is Safer?](https://namoid.in/blog/bff-vs-spa-oauth-security)

> [!warning] Avoir compris OAuth2
> J'ai moi-même fait l'erreur : avant de lire cette page, vous devez comprendre [OAuth2]({{< relref "iam/oauth2/index" >}}). Sinon, vous ne comprendrez ni les schémas ni les noms utilisés (Client, Resource Server, etc.).

Ce site parle d'architecture, alors étudions une question commune lorsqu'on souhaite implémenter l'authentification dans notre application :
- Est-ce au backend de gérer l'authentification, et le frontend n'est que consommateur ? (BFF)
- Est-ce au frontend de gérer l'authentification, et le backend vérifie seulement si c'est valide ? (SPA)

En effet, à la fin du flux [Authorization Code]({{< relref "iam/oauth2/authorization_code/index" >}}), Google ou GitHub nous retourne un jeton d'accès. Qu'en fait-on ?
- On le conserve dans le backend ? Si oui, quelles conséquences sur l'architecture ? (voir [BFF]({{< relref "iam/oauth2/bff_spa_oauth/bff_oauth" >}}))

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

- On le garde dans le navigateur de l'utilisateur ? Si oui, quelles conséquences sur l'architecture et la sécurité ? (voir [SPA]({{< relref "iam/oauth2/bff_spa_oauth/spa_oauth" >}}))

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

## BFF et SPA expliqués

- **BFF** (*Backend For Frontend*) : un backend dédié à un frontend (un pour le web, un pour le mobile) [^1]. Il gère la connexion et garde le jeton, le navigateur n'a qu'un cookie de session.
- **SPA** (*Single Page Application*) : une application qui s'exécute dans le navigateur, comme ReactJS. Ici, elle gère elle-même la connexion et envoie le jeton au backend.

Suivant l'architecture utilisée, nos composants (Frontend/Backend) n'auront pas le même [rôle au sens OAuth]({{< relref "roles_flux" >}})

## Notre application fil rouge

Dans les prochaines sections, nous allons présenter les deux architectures. Pour ce faire, nous allons créer une application permettant à Alice de se connecter et de consulter ses commandes.


[^1]: https://samnewman.io/patterns/architectural/bff/
