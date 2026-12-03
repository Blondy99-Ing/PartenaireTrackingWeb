# FLEETRA V1 — Portail partenaires

> **Composant de l'ancienne plateforme FLEETRA.** Ce dépôt correspond à l'espace web destiné aux partenaires et à leurs équipes. Il est complémentaire du backoffice interne et du service de synchronisation des événements GPS.

## Vue d'ensemble

FLEETRA V1 organise le suivi des véhicules entre un **backoffice interne** et des **espaces partenaires**. Le portail partenaire regroupe les outils de supervision et de gestion opérationnelle d'une flotte selon les droits accordés à ses utilisateurs.

Ce dépôt contient l'application Laravel du **portail partenaires** : tableaux de bord, véhicules, chauffeurs, affectations, alertes, trajets, commandes GPS et fonctions de gestion de contrats.

### Fonctionnalité distinctive : recouvrement et coupure moteur

Le portail intègre un parcours métier allant de la **consultation des contrats et échéances de leasing** à la **gestion des règles de coupure moteur pour impayé**, en s'appuyant sur le système GPS. Le moteur d'intégration Laravel se distingue du service financier Django, développé par une autre équipe. Voir [Automatisation des coupures moteur en cas d'impayé](#automatisation-des-coupures-moteur-en-cas-dimpayé) pour les classes et les limites vérifiées.

## Écosystème FLEETRA — composants liés

| Composant | Rôle | Dépôt |
| --- | --- | --- |
| **Backoffice interne** | Supervision et administration transversale | [ProxymTrackingWeb](https://github.com/Blondy99-Ing/ProxymTrackingWeb) |
| **Portail partenaires** (ce dépôt) | Gestion opérationnelle et suivi côté partenaire | [PartenaireTrackingWeb](https://github.com/Blondy99-Ing/PartenaireTrackingWeb) |
| **Service de synchronisation** | Transmission quasi temps réel des positions et alertes | [WebhookTempsReelTracking](https://github.com/Blondy99-Ing/WebhookTempsReelTracking) |
| **Service de recouvrement** (développé par une autre équipe) | API financière : contrats, échéances, paiements, pénalités et statistiques ; intégrée au portail partenaire | [recouvrement](https://github.com/Proxymobility01/recouvrement) |

## Fonctionnalités identifiées

- **Dashboard partenaire** : informations de flotte, statistiques et alertes.
- **Tracking GPS** : positions, consultation des trajets et rejeu de parcours.
- **Gestion des véhicules et chauffeurs** : associations, affectations et historique des opérations.
- **Gestion des accès** : utilisateurs, rôles, permissions et restriction des actions sensibles.
- **Commandes et contrôle GPS** : opérations sur les véhicules, suivi des commandes et historiques.
- **Gestion des contrats et recouvrement** : contrats lease, opérations de paiement et règles métier associées.
- **Synchronisation** : réception des lots de positions et d'alertes pour actualiser les informations disponibles au partenaire.

Les fonctionnalités correspondent aux contrôleurs, services, modèles et routes inspectés ; elles ne constituent pas une garantie de disponibilité sur chaque installation.

## Stack technique

- **Backend :** PHP, Laravel.
- **Frontend :** Blade, JavaScript, Tailwind CSS.
- **Données :** MySQL, Redis.
- **Intégrations :** API REST, webhooks HTTP, mécanismes de flux SSE et services GPS.
- **Contrôle d'accès :** middleware, permissions et authentification définis côté Laravel.

## Comment le portail reçoit les mises à jour GPS

```text
Base de données GPS
       |
       v
WebhookTempsReelTracking (Node.js)
       |
       | lots de positions / alertes
       v
TrackingWebhookController (Laravel)
       |
       | identification des partenaires concernés
       v
DashboardCacheService
       |
       v
Redis et données du portail partenaire
       |
       v
Dashboard et vues de suivi
```

Le service Node.js transmet notamment les événements `location.batch` et `alert.batch`. Le contrôleur Laravel associe les données aux partenaires concernés, puis actualise les caches de flotte et d'alertes.

L'application conserve une logique d'accès et de cache **scopée par partenaire**. La nature exacte de l'isolation de données dépend des modèles et de la version en place ; cette génération ne doit pas être décrite comme une architecture « une base de données dédiée par partenaire » sans vérification.

## Repères dans le dépôt

- [TrackingWebhookController.php](app/Http/Controllers/Webhooks/TrackingWebhookController.php) — intégration des événements GPS.
- [DashboardCacheService.php](app/Services/DashboardCacheService.php) — données de dashboard et cache Redis par partenaire.
- [routes/web.php](routes/web.php) — parcours métier, permissions et pages.
- [routes/api.php](routes/api.php) — API, authentification et webhooks.
- [Documentation de la gestion des contrats](README_MODULE_LEASE_CUTOFF.md) — règles et opérations spécifiques.

### Notes techniques historiques

Les anciennes notes de migration du dashboard partenaire ont été conservées dans [docs/notes-migration-historique.md](docs/notes-migration-historique.md). Elles reflètent un état et des hypothèses historiques du code et **ne constituent pas nécessairement la description actuelle du modèle de données**.

## Responsabilité du développement

**Responsable du développement de FLEETRA V1 : Patrick Blondy BIKA SAM.**

J'ai assuré la responsabilité du développement de l'ensemble de l'ancienne plateforme FLEETRA, couvrant les trois composants complémentaires : **backoffice interne (ProxymTrackingWeb)**, **portail partenaires (PartenaireTrackingWeb)** et **service Node.js de synchronisation GPS et alertes (WebhookTempsReelTracking)**.

Cette responsabilité porte sur la réalisation technique globale et la cohérence des composants. Elle ne signifie pas nécessairement que chaque ligne de code a été écrite personnellement et n'affecte pas les droits de propriété intellectuelle du produit.

**Concernant le service de recouvrement (Django) :** j'ai **participé à sa conception** et **assuré son intégration avec l'ancienne plateforme FLEETRA**, principalement via le portail partenaire et ses échanges API. **Je n'ai pas développé le service de recouvrement lui-même.** Celui-ci est un composant distinct, réalisé par d'autres développeurs. Ma responsabilité du développement global de FLEETRA V1 mentionnée ci-dessus concerne les trois composants FLEETRA (backoffice, portail partenaire et synchronisation GPS), **pas** le code source du service de recouvrement.

## Service métier connecté : recouvrement

Le portail partenaire, dont j'ai réalisé l'intégration avec le service de recouvrement, communique avec une **API Django REST Framework conçue avec ma participation mais développée par d'autres**, hébergée dans un dépôt séparé : [Proxymobility01/recouvrement](https://github.com/Proxymobility01/recouvrement).

Cette API assure la gestion financière des opérations : **contrats et sous-contrats, échéances (leases), paiements espèces et Mobile Money, règles de génération, pénalités et statistiques**. Elle utilise notamment PostgreSQL, Redis, Keycloak et Django Q2.

### Intégration vérifiée dans le code

| Composant Laravel | Rôle de l'intégration |
| --- | --- |
| [PartnerLeaseApiService.php](app/Services/Leases/PartnerLeaseApiService.php) | Consultation et gestion des contrats, échéances et paiements via l'API Recouvrement |
| [LeaseApiClientService.php](app/Services/Leases/LeaseApiClientService.php) | Lecture des contrats et impayés, notamment pour les règles de coupure liées aux échéances |
| [RecouvrementDriverApiService.php](app/Services/Recouvrement/RecouvrementDriverApiService.php) | Synchronisation des opérations de création, modification et suppression de chauffeurs |

```text
Portail partenaire FLEETRA (Laravel)
             |
             | requêtes API REST avec jetons Keycloak
             v
Service Recouvrement (Django REST Framework)
             |
             +-- Contrats et sous-contrats
             +-- Échéances / règles de génération
             +-- Paiements espèces et Mobile Money
             +-- Pénalités, impayés, statistiques
```

**Distinction architecturale :** le service de synchronisation GPS/alertes et le service de recouvrement sont deux intégrations différentes. Le premier alimente le suivi opérationnel ; le second porte les règles financières et les échéances. Les versions et étapes de déploiement de ces composants peuvent différer ; leur présence dans l'écosystème ne prouve pas qu'ils ont tous été livrés simultanément lors de la première mise en service de FLEETRA V1.

## Automatisation des coupures moteur en cas d'impayé

L'espace partenaire ne se limite pas à afficher les paiements : il comprend une **intégration métier entre recouvrement et contrôle GPS**, visant à déclencher ou gérer les coupures moteur selon les règles associées aux échéances de leasing.

### Chaîne fonctionnelle

1. **Données financières de référence :** l'API Django Recouvrement expose les contrats, échéances et paiements. Cette API est développée par une autre équipe ; Patrick Blondy BIKA SAM a participé à sa conception et **réalisé son intégration à l'ancienne FLEETRA**.
2. **Identification des impayés :** [`LeaseApiClientService.php`](app/Services/Leases/LeaseApiClientService.php) interroge notamment les échéances au statut `NON_PAYE`, filtrées par date, et valide les données reçues.
3. **Règles d'exécution :** la plateforme associe les contrats aux véhicules et aux règles de coupure ; les modules historiques `LeaseCutoff*` assurent la préparation et le suivi des opérations.
4. **Exécution et suivi :** la commande est transmise via les mécanismes GPS appropriés à cette génération, avec traçabilité des actions, traitements en attente et prise en compte des retours.
5. **Réconciliation après paiement :** [`PartnerLeaseApiService.php`](app/Services/Leases/PartnerLeaseApiService.php) intègre les opérations sur contrats, paiements et échéances, ainsi que l'annulation de coupures en attente lors des paiements dans les parcours concernés.

**Garde-fous métier à garantir :** contrôle du statut de paiement le plus récent, exemptions/pardons, prévention des commandes en double, traitement des indisponibilités API/GPS, permissions, journalisation et procédures de remise en service. Ces exigences ne signifient pas qu'elles sont toutes exhaustivement validées par des tests.

Le moteur historique Laravel de FLEETRA V1 doit être distingué de **l'implémentation NestJS** de FLEETRA V2 : les deux générations ne partagent pas nécessairement les mêmes files, planificateurs ni paramètres d'activation.

## Périmètre et confidentialité

Produit professionnel : les exemples publics, captures et études de cas doivent être autorisés et anonymisés avant diffusion. Ne pas exposer de secrets, données clients ou paramètres de production.

**Cette application appartient à l'ancienne génération FLEETRA V1, distincte de la nouvelle plateforme.**
