+++
title = "SPA (bis)"
weight = 25
+++

Reprenons l'exemple du [BFF (bis)]({{< relref "iam/oauth2/bff_spa_oauth/bff_resource_server" >}}) avec une [SPA]({{< relref "iam/oauth2/bff_spa_oauth/spa_oauth" >}}) : lorsqu'Alice passe une commande, l'application ajoute l'horaire de livraison dans son Google Agenda.

On pourrait penser qu'il suffit à Spring de renvoyer à Google le jeton reçu de ReactJS. Mais ce jeton a été créé par Auth0 pour **notre** API, Google Calendar le refuserait. Il nous faut donc un deuxième jeton, créé par Google.

## Les rôles

Il y a maintenant deux échanges OAuth2, et chacun a ses propres rôles :

|                          | **Se connecter à l'application** | **Accéder à l'agenda**  |
| ------------------------ | -------------------------------- | ----------------------- |
| **Resource Owner**       | Alice                            | Alice                   |
| **Client**               | ReactJS                          | Spring                  |
| **Authorization Server** | Auth0                            | Google                  |
| **Resource Server**      | Spring                           | API Google Calendar     |

> [!definition] Spring a deux rôles
> - Pour ReactJS, Spring est Resource Server : il reçoit un jeton et le vérifie
> - Pour Google Calendar, Spring est Client : il possède un jeton et l'envoie
>
> => Client et Resource Server sont des rôles, une même application peut avoir les deux

On retrouve ces deux rôles dans la configuration de Spring :

```yaml
spring:
  security:
    oauth2:

      # Resource Server : vérifie les jetons d'Auth0 envoyés par ReactJS
      resourceserver:
        jwt:
          issuer-uri: https://monapp.eu.auth0.com/
          audiences: https://api.monapp.com

      # Client : obtient un jeton de Google pour l'agenda d'Alice
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            redirect-uri: https://monapp.com/agenda/callback
            scope: https://www.googleapis.com/auth/calendar.events
```

Côté Resource Server, il n'y a aucun secret : Spring vérifie les jetons avec la clé publique d'Auth0. Côté Client, il faut un `client_secret`, car Spring doit prouver son identité à Google.

## Le flux

```mermaid
sequenceDiagram
    participant R as ReactJS<br/>(navigateur d'Alice)
    participant O as Auth0
    participant S as Spring
    participant G as Google
    participant D as API Google Calendar

    rect rgba(66, 133, 244, 0.15)
        Note over R,O: 1. Alice se connecte
        R->>O: Connexion
        O-->>R: Jeton Auth0
    end

    rect rgba(251, 188, 5, 0.15)
        Note over R,G: 2. Alice connecte son agenda (une seule fois)
        R->>G: Redirection avec state + scope de l'agenda
        G-->>R: Redirection avec le code + state
        Note over R: Compare le state
        R->>S: code + jeton Auth0
        Note over S: Vérifie le jeton Auth0<br/>=> c'est Alice
        S->>G: code + client_id + client_secret
        G-->>S: Jeton Google
        Note over S: Enregistre le jeton Google<br/>d'Alice (Redis, Map<>)
    end

    rect rgba(52, 168, 83, 0.15)
        Note over R,D: 3. Alice passe commande
        R->>S: POST /commandes + jeton Auth0
        Note over S: Vérifie le jeton Auth0<br/>et retrouve le jeton Google
        S->>D: Ajoute la livraison + jeton Google
        D-->>S: Événement créé
        S-->>R: Commande validée
    end
```

### 1. Alice se connecte

Rien ne change par rapport à l'exemple [SPA]({{< relref "iam/oauth2/bff_spa_oauth/spa_oauth" >}}). ReactJS reçoit un jeton d'Auth0 et l'enverra à Spring à chaque requête.

### 2. Alice connecte son agenda

Alice clique sur « Connecter mon agenda ». ReactJS crée un `state`, le garde dans le navigateur et redirige Alice vers Google :

```text
https://accounts.google.com/o/oauth2/v2/auth?response_type=code
  &client_id=CLIENT_ID_GOOGLE
  &redirect_uri=https://monapp.com/agenda/callback
  &scope=https://www.googleapis.com/auth/calendar.events
  &access_type=offline
  &state=pL47sT
```

Alice donne son accord, et Google la renvoie vers ReactJS avec un code. ReactJS compare le `state`, puis transmet le code à Spring :

```http
POST /agenda/connexion HTTP/1.1
Host: monapp.com
Authorization: Bearer <jeton Auth0>
Content-Type: application/json

{ "code": "CODE_GOOGLE" }
```

ReactJS ne peut rien faire de ce code, il n'a pas le `client_secret`. C'est Spring qui l'échange contre le jeton de Google.

Spring doit ensuite garder ce jeton. Ici, il n'y a pas de `JSESSIONID` : c'est le jeton Auth0, envoyé à chaque requête, qui permet de retrouver Alice. Spring enregistre donc le jeton Google dans une Map ou dans Redis avec l'identifiant d'Alice, qu'il lit dans le jeton Auth0 (champ `sub`) :

```text
auth0|alice123 → access_token  = ya29.a0Af...
                 refresh_token = 1//0g...
```

L'`access_token` de Google expire au bout d'une heure. Le `refresh_token`, obtenu grâce à `access_type=offline`, permet à Spring d'en demander un nouveau sans déranger Alice.

### 3. Alice passe commande

ReactJS appelle Spring avec le jeton d'Auth0 :

```http
POST /commandes HTTP/1.1
Host: monapp.com
Authorization: Bearer <jeton Auth0>
```

Spring vérifie le jeton, enregistre la commande et retrouve le jeton Google d'Alice dans la Map ou dans Redis. Il appelle ensuite Google Calendar :

```http
POST /calendar/v3/calendars/primary/events HTTP/1.1
Host: www.googleapis.com
Authorization: Bearer <jeton Google>
```

Les deux requêtes se ressemblent, mais les jetons ne sont pas interchangeables. Chacun est fait pour une seule API.

