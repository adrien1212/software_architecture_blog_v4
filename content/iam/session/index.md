+++
title = "Session et Cookie"
weight = 5
+++

> [!ressource] Ressources
> - [Session management](https://developer.mozilla.org/en-US/docs/Web/Security/Authentication/Session_management)
> - [What is a JSESSIONID in Java ?](https://christopher-neve.com/what-is-a-jsessionid-in-java/)

HTTP est une protocole *stateless* (sans mémoire). Cela signifie qu’à chaque fois qu’un client récupère une page Web, il établit une connexion distincte avec le serveur Web, et le serveur ne conserve, par défaut, aucune trace des requêtes précédentes du client.

> Cela pose problème aux sites web qui souhaitent conserver un état spécifique au utilisateur. Par exemple, un site peut permettre à chaque utilisateur de choisir un thème clair ou sombre, un panier etc ... qui représente un état qui doit persister lors des requêtes suivantes

![alt text](sanssession.png)

## Session (centralisé)

![alt text](session.png)

La solution consiste à stocker une session côté serveur et à renvoyer son identifiant au nagivateur afin qu'il le conserve en COOKIE
En Java, ce cookie s'appelle un JSESSIONID, en PHP un PHPSESSID

> In the Java world, the JSESSIONID is the name of that cookie that’s sent between an application server and a client

### Exemple en Java, sans Spring

Reprenons l'exemple du thème. Une simple Servlet suffit : c'est le serveur (Tomcat) qui crée le `JSESSIONID`, pas Spring.

```java
@WebServlet("/theme")
public class ThemeServlet extends HttpServlet {

    // Enregistre le thème choisi
    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws IOException {
        HttpSession session = request.getSession(); // crée la session si elle n'existe pas
        session.setAttribute("theme", request.getParameter("theme"));
        response.getWriter().println("Theme enregistre");
    }

    // Relit le thème
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException {
        HttpSession session = request.getSession(false); // ne crée pas de session
        String theme = (session == null) ? "aucun" : (String) session.getAttribute("theme");
        response.getWriter().println("Theme : " + theme);
    }
}
```

Nous n'écrivons jamais le cookie nous-mêmes : c'est l'appel à `request.getSession()` qui déclenche sa création.

**1. Alice choisit le thème sombre**

```bash
curl -i -d "theme=sombre" http://localhost:8080/theme
```

Tomcat crée la session et renvoie son identifiant dans l'en-tête `Set-Cookie` :

```http
HTTP/1.1 200
Set-Cookie: JSESSIONID=025C537889E4AE7AE0C60D85F0AEC313; Path=/; HttpOnly

Theme enregistre
```

Côté serveur, la session `025C...` contient `theme=sombre`. Le cookie, lui, ne contient que l'identifiant.

**2. Alice revient avec son cookie**

```bash
curl -H "Cookie: JSESSIONID=025C537889E4AE7AE0C60D85F0AEC313" http://localhost:8080/theme
```

```text
Theme : sombre
```

Tomcat retrouve la session grâce à l'identifiant. Un navigateur renvoie ce cookie automatiquement ; avec `curl`, nous devons l'ajouter à la main.

**3. Sans le cookie**

```bash
curl http://localhost:8080/theme
```

```text
Theme : aucun
```

Le serveur ne sait plus qui fait la demande : on retrouve le problème de départ.

## Authentification != Session

> [!definition] Alice n'est pas connectée
> Elle a un `JSESSIONID`, mais n'a saisi ni login ni mot de passe. La session permet de **reconnaître un navigateur**, pas de savoir qui l'utilise. Pour cela, il faut une authentification.

En pratique, une application cumule souvent les deux : **l'authentification vérifie qui est Alice, la session permet de s'en souvenir**. Sans session, Alice devrait redonner son mot de passe à chaque requête.

### Exemple : ReactJS et Spring

Prenons une application avec un frontend ReactJS et un backend Spring. Alice se connecte, puis consulte ses commandes :

```mermaid
sequenceDiagram
    participant A as Navigateur d'Alice<br/>(ReactJS)
    participant S as Backend<br/>(Spring)

    rect rgba(251, 188, 5, 0.15)
        Note over A,S: 1. Authentification : qui es-tu ?
        A->>S: POST /login (login + mot de passe)
        Note over S: Vérifie le mot de passe<br/>Session 456 : utilisateur = Alice
        S-->>A: Set-Cookie: JSESSIONID=456
    end

    rect rgba(66, 133, 244, 0.15)
        Note over A,S: 2. Session : je te reconnais
        A->>S: GET /commandes + JSESSIONID=456
        Note over S: Session 456 → Alice
        S-->>A: Commandes d'Alice
    end
```

1. **L'authentification a lieu une seule fois.** Spring vérifie le mot de passe, puis note dans la session que l'utilisateur est Alice.
2. **La session sert à chaque requête.** Le navigateur renvoie le cookie, et Spring retrouve Alice sans lui redemander son mot de passe.

ReactJS ne manipule jamais le `JSESSIONID` : le navigateur le garde et l'envoie lui-même. Avec l'option `HttpOnly`, le code JavaScript ne peut d'ailleurs pas le lire.

## Session Hijacking

Le `JSESSIONID` peut être volé et donc un attaquant peut utiliser votre compte, c'est ce qu'on appelle du *Session Hijacking* (vol de session). Le serveur ne vérifie que l'identifiant : celui qui l'envoie est traité comme Alice, sans avoir besoin de son mot de passe.

### On limite
- Expiration : la session se ferme après un temps d'inactivité (30 minutes par défaut avec Tomcat).
- Déconnexion : le serveur supprime la session, et l'identifiant volé ne sert plus à rien.
- Nouvelle authentification pour les actions sensibles, comme changer de mot de passe ou payer. L'attaquant a le cookie, mais pas le mot de passe.