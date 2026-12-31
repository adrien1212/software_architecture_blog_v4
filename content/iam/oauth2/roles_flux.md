+++
title = "Rôles et Flux Oauth2"
weight = 20
+++

## Les 4 rôles

Oauth2 définit 4 rôles [^1] :
- **Resource owner** : Entité capable d'accorder l'accès à une ressource protégée (Alice, le compte Google)
- **Resource server** : Serveur hébergeant les ressources protégées, capable d'accepter des requêtes portant sur ces ressources et d'y répondre à l'aide de jetons d'accès (= Google Calendar API)
- **Authorization server** : Serveur qui délivre des jetons d'accès au client, après avoir authentifié avec succès le propriétaire de la ressource et obtenu son autorisation. (= Keycloak, Auth0, GitHub OAuth)
- **Client** : Application effectuant des requêtes sur des ressources protégées (= l'application de rendez-vous)

## Le flux OAuth 2.0

La RFC 6749 décrit les échanges entre les quatre rôles de manière abstraite [^2] :

```mermaid
sequenceDiagram
    participant C as Client
    participant RO as Resource Owner
    participant AS as Authorization Server
    participant RS as Resource Server

    C->>RO: (A) Demande d'autorisation
    RO-->>C: (B) Autorisation accordée (authorization grant)
    C->>AS: (C) Authorization grant
    AS-->>C: (D) Jeton d'accès (access token)
    C->>RS: (E) Jeton d'accès
    RS-->>C: (F) Ressource protégée
```

- **(A)** Le client demande l'autorisation au *resource owner*. La demande peut lui être adressée directement (comme sur le schéma) ou, de préférence, indirectement, en passant par l'*authorization server* comme intermédiaire.
- **(B)** Le client reçoit un *authorization grant* : un justificatif qui représente l'autorisation du *resource owner*. Il prend la forme de l'un des quatre types définis dans la spécification, ou d'un type d'extension. Le type utilisé dépend de la méthode employée par le client pour demander l'autorisation et des types pris en charge par l'*authorization server*.
- **(C)** Le client demande un jeton d'accès en s'authentifiant auprès de l'*authorization server* et en présentant l'*authorization grant*.
- **(D)** L'*authorization server* authentifie le client et vérifie l'*authorization grant*. S'il est valide, **il délivre un jeton d'accès.**
- **(E)** Le client demande la ressource protégée au *resource server* en présentant le jeton d'accès.
- **(F)** Le *resource server* vérifie le jeton d'accès. S'il est valide, il renvoie la ressource protégée.

### Authorization Server VS Resource Server
Une confusion fréquente, concerne la différence entre les deux *Server*. Pour mieux comprendre les objectifs de chacun prenons l'exemple de Google.

Google a un seul serveur d'autorisation, mais possède plusieurs API (*resource servers*) capables de comprendre le *jeton d'accès* qu'il délivre.

Prenons l'application de rendez-vous. Elle a besoin de lire l'agenda d'Alice (API Google Calendar, premier Resource Server) et de retrouver ses emails de confirmation (API Gmail, second Resource Server). Elle demande les deux autorisations en une seule fois, à l'aide de *scopes* :

- `calendar.readonly` : lire l'agenda
- `gmail.readonly` : lire les emails

```mermaid
sequenceDiagram
    participant C as Client<br/>(app de rendez-vous)
    participant RO as Resource Owner<br/>(Alice)
    participant AS as Authorization Server<br/>(Google)
    participant Cal as Resource Server 1<br/>(API Google Calendar)
    participant Mail as Resource Server 2<br/>(API Gmail)

    C->>RO: (A) Demande d'accès à l'agenda et aux emails
    RO-->>C: (B) Autorisation accordée (authorization grant)
    C->>AS: (C) Authorization grant
    AS-->>C: (D) Un seul jeton d'accès (calendar.readonly + gmail.readonly)

    Note over C,Mail: Le même jeton est utilisé pour les deux API

    C->>Cal: (E1) Jeton d'accès
    Cal-->>C: (F1) Événements de l'agenda
    C->>Mail: (E2) Jeton d'accès
    Mail-->>C: (F2) Emails
```

Concrètement, le client envoie le même jeton dans l'en-tête `Authorization` des deux requêtes :

```http
GET /calendar/v3/calendars/primary/events HTTP/1.1
Host: www.googleapis.com
Authorization: Bearer ya29.a0Af...
```

```http
GET /gmail/v1/users/me/messages HTTP/1.1
Host: gmail.googleapis.com
Authorization: Bearer ya29.a0Af...
```

Chaque rôle a donc sa responsabilité :

- L'*authorization server* délivre le jeton, mais n'héberge ni l'agenda ni les emails.
- Les *resource servers* ne délivrent pas de jeton. Chacun vérifie que celui qu'il reçoit est valide et contient le *scope* nécessaire.

Si Alice n'avait accordé que `calendar.readonly`, le jeton fonctionnerait avec l'API Calendar, mais l'API Gmail refuserait la requête (`403 Forbidden`).

## Access Token

Le jeton d'accès (*access token*) est une chaîne de caractères que le client présente au *resource server* pour accéder à une ressource protégée [^3]. Il remplace le mot de passe : l'application de rendez-vous ne connaît jamais celui d'Alice.

Un jeton d'accès est limité :

- **dans le temps** : il expire (souvent au bout d'une heure)
- **dans ses droits** : il ne permet que ce qu'Alice a accepté, grâce aux *scopes*

### Exemple

À l'étape (D), l'*authorization server* répond au client avec un JSON qui contient le jeton d'accès :

```json
{
  "access_token": "ya29.a0Af...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "calendar.readonly gmail.readonly"
}
```

- `access_token` : le jeton à envoyer aux API
- `token_type` : la façon de l'utiliser, ici dans l'en-tête `Authorization: Bearer ...`
- `expires_in` : la durée de validité en secondes (ici, une heure)
- `scope` : les permissions accordées

### Les scopes

Un *scope* représente une permission. Le client indique les *scopes* souhaités dans sa demande d'autorisation, séparés par des espaces [^4] :

```text
scope=calendar.readonly gmail.readonly
```

Google affiche alors ces permissions à Alice sur un écran de consentement. Si elle accepte, le jeton délivré porte ces *scopes*, et chaque API les vérifie :

| Action demandée | Scope nécessaire | Résultat |
| --- | --- | --- |
| Lire l'agenda | `calendar.readonly` | Autorisé |
| Lire les emails | `gmail.readonly` | Autorisé |
| Envoyer un email | `gmail.send` | Refusé (`403 Forbidden`) |

Les *scopes* ne sont pas définis par OAuth 2.0 : chaque *authorization server* choisit les siens. Chez Google, leur nom complet est une URL, par exemple `https://www.googleapis.com/auth/calendar.readonly`. Nous utilisons ici la forme courte pour simplifier.


[^1]: https://www.rfc-editor.org/info/rfc6749/#section-1.1
[^2]: https://www.rfc-editor.org/rfc/rfc6749#section-1.2
[^3]: https://www.rfc-editor.org/rfc/rfc6749#section-1.4
[^4]: https://www.rfc-editor.org/rfc/rfc6749#section-3.3