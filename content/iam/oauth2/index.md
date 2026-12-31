+++
title = "Oauth2"
weight = 10
+++

> [!ressource] Ressources
> - [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/info/rfc6749/)
> - [What's OAuth2 Anyway?](https://www.romaglushko.com/blog/whats-aouth2/#user-credentials-sharing)
> - [What Is OAuth 2.0? OAuth 2 Explained for Developers](https://blog.usebruno.com/what-is-oauth-2.0-oauth-2-explained-for-developers)
> - [OAuth 2.x : la délégation d'accès aux APIs](https://www.stephane-robert.info/docs/services/identite/fondamentaux/oauth2/)

> [!definition] TL;DR
> OAuth2 permet à une application d'accéder à vos données sans connaître votre mot de passe

## Pourquoi OAuth 2.0 existe ?

Vous développez une application de prise de rendez-vous. Pour proposer des créneaux libres, elle doit lire l'agenda Google des clients. Comment avoir accès à cet agenda ?

### Solution 1 : partager son mot de passe

L'application demande à Alice son adresse mail et son mot de passe Google, puis se connecte à sa place (_User Credentials Sharing_). C'est simple, mais dangereux :

- **Accès total** : l'application voulait lire l'agenda, elle peut aussi lire les mails et supprimer des fichiers.
- **Mot de passe exposé** : l'application doit le stocker pour le réutiliser. Si elle est piratée, le compte Google d'Alice l'est aussi.
- **Révocation difficile** : pour couper l'accès, Alice doit changer son mot de passe, ce qui déconnecte aussi toutes les autres applications qui l'utilisent.

### Solution 2 : créer un jeton à la main

Alice génère un _Personal Access Token_ depuis son compte, puis le copie dans l'application. Cette solution est bien meilleure que la précédente, mais Alice devra gérer la création des tokens avec les bons droits et les renouveler à leur expiration sur chaque application

### Solution 3 : OAuth 2.0

C'est pourquoi nous avons besoin d'un framework comme Oauth2.0. OAuth 2.0 garde les avantages du jeton, mais automatise sa création :

1. L'application redirige Alice vers Google.
2. Alice se connecte **chez Google** : l'application ne voit jamais son mot de passe.
3. Google lui demande son accord : « Cette application souhaite consulter votre agenda ».
4. Alice accepte, et l'application obtient un jeton limité à la lecture de l'agenda.

> [!danger] Définition
> OAuth 2.0 est un framework d'autorisation qui permet à une application d'obtenir un accès limité à une ressource, au nom de son propriétaire, sans connaître son mot de passe.


> [!warning] OAuth 2.0 seul ne suffit pas
> OAuth 2.0 gère l'**autorisation** : le jeton d'accès permet d'appeler une API, mais il n'est pas fait pour prouver à votre application qui est connecté. Pour l'**authentification**, il faut ajouter **OpenID Connect (OIDC)**, une couche au-dessus d'OAuth 2.0. **Nous verrons la raison dans une prochaine partie**.

## Comprendre OAuth 2.0

Pour comprendre comment l'application obtient ce jeton, nous allons procéder en trois étapes, à lire dans l'ordre :

1. [Rôles et flux]({{< relref "roles_flux" >}}) : **qui** intervient dans OAuth 2.0, et comment les échanges s'enchaînent jusqu'au jeton d'accès.
2. [Client Registration]({{< relref "client_registration" >}}) : ce qu'il faut **préparer** en enregistrant son Client (notre application) chez Google, GitHub, etc.
3. [Authorization Code]({{< relref "authorization_code" >}}) : **comment** le Client (notre application) obtient concrètement le jeton d'accès, une fois l'accord de l'utilisateur donné.
