---
isIndex: false
draft: false
title: Gestion des accès
description: L’accès transverses aux ressources et services de Gaia Data est garanti par un système d’authentification unique centralisé offrant les fonctions de Single Sign On (SSO)
icon: graph-star
tag: interoperabilite
weight: 1
url: service-generiques/sso
---

L’accès transverses aux ressources et services de Gaia Data est garanti par un système d’authentification unique centralisé offrant les fonctions de Single Sign On (SSO). Le SSO Gaia Data est mis en œuvre dans la continuité de la solution d’Authentification / Autorisation / SSO déployé par le pôle AERIS et servant aujourd’hui les applications des pôles et Data Terra (EasyData, EarthPortal).

Toute nouvelle application ou service doit s'intégrer au SSO GAIA Data.

Les tokens JWT Keycloak ont une durée de vie limitée. Implémenter le rafraîchissement 
automatique dans les applications de longue durée (jobs HPC, notebooks interactifs).