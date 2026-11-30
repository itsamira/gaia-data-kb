---
title: "Architecture SSO/IAM GAIA Data"
description: "Cette page décrit les choix techniques, l'architecture générale et les instances disponibles du SSO GAIA Data"
---
Le système de gestion des identités Gaia Data s’appuie sur deux composantes :

- Une architecture Keycloak, fournissant l’authentification, l’identification (gestion des attributs des utilisateurs), les autorisations (gestion des rôles applicatifs) et le single sign on
- Une application IAM de gestion des autorisations, développée dans le cadre de Gaia Data, destinée à offrir une interface applicative (API) et utilisateur (UI) pour configurer les autorisations des applications (clients) enregistrées dans le Keycloak.



## Choix techniques

* Basé sur Keycloak
* Realm unique (gaia-data)
* Fournisseurs d’identité externes

### Fournisseurs d'identités

* **EduGain** : accès pour les membres d'institutions académiques françaises et européennes via leur compte institutionnel
* **ORCID** : identification pérenne des chercheurs
* **MyAccessId** : EOSC 


### Protocoles

* protocole à privilégier est OIDC.
* SAML possible mais déconseillé


Voir aussi : [Configuration du realm](./admin_manual.qmd#configuration-du-realm)


## Architecture

![Architecture](archi.png)


## Instances du SSO {#instances}
Le SSO Gaia Data est hébergé sur l’infrastructure informatique de l’IPSL. Pour assurer la redondance et la disponibilité du service, deux instances du service keycloak (application + base de données) sont actives sur les plateformes de virtualisation Proxmox de l’IPSL respectivement sur le site de l’Ecole Polytechnique et sur le site de Sorbonne Université. La répartition entre les deux instances est assurée via un round robin DNS du nom de domaine sso.earth-data.fr servi par le BRGM.

### Instance de production 

Domaine: **sso.earth-data.fr**

* ouvert sur internet (pas de filtre d'accès)
* clients : applications des pôles et des projets de Data Terra en production ou recette
* restrictions sur les configurations des clients. Par exemple, pas de redrect_uri vers localhost

### Instance de test 
Domaine: **sso-test.earth-data.fr**
        
* accès restreint  à une liste d'IP (extensible sur demande, normalement déjà ouvert pour l'ipsl)
* sert aux tests de l'équipe SSO => des perturbations peuvent avoir lieu, même si on essaie de les limiter
* clients : applications en développement des pôles et projets de Data Terra
* moins de restrictions sur la conf du client (ex. : redirect_uri autorisé vers localhost)


Pour utiliser l'instance de test, merci de nous communiquer les IPs pour lesquelles autoriser l'accès.



## Architecture appli IAM ?

** TODO **

L’application IAM Gaia Data permet à chaque responsable applicatif de créer des utilisateurs, des groupes, des rôles propres à son application, d’attribuer ou supprimer des rôles à des utilisateurs ou à des groupes. Il peut également définir des modérateurs qui pourront uniquement attribuer ou supprimer des rôles spécifiques à des utilisateurs au sein de son application.