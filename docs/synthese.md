---
title: Synthèse
---

# Synthèse

## Choix retenus

- **WTA en premier :** son historique était disponible au démarrage.
- **ITF :** accès limité aux joueurs canadiens par le contrat; collecte commencée le 23 novembre 2026.
- **BigQuery :** infrastructure déjà utilisée chez Tennis Canada.
- **Python et dlt :** le script définit les appels et les clés; dlt gère la structuration et le chargement par upsert, configuré en mode `merge`. Cela réduit le code de chargement à maintenir.
- **Cloud Run et Cloud Scheduler :** WTA le lundi à 9 h, ITF chaque nuit à 1 h, heure de Toronto.

## Ce qui a fonctionné

Les deux pipelines sont déployés. Pour la WTA, les alertes sont en place et deux exécutions successives ont conservé les volumes sans doublon sur les clés naturelles. Pour l’ITF, les premières jointures n’ont pas multiplié les lignes et aucun doublon n’a été observé au premier chargement dans les contrôles réalisés.

Les données ITF permettent déjà d’étudier la disponibilité du WTN et des meilleurs classements. Les dates de naissance aident au rapprochement ITF / WTA, avec les autres informations d’identité.

## Difficultés et apprentissages

La correction de pagination WTA a fait passer `match_results` d’environ **488 000 à 2,6 millions de lignes**. Un job réussi ne garantit donc pas un historique complet.

Pour l’ITF, les sept jours limitent ce qui est demandé à l’API : les anciens matchs restent dans BigQuery. Mais une correction tardive peut être manquée. Une relecture périodique plus large reste à définir.

La disponibilité des champs et le sens des classements varient selon les disciplines. La source WTA contient aussi des matchs ITF féminins : les deux sources ne doivent pas être additionnées sans traiter leurs recouvrements.

## Travail restant

Confirmer la surveillance ITF, automatiser les contrôles, créer les tables dédupliquées prévues et consolider les analyses. Le rapport final présentera les réalisations et leurs limites. L’ATP reste conditionnelle à la licence.
