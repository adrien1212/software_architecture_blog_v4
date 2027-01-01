+++
title = "OpenID Connect"
weight = 20
+++

> [!ressource] Ressources
> - [OpenID Connect (OIDC) : authentification moderne et SSO](https://www.stephane-robert.info/docs/services/identite/fondamentaux/oidc/)

> [!definition] Définition
> OpenID Connect (OIDC) ajoute l'identité à OAuth 2.0. C'est un protocole d'authentification qui permet à une application de vérifier l'identité d'un utilisateur et de récupérer ses informations : nom, adresse e-mail, auprès d'un service tiers de confiance. 

> OpenID Connect is an open standard published in early 2014 that defines an interoperable way to use OAuth 2.0 to perform user authentication [...] OpenID Connect is built directly on OAuth 2.0 and in most cases is deployed right along with (or on top of) an OAuth infrastructure. [^1]

OAuth2 est un protocole d'autorisation, il permet de dire *qu'un utilisateur à accès à une resource*, OpenID Connect consiste en une couche d'identification *qui est l'utilisateur* sur OAuth2.
C'est OIDC qui permet d'avoir les bouton "Se connecter avec ..." et le SSO.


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


[^1]: https://oauth.net/articles/authentication/