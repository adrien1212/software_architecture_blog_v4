+++
title = "Faille : ne pas vérifier la signature"
weight = 25
+++

L'ID token contient l'identité d'Alice, mais n'importe qui peut écrire un JSON avec le nom d'Alice dedans. C'est la signature qui prouve que le jeton vient de Google et que personne ne l'a modifié. Si nous ne la vérifions pas, tous les autres contrôles (`iss`, `aud`, `exp`) portent sur des valeurs que l'attaquant a pu choisir.

> [!important] Quand cette attaque est-elle possible ?
> Quand le backend accepte un ID token envoyé par le Client OAuth, donc avec une [SPA ou une application mobile]({{< relref "spa_oauth" >}}). Avec un [BFF]({{< relref "iam/oauth2/bff_spa_oauth/bff_oauth" >}}), Spring reçoit l'ID token directement de Google, par une connexion HTTPS. La spécification permet alors de se passer de la signature [^1], mais Spring la vérifie quand même.

## Comment fonctionne la signature ?

Google possède deux clés, créées ensemble :

| Clé | Qui la connaît | À quoi elle sert |
| --- | --- | --- |
| Clé **privée** | Google seulement | Créer la signature |
| Clé **publique** | Tout le monde | Vérifier la signature |

Avec la clé publique, on peut contrôler une signature, mais pas en créer une. Google peut donc la publier sans risque :

```bash
curl https://www.googleapis.com/oauth2/v3/certs
```

Un ID token est composé de trois parties, `header.payload.signature`. Google calcule la signature à partir des deux premières avec sa clé privée, et Spring la vérifie avec la clé publique :

```mermaid
sequenceDiagram
    participant G as OpenID Provider<br/>(Google)
    participant R as ReactJS<br/>(navigateur d'Alice)
    participant V as Notre application<br/>(Spring)

    rect rgba(66, 133, 244, 0.15)
        Note over G: Signe header + payload<br/>avec sa clé privée
        G-->>R: ID token = header.payload.signature
    end

    rect rgba(52, 168, 83, 0.15)
        R->>V: POST /login avec l'ID token
        V->>G: Demande les clés publiques
        G-->>V: Clés publiques
        Note over V: Vérifie la signature<br/>avec la clé publique
        V-->>R: Session d'Alice (JSESSIONID)
    end
```

La signature dépend du contenu exact du jeton. Si l'on change un seul caractère du *payload*, par exemple dans le `sub`, elle n'est plus valide, et il faudrait la clé privée de Google pour en calculer une nouvelle.

> [!note] Signé ne veut pas dire chiffré
> Le *header* et le *payload* sont seulement encodés en Base64URL. Tout le monde peut les lire, sans aucune clé.

## Notre application

ReactJS envoie l'ID token à Spring dans un `POST /login`. Spring le décode, puis contrôle son contenu :

```java
@PostMapping("/login")
void login(@RequestBody LoginRequest body, HttpSession session) throws ParseException {
    // Décode le jeton, mais ne vérifie pas la signature
    JWTClaimsSet claims = JWTParser.parse(body.idToken()).getJWTClaimsSet();

    if (!"https://accounts.google.com".equals(claims.getIssuer())
            || !claims.getAudience().contains(CLIENT_ID)
            || claims.getExpirationTime().before(new Date())) {
        throw new ResponseStatusException(HttpStatus.UNAUTHORIZED);
    }

    User user = users.findByIssAndSub(claims.getIssuer(), claims.getSubject());
    session.setAttribute("userId", user.getId());
}
```

Nous vérifions `iss`, `aud` et `exp`, et nous cherchons le compte avec `iss` + `sub`. Il ne manque que la signature.

## L'attaque

### 1. L'attaquant écrit un faux jeton

Il remplit le *payload* avec les valeurs que nous attendons :

```json
{
  "iss": "https://accounts.google.com",
  "aud": "NOTRE_CLIENT_ID",
  "sub": "110169484474386276334",
  "exp": 1798480800
}
```

Notre `client_id` est visible dans l'URL de connexion. Le `sub` d'Alice n'est pas secret non plus, toutes les applications où elle se connecte avec Google le reçoivent.

Il encode ensuite le *header* et le *payload* en Base64URL, et met n'importe quoi à la place de la signature :

```text
eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJodHRwczov....fausse-signature
```

### 2. Il nous envoie ce jeton

```bash
curl -i -X POST https://notre-application.com/login \
  -H "Content-Type: application/json" \
  -d '{ "idToken": "FAUX_ID_TOKEN" }'
```

```mermaid
sequenceDiagram
    participant J as Attaquant
    participant V as Notre application<br/>(Spring)

    rect rgba(251, 188, 5, 0.15)
        Note over J: 1. Écrit un faux ID token<br/>iss = Google, aud = NOTRE_CLIENT_ID<br/>sub = celui d'Alice
    end

    rect rgba(234, 67, 53, 0.15)
        Note over J,V: 2. Il nous envoie ce jeton
        J->>V: POST /login avec le faux ID token
        Note over V: iss, aud et exp corrects<br/>La signature n'est pas vérifiée
        V-->>J: Session d'Alice (JSESSIONID)
    end
```

Alice ne s'est connectée nulle part, et Google n'a jamais créé ce jeton.

### Notre erreur

Nous avons confondu lire le jeton et le vérifier. `JWTParser.parse` décode du Base64URL et n'utilise aucune clé, donc il accepte tout ce qui a la forme d'un JWT.

## La solution : vérifier la signature avec la clé publique

`JwtDecoder` récupère les clés publiques de Google et refuse le jeton si la signature n'est pas valide :

```java
// Vérifie la signature, iss et exp
JwtDecoder decoder = JwtDecoders.fromIssuerLocation("https://accounts.google.com");

@PostMapping("/login")
void login(@RequestBody LoginRequest body, HttpSession session) {
    // Lève une JwtException si le jeton n'est pas valide
    Jwt idToken = decoder.decode(body.idToken());

    // ... vérification de aud, puis recherche du compte ...
}
```

```mermaid
sequenceDiagram
    participant J as Attaquant
    participant V as Notre application<br/>(Spring)
    participant G as OpenID Provider<br/>(Google)

    rect rgba(52, 168, 83, 0.15)
        J->>V: POST /login avec le faux ID token
        V->>G: Demande les clés publiques
        G-->>V: Clés publiques
        Note over V: La signature ne correspond<br/>à aucune clé de Google
        V--xJ: 401 Unauthorized
    end
```

L'attaquant peut aussi signer le jeton avec sa propre clé privée, mais le résultat est le même, car sa signature ne correspond pas à la clé publique de Google.

> [!important] Refuser alg: none
> Le *header* indique l'algorithme de signature, et le standard JWT prévoit la valeur `none` pour un jeton sans signature. Un backend qui suit le *header* sans réfléchir accepterait donc un jeton non signé. C'est à nous de fixer l'algorithme attendu, `RS256` pour Google. Le `JwtDecoder` de Spring refuse `none`.

## À retenir

| Opération | Clé utilisée | Ce qu'elle prouve |
| --- | --- | --- |
| Décoder le jeton | Aucune | Rien |
| Vérifier la signature | La clé publique de Google | Google a créé ce jeton, et personne ne l'a modifié |

Une signature valide ne dit pas pour quelle application le jeton a été créé. Un vrai jeton de Google, destiné à un autre site, passe cette vérification : c'est la faille de la [page suivante]({{< relref "iam/oidc/flux/verifier_aud" >}}).

[^1]: https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation
