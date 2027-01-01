+++
title = "Flux OIDC"
weight = 20
+++

C'est le flux *Authorization Code* d'[OAuth 2.0]({{< relref "roles_flux" >}}), avec les mêmes étapes (A) à (F). Sur le schéma :

- **En bleu et en vert** : identique à OAuth 2.0
- **En orange** : ce qui est propre à OIDC

```mermaid
sequenceDiagram
    participant RO as Resource Owner<br/>(Alice, navigateur)
    participant C as Relying Party<br/>(= Client OAuth, notre application)
    participant AS as OpenID Provider<br/>(= Authorization Server, Google)
    participant RS as UserInfo Endpoint<br/>(= Resource Server, Google)

    rect rgba(66, 133, 244, 0.15)
        Note over RO,AS: Identique à OAuth 2.0 : Alice donne son accord
        C->>RO: (A) Redirige Alice vers Google
        rect rgba(255, 152, 0, 0.35)
            Note over RO,C: Ajout OIDC : scope = openid profile email
        end
        RO->>AS: Login / mot de passe + accord
        AS-->>RO: (B) Obtient un code temporaire
        RO->>C: Transmet le code
    end

    rect rgba(52, 168, 83, 0.15)
        Note over C,AS: Identique à OAuth 2.0 : le client échange le code, sans Alice
        C->>AS: (C) code + client_id + client_secret
        AS-->>C: (D) Jeton d'accès (access token)
        rect rgba(255, 152, 0, 0.35)
            AS-->>C: Ajout OIDC : ID token (dans la même réponse)
        end
    end

    rect rgba(255, 152, 0, 0.35)
        Note over C: Ajout OIDC : vérifie l'ID token
        C-->>RO: Alice est connectée
    end

    opt Si l'application a besoin de plus d'informations sur Alice
        C->>RS: (E) Jeton d'accès
        RS-->>C: (F) Profil d'Alice (nom, email...)
    end
```

| Étape | OAuth 2.0 | Ce qu'OIDC ajoute |
| --- | --- | --- |
| (A) Redirection | `client_id`, `redirect_uri`, `scope` | Le scope `openid` |
| (B) Code temporaire | `code` | Rien |
| (C) Échange du code | `code`, `client_id`, `client_secret` | Rien |
| (D) Réponse | Le jeton d'accès | L'ID token, que l'application doit vérifier |
| (E) et (F) Appel d'API | Le jeton d'accès donne accès à une ressource | Une ressource standard, le UserInfo Endpoint |

Voyons chaque étape en détail, avec Google comme OpenID Provider. Comme pour OAuth 2.0, notre application est enregistrée auprès de Google, qui lui a fourni un `client_id` et un `client_secret`.

## 1. Rediriger Alice vers Google

```mermaid
sequenceDiagram
    participant RO as Resource Owner<br/>(Alice, navigateur)
    participant C as Relying Party<br/>(notre application)
    participant AS as OpenID Provider<br/>(Google)

    rect rgba(66, 133, 244, 0.15)
        C->>RO: (A) Redirige Alice vers Google
        rect rgba(255, 152, 0, 0.35)
            Note over RO,C: Ajout OIDC : scope = openid profile email
        end
        RO->>AS: Login / mot de passe + accord
    end
```

Alice clique sur « Se connecter avec Google », et notre application la redirige vers cette URL :

```text
https://accounts.google.com/o/oauth2/v2/auth
    ?response_type=code
    &client_id=VOTRE_CLIENT_ID
    &redirect_uri=http://localhost:8080/callback
    &scope=openid%20profile%20email
    &state=abc123
    &nonce=n-xyz789
```

Identique à OAuth 2.0 :

- `response_type=code` : nous voulons utiliser le flux *Authorization Code*
- `client_id` : indique à Google quelle application fait la demande
- `redirect_uri` : l'adresse où Google renverra Alice
- `state` : une valeur aléatoire que l'application vérifiera au retour d'Alice ([voir state]({{< relref "iam/oauth2/authorization_code/state" >}}))

Propre à OIDC :

- `scope=openid` : **c'est lui qui transforme la demande OAuth 2.0 en demande OIDC**. Sans lui, pas d'ID token. Les scopes `profile` et `email` demandent en plus le nom, la photo et l'email d'Alice (`%20` est un espace encodé)
- `nonce` : une valeur aléatoire que Google recopiera dans l'ID token. L'application la garde en session pour la comparer à l'étape 4

## 2. Recevoir le code

```mermaid
sequenceDiagram
    participant RO as Resource Owner<br/>(Alice, navigateur)
    participant C as Relying Party<br/>(notre application)
    participant AS as OpenID Provider<br/>(Google)

    rect rgba(66, 133, 244, 0.15)
        AS-->>RO: (B) Obtient un code temporaire
        RO->>C: Transmet le code
    end
```

Cette étape est identique à OAuth 2.0. Alice se connecte chez Google, donne son accord, puis Google la renvoie vers notre `redirect_uri` avec un `code` :

```text
http://localhost:8080/callback?code=LE_CODE&state=abc123
```

Notre application vérifie que le `state` est bien celui qu'elle a envoyé. Elle ne sait pas encore qui est Alice, le code ne contient aucune information sur elle.

## 3. Échanger le code contre les jetons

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

## 4. Vérifier l'ID token et connecter Alice

```mermaid
sequenceDiagram
    participant RO as Resource Owner<br/>(Alice, navigateur)
    participant C as Relying Party<br/>(notre application)
    participant AS as OpenID Provider<br/>(Google)

    rect rgba(255, 152, 0, 0.35)
        C->>AS: Demande les clés publiques (JWKS)
        AS-->>C: Clés publiques
        Note over C: Vérifie la signature,<br/>iss, aud, exp et nonce
        C-->>RO: Alice est connectée
    end
```

Cette étape n'existe pas en OAuth 2.0. L'ID token est un JWT, composé de trois parties séparées par des points : `header.payload.signature`. Une fois décodé, le *header* indique comment le jeton a été signé :

```json
{
  "alg": "RS256",
  "kid": "a1b2c3d4",
  "typ": "JWT"
}
```

Et le *payload* contient l'identité d'Alice :

```json
{
  "iss": "https://accounts.google.com",
  "aud": "VOTRE_CLIENT_ID",
  "sub": "110169484474386276334",
  "iat": 1798477200,
  "exp": 1798480800,
  "nonce": "n-xyz789",
  "name": "Alice Martin",
  "email": "alice@example.com",
  "email_verified": true
}
```

[N'importe qui peut fabriquer un JWT avec ce contenu, il ne faut donc pas le croire sans le vérifier]({{< relref "iam/oidc/flux/verifier_signature" >}}). Pour contrôler la signature, l'application récupère les clés publiques de Google, le JWKS (*JSON Web Key Set*) :

```bash
curl https://www.googleapis.com/oauth2/v3/certs
```

```json
{
  "keys": [
    {
      "kid": "a1b2c3d4",
      "kty": "RSA",
      "alg": "RS256",
      "use": "sig",
      "n": "0vx7agoebGcQSuu...",
      "e": "AQAB"
    }
  ]
}
```

Elle choisit la clé dont le `kid` est celui du *header*, puis effectue ces vérifications :

| Élément | Ce que l'on vérifie | Sinon |
| --- | --- | --- |
| `alg` | C'est l'algorithme attendu, ici `RS256` | Avec `alg: none`, un jeton sans signature serait accepté |
| Signature | Elle est valide avec la clé publique de Google | Le jeton a été fabriqué ou modifié |
| `iss` | C'est exactement `https://accounts.google.com` | Le jeton vient d'un autre fournisseur |
| `aud` | Il contient notre `client_id` | Le jeton a été créé pour une autre application |
| `exp` | La date n'est pas dépassée | Le jeton a expiré |
| `nonce` | C'est celui envoyé à l'étape 1 | Le jeton est rejoué depuis une autre connexion |

> Nous expliquons différentes faille si nous ne vérifions pas ces élements dans les pages [verifier aud]({{< relref "verifier_aud" >}}), [verifier iss]({{< relref "verifier_iss" >}}) et [comparer sub]({{< relref "verifier_sub" >}})

Si tout est correct, l'application cherche l'utilisateur avec le couple `iss` + `sub` :

```sql
SELECT id FROM users
WHERE iss = 'https://accounts.google.com'
  AND sub = '110169484474386276334';
```

Elle crée le compte s'il n'existe pas, puis ouvre une [session]({{< relref "iam/session" >}}). Alice est connectée.

> [!tip] En pratique
> Nous n'écrivons pas ces vérifications à la main. Spring Security (`oauth2Login()`) récupère les clés et contrôle l'ID token à notre place.

## 5. Récupérer le profil d'Alice (optionnel)

```mermaid
sequenceDiagram
    participant C as Relying Party<br/>(notre application)
    participant RS as UserInfo Endpoint<br/>(Google)

    C->>RS: (E) Jeton d'accès
    RS-->>C: (F) Profil d'Alice (nom, email...)
```

Alice est déjà connectée, mais l'ID token ne contient pas toujours tout son profil. L'application peut alors appeler le UserInfo Endpoint, comme n'importe quelle API OAuth 2.0, avec le **jeton d'accès** et non l'ID token :

```bash
curl https://openidconnect.googleapis.com/v1/userinfo \
  -H "Authorization: Bearer ACCESS_TOKEN"
```

```json
{
  "sub": "110169484474386276334",
  "name": "Alice Martin",
  "given_name": "Alice",
  "family_name": "Martin",
  "picture": "https://lh3.googleusercontent.com/a/...",
  "email": "alice@example.com",
  "email_verified": true
}
```

**L'application DOIT vérifier que le `sub` renvoyé par le UserInfo Endpoint est identique à celui de l'ID token validé**, conservé en session (par exemple dans la session Tomcat). S'ils sont différents, elle rejette la réponse.

Cette vérification protège contre la substitution de jeton : si un attaquant parvient à remplacer le jeton d'accès d'Alice par celui d'un autre utilisateur, le UserInfo Endpoint renvoie le profil de cet autre utilisateur. Sans comparaison des `sub`, l'application associerait ce profil à la session d'Alice.

=> L'application vérifie que le `sub` est le même que celui de l'ID token, pour être sûre que ce profil est bien celui d'Alice.

## À retenir

| Étape | Ce que l'on envoie | Ce que l'on obtient | Propre à OIDC |
| --- | --- | --- | --- |
| 1 et 2. Demander l'accord d'Alice | `client_id`, `redirect_uri`, `scope`, `state`, `nonce` | Un code temporaire | `scope=openid`, `nonce` |
| 3. Échanger le code | `code`, `client_id`, `client_secret` | Un jeton d'accès et un ID token | L'ID token |
| 4. Vérifier l'ID token | Rien, l'application récupère seulement les clés publiques | L'identité d'Alice | Toute l'étape |
| 5. Appeler UserInfo | Le jeton d'accès | Le profil d'Alice | L'API UserInfo, standardisée |