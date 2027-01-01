+++
title = "Faille : ne pas vérifier iss"
weight = 50
+++

Le champ `iss` (*issuer*) dit quel fournisseur a créé l'ID token. Il compte autant que le `sub`, parce qu'un `sub` n'est unique que chez son fournisseur [^2] : `110169484474386276334` désigne Alice chez Google, mais un autre fournisseur peut donner la même valeur à quelqu'un d'autre.

> [!important] Quand cette attaque est-elle possible ?
> Comme pour [aud]({{< relref "iam/oidc/flux/verifier_aud" >}}), il faut que le backend accepte un ID token envoyé par le [Client SPA ou une application mobile]({{< relref "spa_oauth" >}}). Il faut aussi qu'il accepte les clés d'un autre fournisseur que celui attendu. S'il n'utilise que les clés de Google, la signature d'un faux jeton est refusée. La vérification de `iss` reste quand même obligatoire [^1].

## Notre application

Alice peut se connecter avec Google ou avec le Keycloak de son entreprise. ReactJS envoie l'ID token à Spring dans un `POST /login`, et Spring doit savoir avec quelles clés vérifier la signature. Nous avons choisi de lire le fournisseur dans le jeton :

```java
@PostMapping("/login")
void login(@RequestBody LoginRequest body, HttpSession session) throws ParseException {
    // Lit iss dans le jeton, avant toute vérification
    String iss = JWTParser.parse(body.idToken()).getJWTClaimsSet().getIssuer();

    // Récupère les clés de ce fournisseur, puis vérifie la signature et exp
    JwtDecoder decoder = JwtDecoders.fromIssuerLocation(iss);
    Jwt idToken = decoder.decode(body.idToken());

    if (!idToken.getAudience().contains(CLIENT_ID)) {
        throw new ResponseStatusException(HttpStatus.UNAUTHORIZED);
    }

    User user = users.findBySub(idToken.getSubject());
    session.setAttribute("userId", user.getId());
}
```

Le code fonctionne avec Google et avec Keycloak. Il fonctionne aussi avec n'importe quel autre fournisseur, y compris celui de l'attaquant.

## L'attaque

### 1. L'attaquant crée son propre fournisseur

Il installe un OpenID Provider sur `https://evil.com`, avec ses propres clés. Il peut alors signer un ID token avec les valeurs de son choix :

```json
{
  "iss": "https://evil.com",
  "aud": "NOTRE_CLIENT_ID",
  "sub": "110169484474386276334",
  "exp": 1798480800
}
```

Notre `client_id` est public, on le voit dans l'URL de connexion. Le `sub` d'Alice n'est pas secret non plus : le jeu malveillant des pages précédentes l'a reçu quand elle s'y est connectée.

### 2. Il nous envoie ce jeton

```bash
curl -i -X POST https://notre-application.com/login \
  -H "Content-Type: application/json" \
  -d '{ "idToken": "ID_TOKEN_SIGNE_PAR_EVIL" }'
```

Spring lit `https://evil.com` dans le jeton, va y chercher les clés publiques, et la signature est valide puisque ce sont les clés de l'attaquant.

```mermaid
sequenceDiagram
    participant J as Attaquant
    participant E as Faux OpenID Provider<br/>(evil.com)
    participant V as Notre application<br/>(Spring)

    rect rgba(251, 188, 5, 0.15)
        Note over J,E: 1. L'attaquant fabrique le jeton
        J->>E: Crée un ID token avec le sub d'Alice
        E-->>J: ID token signé par evil.com<br/>aud = NOTRE_CLIENT_ID, sub = 110...
    end

    rect rgba(234, 67, 53, 0.15)
        Note over J,V: 2. Il nous envoie ce jeton
        J->>V: POST /login avec l'ID token
        Note over V: Lit iss = evil.com dans le jeton
        V->>E: Demande les clés publiques
        E-->>V: Clés de l'attaquant
        Note over V: Signature, aud et exp valides<br/>Cherche le compte avec sub = 110...
        V-->>J: Session d'Alice (JSESSIONID)
    end
```

Alice n'a rien eu à faire, et Google n'est jamais intervenu.

### Notre erreur

Nous avons cherché le compte avec le `sub` seul. Or le jeton désigne l'utilisateur `110...` de `evil.com`, et nous l'avons confondu avec l'utilisateur `110...` de Google :

| Utilisateur | `iss` | `sub` |
| --- | --- | --- |
| Alice | `https://accounts.google.com` | `110169484474386276334` |
| L'attaquant | `https://evil.com` | `110169484474386276334` |

## La solution : utiliser le couple <iss, sub>

**Un utilisateur est identifié par le couple `<iss, sub>`, jamais par le `sub` seul** [^2]. Nous enregistrons donc les deux valeurs en base, et c'est leur couple qui est unique :

```sql
CREATE TABLE users (
    id    BIGINT PRIMARY KEY,
    iss   VARCHAR(255) NOT NULL,
    sub   VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    UNIQUE (iss, sub)
);
```

Puis nous cherchons le compte avec les deux :

```java
User user = users.findByIssAndSub(
    idToken.getClaimAsString("iss"), idToken.getSubject());
```

```mermaid
sequenceDiagram
    participant J as Attaquant
    participant V as Notre application<br/>(Spring)
    participant B as Base de données

    rect rgba(52, 168, 83, 0.15)
        J->>V: POST /login avec l'ID token<br/>iss = evil.com, sub = 110...
        V->>B: Cherche iss = evil.com et sub = 110...
        B-->>V: Aucun compte
        V--xJ: Pas d'accès au compte d'Alice
    end
```

Si l'attaquant écrit `https://accounts.google.com` dans `iss`, Spring utilise les clés de Google et la signature est refusée.

> [!tip] Dans la configuration de Spring
> Avec `issuer-uri`, Spring vérifie `iss` tout seul. Si on configure seulement `jwk-set-uri`, il vérifie la signature et l'expiration, **mais pas `iss`**.

## Et avec un seul fournisseur ?

Si Google est notre seul fournisseur et que ses clés sont fixées dans la configuration, la signature suffit à bloquer le jeton de `evil.com`. Mais certains fournisseurs utilisent les mêmes clés pour plusieurs clients. C'est le cas de Microsoft Entra ID, où le jeton d'une autre entreprise peut avoir une signature valide, et où `iss` permet de savoir de laquelle il vient.

## À retenir

| Oubli | Ce que nous acceptons à tort |
| --- | --- |
| [`aud`]({{< relref "iam/oidc/flux/verifier_aud" >}}) | Un jeton créé pour une autre application |
| [Comparer les `sub`]({{< relref "iam/oidc/flux/verifier_sub" >}}) | Deux jetons qui concernent deux utilisateurs différents |
| Le couple `<iss, sub>` | L'utilisateur d'un autre fournisseur, qui a le même `sub` |

[^1]: https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation
[^2]: https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability
