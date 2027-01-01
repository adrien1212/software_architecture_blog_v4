+++
title = "ID Token vs Access Token"
weight = 5
+++

> [!ressource] Ressource
> - [ID Token vs Access Token](https://www.stephane-robert.info/docs/services/identite/fondamentaux/oidc/#id-token-vs-access-token)

Ces deux jetons arrivent dans la même réponse du token endpoint, lorsqu'on échange `code` contre les *jetons*. Ils n'ont pourtant ni le même destinataire ni le même rôle : l'ID Token s'arrête chez le client qui l'a demandé, l'Access Token voyage vers les Resources Servers (APIs)

```mermaid
sequenceDiagram
    participant C as Relying Party<br/>(notre application)
    participant AS as OpenID Provider<br/>(Google)

    rect rgba(52, 168, 83, 0.15)
        C->>AS: (C) code + client_id + client_secret
        AS-->>C: (D) Jeton d'accès (access token)
        rect rgba(255, 152, 0, 0.35)
            AS-->>C: Ajout OIDC : ID token (dans la même réponse)
        end
    end
```

La requête est la même qu'en OAuth 2.0 :

```bash
curl -X POST https://oauth2.googleapis.com/token \
  -d "grant_type=authorization_code" \
  -d "client_id=VOTRE_CLIENT_ID" \
  -d "client_secret=VOTRE_CLIENT_SECRET" \
  -d "code=LE_CODE" \
  -d "redirect_uri=http://localhost:8080/callback"
```

C'est la réponse qui change, avec un champ de plus, l'`id_token` :

```json
{
  "access_token": "ya29.a0Af...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "openid https://www.googleapis.com/auth/userinfo.profile https://www.googleapis.com/auth/userinfo.email",
  "id_token": "eyJhbGciOiJSUzI1NiIs...eyJpc3MiOiJodHRwczov...SflKxwRJSMeKKF2QT4..."
}
```

Les deux jetons n'ont pas le même destinataire :

| Jeton | Destiné à | Sert à |
| --- | --- | --- |
| `access_token` | L'API (UserInfo, Google Calendar...) | Accéder à une ressource |
| `id_token` | Notre application | Savoir qui est Alice |


|     Aspect     |          ID Token         |          Access Token          |
|:--------------:|:-------------------------:|:------------------------------:|
| Consommé par   | Le client (Relying Party) | L'API (Resource Server)        |
| Contenu        | Identité de l'utilisateur | Permissions (scopes)           |
| Question       | "Qui est connecté ?"      | "Quels accès sont autorisés ?" |
| Format         | Toujours JWT              | JWT ou opaque                  |
| Durée de vie   | Courte (minutes)          | Courte (minutes)               |
| Envoyé à l'API | Non                       | Oui                            |