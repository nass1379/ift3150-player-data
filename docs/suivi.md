---
title: Suivi du projet
---

# Suivi du projet

## Mise à jour du 27 novembre 2026

### Pipeline ITF déployé

La collecte a commencé le **23 novembre 2026**. L’API donne accès uniquement aux joueurs canadiens, conformément au contrat. Le pipeline alimente sept tables BigQuery chaque nuit à 1 h (Toronto).

### Premières validations

- Deux contrôles de jointure ont conservé les volumes : **197 → 197** et **345 → 345**, sans multiplication des lignes.
- Aucun doublon observé au premier chargement dans les contrôles réalisés.
- Requêtes écrites pour vérifier les volumes, les doublons, les jointures et les descriptions manquantes. Leur automatisation reste à faire.
- Descriptions ajoutées à partir du dictionnaire ITF v2.4.2. Une erreur de cette étape ne bloque pas le chargement.

### Premières analyses

| Observation | Résultat |
|---|---|
| Joueurs dans l’ensemble analysé | **1 103** |
| WTN renseigné | **Environ 90 %**; tous les pros et tous les juniors sauf un |
| Tennis de plage | WTN absent pour **27 joueurs sur 30** |
| Date de naissance | **100 %**; utilisée avec les autres informations d’identité pour le rapprochement ITF / WTA |
| Meilleur classement junior combiné | Renseigné pour **248 joueurs sur 372** |

Le meilleur classement en carrière est fourni par l’ITF : il n’est pas recalculé à partir de la collecte récente. Les professionnels ont des champs de simple et de double; le tennis de plage, de double seulement. Ces classements ne sont donc pas directement comparables entre disciplines.

### Points à terminer

- Confirmer les alertes Cloud Monitoring ITF et automatiser les contrôles de qualité.
- Vérifier la région réelle du dataset, encore notée « à confirmer » dans la configuration documentée.
- Créer les tables dédupliquées de tournois, d’épreuves et de matchs.
- Définir une relecture des résultats anciens : une correction après sept jours peut échapper à la collecte quotidienne, car l’API ne fournit pas de date de modification.
- Consolider les analyses, la documentation et le rapport final.

## Bilan WTA au 18 novembre 2026

Le pipeline WTA est déployé; les points ci-dessous concernent ses vérifications.

### Réalisé

- **Cloud Monitoring WTA :** alerte par courriel en cas d’échec du job.
- **Idempotence :** deux exécutions successives, volumes inchangés et aucun doublon sur les clés naturelles dans le test réalisé.
- **Pagination corrigée :** nouveau chargement historique, d’environ 488 000 à 2,6 millions de lignes dans `match_results`.
- **Correspondance ITF / WTA :** liens trouvés uniques, sans ambiguïté observée. Cela ne garantit pas une correspondance pour chaque joueuse.
- **Documentation :** descriptions des tables et colonnes.

### Difficulté principale : la pagination

L’API pouvait renvoyer une page vide avant la fin, remettre le nombre de pages à zéro ou annoncer trop peu de pages. Le traitement conserve désormais la métadonnée de la première page, la compare au nombre calculé à partir du total d’enregistrements et poursuit malgré les pages vides. Sans métadonnées, il utilise une page courte comme signal de fin.

**Leçon : une exécution réussie et un test d’idempotence ne prouvent pas que l’historique est complet.**

### Limites relevées

- Résultats peu fournis avant 2000 et majorité de tournois ITF féminins dans la source WTA.
- Aucune donnée retournée par l’endpoint de statistiques de saison lors des vérifications.
- Fiches détaillées limitées à 2 107 joueuses actives, avec un historique depuis juillet 2026.
- Champs peu renseignés, dates en texte et certaines périodes incomplètes.

## Étapes précédentes

| Période | Travail réalisé |
|---|---|
| Septembre | Analyse des besoins, étude de l’API WTA et choix techniques. |
| Octobre | Déploiement WTA, chargement historique et planification hebdomadaire. |
| Début novembre | Correction de pagination, vérification du dataset et préparation de la mise en commun II. |

## Suite du trimestre

| Période | Objectif |
|---|---|
| Fin novembre | Finaliser les validations ITF et préciser les limites des analyses. |
| 30 novembre–11 décembre | Fiabiliser l’ITF, consolider les analyses WTA / ITF et préparer le rapport et la présentation. |
| 11–17 décembre | Présentation finale en présentiel : 25 minutes, questions incluses. Créneau à confirmer. |
| Date à confirmer | Remise du rapport final. |

La présentation finale nécessite la présence du superviseur. Au moins trois créneaux de préférence doivent être proposés après vérification de ses disponibilités.

**Accès externes :** l’ITF est désormais collectée dans le périmètre canadien autorisé. La collecte depuis le 23 novembre ne signifie pas qu’un historique complet a été obtenu. L’intégration ATP reste conditionnelle à l’accès aux données.
