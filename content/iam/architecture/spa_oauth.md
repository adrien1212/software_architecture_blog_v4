+++
title = "SPA"
weight = 20
+++

Cette architecture s'appelle *Single Page Application* (SPA). ReactJS gère toute la connexion et garde le jeton. Spring ne connecte personne, il vérifie seulement le jeton qu'il reçoit à chaque requête.

## Les rôles

- **Resource Owner** : Alice
- **Client** : ReactJS, c'est lui qui demande le jeton et qui le garde
- **Authorization Server** : Auth0 ou Keycloak
- **Resource Server** : Spring, il accepte un jeton d'accès pour donner les commandes d'Alice

> [!definition] Pas de session
> Contrairement au [BFF]({{< relref "iam/oauth2/bff_spa_oauth/bff_oauth" >}}), il n'y a pas de `JSESSIONID`. Spring ne se souvient de rien entre deux requêtes, c'est le jeton d'accès qui lui dit à chaque fois qui est Alice.
>
> => On dit que **Spring est Resource Server**

> [!note] Pourquoi pas Google ?
> Le jeton d'accès de Google est fait pour les API de Google, pas pour la nôtre. Il nous faut un Authorization Server qui délivre un jeton pour notre API, comme Auth0 ou Keycloak. Alice peut quand même se connecter avec Google : Auth0 affiche le bouton et s'occupe du reste.

## Le flux

```mermaid
sequenceDiagram
    participant R as ReactJS<br/>(Client, navigateur d'Alice)
    participant G as Authorization Server<br/>(Auth0)
    participant S as Spring<br/>(Resource Server)
    participant B as Base de données

    rect rgba(66, 133, 244, 0.15)
        Note over R,G: Connexion : uniquement ReactJS
        Note over R: Crée le state<br/>et le code_verifier
        R->>G: Redirection avec state + code_challenge
        R->>G: Login / mot de passe
        G-->>R: Redirection avec le code + state
        Note over R: Compare le state
        R->>G: code + client_id + code_verifier
        G-->>R: ID token + jeton d'accès
    end

    rect rgba(52, 168, 83, 0.15)
        Note over R,B: Ensuite : le jeton à chaque requête
        R->>S: GET /commandes + jeton d'accès
        Note over S: Vérifie le jeton<br/>et y lit qui est Alice
        S->>B: Cherche les commandes d'Alice
        B-->>S: Commandes
        S-->>R: Commandes d'Alice
    end
```

### 1. Alice clique sur « Se connecter »

Cette fois, le bouton n'appelle pas Spring. ReactJS prépare lui-même la demande, en général avec une librairie comme celle d'Auth0 :

```jsx
const { loginWithRedirect } = useAuth0();

<button onClick={() => loginWithRedirect()}>Se connecter</button>
```

La librairie crée le `state` et le `code_verifier`, les garde dans le navigateur, puis redirige Alice vers Auth0 :

```text
https://monapp.eu.auth0.com/authorize?response_type=code
  &client_id=CLIENT_ID
  &redirect_uri=https://monapp.com
  &scope=openid profile
  &audience=https://api.monapp.com
  &state=xK92fP
  &code_challenge=E9Melhoa...
  &code_challenge_method=S256
```

Le paramètre `audience`, propre à Auth0, indique pour quelle API nous voulons un jeton, ici la nôtre.

### 2. Alice se connecte chez Auth0

Même principe que pour le BFF, Alice saisit son login et son mot de passe chez Auth0, sans que ReactJS ni Spring ne les voient. Auth0 la renvoie ensuite vers ReactJS, et non vers Spring :

```text
https://monapp.com?code=CODE_ALICE&state=xK92fP
```

ReactJS compare le `state` avec celui qu'il avait gardé, puis échange le code. Il n'a pas de `client_secret`, puisque tout son code est visible dans le navigateur, donc il envoie le `code_verifier` à la place (voir [PKCE]({{< relref "iam/oauth2/authorization_code/PKCE" >}})).

### 3. ReactJS reçoit les jetons

L'`id_token` est pour ReactJS, qui peut par exemple afficher « Bonjour Alice ». L'`access_token` est pour Spring : ReactJS le garde et l'enverra à chaque requête. C'est un JWT, et une fois décodé il contient :

```json
{
  "iss": "https://monapp.eu.auth0.com/",
  "sub": "auth0|alice123",
  "aud": "https://api.monapp.com",
  "exp": 1798814983
}
```

Spring n'a toujours pas été appelé, il ne sait pas qu'Alice vient de se connecter.

### 4. ReactJS affiche les commandes

**ReactJS doit ajouter lui-même le jeton à CHAQUE requête**, le navigateur ne le fait pas tout seul comme avec un cookie :

```js
const token = await getAccessTokenSilently();

const response = await fetch("/commandes", {
  headers: { Authorization: `Bearer ${token}` },
});
```

Spring reçoit donc :

```http
GET /commandes HTTP/1.1
Host: monapp.com
Authorization: Bearer eyJhbGciOi...
```

Avant de répondre, il vérifie la signature, pour être sûr que le jeton a bien été créé par Auth0 et n'a pas été modifié. Il regarde aussi si le jeton vient de notre compte Auth0 (`iss`), s'il a été créé pour notre API (`aud`) et s'il n'a pas expiré (`exp`). Avec Spring Security, il suffit de le configurer :

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://monapp.eu.auth0.com/
          audiences: https://api.monapp.com
```

Attention à ne pas oublier `audiences`, sans cette ligne Spring ne vérifie pas le champ `aud`.

Si tout est bon, Spring lit `auth0|alice123` dans le champ `sub` et cherche ses commandes en base. Il n'a pas besoin d'appeler Auth0 à chaque requête, la clé publique d'Auth0 lui suffit pour vérifier la signature.