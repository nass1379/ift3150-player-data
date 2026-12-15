---
title: Vue d'ensemble du projet
---

<div class="project-brand"><img src="assets/tennis-canada-logo.svg" alt="Tennis Canada" width="100"><span>IFT 3150 · Automne 2026<br><strong>Player data</strong></span></div>

# Le projet

**Nassim Barhoumi** · Superviseur : Louis-Edouard Lafontant (DIRO, Université de Montréal)

!!! success "Mise à jour du 27 novembre 2026"
    **Pipelines WTA et ITF déployés.** La WTA contient environ **2,6 millions de lignes de résultats** après correction de pagination. La collecte ITF a commencé le **23 novembre 2026**; les premières validations et analyses sont réalisées.

## Problématique

Tennis Canada a besoin de données centralisées et à jour pour suivre les athlètes et analyser leurs performances. Le projet automatise leur récupération et leur chargement dans BigQuery, déjà utilisé par l'organisation.

La **WTA est traitée en premier** : son historique est accessible, contrairement à celui de l'ITF au moment du choix.

## Solution réalisée : pipeline WTA

![API WTA vers Python et dlt sur Cloud Run, puis BigQuery. Cloud Scheduler déclenche le traitement, Secret Manager fournit la clé API et Cloud Monitoring signale les échecs.](assets/pipeline-wta.svg)

- **Données :** joueuses, classements, tournois et résultats.
- **Traitement :** Python et dlt structurent les données et les chargent dans BigQuery.
- **Mise à jour :** chaque lundi à 9 h (Toronto), avec Cloud Run et Cloud Scheduler.
- **Surveillance :** Cloud Monitoring envoie un courriel en cas d’échec.
- **Relances :** deux exécutions successives ont conservé les volumes, sans doublon sur les clés naturelles dans le test réalisé.

### Le staging dans BigQuery

Le **staging** est une zone intermédiaire : dlt y charge le lot récupéré avant de le fusionner dans les tables finales avec `merge`, selon les identifiants configurés.

**Données WTA → staging → tables finales BigQuery**

Le mode `merge` permet d’intégrer les ajouts et corrections selon les clés configurées. Il évite de simplement ajouter les mêmes lignes à chaque relance ou de remplacer tout l’historique par le lot courant.

<details>
<summary>Voir les tables de staging</summary>
<p><img src="assets/wta-staging.png" alt="Capture BigQuery : dataset wta_phase1_staging et ses tables de résultats, joueuses, classements et tournois." style="max-width: 440px; width: 100%;"></p>
</details>

## Résultats des vérifications

Un bug de pagination tronquait l’historique sans faire échouer le job. Après correction et rechargement, `match_results` est passée d’environ **488 000 à 2,6 millions de lignes**. Les vérifications indiquent que les données disponibles dans l’API pour **2000–2025** ont été chargées.

La majorité des résultats concerne des **tournois ITF féminins**. Il faut filtrer pour une analyse WTA seule et éviter le double comptage avec une autre source ITF. Les résultats avant 2000 sont peu fournis et l’endpoint de statistiques de saison ne renvoie aucune donnée lors des vérifications.

## Pipeline ITF

L’accès à l’API est **limité aux joueurs canadiens par le contrat signé**. Le pipeline couvre les professionnels, les juniors, les seniors, le fauteuil roulant et le tennis de plage.

![Pipeline ITF : API vers Python et dlt sur Cloud Run, puis sept tables BigQuery. Cloud Scheduler déclenche le traitement chaque nuit à 1 h, et Secret Manager conserve les identifiants.](assets/pipeline-itf.svg)

- **Extraction :** `GetPlayerResults` pour les résultats et `GetCurrentRankings` pour les classements courants.
- **Chargement :** le script définit les appels et les clés; dlt structure les données et exécute le chargement dans BigQuery.
- **Exécution :** chaque nuit à **1 h (Toronto)** avec Cloud Scheduler et Cloud Run. L’image Docker est stockée dans Artifact Registry; les identifiants sont dans Secret Manager.

### Résultats et classements

Les résultats des **sept derniers jours** sont intégrés par **upsert** : ajout des nouveaux enregistrements et mise à jour de ceux déjà présents, selon `dedupe_key` (mode `merge` de dlt). Les matchs plus anciens restent dans la table `matches` du dataset `itf` dans BigQuery. **L’historique se construit progressivement dans cette même table.**

Les classements sont une **photo du classement courant**, ou snapshot. La clé de `current_rankings` inclut la date du classement : différentes dates peuvent être conservées, sans ajouter une copie quotidienne du même classement. En l’absence de résultats, les tables qui en dépendent restent intactes et la collecte des classements continue.

<details>
<summary>Les sept tables ITF</summary>

| Table | Contenu |
|---|---|
| `players` | Informations sur les joueurs |
| `player_statistics` | Statistiques des joueurs |
| `current_rankings` | Classements obtenus par l’appel dédié |
| `rankings_from_results` | Classements présents dans les réponses de résultats |
| `tournaments` | Tournois |
| `events` | Épreuves |
| `matches` | Matchs |

Une **épreuve** est une compétition au sein d’un tournoi. Par exemple : **Wimbledon → simple messieurs → un match de demi-finale**. Le double messieurs est une autre épreuve, avec son propre tableau.

</details>

## Schémas des données

Consulter les [tables ITF et WTA, leurs clés de rapprochement et les huit vues SQL](donnees.md). Les schémas distinguent les données des joueurs, les classements et les résultats de compétition.

## Collaboration

- **Nassim :** développement du pipeline.
- **Direction de Tennis Canada :** supervision et priorités.
- **Scientifique des données en chef (INS Québec) :** analyses pour la haute performance.
- **Entraîneurs :** futurs utilisateurs des rapports.

Les besoins concernent le développement des athlètes, la haute performance et les tournois.

## Prochaines étapes

Automatiser les contrôles de qualité ITF, confirmer les alertes et créer les tables dédupliquées de tournois, d’épreuves et de matchs. Prévoir aussi une relecture des résultats anciens pour récupérer leurs éventuelles corrections. Les [premiers résultats et le plan de fin de trimestre](suivi.md) détaillent l’avancement.

**Présentation finale :** du 11 au 17 décembre 2026, en présentiel, pendant 25 minutes incluant les questions. Créneau à confirmer avec le superviseur.

*Les données sous licence et les clés d'accès restent privées.*
