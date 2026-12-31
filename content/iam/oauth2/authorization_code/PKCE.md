+++
title = "PKCE"
weight = 5
+++

> [!ressource] Ressource
> - [RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)
> - [Proof Key for Code Exchange (PKCE)](https://oauth.net/2/pkce/)

Lorsqu'on enregistre un nouveau [Client OAuth]({{< relref "client_registration" >}}) (notre application dans GitHub), nous obtenions un `client_id` et un `client_secret` qui ne devait pas être publié. Or, les application mobile ou ReactJS (sans backend) n'ont pas de `client_secret`; un secret placé dedans serait lisible par tous.

Ceci conduit à une faille sur le `code` obtenu à [l'étape 2]({{< relref "iam/oauth2/authorization_code/#2-recevoir-le-code" >}}). **Celui qui vole le code peut l'échanger contre le jeton (puisque nous n'avons pas de secret)**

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

L'application malveillante s'est enregistrée sur le téléphone avec la même adresse de redirection que l'application légitime (par exemple `monapp://callback`). À l'étape (4), le système peut donc lui transmettre le code. Comme aucun secret n'est demandé, elle l'échange contre le jeton d'accès [^1].

[^1]: Schéma adapté de la [RFC 7636, section 1](https://datatracker.ietf.org/doc/html/rfc7636#section-1)

## PKCE pour sécuriser

>  Avec PKCE, l'échange n'aboutit que si le demandeur présente le code_verifier d'origine, un secret qui n'a jamais circulé sur le réseau [^2]

1. Le Client (notre application) génère une valeur aléatoire, le `code_verifier`, et la garde pour elle
2. Le Client envoie seulement son empreinte au départ : `code_challenge = BASE64URL(SHA256(code_verifier))`
3. Le serveur associe cette empreinte au code
4. À l'échange, il exige le `code_verifier`, recalcule l'empreinte et compare

### Exemple

Voici ces 4 étapes avec les valeurs d'exemple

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

Il envoie `code=abc123` et `code_verifier=dBjftJeZ...`. Le serveur recalcule l'empreinte et compare :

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

Le serveur sait ainsi que l'application qui échange le code est bien **celle qui l'a demandé** [^3].

### L'attaque est bloquée

Reprenons l'application malveillante. Elle intercepte toujours le code, mais ne peut plus l'échanger :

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

L'attaquant a volé `abc123`, et il a peut-être même vu le `code_challenge`. Il a deux possibilités :

**1. Envoyer le code sans `code_verifier`.** Le serveur en attend un pour ce code : il refuse.

**2. Envoyer le `code_challenge` à la place du `code_verifier`.** Le serveur calcule l'empreinte de ce qu'il reçoit, et elle ne correspond pas :

```text
SHA-256 + Base64URL de E9Melhoa...  =  DSmbHrVI...
Valeur retenue pour abc123          =  E9Melhoa...
→ différentes : jeton refusé ❌
```

Il lui faudrait retrouver `dBjftJeZ...` à partir de `E9Melhoa...`, ce qui est impossible en pratique : SHA-256 ne se calcule que dans un sens.

**PKCE n'empêche pas de voler le code : il le rend inutile pour le voleur.**

[^2]: https://www.stephane-robert.info/docs/services/identite/fondamentaux/oauth2/
[^3]: Schéma adapté de la [RFC 7636, section 1.1](https://datatracker.ietf.org/doc/html/rfc7636#section-1.1)
[^4]: [RFC 7636, annexe B](https://datatracker.ietf.org/doc/html/rfc7636#appendix-B)
