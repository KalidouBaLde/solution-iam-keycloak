---

## 🎥 Démonstration Vidéo

Voici la démonstration complète du projet en action : SSO, connexion, gestion des rôles et MFA.

👉 **[Voir la démo vidéo sur YouTube](https://youtu.be/68tWm1kaK3w)**

[![Démo Keycloak](https://img.youtube.com/vi/68tWm1kaK3w/0.jpg)](https://youtu.be/68tWm1kaK3w)

# Solution IAM avec Keycloak - SSO Université

Mise en place d'un SSO centralisé avec Keycloak pour sécuriser l'accès aux applications de l'université via une authentification unique, une gestion des rôles, le MFA et SAML 2.0.

## 🎯 Objectifs du Projet

- Centraliser l'authentification dans un seul serveur Keycloak
- Créer un Realm dédié à l'université
- Gérer les utilisateurs et leurs rôles (Etudiant, Enseignant, Administratif)
- Connecter deux applications web (App1 et App2) en OpenID Connect
- Mettre en place le SSO, le RBAC, le MFA, SAML 2.0 et la gestion des sessions
- Personnaliser l'interface aux couleurs de l'université

## 🏗️ Architecture
Utilisateurs (Etudiant / Enseignant / Admin)
        |
        v
   [ Keycloak - Realm Université ]
        |
   +----+----+
   |         |
[App1]    [App2]
OIDC      OIDC


## 🛠️ Technologies utilisées

- **Keycloak** - Identity and Access Management
- **OpenID Connect / OAuth 2.0** - Protocole d'authentification
- **SAML 2.0** - Fédération d'identité
- **Docker** - Déploiement
- **HTML / CSS** - Personnalisation du thème

## 🔐 Fonctionnalités implémentées

- [x] Single Sign-On (SSO)
- [x] Role-Based Access Control (RBAC)
- [x] Multi-Factor Authentication (MFA)
- [x] Gestion des sessions
- [x] Thème personnalisé université
- [x] Gestion des utilisateurs et groupes

## 👨‍💻 Auteur

**Kalidou Ba**
Etudiant Master 2 Cybersécurité

---

## 🎥 Démonstration Vidéo

Voici la démonstration complète du projet en action : SSO, connexion, gestion des rôles et MFA.

👉 **[Voir la démo vidéo sur YouTube](https://youtu.be/68tWm1kaK3w)**

[![Démo Keycloak](https://img.youtube.com/vi/68tWm1kaK3w/0.jpg)](https://youtu.be/68tWm1kaK3w)
