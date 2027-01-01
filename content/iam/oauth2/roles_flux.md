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

Voici les échanges simplifiés entre les quatre rôles avec le flux *Authorization Code*, le plus courant [^2]. Nous reviendrons en détail sur ce flux, avec les requêtes, dans la page [Authorization Code]({{< relref "iam/oauth2/authorization_code" >}}).


```mermaid
sequenceDiagram
    participant RO as Resource Owner<br/>(Alice, navigateur)
    participant C as Client<br/>(app de rendez-vous)
    participant AS as Authorization Server<br/>(Google)
    participant RS as Resource Server<br/>(API Google Calendar)

    rect rgba(66, 133, 244, 0.15)
        Note over RO,AS: Alice donne son accord
        C->>RO: (A) Redirige Alice vers Google<br/>
        RO->>AS: Login / mot de passe + accord
        AS-->>RO: (B) Obient un code temporaire
        RO->>C: Transmet le code
    end

    rect rgba(52, 168, 83, 0.15)
        Note over C,AS: Le client échange le code, sans Alice
        C->>AS: (C) code + client_id + client_secret
        AS-->>C: (D) Jeton d'accès (access token)
    end

    C->>RS: (E) Jeton d'accès
    RS-->>C: (F) Événements de l'agenda
```

- **(A)** Le client redirige Alice vers l'*authorization server*, avec son `client_id` pour indiquer quelle application fait la demande. Alice se connecte directement chez Google et donne son accord, le client ne voit jamais son mot de passe.
- **(B)** L'*authorization server* renvoie Alice vers le client avec un `code` temporaire, qui représente son accord. C'est ce que la RFC appelle un *authorization grant*.
- **(C)** Le client envoie ce `code` à l'*authorization server*, avec son `client_id` et son `client_secret` pour prouver son identité. Il obtient ces deux valeurs en [enregistrant l'application]({{< relref "client_registration" >}}).
- **(D)** L'*authorization server* vérifie le `code` et le `client_secret`. S'ils sont valides, il délivre un jeton d'accès.
- **(E)** Le client demande la ressource protégée au *resource server* en présentant le jeton d'accès.
- **(F)** Le *resource server* vérifie le jeton d'accès. S'il est valide, il renvoie la ressource protégée.


### Authorization Server VS Resource Server

On confond souvent les deux *Server*. Google, par exemple, a un seul serveur d'autorisation mais possède plusieurs API (*resource servers*) capables de comprendre le *jeton d'accès* qu'il délivre.

L'application de rendez-vous a besoin de lire l'agenda d'Alice (API Google Calendar, premier Resource Server) et de retrouver ses emails de confirmation (API Gmail, second Resource Server). Elle demande les deux autorisations en une seule fois avec deux *scopes*, `calendar.readonly` pour l'agenda et `gmail.readonly` pour les emails :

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

Le client envoie le même jeton dans l'en-tête `Authorization` des deux requêtes :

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

L'*authorization server* délivre le jeton, mais n'héberge ni l'agenda ni les emails. Les *resource servers*, eux, ne délivrent pas de jeton, ils vérifient que celui qu'ils reçoivent est valide et contient le *scope* nécessaire. Si Alice n'avait accordé que `calendar.readonly`, le jeton fonctionnerait avec l'API Calendar, mais l'API Gmail refuserait la requête (`403 Forbidden`).

## Access Token

Le jeton d'accès (*access token*) est une chaîne de caractères que le client présente au *resource server* pour accéder à une ressource protégée [^3]. Il remplace le mot de passe d'Alice, que l'application de rendez-vous ne connaît jamais. Contrairement à un mot de passe, il expire (souvent au bout d'une heure) et ne permet que ce qu'Alice a accepté, grâce aux *scopes*.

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

Le client envoie l'`access_token` aux API, et le `token_type` lui dit comment, ici dans l'en-tête `Authorization: Bearer ...`. Le reste donne les limites du jeton : sa durée de validité en secondes (`expires_in`, ici une heure) et les permissions accordées (`scope`).

### Les scopes

Un *scope* représente une permission, et le client indique ceux qu'il souhaite dans sa demande d'autorisation, séparés par des espaces [^4] :

```text
scope=calendar.readonly gmail.readonly
```

Google affiche alors ces permissions à Alice sur un écran de consentement. Si elle accepte, le jeton délivré porte ces *scopes*, et chaque API les vérifie :

| Action demandée | Scope nécessaire | Résultat |
| --- | --- | --- |
| Lire l'agenda | `calendar.readonly` | Autorisé |
| Lire les emails | `gmail.readonly` | Autorisé |
| Envoyer un email | `gmail.send` | Refusé (`403 Forbidden`) |

OAuth 2.0 ne définit pas les *scopes*, chaque *authorization server* choisit les siens. Chez Google, leur nom complet est une URL, par exemple `https://www.googleapis.com/auth/calendar.readonly`, mais nous utilisons ici la forme courte pour simplifier.


[^1]: https://www.rfc-editor.org/info/rfc6749/#section-1.1
[^2]: https://www.rfc-editor.org/rfc/rfc6749#section-4.1
[^3]: https://www.rfc-editor.org/rfc/rfc6749#section-1.4
[^4]: https://www.rfc-editor.org/rfc/rfc6749#section-3.3