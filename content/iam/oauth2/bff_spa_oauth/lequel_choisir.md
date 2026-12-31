+++
title = "Lequel choisir ?"
weight = 50
+++

> [!ressource] Ressource
> - [BFF vs SPA OAuth: Which Architecture Is Safer?](https://namoid.in/blog/bff-vs-spa-oauth-security)
> - [OAuth2 Backend for Frontend With Spring Cloud Gateway (Baeldung)](https://www.baeldung.com/spring-cloud-gateway-bff-oauth2)
> - [The Backend for Frontend Pattern (Auth0)](https://auth0.com/blog/the-backend-for-frontend-pattern-bff)
> - [RFC 10017 - OAuth 2.0 for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc10017.html)

## SPA

### Le problème : le jeton est dans le navigateur

Un script malveillant (faille XSS) peut récupérer le jeton et l'utiliser depuis une autre machine. Et comme Spring n'a pas de session à supprimer, le jeton marche jusqu'à son expiration, même si Alice se déconnecte.

On choisit donc une durée de vie courte, quelques minutes plutôt que 24 heures. Mais ça ne suffit pas toujours : tant que le script tourne dans la page, il peut demander un nouveau jeton à l'Authorization Server à la place d'Alice [^1].

### Les avantages

Spring ne garde aucune session, donc on peut lancer plusieurs instances sans se poser de questions. La même API peut servir au site web, à l'application mobile et à d'autres services, puisqu'ils envoient tous un jeton, et si elle existe déjà on a moins de choses à déployer.

Il n'y a pas non plus d'attaque CSRF, car le navigateur n'envoie pas le jeton tout seul.

## BFF

### L'avantage : il n'y a pas de jeton à voler

Le jeton reste sur le serveur et JavaScript ne peut pas lire le cookie (`HttpOnly`). Un script malveillant ne peut donc rien emporter.

On garde aussi le contrôle sur la connexion : pour déconnecter Alice, on supprime sa session et c'est immédiat, alors qu'avec un JWT il faut attendre qu'il expire [^2].

La RFC 10017 conseille le BFF dans les cas suivants :

> This architecture is strongly recommended for business applications, sensitive applications, and applications that handle personal data. [^3]

### Les inconvénients

- Il faut se protéger des attaques CSRF, car le navigateur envoie le cookie tout seul
- Spring garde les sessions en mémoire. Avec plusieurs instances, il faut les partager, par exemple avec Spring Session et Redis
- ReactJS et Spring doivent être sur le même site, sinon le cookie n'est pas envoyé

## Comparaison

|                                | **SPA**                        | **BFF**                                 |
| ------------------------------ | ------------------------------ | --------------------------------------- |
| Vol du jeton (XSS)             | Possible                       | Non                                     |
| Agir depuis la page (XSS)      | Possible                       | Possible                                |
| CSRF                           | Non                            | À gérer                                 |
| Déconnecter Alice tout de suite | Non, il faut attendre l'expiration | Oui, on supprime la session         |
| Plusieurs instances de Spring  | Rien à faire                   | Partager les sessions                   |
| Plusieurs clients (mobile, API) | Ils utilisent la même API     | Il faut aussi une API qui accepte les jetons |



[^1]: [RFC 10017, section 5.1.3](https://www.rfc-editor.org/rfc/rfc10017.html#section-5.1.3)
[^2]: [Baeldung, section 2.2](https://www.baeldung.com/spring-cloud-gateway-bff-oauth2)
[^3]: [RFC 10017, section 6.1.4.3](https://www.rfc-editor.org/rfc/rfc10017.html#section-6.1.4.3)
[^4]: [RFC 10017, section 6.3.4.3](https://www.rfc-editor.org/rfc/rfc10017.html#section-6.3.4.3)
