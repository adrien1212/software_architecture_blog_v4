+++
title = "OpenID Connect"
weight = 20
+++

> [!definition] Définition
> OpenID Connect (OIDC) ajoute l'identité à OAuth 2.0

OIDC répond à la question *qui est l'utilisateur connecté ?*

L'application délègue la connexion à un fournisseur d'identité, l'**OpenID Provider** (Google, Keycloak...), qui vérifie le mot de passe puis renvoie une preuve signée, l'**ID token**. L'application ne voit donc jamais le mot de passe.

Cela permet le SSO (*Single Sign-On*) : Alice se connecte une fois chez le fournisseur, et accède à toutes les applications qui lui font confiance.

## Le flux

C'est le flux *Authorization Code* d'OAuth 2.0, avec deux différences : le scope `openid` dans la demande, et l'ID token dans la réponse.

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant A as Application
    participant G as Google (OpenID Provider)

    N->>A: Clic sur « Se connecter avec Google »
    A-->>N: Redirection avec scope=openid
    N->>G: Connexion et accord
    G-->>N: Redirection vers /callback avec le code
    N->>A: Code
    A->>G: Code + client_secret
    G-->>A: Access token + ID token
    A->>A: Vérifie l'ID token
    A-->>N: Alice est connectée
```

## L'ID token

L'ID token est un JWT, c'est-à-dire un JSON signé par le fournisseur, et une fois décodé il contient :

```json
{
  "iss": "https://accounts.google.com",
  "sub": "1234567890",
  "aud": "client_id_de_votre_application",
  "exp": 1798480800
}
```

- `iss` : qui a créé le jeton
- `sub` : l'identifiant de l'utilisateur
- `aud` : l'application à qui le jeton est destiné
- `exp` : la date d'expiration

## Vérifier l'ID token

Avant de connecter Alice, l'application vérifie la signature avec la clé publique du fournisseur, puis elle regarde si le jeton vient bien de Google (`iss`), s'il est destiné à notre application (`aud`) et s'il n'est pas expiré (`exp`).

Dans l'attaque de la page précédente, le pirate enverrait à votre application l'ID token d'Alice obtenu par le jeu. Mais comme son `aud` est le `client_id` du jeu et pas le vôtre, le jeton est refusé.

## Ce qu'OIDC ajoute à OAuth 2.0

> [!ressource] Ressource
> [What's the difference between OpenID and OAuth?](https://stackoverflow.com/questions/1087031/whats-the-difference-between-openid-and-oauth)

En plus de l'ID token, OIDC définit une API, **UserInfo**, qui renvoie le profil de l'utilisateur (nom, email...). Il prévoit aussi une URL de **Discovery** qui décrit la configuration du fournisseur, par exemple [celle de Google](https://accounts.google.com/.well-known/openid-configuration), et c'est grâce à elle que Spring peut se configurer tout seul.

| L'app Spring... | C'est |
| --- | --- |
| connecte l'utilisateur avec Google ou Keycloak (`oauth2Login`) | OIDC |
| connecte l'utilisateur avec GitHub (`oauth2Login`) | OAuth 2.0 seul |
| appelle l'API Google Calendar pour Alice (`oauth2Client`) | OAuth 2.0 |
| est une API qui vérifie des access tokens (`oauth2ResourceServer`) | OAuth 2.0 |