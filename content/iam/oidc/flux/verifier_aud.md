+++
title = "Faille : ne pas vérifier aud"
weight = 30
+++

Dans [Oauth2 != Authentification]({{< relref "iam/oauth2/authorization_code/oauth2_nest_pas_authentication" >}}), un jeu malveillant utilisait le jeton d'accès d'Alice pour lire ses commandes dans notre application. Ce jeton ne disait pas pour quelle application il avait été créé, donc nous ne pouvions pas nous en rendre compte.

L'ID token, lui, le dit dans son champ `aud` (*audience*), qui contient le `client_id` de l'application à laquelle il est destiné. Mais si nous oublions de le lire, la même attaque fonctionne encore.

> [!important] Quand cette attaque est-elle possible ?
> Lorsque le backend accepte un jeton envoyé par le client par exemple avec une [SPA ou une application mobile]({{< relref "spa_oauth" >}}). Avec un [BFF]({{< relref "iam/oauth2/bff_spa_oauth/bff_oauth" >}}), Spring reçoit l'ID token directement de Google et l'attaquant ne peut pas y glisser le sien. La vérification de `aud` reste quand même obligatoire [^1].

## Notre application

ReactJS connecte Alice avec Google, reçoit son ID token et son jeton d'accès, puis les envoie à Spring :

```http
POST /login HTTP/1.1
Host: notre-application.com
Content-Type: application/json

{
  "idToken": "eyJhbGciOi...",
  "accessToken": "ya29.a0Af..."
}
```

Pour connecter Alice, Spring n'utilise que l'ID token. Il le vérifie, retrouve l'utilisateur et ouvre une [session]({{< relref "iam/session" >}}) :

```java
// Vérifie la signature, iss et exp, mais pas aud
JwtDecoder decoder = JwtDecoders.fromIssuerLocation("https://accounts.google.com");

@PostMapping("/login")
void login(@RequestBody LoginRequest body, HttpSession session) {
    Jwt idToken = decoder.decode(body.idToken());

    User user = users.findByIssAndSub(
        idToken.getClaimAsString("iss"), idToken.getSubject());
    session.setAttribute("userId", user.getId());
}
```

Ce code a l'air correct, puisqu'un jeton fabriqué, modifié ou expiré est bien refusé.

## L'attaque

### 1. Alice se connecte au jeu

Le jeu malveillant propose « Se connecter avec Google », et Alice accepte. Google crée un ID token pour le jeu :

```json
{
  "iss": "https://accounts.google.com",
  "aud": "CLIENT_ID_DU_JEU",
  "sub": "110169484474386276334",
  "exp": 1798480800
}
```

Le `sub` est celui d'Alice, et c'est le même que dans notre application, car Google donne le même identifiant à toutes les applications.

### 2. L'attaquant nous envoie les jetons du jeu

Il n'a pas besoin de passer par ReactJS, un `curl` suffit :

```bash
curl -i -X POST https://notre-application.com/login \
  -H "Content-Type: application/json" \
  -d '{
    "idToken": "ID_TOKEN_OBTENU_PAR_LE_JEU",
    "accessToken": "ACCESS_TOKEN_OBTENU_PAR_LE_JEU"
  }'
```

Spring vérifie la signature, `iss` et `exp` de l'ID token, et tout est valide puisqu'il vient vraiment de Google. Il ouvre donc une session au nom d'Alice et renvoie le cookie à l'attaquant.

```mermaid
sequenceDiagram
    participant A as Alice
    participant J as Attaquant<br/>(jeu malveillant)
    participant V as Notre application<br/>(Spring)
    participant G as OpenID Provider<br/>(Google)

    rect rgba(66, 133, 244, 0.15)
        Note over A,G: 1. Alice se connecte au jeu
        A->>G: Accepte « Se connecter avec Google »
        G-->>J: Jeton d'accès + ID token d'Alice<br/>aud = CLIENT_ID_DU_JEU
    end

    rect rgba(234, 67, 53, 0.15)
        Note over J,V: 2. L'attaquant réutilise les jetons d'Alice
        J->>V: POST /login<br/>ID token + jeton d'accès d'Alice
        Note over V: Signature, iss et exp valides<br/>aud n'est pas vérifié
        V-->>J: Session d'Alice (JSESSIONID)
        J->>V: GET /commandes + JSESSIONID
        V-->>J: Commandes d'Alice
    end
```

### Notre erreur

Nous avons vérifié que Google avait bien identifié Alice, sans regarder pour quelle application. Alice s'est connectée au jeu, jamais chez nous.

## La solution : comparer aud à notre client_id

```java
Jwt idToken = decoder.decode(body.idToken());

if (!idToken.getAudience().contains(CLIENT_ID)) {
    throw new ResponseStatusException(HttpStatus.UNAUTHORIZED);
}
```

Le jeton du jeu est maintenant refusé avant l'ouverture de la session :

```mermaid
sequenceDiagram
    participant J as Attaquant<br/>(jeu malveillant)
    participant V as Notre application<br/>(Spring)

    rect rgba(52, 168, 83, 0.15)
        J->>V: POST /login<br/>ID token + jeton d'accès d'Alice<br/>aud = CLIENT_ID_DU_JEU
        Note over V: aud attendu : NOTRE_CLIENT_ID<br/>aud reçu : CLIENT_ID_DU_JEU
        V--xJ: 401 Unauthorized
    end
```

L'attaquant ne peut pas remplacer `aud` par notre `client_id`, car la signature de Google ne serait plus valide.

> [!tip] Avec oauth2Login
> Spring compare lui-même `aud` au `client_id`. Il faut y penser quand on décode l'ID token à la main, comme ici.


## À retenir

| Vérification | Ce qu'elle prouve |
| --- | --- |
| Signature et `iss` | Le jeton a été créé par Google |
| `exp` | Il n'a pas expiré |
| `aud` | Il a été créé **pour notre application** |

Et si l'attaquant utilise un ID token destiné à notre application, le sien, avec le jeton d'accès d'Alice ? C'est la faille de la [page suivante]({{< relref "iam/oidc/flux/verifier_sub" >}}).

[^1]: https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation
