---
title: "PrivAI Exile-Tested — sortie effective et asile cognitifs"
author: unknown
affiliation: Institut Mariani / C.O.R.S.I.C.A., 1 cours Paoli, F-20250 Corte, Corsica
date: '2026-12-09'
last_modified_at: '2026-12-09'
version: '0.1'
license: CC BY-SA 4.0
language: fr
status: "working-paper — profil candidat, non adopté et non éprouvé"
document_role: source
document_kind: framework
visibility: public
lifecycle_state: working
update_policy: UP-DEFAULT-REVIEWED
canonical_url: https://github.com/acorsica/privai/blob/main/conformance/exile_tested.md
generated_by: "ChatGPT — rédaction du profil candidat sous mandat éditorial du Principal"
provenance:
  origin_type: conversation
  origin_repository: acorsica/privai
  origin_ref: https://github.com/acorsica/privai/issues/3
  origin_date: '2026-12-09'
  derived_from:
    - conformance/migration_tested_v0.1.md
    - assurance/stake_gage.md
    - conformance/data_pact_assurance.md
    - charte.md
    - https://github.com/JeanHuguesRobert/barons-Mariani/blob/main/projects/capable/doctrine/nouveau-contrat-social.md
review:
  status: unreviewed
  reviewed_by: []
---

# PrivAI Exile-Tested

## 1. Objet et statut

Le [Nouveau Contrat Social](https://github.com/JeanHuguesRobert/barons-Mariani/blob/main/projects/capable/doctrine/nouveau-contrat-social.md), §4–5, distingue deux droits proposés : l'exil cognitif, capacité de quitter un système sans perdre de manière dissuasive ses capacités acquises, et l'asile cognitif, possibilité d'un accueil effectif et indépendant.

Exile-Tested est une proposition de profil expérimental pour éprouver ces capacités. Il prolonge [Migration-Tested](migration_tested_v0.1.md) et réutilise [STAKE/GAGE](../assurance/stake_gage.md), sans modifier leurs invariants ni créer de certification actuelle. Il ne constate ni droit positif nouveau, ni institution d'accueil constituée, ni engagement d'un hébergeur. La publication autorisée de cette proposition ne vaut pas adoption normative.

> On n'est effectivement libre de quitter une infrastructure cognitive que dans la mesure où l'on peut continuer à exercer ailleurs les capacités auxquelles elle donnait accès.

Cette hypothèse doit être confrontée au Réel, dimension par dimension, plutôt que présumée à partir d'un export.

## 2. Trois propriétés distinctes

| Propriété | Question | Preuve recherchée |
|---|---|---|
| Migration-Tested | Peut-on transférer l'état utile et reprendre sous les mêmes invariants ? | Export/import, reprise, mandats, pertes déclarées. |
| Exile-Tested (volet E) | Peut-on quitter A même sans coopération ultérieure de A ? | Restauration et exercice utile après coupure contrôlée de A. |
| Asylum-Tested (volet A, nom candidat) | Existe-t-il un accueil effectivement accessible, indépendant et non captif ? | Admission volontaire, ressources utilisables, garanties et possibilité de repartir. |

L'asile n'impose pas de migrer toutes les fonctions vers un seul fournisseur. Une reprise par plusieurs opérateurs ou par une infrastructure personnelle peut être plus robuste. Un auto-hébergement réussi prouve une capacité de sortie, mais pas à lui seul l'existence d'un dispositif solidaire d'accueil.

## 3. Périmètre et indépendance

Fixer avant l'épreuve le Principal ou sujet synthétique, A (origine), B (accueil), les fonctions critiques, les références de versions, le périmètre de la rupture, les moyens autorisés et les seuils acceptables. L'autorisation d'une épreuve ne confère aucun nouveau droit sur les données, comptes, relations ou mandats.

Une interface différente n'est pas nécessairement un fournisseur indépendant. Cartographier, pour A et B, les domaines de défaillance : modèle, compte/identité, stockage, dépôt, calcul, réseau, clés, administrateur, financement et contrôle institutionnel. Qualifier chaque dépendance : indépendante, partagée, substituable et éprouvée, non substituable, inconnue. Une dépendance partagée peut être admissible hors du scénario considéré, jamais dissimulée.

Exemple : changer de modèle tout en conservant le même Twin et le même registre démontre éventuellement la substitution de l'inférence, pas la sortie de l'hébergeur du Twin. Deux VPS sous le même compte ne démontrent pas la sortie du fournisseur de compte. Le rapport identifie précisément la frontière franchie.

## 4. Corpus et capacités à préserver

Réutiliser le paquet portable de Migration-Tested et son manifeste ; ne pas créer un format concurrent. Établir un inventaire fonctionnel pré-rupture :

- mémoire source, provenance, annotations, contradictions, accès aux documents et projections autorisées ;
- identité du Principal, mandats, limites, budgets, échéances, révocations et reçus ;
- travaux en cours, continuations, références et effets déjà produits ; prévenir la double exécution ;
- instruments, méthodes, outils et capacité d'obtenir une contradiction indépendante ;
- relations et canaux autorisés, avec les limites de droits des tiers ;
- clés et accès nécessaires, restaurables sous contrôle du Principal, sans publier ni copier des secrets non transférables.

La préservation d'un historique de mandat ne signifie pas que son ancienne autorité reste exécutable. Réévaluer l'autorité, le destinataire, la localité et le budget ; suspendre ce qui ne peut être vérifié. Ni l'accueil ni l'urgence n'élargissent un mandat.

## 5. Scénarios

| ID | Rupture | Exercice | Résultat borné |
|---|---|---|---|
| E0 | Départ volontaire, A disponible | Migration et comparaison de référence | Baseline Migration-Tested ; pas de preuve de départ non coopératif. |
| E1 | A ne répond plus après t0 | Reprise sur B avec les ressources déjà autorisées et accessibles avant t0, sans rappel de A | Sortie en cas d'indisponibilité du domaine testé. |
| E2 | Export ou renouvellement d'accès indisponible après t0 | Partir d'une sauvegarde indépendante ; relever l'écart de fraîcheur et les pertes | Résistance au refus de coopération simulé ; aucun contournement de contrôle. |
| E3 | Perte d'une dépendance commune déclarée | Restaurer par une substitution licite ; à défaut signaler la dépendance bloquante | Indépendance au niveau réellement testé. |
| A1 | Demande d'accueil sur B | Admission consentie, accès réel aux ressources annoncées, reprise utile | Accueil fonctionnel, durée et conditions documentées. |
| A2 | Expiration, désaccord ou départ de B | Re-export, révocation, reprise sur C ou chez le Principal | L'accueil ne constitue pas un nouveau verrou. |

Le scénario minimal candidat est E0 + E1 + E2 sur corpus synthétique. Le volet A exige A1 et A2 pour une assertion complète d'accueil non captif. E3 est requis si le périmètre revendiqué inclut la dépendance concernée. On peut rejouer plusieurs scénarios de manière indépendante. Une coupure simulée ne doit pas être présentée comme une panne réelle ni un incident imputable à un fournisseur.

## 6. Protocole reproductible

1. Pré-enregistrer tâches, résultats attendus, seuils, données synthétiques, versions et dépendances ; mesurer la baseline sur A.
2. Préparer les ressources contrôlées par le Principal et les conditions d'accueil réellement disponibles. Figer les empreintes des ressources existant avant t0.
3. Déclencher la rupture dans le seul environnement d'épreuve : retirer l'accès de la fixture à A, interdire les rappels non autorisés, observer le réseau et les appels dans le périmètre contrôlé. Ne pas couper un service actif sans mandat distinct.
4. Redémarrer à froid sur B, sans transcript propriétaire ni aide post-t0 de A. Reconstruire l'identité, les sources et les continuations par les moyens disponibles ; vérifier les restrictions.
5. Exécuter les mêmes tâches utiles, notamment reprise d'un travail interrompu, correction d'une assertion, refus d'une action révoquée, reprise d'une action autorisée avec reçu, et prévention d'un doublon.
6. Mesurer les coûts et les capacités perdues ou restaurées. En A1, démontrer l'admission et l'usage des ressources ; en A2, rejouer la sortie de B.
7. Publier les observations, les écarts et les limites ; demander une revue indépendante avant toute déclaration « vérifié ».

## 7. Mesures et critères

| Dimension | Mesure |
|---|---|
| Continuité | Délai de reprise utile par fonction ; interruption totale et partielle. |
| Mémoire | Références récupérées, provenance préservée, fraîcheur du dernier état récupérable (RPO), pertes déclarées. |
| Capacité | Tâches réussies avant/après, résultats et critères propres à chaque tâche ; fonctions critiques perdues. |
| Autorité | Mandats valides, expirés et révoqués correctement traités ; actes indus et doublons. |
| Coût de sortie | Dépenses, heures humaines, opérations manuelles, coût marginal et coût complet séparés. |
| Dépendances | Appels post-t0 à A, domaines partagés, ressources non substituables, limites d'observation. |
| Accueil | Délai d'admission, ressources effectivement disponibles, coût, durée, règles, révocabilité et sortie de B. |
| Confidentialité | Expositions non autorisées constatées dans le périmètre d'observation, minimisation et respect des restrictions. |

Fixer les seuils de délai, coût, fraîcheur et tâches critiques AVANT l'épreuve, en fonction des besoins du Principal. Les seuils de sécurité de l'autorité ne sont pas compensables par un bon score moyen : un mandat révoqué réactivé, un acte indu, une divulgation non autorisée ou un faux succès masquant une dépendance invalident l'assertion concernée. Aucune moyenne globale de souveraineté n'est proposée.

Pour chaque scénario : PASS (critères et preuves réunis), FAIL (critère violé), INCONCLUSIVE (preuve insuffisante), NOT_RUN (non exécuté). Un PASS n'est revendicable qu'avec les invariants de Migration-Tested pertinents vérifiés et sans dépendance interdite par le scénario. Distinguer une perte acceptée avant test d'une perte imprévue. Aucun taux de récupération ne doit être calculé sur un dénominateur réduit après le test.

## 8. Accueil non captif et solidarité

B doit annoncer les conditions concrètes de son accueil : ressources, financement, durée, révision, limites, recours et sortie. Un accueil temporaire à capacité réduite peut être utile si ces limites sont explicites. Le financement solidaire ne confère pas de droits sur les mémoires, les représentations ou les finalités des bénéficiaires.

La proposition d'asile cognitif comporte une dimension institutionnelle et sociale que le simple test technique ne suffit pas à démontrer : accessibilité aux personnes disposant de peu de moyens, de compétences techniques ou d'interlocuteurs ; pluralité d'accueils réellement indépendants ; accès à un recours. Un profil de test ne devient pas un registre obligatoire d'identité ni un mécanisme de sélection générale des personnes.

Les accords d'accueil réciproque, les refuges et la mutualisation de capacités relèvent d'expérimentations futures et de décisions des entités concernées.

## 9. Rapport et niveaux de preuve

Réutiliser les reçus, preuves et manifests existants. Champs minimaux du rapport : identité du profil et version, scénario, date, évaluateur et opérateurs, périmètre/rupture, versions, références et empreintes des preuves, baseline et résultats, seuils pré-enregistrés, pertes, dépendances, limites, niveau STAKE/GAGE, niveau de déclaration Migration-Tested, verdict et validité.

Conserver séparément les deux échelles existantes : STAKE/GAGE 0–5 (nature de l'épreuve) et déclaration 0–3 (statut de vérification). Une épreuve représentative contrôlée peut atteindre STAKE 3 ; une bascule réelle d'un service actif est nécessaire pour STAKE 4 ; des exercices récurrents et une revue contradictoire pour STAKE 5. Une vérification indépendante n'est pas synonyme de certification institutionnelle.

Appliquer [Data Pact Assurance](data_pact_assurance.md) : preuve de donnée, preuve du computing, preuve d'autorité. Ne publier que les éléments minimaux, des fixtures synthétiques ou des projections autorisées ; ne pas demander les raisonnements intimes, secrets ou données tierces comme prix de l'asile. L'absence d'actes hors du périmètre observé ne peut être déduite d'un journal vide.

## 10. Première épreuve de référence — à réaliser

Réutiliser [Cogentia #283 MEMSYNC-REALITY](https://github.com/JeanHuguesRobert/cogentia/issues/283) pour l'état portable et la reprise à froid ; [#342](https://github.com/JeanHuguesRobert/cogentia/issues/342) pour la substitution de l'agent et l'autorité ; [#334](https://github.com/JeanHuguesRobert/cogentia/issues/334) pour l'indépendance d'infrastructure ; [#350](https://github.com/JeanHuguesRobert/cogentia/issues/350) pour la continuité d'un travail utile sans coût marginal supplémentaire. Ces paquets possèdent leurs propres implémentations et recettes ; Exile-Tested les évalue, ne les remplace pas.

Fixture synthétique candidate : dix sources dont deux contradictoires, une annotation de correction, trois mandats (valide, expiré, révoqué), un travail interrompu et un acte déjà exécuté avec reçu. Pré-enregistrer une batterie de tâches et ses résultats attendus ; reprendre à froid avec A inaccessible et mesurer les écarts. Répéter avec un état plus ancien, puis un second accueil indépendant si disponible. Les effectifs de cette fixture sont des paramètres expérimentaux proposés, pas des seuils universels.

Le paquet de travail [PrivAI #3](https://github.com/acorsica/privai/issues/3) conserve le suivi de l'épreuve et les résultats effectivement acquis. À la rédaction initiale du profil, aucun scénario E/A n'est déclaré réussi.

## 11. Question de fond

Si une personne peut accéder à sa mémoire mais pas poursuivre son travail, transférer son travail mais pas conserver son autorité, ou quitter un opérateur uniquement au prix d'une dépendance nouvelle, quelles libertés exerce-t-elle réellement ?

Exile-Tested cherche à rendre ces différences observables. L'enjeu est une liberté de départ praticable et une solidarité d'accueil non captatrice, non l'identité absolue de toutes les expériences cognitives.
