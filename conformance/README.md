---
last_modified_at: '2026-12-09'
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

Le premier profil est [Migration-Tested v0.1](migration_tested_v0.1.md).
Il s’articule avec [STAKE / GAGE](../assurance/stake_gage.md), qui fournit
l’échelle générale de preuve fondée sur l’épreuve.

Le cadre [Assurance Data Pact](data_pact_assurance.md) distingue la validité
ou la provenance des données, le comportement vérifiable du computing qui les
traite et l’autorité qui rend cet usage admissible. Il prépare des profils KYS
et COP complémentaires, sans les confondre avec une certification
institutionnelle déjà établie.

[Exile-Tested](exile_tested.md) est une proposition expérimentale qui prolonge Migration-Tested sans en modifier les invariants. Elle distingue sortie effective sans coopération ultérieure de l'opérateur quitté, accueil indépendant (volet Asylum-Tested, nom candidat) et capacité de repartir. Les scénarios, seuils et niveaux de preuve sont à éprouver ; aucune certification n'est délivrée. Suivi : [PrivAI #3](https://github.com/acorsica/privai/issues/3).
