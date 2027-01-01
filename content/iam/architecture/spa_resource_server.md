+++
title = "SPA (bis)"
weight = 25
+++

Reprenons l'exemple du [BFF (bis)]({{< relref "iam/oauth2/bff_spa_oauth/bff_resource_server" >}}) avec une [SPA]({{< relref "iam/oauth2/bff_spa_oauth/spa_oauth" >}}). L'application doit toujours noter l'horaire de livraison dans le Google Agenda d'Alice quand elle passe commande.

Spring reçoit déjà un jeton de ReactJS, donc on se dit qu'il n'a qu'à le transmettre à Google. Ça ne marche pas. Ce jeton a été créé par Auth0 pour notre API, Google Calendar n'en voudra pas, et il nous en faut donc un deuxième, créé cette fois par Google.

## Les rôles

Qui dit deux jetons dit deux échanges OAuth2, et les rôles ne sont pas les mêmes dans les deux :

|                          | **Se connecter à l'application** | **Accéder à l'agenda**  |
| ------------------------ | -------------------------------- | ----------------------- |
| **Resource Owner**       | Alice                            | Alice                   |
| **Client**               | ReactJS                          | Spring                  |
| **Authorization Server** | Auth0                            | Google                  |
| **Resource Server**      | Spring                           | API Google Calendar     |

> [!definition] Spring a deux rôles
> Spring reste Resource Server, puisque ReactJS lui envoie un jeton à vérifier, mais il devient aussi Client le jour où il doit lui-même envoyer un jeton à Google Calendar.
>
> => Une même application peut avoir les deux rôles

Ça se voit bien dans la configuration de Spring :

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

Il n'y a qu'un seul `client_secret`, celui de Google, parce que Spring doit lui prouver son identité. Pour vérifier les jetons d'Auth0, une clé publique suffit.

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

Rien ne change par rapport à l'exemple [SPA]({{< relref "iam/oauth2/bff_spa_oauth/spa_oauth" >}}), ReactJS reçoit un jeton d'Auth0 et l'enverra à Spring à chaque requête.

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

ReactJS ne peut rien faire de ce code sans le `client_secret`. Spring, lui, l'a, et il échange le code contre le jeton de Google.

Dans le BFF nous avions le `JSESSIONID` pour retrouver Alice et son jeton, mais ici il n'y en a pas, et la seule chose que Spring reçoit à chaque requête c'est le jeton Auth0, donc il y lit l'identifiant d'Alice (champ `sub`) et s'en sert de clé pour ranger le jeton Google dans une Map ou dans Redis :

```text
auth0|alice123 → access_token  = ya29.a0Af...
                 refresh_token = 1//0g...
```

L'`access_token` de Google ne dure qu'une heure. C'est pour ça que nous avons mis `access_type=offline` dans l'URL, Google nous donne alors aussi un `refresh_token`, et Spring peut demander un nouveau jeton sans déranger Alice.

### 3. Alice passe commande

ReactJS appelle Spring avec le jeton d'Auth0 :

```http
POST /commandes HTTP/1.1
Host: monapp.com
Authorization: Bearer <jeton Auth0>
```

Spring vérifie le jeton et enregistre la commande. Il va ensuite chercher le jeton Google d'Alice dans la Map ou dans Redis pour appeler Google Calendar :

```http
POST /calendar/v3/calendars/primary/events HTTP/1.1
Host: www.googleapis.com
Authorization: Bearer <jeton Google>
```

Attention à ne pas inverser les deux jetons, chacun ne marche que pour une seule API.

