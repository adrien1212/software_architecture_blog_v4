+++
title = "Client Registration"
weight = 30
+++

> Ici, « client » est à prendre au sens OAuth 2.0 : c'est l'**application** qui demande l'accès (par exemple votre application Spring), et non l'utilisateur.

## Pourquoi enregistrer son application ?

Quand une application demande l'accès à l'agenda d'Alice, comment Google sait-il quelle application fait la demande ?

Il faut que Google la connaisse déjà. Le développeur doit donc **enregistrer** son application auprès de l'*authorization server* [^1]. Il le fait une seule fois, avant tout échange avec Alice.

## Ce que l'on déclare, ce que l'on reçoit

Le développeur déclare :

- le nom de l'application, qu'Alice verra au moment de donner son accord
- la `redirect_uri` : l'adresse où renvoyer Alice ensuite
- le type de client

L'*authorization server* lui fournit en retour :

- un `client_id`
- un `client_secret`, si l'application est capable de le garder secret

### Exemple avec GitHub

Le principe est le même chez tous les *authorization servers*. Chez GitHub, allez dans *Settings > Developer settings > OAuth Apps*, puis cliquez sur *New OAuth App* :

![Formulaire d'enregistrement d'une application OAuth sur GitHub](githubclient.png)

- **Application name** : `MonApplication`
- **Homepage URL** : `http://localhost:8080`
- **Redirect URI** : `http://localhost:8080/callback`

Une fois l'application enregistrée, GitHub fournit le `client_id` et permet de générer un `client_secret` :

```text
Client ID:     xxxxxxxxxxxxxxxxxxxx
Client Secret: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### client_id et client_secret

| | `client_id` | `client_secret` |
| --- | --- | --- |
| Rôle | Identifie l'application | Prouve son identité |
| Visibilité | Public, visible dans les URL | Privé, reste côté serveur |

> [!important] Protéger le client_secret
> - Ne le mettez jamais dans le code frontend et ne le commitez jamais dans Git.
> - Stockez-le dans une variable d'environnement ou un gestionnaire de secrets :
>   ```bash
>   GITHUB_CLIENT_ID=xxxxxxxxxxxxxxxxxxxx
>   GITHUB_CLIENT_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
>   ```
> - Si vous utilisez un fichier `.env`, ajoutez-le au `.gitignore`.

### La redirect_uri

La `redirect_uri` est l'adresse de votre application vers laquelle l'*authorization server* renvoie Alice après son accord [^3].

Pourquoi la déclarer à l'avance ? Le `client_id` étant public, un attaquant peut le réutiliser dans une fausse demande, avec sa propre adresse :

```text
client_id=CLIENT_ID_DE_MONAPPLICATION&redirect_uri=https://site-pirate.com
```

Sans vérification, la réponse destinée à votre application arriverait chez l'attaquant. Comme `https://site-pirate.com` n'a pas été déclarée, l'*authorization server* refuse la demande.

## Et ensuite ?

L'application est maintenant connue de l'*authorization server*. Ainsi, nos clients (Alice) vont pouvoir obtenir un jeton d'accès GitHub pour notre application (grace au `client_id`). Par conséquent, notre application aura les autorisations nécessaire pour pouvoir contacter un Resource Server de GitHub, par exemple l'API GitHub permettant de récupérer les projets d'un client (Alice)

[^1]: https://www.rfc-editor.org/rfc/rfc6749#section-2
[^2]: https://www.rfc-editor.org/rfc/rfc6749#section-2.1
[^3]: https://www.rfc-editor.org/rfc/rfc6749#section-3.1.2
