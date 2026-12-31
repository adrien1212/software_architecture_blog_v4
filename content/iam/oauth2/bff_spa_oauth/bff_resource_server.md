+++
title = "BFF (bis)"
weight = 15
+++

Dans l'exemple [précédent]({{< relref "bff_oauth" >}}), nous n'avions pas de *Resource Server*. Ajoutons-en un. Quand Alice passe une commande, l'application va maintenant noter l'horaire de livraison dans son Google Agenda.

## Les rôles

- **Resource Owner** : Alice, à qui appartient l'agenda
- **Client** : Spring (le BFF)
- **Authorization Server** : Google
- **Resource Server** : l'API Google Calendar

Les commandes restent dans la base de données de Spring. L'agenda, lui, est chez Google, et c'est pour y écrire qu'il nous faut un jeton d'accès.

> [!definition] À quoi sert chaque élément
> L'`id_token` sert une seule fois, à la connexion, pour savoir qui est Alice. Ensuite c'est le `JSESSIONID` qui permet à Spring de la reconnaître à chaque requête, et l'`access_token` n'intervient que lorsque Spring doit écrire dans son agenda.

## Le flux

```mermaid
sequenceDiagram
    participant R as ReactJS<br/>(navigateur d'Alice)
    participant S as Spring<br/>(Client)
    participant G as Authorization Server<br/>(Google)
    participant B as Base de données
    participant D as Resource Server<br/>(API Google Calendar)

    rect rgba(66, 133, 244, 0.15)
        Note over R,G: Connexion : OAuth2 + OIDC
        R->>S: Clique sur « Se connecter »
        Note over S: Crée une session anonyme<br/>et y met le state
        S-->>R: Cookie JSESSIONID + redirection vers Google avec le state + scope de l'agenda
        R->>G: Login / mot de passe + accord pour l'agenda
        G-->>R: Redirection avec le code + state
        R->>S: code + state + JSESSIONID
        Note over S: Compare le state<br/>avec celui de la session
        S->>G: code + client_id + client_secret
        G-->>S: ID token + jeton d'accès
        Note over S: Enregistre Alice<br/>et garde le jeton d'accès
        S-->>R: Nouveau cookie JSESSIONID
    end

    rect rgba(52, 168, 83, 0.15)
        Note over R,D: Alice passe commande
        R->>S: POST /commandes + JSESSIONID
        Note over S: Retrouve Alice<br/>et son jeton d'accès
        S->>B: Enregistre la commande
        S->>D: Ajoute la livraison à l'agenda + jeton d'accès
        D-->>S: Événement créé
        S-->>R: Commande validée
    end
```

La connexion ne change presque pas, donc je ne détaille que les différences.

### 1. Spring demande l'accès à l'agenda

Ce n'est pas parce qu'Alice se connecte avec Google que nous avons accès à son agenda. Il faut le demander, avec un scope :

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope:
              - openid
              - profile
              - https://www.googleapis.com/auth/calendar.events
```

Nous avions déjà besoin de `openid` et `profile` pour savoir qui est Alice. Le nouveau, c'est `calendar.events`, qui permet de lire et modifier les événements de son agenda, et comme ce n'est pas rien, Google affiche une page à Alice pour lui demander si elle est d'accord avant de nous donner quoi que ce soit (c'est l'accord du *Resource Owner*).

### 2. Spring garde le jeton d'accès

Après la connexion, Google renvoie les deux jetons à Spring :

```json
{
  "access_token": "ya29.a0Af...",
  "id_token": "eyJhbGciOi...",
  "token_type": "Bearer",
  "expires_in": 3599
}
```

Avant, nous ne nous servions que de l'`id_token`. Là, il nous faut les deux :

```text
session 456 → utilisateur = Alice
              access_token = ya29.a0Af...
```

> [!note] Avec Spring
> Pour simplifier, nous disons que le jeton d'accès est dans la session. Par défaut, Spring le garde dans un espace séparé, toujours côté serveur, et le retrouve grâce à l'utilisateur de la session.

### 3. Alice passe commande

```mermaid
sequenceDiagram
    participant R as ReactJS<br/>(navigateur d'Alice)
    participant S as Spring<br/>(Client)
    participant D as Resource Server<br/>(API Google Calendar)

    R->>S: POST /commandes + JSESSIONID=456
    Note over S: Session 456 → Alice<br/>et son jeton d'accès
    S->>D: POST /calendar/v3/calendars/primary/events + jeton d'accès
    D-->>S: Événement créé
    S-->>R: Commande validée
```

ReactJS appelle Spring, avec le cookie :

```http
POST /commandes HTTP/1.1
Host: monapp.com
Cookie: JSESSIONID=456
Content-Type: application/json

{ "produit": "Clavier", "quantite": 1 }
```

Spring enregistre la commande, calcule l'horaire de livraison, puis appelle à son tour Google Calendar, mais avec le jeton d'accès :

```http
POST /calendar/v3/calendars/primary/events HTTP/1.1
Host: www.googleapis.com
Authorization: Bearer ya29.a0Af...
Content-Type: application/json

{
  "summary": "Livraison de votre commande",
  "start": { "dateTime": "2027-01-05T14:00:00+01:00" },
  "end": { "dateTime": "2027-01-05T16:00:00+01:00" }
}
```

ReactJS ne voit jamais le jeton d'accès, et Google Calendar ne voit jamais le `JSESSIONID`.

## Ce qui change par rapport au premier exemple

|                      | **BFF**                      | **BFF (bis)**                        |
| -------------------- | ---------------------------- | ------------------------------------ |
| Resource Server      | Aucun                        | API Google Calendar                  |
| Scopes               | `openid`, `profile`          | `openid`, `profile`, `calendar.events` |
| `access_token`       | Pas utilisé                  | Envoyé à Google Calendar             |
| Côté ReactJS         | Un cookie                    | Un cookie, rien ne change            |

Le BFF peut donc appeler autant d'API qu'il veut, ReactJS n'en sait rien.
