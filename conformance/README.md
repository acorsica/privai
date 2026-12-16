---
last_modified_at: '2026-12-16'
canonical_url: https://github.com/acorsica/privai/blob/main/conformance/README.md
title: Conformance PrivAI
author: Jean Hugues Noël Robert
date: '2026-08-23'
document_role: source
document_kind: framework
visibility: public
lifecycle_state: working
update_policy: UP-DEFAULT-REVIEWED
license: CC BY-SA 4.0
affiliation: Institut Mariani / C.O.R.S.I.C.A., 1 cours Paoli, F-20250 Corte, Corsica
language: fr
status: working-paper
review:
  status: unreviewed
  reviewed_by: []
provenance:
  origin_type: unknown
  origin_repository: unknown
  origin_ref: unknown
  origin_date: unknown
  derived_from: []
---


# Conformance PrivAI

Ce répertoire réunit des profils de conformance et des épreuves publiques.
Ils ne constituent pas encore une certification institutionnelle.

L’ambition initiale est modeste et vérifiable : publier des assertions
précises, leurs preuves, leurs limites et leur date de validité. Un résultat
ne vaut que pour la version, le scénario et les dépendances indiqués.

## Socle juridique et certifications volontaires

Orientation précisée par le Principal le 16 décembre 2026 : l'instruction juridique des restrictions opposées aux utilisateurs constitue un volet de PrivAI qui précède l'établissement de critères de certification volontaire des offres des fournisseurs, selon leur degré d'ouverture et de non-capture.

Le [dossier juridique sur les capacités assistées par ordinateur](https://github.com/JeanHuguesRobert/cogentia/blob/main/research/right_to_computer_assisted_capabilities.md) instruit les obligations déjà opposables, les restrictions constatées et les voies de recours. Son argumentation reste exclusivement juridique et indépendante de toute adhésion à PrivAI. La qualification des obligations applicables précède la définition d'exigences volontaires supplémentaires ; la conformité au droit ne suffit pas à démontrer un degré élevé d'ouverture, et une certification privée ne dispense jamais du respect du droit.

**Chantier de référentiel à instruire :** évaluer des offres identifiées (fournisseur, plan, version, canal, périmètre et date), et non attribuer indistinctement un label à toute une entreprise. Les axes candidats sont l'interopérabilité et le choix des instruments, la portabilité et la continuité fonctionnelle, la possibilité de sortie et de substitution, l'usage parallèle, la transparence des restrictions et la contestabilité. Réutiliser les profils et preuves existants, publier les critères, distinguer déclarations et résultats d'épreuves, et documenter les limites et coûts de substitution. Des degrés d'ouverture pourront être proposés après définition et validation des critères ; aucun niveau ni barème n'est adopté ici.

La participation des fournisseurs au dispositif de certification envisagé est volontaire. Les mêmes critères ont vocation à s'appliquer à Cogentia et aux autres offres candidates, indépendamment des relations de financement ou de coopération. L'instruction juridique, elle, ne dépend pas d'une candidature à la certification.

## Profils et épreuves existants

Le premier profil est [Migration-Tested v0.1](migration_tested_v0.1.md).
Il s’articule avec [STAKE / GAGE](../assurance/stake_gage.md), qui fournit
l’échelle générale de preuve fondée sur l’épreuve.

Le cadre [Assurance Data Pact](data_pact_assurance.md) distingue la validité
ou la provenance des données, le comportement vérifiable du computing qui les
traite et l’autorité qui rend cet usage admissible. Il prépare des profils KYS
et COP complémentaires, sans les confondre avec une certification
institutionnelle déjà établie.

[Exile-Tested](exile_tested.md) est une proposition expérimentale qui prolonge Migration-Tested sans en modifier les invariants. Elle distingue sortie effective sans coopération ultérieure de l'opérateur quitté, accueil indépendant (volet Asylum-Tested, nom candidat) et capacité de repartir. Les scénarios, seuils et niveaux de preuve sont à éprouver ; aucune certification n'est délivrée. Suivi : [PrivAI #3](https://github.com/acorsica/privai/issues/3).
