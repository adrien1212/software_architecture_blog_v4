+++
title = "Faille : ne pas comparer les sub"
weight = 40
+++

À la connexion, Google délivre deux jetons : 
- l'ID token, qui dit qui est l'utilisateur, 
- et le jeton d'accès, qui permet de demander son profil au UserInfo Endpoint.

On suppose facilement qu'ils concernent la même personne. Néanmoins, les deux peuvent être valides et appartenir à deux utilisateurs différents.

> [!important] Quand cette attaque est-elle possible ?
> Quand le Client OAuth/OICD est [une SPA ou une application mobile]({{< relref "spa_oauth" >}}), envoie **les deux jetons** au backend. Avec un [BFF]({{< relref "iam/oauth2/bff_spa_oauth/bff_oauth" >}}), Spring les reçoit de Google dans la même réponse et l'attaquant ne peut pas en remplacer un. La comparaison reste quand même obligatoire dès qu'on appelle UserInfo [^1].

## Notre application

Nous reprenons le `POST /login` de la [page précédente]({{< relref "iam/oidc/flux/verifier_aud" >}}), qui vérifie maintenant `aud`. Cette fois, Spring utilise aussi le jeton d'accès, pour récupérer le profil complet :

```http
POST /login HTTP/1.1
Host: notre-application.com
Content-Type: application/json

{ "idToken": "eyJhbGciOi...", "accessToken": "ya29.a0Af..." }
```

```java
@PostMapping("/login")
void login(@RequestBody LoginRequest body, HttpSession session) {
    // Vérifie la signature, iss, exp et aud
    Jwt idToken = verifier(body.idToken());

    // GET https://openidconnect.googleapis.com/v1/userinfo
    UserInfo profil = appelerUserInfo(body.accessToken());

    User user = users.findByIssAndSub(
        "https://accounts.google.com", profil.sub());
    session.setAttribute("userId", user.getId());
}
```

L'ID token est correctement vérifié, mais le compte est cherché avec le `sub` de UserInfo (`body.accessToken().sub()`); le `sub` contenu dans le jeton d'accès.

## L'attaque

### 1. L'attaquant récupère le jeton d'accès d'Alice

C'est toujours le même jeu malveillant. Alice s'y connecte avec Google, et le jeu obtient un jeton d'accès qui permet de lire son profil, `ya29.ALICE`.

### 2. Il se connecte chez nous avec son propre compte

L'attaquant a aussi un compte Google. Il se connecte normalement à notre application et récupère son ID token dans son navigateur :

```json
{
  "iss": "https://accounts.google.com",
  "aud": "NOTRE_CLIENT_ID",
  "sub": "999888777666555444333",
  "exp": 1798480800
}
```

Ce jeton est tout à fait valide, et son `aud` est le bon.

### 3. Il mélange les deux jetons

```bash
curl -i -X POST https://notre-application.com/login \
  -H "Content-Type: application/json" \
  -d '{ "idToken": "ID_TOKEN_ATTAQUANT", "accessToken": "ya29.ALICE" }'
```

Spring accepte l'ID token, puis appelle UserInfo avec le jeton d'Alice (`body.accessToken().sub()`). Google renvoie donc le profil d'Alice :

```json
{
  "sub": "110169484474386276334",
  "name": "Alice Martin",
  "email": "alice@example.com",
  "email_verified": true
}
```

```mermaid
sequenceDiagram
    participant A as Alice
    participant J as Attaquant<br/>(jeu malveillant)
    participant V as Notre application<br/>(Spring)
    participant G as OpenID Provider<br/>(Google)

    rect rgba(66, 133, 244, 0.15)
        Note over A,G: 1. Alice se connecte au jeu
        A->>G: Accepte « Se connecter avec Google »
        G-->>J: Jeton d'accès d'Alice
    end

    rect rgba(251, 188, 5, 0.15)
        Note over J,G: 2. L'attaquant se connecte chez nous
        J->>G: Login / mot de passe de l'attaquant
        G-->>J: ID token de l'attaquant<br/>aud = NOTRE_CLIENT_ID, sub = 999...
    end

    rect rgba(234, 67, 53, 0.15)
        Note over J,G: 3. Il mélange les deux jetons
        J->>V: POST /login<br/>ID token de l'attaquant + jeton d'accès d'Alice
        Note over V: ID token valide (sub = 999...)
        V->>G: GET /userinfo avec le jeton d'accès d'Alice
        G-->>V: Profil d'Alice (sub = 110...)
        Note over V: Cherche le compte avec sub = 110...
        V-->>J: Session d'Alice (JSESSIONID)
    end
```

### Notre erreur

Nous avons vérifié 
- l'identité de l'attaquant : l'ID Token est bien valide (celui de l'attique) 
- puis utilisé le jeton d'accès d'Alice.

## La solution : comparer les deux sub

Si les `sub` sont différents (`idToken.sub != accessToken.sub`), la spécification interdit d'utiliser la réponse de UserInfo [^1] :

```java
Jwt idToken = verifier(body.idToken());
UserInfo profil = appelerUserInfo(body.accessToken());

if (!idToken.getSubject().equals(profil.sub())) {
    throw new ResponseStatusException(HttpStatus.UNAUTHORIZED);
}

User user = users.findByIssAndSub(
    idToken.getClaimAsString("iss"), idToken.getSubject());
```

```mermaid
sequenceDiagram
    participant J as Attaquant<br/>(jeu malveillant)
    participant V as Notre application<br/>(Spring)
    participant G as OpenID Provider<br/>(Google)

    rect rgba(52, 168, 83, 0.15)
        J->>V: POST /login<br/>ID token de l'attaquant + jeton d'accès d'Alice
        Note over V: ID token valide (sub = 999...)
        V->>G: GET /userinfo avec le jeton d'accès d'Alice
        G-->>V: Profil d'Alice (sub = 110...)
        Note over V: 999... et 110... sont différents
        V--xJ: 401 Unauthorized
    end
```

> [!tip] Le plus simple : n'envoyer que l'ID token
> Le jeton d'accès sert à appeler un Resource Server, comme l'API Google Calendar. Si nous voulons seulement connaître l'utilisateur, son nom et son email sont souvent déjà dans l'ID token, avec les scopes `profile` et `email`. Une fois ce jeton vérifié (signature, `iss`, `aud` et `exp`), le backend n'a pas besoin du jeton d'accès, et il n'y a plus deux jetons à mélanger.
>
> **Ceci n'est pas valable pour l'architecture [SPA]({{< relref "iam/oauth2/bff_spa_oauth/spa_oauth" >}})**, où Spring est Resource Server et n'ouvre pas de session. ReactJS doit alors lui envoyer le jeton d'accès à chaque requête, et jamais l'ID token.



[^1]: https://openid.net/specs/openid-connect-core-1_0.html#UserInfoResponse
