+++
title = "Roles OIDC"
weight = 10
+++

OIDC renomme les acteurs d'OAuth 2.0
- L'Authorization Server d'OAuth et l'OpenID Provider d'OIDC désignent la même chose
- Le Client OAuth devient un Relying Party chez OIDC
- OIDC **ajoute** deux éléments : l'ID Token et le UserInfo Endpoint

|    Terme OAuth 2.0   |       Équivalent OIDC       |
|:--------------------:|:---------------------------:|
| Authorization Server | OpenID Provider (OP)        |
| Client               | Relying Party (RP)          |
| (aucun)              | ID Token (nouveau)          |
| (aucun)              | UserInfo Endpoint (nouveau) |

## ID Token

> The OpenID Connect ID Token is a signed JSON Web Token (JWT) that is given to the client application along side the regular OAuth access token. The ID Token contains a set of claims about the authentication session, including an identifier for the user (sub), the identifier for the identity provider who issued the token (iss), and the identifier of the client for which this token was created (aud). [^1]

Un jeton d'identification (ID token) est un **JWT signé**. Une fois décodé, son payload est un objet JSON contenant un ensemble de paires nom/valeur.

```json
{
  "iss": "https://accounts.google.com",
  "aud": "1234987819200.apps.googleusercontent.com",
  "sub": "10769150350006150715113082367",
  "iat": 1353601026,
  "exp": 1353604926,
  "email": "jsmith@example.com",
  "email_verified": "true"
}
```

### JWT Signé

Le jeton qui circule n'est pas le JSON ci-dessus, mais une chaîne de trois parties séparées par des points :

```text
eyJhbGciOiJSUzI1NiIs...  .  eyJpc3MiOiJodHRwczov...  .  SflKxwRJSMeKKF2QT4...
        header                      payload                  signature
```

- **Header** : l'algorithme de signature (`alg`) et l'identifiant de la clé utilisée (`kid`)
- **Payload** : le JSON avec les informations sur l'utilisateur
- **Signature** : calculée par Google sur le *header* et le *payload* entiers, avec sa clé privée

L'application vérifie la signature avec la clé publique de Google. Si elle est valide, le jeton vient bien de Google et aucun champ n'a été modifié. On ne peut donc pas garder le `sub` et remplacer l'`email`, par exemple. Le détail est expliqué dans [Faille : ne pas vérifier la signature]({{< relref "iam/oidc/flux/verifier_signature" >}}).

> [!note] Signé ne veut pas dire chiffré
> Le *header* et le *payload* sont seulement encodés en Base64URL, donc tout le monde peut les lire.

### Claims de jeton d’ID (ID Token Claims)

> [!ressource] Ressource
> - [ID Token Specification](https://openid.net/specs/openid-connect-core-1_0.html#IDToken)

Les 5 premiers attributs (== claim) sont obligatoires dans tout ID Token OICD

| Claim | Statut | Description |
|-------|--------|-------------|
| `iss` | Obligatoire | Représente l’émetteur du jeton. |
| `sub` | Obligatoire | **Représente le sujet : identifiant unique de l’utilisateur.** |
| `aud` | Obligatoire | Représente le public auquel le jeton est destiné. |
| `exp` | Obligatoire | Indique le moment où le jeton expire. |
| `iat` | Obligatoire | Représente le moment où le jeton a été émis. |
| `auth_time` | Optionnel* | Indique le moment où l’utilisateur s’est authentifié. |
| `nonce` | Optionnel* | Utilisé pour empêcher les attaques par rejeu. |
| `acr` | Optionnel | Représente la référence de classe de contexte d’authentification. |
| `amr` | Optionnel | Contient les méthodes d’authentification utilisées. |
| `azp` | Optionnel | Représente la partie autorisée, c’est-à-dire le client auquel le jeton a été délivré. |

Le `sub` est l'identifiant unique de l'utilisateur. La [section 5.7 - Claim Stability and Uniqueness](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability) précise que seul le couple `iss + sub` identifie un utilisateur de façon fiable.

Dans une application on va stocker le `sub` et `iss` dans notre base de données. Par exemple, lorsqu'un utilisateur crée un compte dans notre application nous enregistrons les informations suivante dans notre base de données

```
| id | iss | sub | email |
|----|-----|-----|-------|
| 1 | `https://accounts.google.com` | `110169484474386276334` | `alice@example.com` |
| 2 | `https://login.example.com` | `248289761001` | `bob@example.com` |
```

Lors des connexions suivantes, nous validons l'ID Token, puis nous recherchons l'utilisateur à partir du couple `iss` + `sub` :

- s'il existe, nous le connectons à son compte ;
- sinon, nous lui créons un nouveau compte.


### Claims d’identité standards

En plus des claims de jeton, il existe des claims d’identité standards qui fournissent des informations spécifiques sur le profil et les attributs de l’utilisateur. 

| Claim | Scope | Description |
|-------|-------|-------------|
| `name` | `profile` | Représente le nom complet de l’utilisateur. |
| `given_name` | `profile` | Contient le prénom de l’utilisateur. |
| `family_name` | `profile` | Représente le nom de famille de l’utilisateur. |
| `preferred_username` | `profile` | Représente le nom d’utilisateur ou l’identifiant préféré de l’utilisateur. |
| `picture` | `profile` | Fournit une URL vers la photo de profil ou l’avatar de l’utilisateur. |
| `email` | `email` | Représente l’adresse e-mail de l’utilisateur. |
| `email_verified` | `email` | Indique si l’adresse e-mail de l’utilisateur a été vérifiée. |

La liste présente 7 claims mais il en existe d'autre.

## UserInfo Endpoint

> OpenID Connect defines a standard protected resource that contains claims about the current user [...] provide bundled *identity attributes* that make the authentication protocol more valuable to application developers : profile, email, phone, and address

Le UserInfo endpoint retourne des informations supplémentaires sur l'utilisateur authentifié.

```
curl -H "Authorization: Bearer <access_token>" \
  https://auth.example.com/userinfo
```

```json
{
  "sub": "user-123",
  "name": "Alice Martin",
  "email": "alice@example.com",
  "email_verified": true,
  "picture": "https://example.com/photos/alice.jpg"
}
```
