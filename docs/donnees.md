---
title: Schémas des données
---

# Schémas des données

**État du schéma exporté le 14 décembre 2026.** Les diagrammes présentent les principales colonnes des datasets `itf` et `wta_phase1`.

Les traits pointillés indiquent des **champs de rapprochement à valider sur les données**, pas des contraintes de clé étrangère déclarées. Les cardinalités ne sont pas affirmées à partir du seul schéma.

## ITF

![Les sept tables ITF, leurs principales colonnes et leurs champs de rapprochement.](assets/schema-itf.svg)

[Ouvrir le schéma ITF en grand](assets/schema-itf.svg)

- `player_id` identifie le joueur dans les tables ITF; son unicité doit être contrôlée du côté utilisé comme référence.
- `tournament_key` et `event_key` servent à relier tournois, épreuves et matchs. Les liens par joueur des tables `events` et `matches` ne sont pas tous tracés pour garder le schéma lisible.
- `dedupe_key`, présente dans les sept tables, sert aux upserts. Elle n’est pas représentée dans chaque boîte.
- Les tables de résultats sont liées aux joueurs : une ligne n’équivaut pas nécessairement à un tournoi ou un match unique dans le monde réel.

**Exemple :** Wimbledon est un tournoi; le simple messieurs est une épreuve; une demi-finale de simple messieurs est un match de cette épreuve.

## WTA

![Principales tables WTA : joueuses, profils, classements, gains, participantes aux matchs, résultats et tournois.](assets/schema-wta.svg)

[Ouvrir le schéma WTA en grand](assets/schema-wta.svg)

- `players.id` correspond à l’identifiant WTA utilisé comme `player_id` dans plusieurs tables.
- Dans `match_results__players`, `id` identifie la joueuse; `_dlt_parent_id` référence le `_dlt_id` du résultat parent. C’est une table enfant issue de la structuration des réponses.
- Le rapprochement d’un résultat avec un tournoi utilise `tournament__id` et `tournament__year`, face à `tournaments.id` et `year`.
- Plusieurs tables conservent des extractions datées. Avant une jointure, sélectionner la version voulue pour éviter de multiplier les lignes.

Ce schéma est volontairement partiel. Le dataset contient également `rankings_enhanced`, sa table enfant `rankings_enhanced__form`, `records_tiers`, `team_race` et `tournaments__draws`.

## Correspondance ITF et WTA

![La table player_id_crosswalk relie itf_player_id à wta_player_id et conserve un niveau de confiance.](assets/schema-correspondance.svg)

`wta_phase1.player_id_crosswalk` rapproche les identités. La vue `v_players_unified` utilise cette correspondance pour réunir des informations de profils ITF et WTA. **Cela ne constitue pas une fusion des historiques de matchs.**

## Vues SQL disponibles

Les huit vues ont été confirmées dans BigQuery.

| Usage | Vues |
|---|---|
| Profils et joueuses canadiennes | `v_player_profile`, `v_canadian_players` |
| Profils rapprochés ITF / WTA | `v_players_unified` |
| Classements courants et historique | `v_current_rankings`, `v_ranking_history` |
| Gains | `v_prize_money`, `v_prize_money_by_year` |
| Calendrier des tournois | `v_season_calendar` |

## Tables intermédiaires

`itf_staging` et `wta_phase1_staging` servent au chargement avant intégration dans les tables finales. Elles ne sont pas représentées une seconde fois. Les tables techniques `_dlt_*` suivent le fonctionnement des pipelines.

*Source : export du schéma BigQuery et définitions des vues. La présence d’une colonne ne garantit pas son remplissage ni la validité d’une jointure.*
