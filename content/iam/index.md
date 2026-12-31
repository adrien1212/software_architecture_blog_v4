+++
title = "Identity and Access Management (IAM)"
weight = 90
+++

> [!danger] Définition
> La Gestion des Identités et des Accès (GIA), en anglais _Identity and Access Management_ (IAM), consiste à gérer l'identification, l'authentification et l'autorisation des utilisateurs d'un système.

Ces trois notions répondent chacune à une question :

- **Identification** : qui êtes-vous ? Alice saisit son adresse mail.
- **Authentification** : pouvez-vous le prouver ? Alice saisit son mot de passe, puis valide la connexion sur son téléphone.
- **Autorisation** : que pouvez-vous faire ? Alice peut lire un document, mais pas le supprimer.

## Les besoins couverts par l'IAM

En pratique, l'IAM va au-delà de ces trois notions. Il faut aussi créer et supprimer les comptes, éviter à Alice de se reconnecter à chaque application, ou encore garder une trace de ses actions. Chaque besoin correspond à une question et dispose de ses propres outils.

| Besoin de l'IAM | Question | Outils courants | Géré par le développeur ? |
| --- | --- | --- | --- |
| Gérer les identités | Qui existe ? (arrivée, départ) | Annuaire LDAP, Active Directory, SCIM | ❌ Non, plutôt l'équipe IT |
| **Authentifier** | Est-ce bien Alice ? | Mot de passe, MFA, passkeys | ✅ Oui, dans l'application ou via un fournisseur d'identité |
| **Partager la connexion (SSO)** | Alice est-elle déjà connectée ? | OpenID Connect, SAML | ✅ Oui, connecter l'application au fournisseur d'identité |
| **Déléguer un accès** | Que peut faire cette app pour Alice ? | OAuth 2.0 | ✅ Oui, obtenir un jeton ou valider ceux reçus par l'API |
| **Gérer les droits** | Alice peut-elle supprimer ce fichier ? | Rôles (RBAC), règles (ABAC) | ✅ Oui, protéger les routes et les méthodes |
| Contrôler | Qui a fait quoi ? | Journaux d'audit | ⚠️ En partie, l'application émet les événements |

Ce cours s'adresse aux développeurs : il se concentre sur les lignes en gras, c'est-à-dire sur la mise en place de l'authentification et de l'autorisation dans une application, par exemple avec Spring Security.
