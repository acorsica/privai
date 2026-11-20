---
title: "Contrat de confiance capacitaire — IA personnelle dans un cadre professionnel"
subtitle: "Proposition de profil KYS Collaboration professionnelle et de garanties réciproques"
author: "Jean Hugues Noël Robert, baron Mariani"
affiliation: "Institut Mariani / C.O.R.S.I.C.A."
date: "2026-11-20"
last_modified_at: "2026-11-20"
version: "0.2"
status: "working-paper — proposition non certifiée et non signée"
license: "CC BY-SA 4.0"
language: fr
document_role: source
document_kind: design
visibility: public
lifecycle_state: working
update_policy: UP-DEFAULT-REVIEWED
canonical_url: "https://github.com/acorsica/privai/blob/main/contracts/contrat_confiance_capacitaire.md"
provenance:
  origin_type: conversation
  origin_repository: "JeanHuguesRobert/cogentia"
  origin_ref: "https://github.com/JeanHuguesRobert/cogentia/issues/342"
  origin_date: "2026-11-20"
  derived_from:
    - "contracts/README.md"
    - "contracts/kys_contract_template.yaml"
    - "profiles/README.md"
    - "conformance/data_pact_assurance.md"
review:
  status: unreviewed
  reviewed_by: []
---

# Contrat de confiance capacitaire (CCC)

## 1. Finalité : passer du BYOAI officieux à la coopération gouvernée

Une personne peut disposer, dans sa vie privée, d'un agent conversationnel, d'un Cogentia Digital Twin, d'un corpus, d'une mémoire et de capacités acquises dont une organisation pourrait tirer parti. Inversement, l'organisation dispose de données, d'outils, de pouvoirs et de ressources qui permettraient à cette personne d'accomplir davantage.

Une **défiance réciproque raisonnable** freine cependant ces échanges : l'organisation veut éviter les fuites et usages non autorisés ; la personne veut éviter la capture de son agent, de sa mémoire ou de son profil cognitif, ainsi que la surveillance excessive. L'objectif n'est ni l'absence de contrôle ni un contrôle généralisé, mais la substitution au BYOAI officieux et aux contrôles improvisés d'une **coopération explicitement autorisée, proportionnée, traçable, contestable et vérifiable**.

**Nom de travail adopté ici :** *Contrat de confiance capacitaire* (CCC). Nom susceptible de révision éditoriale ; pas de marque, certification ou statut juridique présumé. **KYS Collaboration professionnelle** est un **profil spécialisé candidat**, distinct de `KYS Works` (profil existant pour les œuvres). Le CCC n'est pas un format concurrent du [modèle de contrats KYS](README.md) ni une nouvelle autorité par-dessus COP : il en est une déclinaison pour la collaboration individuelle–organisationnelle, employeur–salarié ou donneur d'ordre–contractuel.

## 2. Parties et souverainetés : intérêts légitimes, droits non identiques

- **Personne** : Principal de son Twin et titulaire des droits individuels applicables ; conserve ses mémoires, représentations privées, méthodes personnelles et le contrôle des mandats qu'elle accorde.
- **Organisation** : responsable des informations, systèmes et finalités dont elle a légitimement la maîtrise ; protège notamment ses obligations de confidentialité et ses secrets d'affaires dans les conditions du droit.
- **Intermédiaires techniques** : opérateurs de modèles, agents conversationnels, fournisseurs MCP, hébergeurs ; leurs propres politiques, destinations, droits et rôles dans les traitements doivent être connus.
- **PrivAI (candidat)** : référentiel indépendant de garanties, tests et attestations, sans pouvoir déduit de la qualité de fournisseur de Cogentia ; l'hébergement actuel sous C.O.R.S.I.C.A. n'est pas une accréditation ni une fondation juridiquement constituée.

La symétrie du CCC porte sur la **réciprocité des obligations**, non sur une assimilation juridique du *secret des affaires* à la vie privée d'une personne ni sur l'effacement du lien de subordination. La protection des données personnelles de salariés ne peut reposer automatiquement sur un consentement présumé libre.

## 3. Trois espaces et des flux autorisés, pas une fusion de mémoires

| Espace | Autorité d'origine | Export par défaut |
| --- | --- | --- |
| **Personnel** : Twin, Corpus, profil cognitif et mémoires privés | Personne et droits des tiers concernés | **Non** : uniquement des capacités ou résultats expressément divulgables |
| **Professionnel** : documents, dossiers clients, systèmes et éventuels secrets d'affaires | Organisation, droits des personnes concernées et contrats applicables | **Non** : uniquement des données ou tâches explicitement autorisées |
| **Échange gouverné** : demande, tâche, résultat, reçus, autorisations, durée, destinataire | Contrat CCC + mandats applicables + droit impératif | Seulement le périmètre défini, avec preuve de l'acte et destinataire vérifié |

**Principe** : mobiliser une *capacité* n'impose pas de transférer les *données* auxquelles elle s'applique. L'exécution des méthodes apportées par un Twin peut se dérouler dans un environnement professionnel contrôlé, si le canal technique et les contrats le permettent ; réciproquement, un résultat professionnel limité peut être retourné sans extraire toute la mémoire privée qui a aidé à le produire.

Deux contrôles indépendants doivent pouvoir coexister :

1. la personne autorise l'usage de certaines capacités ou la divulgation d'un certain résultat ;
2. l'organisation autorise l'accès à ses ressources et la destination de chaque flux professionnel.

Aucun de ces contrôles ne peut *par lui-même* élargir les droits de l'autre partie. `may_read` n'implique ni `may_disclose` ni `may_train` ; authentifier un compte ChatGPT ou une identité MCP ne crée pas un mandat COP.

## 4. Garanties réciproques à contractualiser

**Engagements minimaux de l'organisation** :

- ne pas exiger l'accès général au Twin privé, à sa mémoire brute, à ses conversations personnelles, à ses secrets ni à un Cogentigram complet pour vérifier un travail professionnel ;
- limiter les contrôles aux **actes professionnels pertinents**, aux résultats et aux événements de sécurité nécessaires, selon des finalités connues, des durées déclarées et des accès bornés ;
- ne pas détourner les traces CCC vers un profilage psychologique, une notation cognitive permanente, un contrôle occulte ou une sélection d'emploi non prévue ;
- informer, consulter les représentants du personnel lorsque requis, assurer un canal de contestation et un arrêt effectif ;
- préserver les droits impératifs, notamment l'exercice de droits du salarié, les alertes et divulgations légalement protégées.

**Engagements minimaux de la personne** :

- ne pas transmettre les données, identifiants, prompts confidentiels ou résultats professionnels vers un compte, une mémoire, un fournisseur ou un environnement personnel non autorisé ;
- respecter les mandats, la classification légitime des ressources professionnelles, les conditions du fournisseur et les finalités de la mission ;
- accepter des **reçus proportionnés** attestant des actes réalisés, des destinataires, des flux et de l'état de livraison, sans prétendre qu'une preuve d'exécution prouve la vérité de tout résultat ;
- signaler les erreurs et incidents pertinents, coopérer à leur réparation dans un cadre contradictoire et documenté ;
- assurer, à la fin de la mission, la remise des travaux et informations dus à l'organisation, sans transférer par défaut le Twin ni sa mémoire privée.

**Engagements communs** : transparence sur les finalités et sur les canaux de sortie, réversibilité, suspension ciblée, gestion des accès, suppression ou conservation légale, vérification des incidents et recours effectif. Un manquement allégué nécessite des éléments vérifiables ; une anomalie de transport n'est pas à elle seule la preuve d'une fraude.

## 5. Dispositif technique : COP et profil KYS

Le [modèle KYS Contract](kys_contract_template.yaml) fournit la structure commune : parties, profil, autorisations, exclusions, finalités, audit, durée, sorties, révocation et signatures. Le CCC **spécialise ces champs**, sans ouvrir un second registre ni créer une nouvelle table de mandat. Les effets réels relèvent du Core COP et des politiques propres à chaque partie.

Sur la [passerelle capacitaire Cogentia #342](https://github.com/JeanHuguesRobert/cogentia/issues/342), le contrat doit pouvoir être projeté vers les décisions effectives : identité du Principal, agent requérant, agent exécutant, mandant, organisation de destination, ressource, finalité, canal fournisseur, budget, catégorie d'effet, droits de lecture et de divulgation **distincts**, reçu, expiration, révocation et recours.

**Ne pas confondre** une déclaration de destination professionnelle fournie par un client MCP et une preuve authentifiée de l'organisation qui reçoit le résultat. Un client professionnel peut être administré par l'employeur ; des messages retournés à sa conversation peuvent donc être accessibles à des personnes et systèmes autres que le Principal. Cette incertitude doit apparaître dans l'évaluation de la divulgation.

L'audit est **proportionné** : horodatages, références d'actes, mandat applicable, classes de données, destination, statut et preuves de résultat ; pas de collecte générale des raisonnements intimes, des conversations personnelles ni de la totalité des prompts par défaut. Des exigences légales de conservation, d'accès ou d'enquête peuvent modifier cette frontière dans des cas précisément encadrés.

## 6. Ce qu'un contrôle régulé doit démontrer

Un CCC digne de confiance n'est pas seulement une promesse de non-surveillance. Il offre aux deux parties une **preuve proportionnée et contestable** :

- qui a autorisé quoi, pour quelle mission et pour quelle durée ;
- quel agent et quelle capacité ont été mobilisés ;
- quelles classes de données ont franchi quelle frontière ;
- quel résultat a été livré, à quel destinataire et avec quel degré de vérification ;
- comment suspendre, révoquer, rectifier, notifier et régler un désaccord ;
- ce qui demeure inconnu, indémontré ou hors périmètre de garantie.

L'organisation peut examiner les résultats et les obligations effectivement contractées, **non transformer ce droit en accès sans limites aux données privées du Twin**. La personne peut vérifier l'usage de ses capacités personnelles, **non se réserver un droit d'exporter des informations organisationnelles protégées**.

## 7. PrivAI : évaluation indépendante et assurance mesurée

Une future **attestation PrivAI CCC** pourrait constater un périmètre, une version, une durée, des tests et des limites : séparation des mémoires, contrôle réel des flux, révocation, reproductibilité, traitement contradictoire des incidents, absence de transfert implicite de droits. Elle doit indiquer explicitement si le test porte sur une simulation, un véritable couple personne–organisation, un client MCP générique ou un compte professionnel administré.

Le [Data Pact Assurance](../conformance/data_pact_assurance.md), les [profils KYS](../profiles/README.md) et les [contrats KYS](README.md) sont les instruments existants à réutiliser. La suite `mesure → représentation → interprétation → attestation` sépare la réalisation technique de son évaluation institutionnelle. **Aucune attestation n'est actuellement émise par ce document.** Une attestation privée volontaire n'est pas une certification réglementaire RGPD ni un audit de conformité générale au droit du travail.

Pour être crédible, PrivAI doit publier des critères réfutables, des procédures de réévaluation, les conflits d'intérêts, un recours et la séparation entre l'auteur de Cogentia et l'évaluateur de sa conformité. Ne publier ni mémoire privée ni secret professionnel comme « preuve » accessible à tous.

## 8. Reality Tests : de l'usage officieux à un accord réversible

**Premier test** : un utilisateur volontaire travaille pour une organisation partenaire sur une mission synthétique, avec un client conversationnel MCP distinct de son agent personnel et un Twin Cogentia. L'organisation autorise les outils, finalités et classes de données de test ; l'utilisateur autorise certaines capacités du Twin et le retour borné du résultat.

- **Test permis** : obtenir un résultat réellement utile et vérifiable sans partager la mémoire personnelle brute ni les secrets de l'organisation avec un fournisseur non habilité.
- **Test refusé** : tenter d'exporter un document professionnel hors finalité et d'obtenir la mémoire privée depuis le compte administré ; absence de flux / refus correctement attestés.
- **Test interruption** : suspendre le contrat, couper l'accès, conserver les résultats professionnels dus, permettre à la personne de repartir avec son Twin, et vérifier qu'un ancien mandat ne reste pas utilisable.
- **Test d'audit** : deux vues contradictoires mais compatibles des événements, l'une pour la personne, l'autre pour l'organisation, sans divulgation croisée du contenu confidentiel.
- **Test de contrat** : distinguer le cas salarié (droit du travail, CSE le cas échéant) du cas contractuel (obligations commerciales et données personnelles), sans faire passer une politique privée pour une exception au droit impératif.

La réussite technique de la passerelle **n'établit pas** que le modèle fournisseur, l'employeur ou le client a contractuellement accepté son usage ; l'absence de cette preuve est explicitement `unknown`.

## 9. Coopération entre Twins personnels et collectifs

**Précision du Principal, 20 novembre 2026 :** l'organisation peut elle-même disposer d'un `Cogentia Collective Twin`. Le CCC peut donc gouverner une **relation de pair à pair** entre Twin personnel et Twin collectif, utilisant les mandats, travaux, reçus et contrôles déjà prévus dans COP plutôt qu'une collection de passerelles spéciales entre comptes ChatGPT.

Réutiliser la [frontière Inseme #30 — Twin Instance ↔ Twin Instance](https://github.com/JeanHuguesRobert/inseme/issues/30) et le [paquet Cogentia #342](https://github.com/JeanHuguesRobert/cogentia/issues/342). Une demande reçue n'est ni une acceptation, ni un mandat local, ni une preuve d'exécution. Chaque partie applique sa propre constitution, son mandat, ses droits de divulgation et ses règles d'admission.

Un Twin individuel peut **héberger** des Twins ou représentations collectifs, et réciproquement un Twin collectif peut héberger des Twins ou représentations personnels. **Héberger n'est pas être le Principal, le propriétaire ou le mandataire légal du sujet représenté.** Il faut distinguer sujet, TwinRoot, instance déployée, hébergeur, organisation membre, agent responsable et autorité d'un acte. Aucune imbrication de déploiement ne crée d'autorité implicite.

## 10. Financement et continuité des capacités

Une entreprise pourrait financer ou cofinancer le Twin personnel (hébergement, mémoire, outils, modèles), par analogie économique avec un avantage social. **Financement ≠ propriété de la mémoire ≠ droit de gouverner le Twin.** Le contrat précise les sommes, les coûts, la durée, les conséquences d'un départ, la portabilité du Twin et les droits d'usage réellement accordés. L'analogie avec la mutuelle ne présume pas d'une qualification fiscale ou sociale identique.

La personne peut être indisponible sans que le logiciel le soit : le Twin peut maintenir **des travaux préalablement autorisés, bornés et techniquement autonomes**. Il ne peut pas en déduire un droit de contracter à nouveau, de représenter juridiquement la personne ou d'outrepasser une suspension de mandat. **La continuité du service est distincte du travail du salarié pendant un arrêt maladie** : les règles d'indemnisation et d'activité non autorisée demeurent applicables à la personne et nécessitent une analyse juridique du montage concret. Voir [Assurance Maladie — arrêt des indépendants](https://www.ameli.fr/assure/droits-demarches/maladie-accident-hospitalisation/arret-travail-maladie/arret-travail-maladie-independants).

## 11. « Embauchez mon jumeau numérique » — prestation de capacités sous mandat

**Hypothèse économique distincte :** une personne pourrait proposer à une ou plusieurs organisations les **capacités de son Cogentia Personal Digital Twin**, sans nécessairement vendre directement son propre temps de travail. La formule *« Embauchez mon jumeau numérique, tarif horaire et au forfait sur demande »* est une accroche possible, **pas la qualification juridique** du service.

| Situation | Rémunération | Contrat |
| --- | --- | --- |
| Salarié assisté de son Twin | Travail humain salarié | Contrat de travail, règles applicables |
| Entreprise finançant le Twin de la personne | Accès à une capacité ou avantage négocié | Accord de financement et d'usage, régime à qualifier |
| **Twin exploité comme prestataire de service** | Temps de calcul/service, livrables ou disponibilité | Contrat entre client et personne physique ou morale exploitant le Twin |

Un Twin logiciel n'est **pas une personne juridique autonome** ; il n'est ni salarié, ni partie contractante, ni titulaire autonome de factures. Le prestataire juridique, la facturation, les obligations professionnelles et la responsabilité doivent être attribués à une personne ou organisation identifiable. Si la relation humaine réelle présente un **lien de subordination**, sa qualification peut relever du salariat, malgré un habillage en « prestation de Twin ». Sources : [Service Public — indépendant ou salarié](https://entreprendre.service-public.gouv.fr/vosdroits/F1691), [facturation des prestations](https://entreprendre.service-public.gouv.fr/vosdroits/F23208).

### Modalités de service

- **Tarif horaire** : définir et mesurer l'unité facturable (heure d'exécution active, capacité réservée, créneau de disponibilité, consommation de calcul), et **ne pas prétendre facturer du temps de travail humain inexistant**. Tracer interruption et reprise pour éviter les doublons.
- **Forfait** : livrable, critères de réception, délais, plafond de ressources, corrections et traitement des échecs. Le résultat livré n'est pas nécessairement validé au seul motif qu'un calcul a réussi.
- **Abonnement** : capacité garantie dans une enveloppe, quota, disponibilité mesurée, conditions de suspension et changement de tarif.
- **Devis dynamique** : un agent peut préparer ou proposer des conditions sous mandat ; l'engagement contractuel exige des personnes dûment habilitées ou un mécanisme de conclusion juridiquement valide et effectivement autorisé.

### Parcours entre deux Twins

```text
Twin collectif : besoin professionnel, budget, données et règles de sortie
    -> sollicite une capacité du Twin personnel
Twin personnel : propose faisabilité, tarif, durée, conditions et limites
    -> accord des parties juridiquement habilitées
COP de chaque côté : mandat et travail accepté, responsabilité identifiée
    -> exécution, reçus, livraison, contrôle, corrections
Prestataire juridique : facture / responsabilité / contestation
```

Les données et secrets d'affaires du client peuvent rester dans son environnement, lorsque l'exécution distante de la capacité le permet. Les informations privées du Twin personnel ne sont pas fournies en bloc. Lorsqu'un service implique un traitement de données personnelles, déterminer les responsables/sous-traitants réels et les accords requis ([CNIL — rôles RGPD](https://www.cnil.fr/fr/rgpd-comment-bien-identifier-son-role)).

**Critères de réalité supplémentaires** : démontrer (1) un devis non engageant puis une acceptation autorisée, (2) un travail au forfait avec livrable utile, (3) la mesure d'une heure de service réellement définie et sans double facturation, (4) la continuité technique pendant l'absence sans requérir d'activité humaine interdite, (5) l'absence de fuite entre deux clients, (6) la résiliation avec conservation des obligations professionnelles et portabilité du Twin personnel. Tester sur des identités et données synthétiques avant toute offre réelle.

**Frontière de programme :** ce modèle marchand est un prolongement prospectif du CCC, non un service déjà déployé ni une preuve de certification PrivAI. Il n'impose ni marketplace Cogentia, ni nouveau scheduler, ni reconnaissance d'une personnalité juridique au Twin. Le [CPKT de passerelle #342](https://github.com/JeanHuguesRobert/cogentia/issues/342) reste propriétaire du premier test technique ; l'offre commerciale fera l'objet d'un travail autonome uniquement lorsqu'une expérimentation spécifique sera décidée.

## 12. Références juridiques principales (France / UE, vérifiées le 20 novembre 2026)

- [Code du travail, art. L.1222-4](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006900861/) : information préalable du salarié sur les dispositifs recueillant des informations personnelles.
- [Code du travail, art. L.2312-38](https://www.legifrance.gouv.fr/codes/id/LEGISCTA000035610273/) : information et consultation préalables du CSE sur les moyens de contrôle de l'activité des salariés, lorsque les conditions légales sont remplies.
- [CNIL — Contrôle de l'activité des personnes employées](https://www.cnil.fr/fr/controle-de-lactivite-des-personnes-employees) : transparence et proportionnalité ; mise en garde contre les enregistrements généralisés et la surveillance permanente.
- [Comité européen de la protection des données — Base légale et consentement](https://www.edpb.europa.eu/sme/be-compliant/process-personal-data-lawfully_en) : prudence particulière face au déséquilibre de pouvoir dans l'emploi.
- [Code de commerce, art. L.151-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000037266553/) : conditions cumulatives du secret des affaires. Sa protection ne se confond pas avec la vie privée d'une personne physique.
- [Commission européenne — AI Act](https://digital-strategy.ec.europa.eu/fr/policies/regulatory-framework-ai) : obligations applicables selon les systèmes et usages, avec un calendrier susceptible d'évoluer ; la qualification et les obligations concrètes se vérifient au moment de déployer.

**Portée :** note de recherche et de conception, **non un contrat signé, un avis juridique individualisé ou une certification existante**. Chaque adoption réelle exigera les vérifications juridiques, organisationnelles et techniques propres au contexte.
