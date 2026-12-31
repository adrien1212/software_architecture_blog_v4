+++
title = "PKCE"
weight = 5
+++

> [!ressource] Ressource
> - [RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)
> - [Proof Key for Code Exchange (PKCE)](https://oauth.net/2/pkce/)

Quand nous avons enregistré notre [Client OAuth]({{< relref "client_registration" >}}) dans GitHub, nous avons obtenu un `client_id` et un `client_secret` à ne surtout pas publier. Mais si notre application est une application mobile ou du ReactJS sans backend, nous n'avons nulle part où cacher ce secret, puisque n'importe qui peut ouvrir le code et le lire, et donc nous devons faire sans.

Ceci conduit à une faille sur le `code` obtenu à [l'étape 2]({{< relref "iam/oauth2/authorization_code/#2-recevoir-le-code" >}}). **Celui qui vole le code peut l'échanger contre le jeton (puisque nous n'avons pas de secret).**

```mermaid
sequenceDiagram
    box rgba(128, 128, 128, 0.1) Téléphone d'Alice
        participant L as Application légitime
        participant M as Application malveillante
        participant N as Système / Navigateur
    end
    participant G as Authorization Server

    L->>N: (1) Demande d'autorisation
    N->>G: (2) Demande d'autorisation
    G-->>N: (3) Code

    rect rgba(234, 67, 53, 0.15)
        Note over L,G: Le code est intercepté
        N-->>L: (4) Code
        N-->>M: (4) Code
        M->>G: (5) Code + client_id
        G-->>M: (6) Jeton d'accès
    end
```

L'application malveillante s'est enregistrée sur le téléphone avec la même adresse de redirection que l'application légitime (par exemple `monapp://callback`). À l'étape (4), le système peut donc lui transmettre le code, et comme aucun secret n'est demandé, elle l'échange contre le jeton d'accès [^1].

[^1]: Schéma adapté de la [RFC 7636, section 1](https://datatracker.ietf.org/doc/html/rfc7636#section-1)

## PKCE pour sécuriser

>  Avec PKCE, l'échange n'aboutit que si le demandeur présente le code_verifier d'origine, un secret qui n'a jamais circulé sur le réseau [^2]

1. Le Client (notre application) génère une valeur aléatoire, le `code_verifier`, et la garde pour elle
2. Le Client envoie seulement son empreinte au départ : `code_challenge = BASE64URL(SHA256(code_verifier))`
3. Le serveur associe cette empreinte au code
4. À l'échange, il exige le `code_verifier`, recalcule l'empreinte et compare

### Exemple

Reprenons ces 4 étapes avec les valeurs données dans la RFC [^4], vous pouvez refaire le calcul chez vous.

**1. Le Client prépare les deux valeurs**

```text
code_verifier  = dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk   ← secret, gardé dans l'application
                        │
                        │  SHA-256, puis Base64URL
                        ▼
code_challenge = E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM   ← peut être vu
```

**2. Il envoie le `code_challenge` au départ**

```text
GET /authorize?response_type=code
  &client_id=notre-app
  &redirect_uri=monapp://callback
  &state=xyz
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256
```

`S256` indique au serveur que l'empreinte est calculée avec SHA-256.

**3. Le serveur renvoie le code et retient l'empreinte**

```text
code = abc123
Le serveur retient : abc123 → E9Melhoa...
```

**4. Le Client échange le code**

Il envoie `code=abc123` et `code_verifier=dBjftJeZ...`, et le serveur refait le même calcul que nous à l'étape 1 :

```text
SHA-256 + Base64URL de dBjftJeZ...  =  E9Melhoa...
Valeur retenue pour abc123          =  E9Melhoa...
→ identiques : jeton délivré ✅
```

En schéma :

```mermaid
sequenceDiagram
    participant C as Client<br/>(application légitime)
    participant G as Authorization Server

    Note over C: Crée le code_verifier<br/>et calcule le code_challenge

    rect rgba(66, 133, 244, 0.15)
        Note over C,G: Obtenir le code
        C->>G: (A) Demande d'autorisation<br/>+ code_challenge = E9Melhoa...
        Note over G: Retient abc123 → E9Melhoa...
        G-->>C: (B) code = abc123
    end

    rect rgba(52, 168, 83, 0.15)
        Note over C,G: Échanger le code
        C->>G: (C) code = abc123<br/>+ code_verifier = dBjftJeZ...
        Note over G: Empreinte de dBjftJeZ...<br/>= E9Melhoa... ✅
        G-->>C: (D) Jeton d'accès
    end
```

Si les deux empreintes sont les mêmes, c'est que nous avons bien demandé ce code nous-mêmes au départ [^3].

### L'attaque est bloquée

L'application malveillante intercepte toujours le code, mais elle ne peut plus l'échanger :

```mermaid
sequenceDiagram
    box rgba(128, 128, 128, 0.1) Téléphone d'Alice
        participant L as Application légitime
        participant M as Application malveillante
        participant N as Système / Navigateur
    end
    participant G as Authorization Server

    Note over L: Crée le code_verifier (secret)<br/>et calcule le code_challenge

    L->>N: (1) Demande d'autorisation + code_challenge
    N->>G: (2) Demande d'autorisation + code_challenge
    Note over G: Associe le code_challenge au code
    G-->>N: (3) Code

    rect rgba(234, 67, 53, 0.15)
        Note over L,G: Le code est intercepté, mais inutilisable
        N-->>L: (4) Code
        N-->>M: (4) Code
        M->>G: (5) Code + client_id, sans le code_verifier
        Note over G: Impossible de vérifier l'empreinte
        G--xM: (6) Refusé : invalid_grant
    end

    rect rgba(52, 168, 83, 0.15)
        Note over L,G: Seule l'application légitime peut échanger le code
        L->>G: (7) Code + client_id + code_verifier
        Note over G: SHA256(code_verifier) = code_challenge
        G-->>L: (8) Jeton d'accès
    end
```

Mettons-nous à la place de l'attaquant. Nous avons volé `abc123` et peut-être même vu passer le `code_challenge`, mais si nous envoyons le code tout seul, le serveur refuse car il attend aussi un `code_verifier`. Et si nous envoyons le `code_challenge` à la place, en espérant que ça passe, le serveur calcule l'empreinte de cette valeur et tombe sur autre chose :

```text
SHA-256 + Base64URL de E9Melhoa...  =  DSmbHrVI...
Valeur retenue pour abc123          =  E9Melhoa...
→ différentes : jeton refusé ❌
```

Il nous manque `dBjftJeZ...`, et avoir `E9Melhoa...` sous les yeux ne nous aide pas, car on ne sait pas inverser un SHA-256.

[^2]: https://www.stephane-robert.info/docs/services/identite/fondamentaux/oauth2/
[^3]: Schéma adapté de la [RFC 7636, section 1.1](https://datatracker.ietf.org/doc/html/rfc7636#section-1.1)
[^4]: [RFC 7636, annexe B](https://datatracker.ietf.org/doc/html/rfc7636#appendix-B)
