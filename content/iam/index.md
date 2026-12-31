+++
title = "Identity and Access Management (IAM)"
weight = 90
+++

> [!danger] Définition
> La Gestion des Identités et des Accès (GIA), en anglais _Identity and Access Management_ (IAM), consiste à gérer l'identification, l'authentification et l'autorisation des utilisateurs d'un système.

Prenons Alice qui ouvre une application. Elle saisit son adresse mail, c'est l'**identification**. Elle doit ensuite prouver que c'est bien elle, avec son mot de passe puis une validation sur son téléphone, et là on parle d'**authentification**. Une fois connectée, elle peut lire un document mais pas le supprimer : c'est l'**autorisation**.

## Les besoins couverts par l'IAM

L'IAM ne s'arrête pas à ces trois notions. Il faut aussi créer et supprimer les comptes, éviter à Alice de se reconnecter à chaque application, ou encore garder une trace de ses actions.

| Besoin de l'IAM | Question | Outils courants | Géré par le développeur ? |
| --- | --- | --- | --- |
| Gérer les identités | Qui existe ? (arrivée, départ) | Annuaire LDAP, Active Directory, SCIM | ❌ Non, plutôt l'équipe IT |
| **Authentifier** | Est-ce bien Alice ? | Mot de passe, MFA, passkeys | ✅ Oui, dans l'application ou via un fournisseur d'identité |
| **Partager la connexion (SSO)** | Alice est-elle déjà connectée ? | OpenID Connect, SAML | ✅ Oui, connecter l'application au fournisseur d'identité |
| **Déléguer un accès** | Que peut faire cette app pour Alice ? | OAuth 2.0 | ✅ Oui, obtenir un jeton ou valider ceux reçus par l'API |
| **Gérer les droits** | Alice peut-elle supprimer ce fichier ? | Rôles (RBAC), règles (ABAC) | ✅ Oui, protéger les routes et les méthodes |
| Contrôler | Qui a fait quoi ? | Journaux d'audit | ⚠️ En partie, l'application émet les événements |

