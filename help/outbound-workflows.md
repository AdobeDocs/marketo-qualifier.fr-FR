---
title: Créer et gérer des workflows sortants
description: Découvrez comment créer, partager, réviser et gérer des workflows sortants générés par l’IA dans [!DNL Adobe Marketo Qualifier] pour exécuter des cadences de sensibilisation axées sur des objectifs.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/n3FbuiM2zF9QSqaKx1bhBSdbsf-w7vEsEGjCQTBo3g4'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: abf46024-b86e-4240-96ee-3f23636dfc27
    internal-label: Outbound Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: d869dc2cd17714a4ce23c39c625cb70dbbe00036
workflow-type: tm+mt
source-wordcount: '4244'
ht-degree: 0%
---

# Workflows sortants

Un workflow sortant est une cadence de diffusion pilotée par les objectifs. Vous définissez l’objectif et les critères de ciblage. L’IA propose ensuite une cadence multipoint et écrit du contenu d’e-mail personnalisé pour chaque prospect. Avant d’activer le rythme, passez en revue et approuvez chaque e-mail.

Pour parcourir vos workflows, sélectionnez **[!UICONTROL Workflows sortants]** dans le volet de navigation de gauche.

![Page de destination des workflows sortants avec l’onglet Parcourir et le tableau des workflows](assets/outbound-workflows-default.png){width="800" zoomable="yes"}

Un workflow sortant connecte quatre éléments :

* **Objectif** : résultat que vous attendez de la sensibilisation, tel que la réservation d’un appel de découverte ou l’augmentation de l’enregistrement à l’événement.
* **Filtres de ciblage** : conditions qui déterminent les prospects éligibles.
* **Cadence des points de contact** : séquence ordonnée d’étapes d’e-mail, d’appel téléphonique et LinkedInMail.
* **Contenu d’e-mail personnalisé** : contenu généré par l’IA en fonction du profil du prospect, du contexte du compte, de l’historique d’engagement et des actualités récentes.

L’IA utilise l’objectif pour suggérer des filtres de ciblage, concevoir la cadence, créer des brouillons d’invites de point de contact et personnaliser chaque e-mail généré.

## Principaux concepts

| Concept | Description |
| --- | --- |
| **Workflow Sortant** | Activité sortante réutilisable définie par un objectif, des filtres de ciblage, une cadence et des paramètres. |
| **Objectif** | Ce que la sensibilisation devrait accomplir. |
| **Point De Contact** | Une étape de la cadence (e-mail, appel téléphonique ou LinkedInMail), planifiée par rapport à l’inscription. |
| **Invite de point de contact** | Instructions que l’IA suit lors de la génération de l’objet et du corps d’un e-mail pour un prospect, notamment le ton, la longueur, le focus et le call to action. |
| **Cadence** | La séquence complète des points de contact : combien, dans quel ordre et à quels jours. |
| **Filtre de ciblage** | Une condition qui limite le workflow sortant à un sous-ensemble de prospects. |
| **Brouillon** | Un e-mail généré qui n’est pas encore approuvé. Chaque brouillon indique s’il a passé toutes les vérifications de qualité ou s’il nécessite des modifications. |
| **Contrôles qualité** | Vérifie que les brouillons générés par le score respectent les instructions, la qualité d’écriture et le formatage avant approbation. |
| **Raisonnement** | L’IA explique comment elle a écrit un e-mail donné, y compris les signaux et les sources de données qu’elle a utilisés. |
| **Inscription** | la validation des brouillons d’un prospect, qui active le rythme et met en file d’attente les e-mails à envoyer pendant la fenêtre d’envoi du workflow sortant ; |

Les sections suivantes expliquent comment créer un workflow sortant, passer en revue les e-mails générés, approuver les prospects et gérer les workflows sortants.

## Création d’un workflow sortant

L’expérience de configuration compacte organise la configuration des workflows autour des objectifs, du ciblage, des points de contact et des paramètres. Utilisez la navigation de section pour vous déplacer entre eux. Pour générer des e-mails, enregistrez le workflow et ajoutez des prospects.

1. Dans le volet de navigation de gauche, sélectionnez **[!UICONTROL Workflows sortants]**.
1. Dans l’onglet **[!UICONTROL Parcourir]**, sélectionnez **[!UICONTROL + Créer un workflow sortant]** dans le coin supérieur droit.

Les administrateurs peuvent affecter le workflow sortant à un coéquipier au lieu de l’administrateur. Avant de lancer le workflow, sélectionnez **[!UICONTROL Affecter un utilisateur]** dans la liste déroulante et choisissez l’utilisateur affecté.

### Définir votre objectif {#step-1-define-your-goal}

L’objectif définit le résultat prévu et guide le ciblage, la cadence et la génération d’e-mails.

1. Pour écrire votre propre objectif, sélectionnez **[!UICONTROL Démarrer à partir de zéro]**, ou pour utiliser un modèle enregistré, sélectionnez **[!UICONTROL Démarrer à partir d&#39;un modèle]**.

1. Sélectionnez l&#39;un des **[!UICONTROL objectifs recommandés]** correspondant à votre entreprise. Chaque recommandation comprend une brève explication de sa pertinence. Pour renseigner l’objectif, sélectionnez une recommandation. Pour parcourir l’ensemble complet des recommandations, sélectionnez **[!UICONTROL Afficher tout]** ou saisissez votre propre objectif. Vous pouvez également choisir parmi les **[!UICONTROL Objectifs populaires]**.
1. Continuez vers le ciblage.

Indiquez un résultat spécifique dans l’objectif. Par exemple, saisissez `Book a 15-minute discovery call with marketing leaders evaluating campaign automation` au lieu de `Promote campaign automation`.

L’IA conserve les exigences des objectifs exactement dans les points de contact générés. Insérez des phrases exactes, les lignes d’ouverture ou de fermeture requises, les sessions et les dates nommées ou une structure spécifique lorsque le contenu généré doit les conserver.

### Configuration des filtres de ciblage {#step-2-configure-targeting-filters}

Les filtres de ciblage définissent les prospects éligibles. Lorsque vous ajoutez des prospects ultérieurement, seuls ceux qui correspondent à ces filtres apparaissent dans la liste de sélection.

Décrivez en langage simple les prospects et les contacts que vous souhaitez joindre dans votre CRM. Par exemple, saisissez `Contacts with open opportunities closing in the next 30 days` ou utilisez une invite d&#39;exemple intégrée. [!DNL Adobe Marketo Qualifier] convertit la description en filtres que vous pouvez réviser et modifier avant d&#39;enregistrer. Si une partie de la description ne peut pas être convertie en filtre, elle est marquée de sorte que vous puissiez examiner la condition plutôt que de l’exclure sans le savoir.

Le créateur de filtres utilise la même expérience que les [filtres de mises en évidence marketing](prospects.md#filter-by-marketing-highlights) sur la page Prospects. Utilisez-le pour ajouter, modifier ou effacer des conditions.

1. Passez en revue les filtres générés à partir de votre description ou sélectionnez un filtre pour ajouter manuellement une condition.
1. Choisissez l’opérateur et saisissez ou sélectionnez les valeurs de chaque condition.
1. Ajoutez, modifiez ou effacez des conditions pour affiner l’audience.
1. Sélectionnez **[!UICONTROL Prévisualiser les leads]** ou **[!UICONTROL Prévisualiser les contacts]** pour voir quels prospects correspondent.
1. Passez en revue l’aperçu et ajustez les filtres si nécessaire avant de continuer à utiliser les points de contact.

Le ciblage peut utiliser le type d’activité, le score, l’évaluation et d’autres attributs disponibles. Combinez des critères avec [!DNL AND] ou [!DNL OR] et utilisez des opérateurs tels que égal à, contient, supérieur à, inférieur à et entre.

Chaque filtre des listes **[!UICONTROL Leads]** et **[!UICONTROL Contacts]** peut être utilisé dans le ciblage, y compris les champs de compte, d’opportunité, d’enregistrement lié et de nombre, le statut du workflow et les catégories de contact. Les administrateurs choisissent les champs CRM filtrables dans le [mappage entrant](integrations.md#map-crm-fields-inbound-mapping).

Tous les filtres de ciblage sont enregistrés avec le workflow et appliqués automatiquement lorsque vous ajoutez des prospects. [Les suggestions d’agent](tasks.md#agent-suggestions) utilisent le même ensemble complet de filtres. Les prospects recommandés correspondent donc à vos critères de ciblage.

### Obtenir des recommandations à partir des points forts du marketing {#automatically-enroll-prospects-from-marketing-highlights}

Un workflow sortant peut évaluer les leads et l’activité à partir des points forts marketing par rapport à ses critères de ciblage. Envoyez des prospects à partir d’un déclencheur ou d’une campagne intelligente par lots avec l’étape de flux **[!UICONTROL Envoyer à Marketo Qualifier]** dans [!DNL Marketo Engage]. Voir [Configurer les points forts marketing](marketing-highlights-setup.md).

Lorsque les critères correspondent, [!DNL Marketo Qualifier] résout le propriétaire du prospect à partir de Salesforce ou Microsoft Dynamics 365 et recommande le prospect uniquement au représentant affecté. Les leads ne sont pas inscrits automatiquement.

Les recommandations s’enchaînent comme suit :

1. Le représentant définit les critères de ciblage du workflow.
1. Un prospect arrive dans les points forts marketing d’une campagne dynamique Marketo Engage.
1. Marketo Qualifier fait correspondre le prospect à son propriétaire CRM et évalue le prospect et l’activité par rapport aux workflows éligibles du propriétaire.
1. Lorsque les critères correspondent, le propriétaire affecté reçoit une recommandation dans **[!UICONTROL Tâches]** > **[!UICONTROL Suggestions d’agent]**.
1. Le propriétaire affecté examine le prospect recommandé et les e-mails générés, puis [approuve et inscrit le prospect](#approve-and-enroll-prospects) avant le début de la diffusion.

Si un autre représentant contacte déjà le prospect, [!DNL Marketo Qualifier] affiche un avertissement avant le début de la diffusion en double.

### Configurer les points de contact {#step-3-generate-and-review-touchpoints}

Une fois le ciblage configuré, l’IA analyse l’objectif et les critères de ciblage, définit la cadence et écrit une invite pour chaque point de contact. Le rythme peut inclure des étapes d’e-mail, d’appel téléphonique et LinkedInMail.

Les points de contact utilisent une disposition de séquence qui facilite l’analyse de l’ordre des étapes.

![Points de contact](assets/create-workflow-touchpoints.png){width="800" zoomable="yes"}

Pour lire son invite, développez un point de contact d’e-mail. L’invite guide l’IA lorsqu’elle écrit l’e-mail de chaque prospect, y compris le ton, la longueur, le focus et le CTA.

Pour insérer un champ dans l’objet ou le corps de l’e-mail, sélectionnez **[!UICONTROL Personnaliser]** dans l’éditeur d’e-mail. Les jetons CRM et Marketo renseignent les valeurs de prospect, avec un texte de remplacement facultatif pour les valeurs manquantes.

Pour les prospects, les jetons de contact et de compte utilisent les enregistrements liés du prospect. Par exemple, utilisez un jeton de titre de fonction de contact pour personnaliser l’e-mail d’un prospect avec le rôle du contact lié. Le sélecteur de jeton identifie l’objet source afin que vous puissiez distinguer les champs de prospect, de contact et de compte portant le même nom.

Les jetons CRM pour les champs liés à un autre enregistrement insèrent le nom de cet enregistrement, tel que le nom de la campagne, plutôt que son identifiant.

Pour insérer votre lien de réservation, sélectionnez **[!UICONTROL Réservation de réunion]** et saisissez le texte du lien. Laissez le texte vide pour afficher **[!UICONTROL Réservez une réunion]**. Voir [Réservation de réunion](#meeting-booking).

#### Régénérer la cadence

Si la cadence ne vous convient pas, sélectionnez **[!UICONTROL Régénérer]** et saisissez une instruction d&#39;affinement. Par exemple :

* `Use three touchpoints across two weeks`
* `Lead with an executive briefing offer in the first email`
* `Add a nurture touch focused on a relevant case study`

L’IA réécrit la cadence complète en fonction de vos instructions. Pour ajuster un point de contact d’e-mail, modifiez son invite au lieu de générer à nouveau la cadence entière.

Définissez un délai du point de contact en jours, heures et minutes. Définissez les jours, heures et minutes sur `0` pour envoyer le point de contact sans attente après l’inscription ou l’achèvement du point de contact précédent. Utilisez un délai plus long pour espacer les points de contact ultérieurs au cours de la cadence.

#### Utiliser le Centre de connaissances dans les invites

Si votre organisation a créé un playbook [Centre de connaissances](admin-settings.md#knowledge-center), reportez-vous à celui-ci dans l’invite. Nommez le document et décrivez le contexte à utiliser. Par exemple, saisissez `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`.

Lorsque la cadence et les invites sont prêtes, passez aux paramètres.

Affinez les invites de point de contact avant de générer les e-mails de prospect. L’IA utilise ces invites pour chaque prospect sélectionné.

### Configurer les paramètres du workflow sortant {#step-4-configure-outbound-workflow-settings}

La section **[!UICONTROL Paramètres]** contrôle le fonctionnement du workflow sortant.

![Panneau Paramètres](assets/create-workflow-settings.png){width="800" zoomable="yes"}

1. Vérifiez le **[!UICONTROL nom du workflow sortant]** et modifiez-le si nécessaire.
1. Dans **[!UICONTROL Nombre maximal de prospects par workflow sortant]**, confirmez le nombre maximal de prospects que le workflow sortant peut gérer à la fois.
1. Définissez la **[!UICONTROL fenêtre d’envoi]** pour les heures pendant lesquelles l’envoi de courriers électroniques sortants est autorisé.
1. Select jours de la semaine où les e-mails peuvent être envoyés. Pour éviter les envois de week-end, sélectionnez uniquement les jours de la semaine au lieu d’utiliser un paramètre **[!UICONTROL Ignorer les week-ends]** distinct.
1. Choisissez si vous souhaitez envoyer pendant les heures les plus actives de chaque prospect.
1. Pour arrêter automatiquement les points de contact de suivi une fois qu’un prospect réserve une réunion, activez **[!UICONTROL Pause de la réservation de réunion]**.
1. Choisissez d&#39;utiliser le fuseau horaire de chaque prospect ou le fuseau horaire du workflow sortant **[!UICONTROL Fuseau horaire]** pour l&#39;envoi. Si vous utilisez le fuseau horaire du workflow sortant, vérifiez qu’il correspond à votre audience.
1. Sous **[!UICONTROL Autorisations]**, conservez **[!UICONTROL Privé]** (valeur par défaut) ou sélectionnez **[!UICONTROL Partagé avec tout le monde]**. Pour plus d&#39;informations, consultez [Partager un workflow sortant](#share-an-outbound-workflow).
1. Sélectionnez **[!UICONTROL Enregistrer et ajouter des prospects]** pour ouvrir la vue de sélection des prospects.

Pour rétablir la fenêtre d&#39;envoi, le fuseau horaire, les jours, les règles de suivi et d&#39;absence du bureau, la visibilité et la cadence des suggestions à leurs valeurs par défaut, activez **[!UICONTROL Réinitialiser les paramètres par défaut]**. Le nom du workflow sortant reste inchangé.

Un administrateur configure globalement le pied de page d’opt-out, qui s’applique aux e-mails sortants indépendamment des paramètres du workflow sortant. Voir [Configuration du processus d’opt-out global des e-mails](integrations.md#configure-global-email-opt-out).

### Ajouter des prospects et commencer la génération d’e-mails {#step-5-add-prospects-and-start-email-generation}

Après l’enregistrement, ajoutez les prospects à partir de la vue de sélection. Les filtres de ciblage que vous avez configurés sont appliqués.

Vous pouvez également ajouter des prospects à un workflow sortant existant à partir d’une [liste d’audiences intelligentes (Beta)](smart-audience.md#add-leads-to-an-outbound-workflow). Passez en revue les prospects et le workflow sélectionnés avant de confirmer. L’ajout de prospects ne remplace pas les étapes de révision et d’approbation des e-mails décrites ci-dessous.

1. Passez en revue la liste.

   Les lignes comprennent généralement le nom, le compte, l’adresse e-mail, la fonction, le statut d’engagement et le statut du prospect.

1. Ajustez les filtres ici si vous devez développer ou réduire la liste.
1. Sélectionnez des prospects à l’aide des cases à cocher.

   Utilisez la case à cocher Tout sélectionner pour sélectionner les prospects en bloc. Pour sélectionner une plage, sélectionnez un prospect, puis maintenez la touche Maj enfoncée et sélectionnez un autre prospect pour inclure les prospects éligibles entre eux dans l&#39;ordre actuel de la liste.

   Vérifier le nombre sélectionné avant de continuer. Vous pouvez désélectionner des prospects individuels ou effacer la sélection. Votre sélection est conservée pendant que vous faites défiler la liste ou la page et qu’elle est transférée vers les **[!UICONTROL points de contact de révision]**. Les prospects inéligibles restent indisponibles, avec la raison indiquée.

1. Pour commencer la génération d’e-mails par prospect, sélectionnez **[!UICONTROL Suivant : vérifier les points de contact]**.

L’IA génère un e-mail personnalisé pour chaque prospect et point de contact d’e-mail sélectionné. Les points de contact Phone et LinkedInMail restent des étapes planifiées.

La page **[!UICONTROL Vérifier les points de contact]** affiche la progression à mesure que les brouillons sont écrits, vérifiés et notés. Le **[!UICONTROL Résumé de génération]** indique le nombre de brouillons de prospects prêts alors que les autres sont en cours de rédaction. Le graphique se remplit au fur et à mesure que les vérifications se terminent et la page est automatiquement mise à jour sans actualisation. Pour continuer à travailler pendant la génération, sélectionnez **[!UICONTROL Notifier lorsque vous êtes prêt]**.

Pour chaque prospect, l’IA associe l’invite de point de contact aux données de personne et de compte, à l’historique d’engagement et aux actualités récentes afin de produire une ligne d’objet et un corps.

Les e-mails générés utilisent toutes les données supplémentaires enregistrées sur un prospect, y compris les [champs personnalisés importés avec le prospect](prospects.md#build-your-prospect-list). Les brouillons sont donc plus pertinents. Il n’existe pas de liste fixe de champs pris en charge et les champs nouveaux ou personnalisés fonctionnent sans configuration supplémentaire. L’IA utilise ces données lorsqu’elles sont pertinentes ; si un prospect ne dispose pas de données supplémentaires, la génération d’e-mails fonctionne comme auparavant.

Les e-mails peuvent également être générés dans la langue du prospect, avec des salutations correctes, des expressions naturelles et un ton professionnel. Les langues prises en charge sont le français, l’allemand, l’espagnol, etc.

## Consulter et affiner les e-mails générés

La page **[!UICONTROL Vérifier les points de contact]** vous aide à trouver les brouillons qui nécessitent de l’attention avant d’approuver la diffusion. [!DNL Marketo Qualifier] vérifie les brouillons générés et réécrit automatiquement un brouillon pour lequel un contrôle qualité n&#39;a pas été effectué, puis le vérifie à nouveau. S’il manque toujours un chèque, le prospect est marqué pour révision. Les prospects identifiés ne peuvent pas être approuvés et leurs e-mails ne sont pas envoyés tant que vous n&#39;avez pas corrigé les brouillons ou [ignorer la révision](#skip-review-for-a-flagged-prospect).

1. Pour ouvrir les **[!UICONTROL points de contact de révision]** dans la vue détaillée du workflow sortant, sélectionnez **[!UICONTROL Vérifier les brouillons]** dans la bannière.
1. Consultez le **[!UICONTROL Résumé de la génération]**. Il indique le pourcentage et le nombre de prospects dont les brouillons ont passé chaque vérification, avec des prospects regroupés par préparation.

   ![Résumé de la génération avec des groupes et des scores de préparation au brouillon pour cinq contrôles qualité](assets/review-touchpoints-quality-checks.png){width="800" zoomable="yes"}

1. Pour cibler la liste des prospects, sélectionnez un groupe :

   * **[!UICONTROL Réussite de toutes les vérifications]** : chaque brouillon a réussi chaque vérification de qualité.
   * **[!UICONTROL Indicateur pour révision]** : au moins un brouillon comporte un contrôle à réviser et à corriger avant l’envoi.
   * **[!UICONTROL Non généré]** : impossible d&#39;écrire les brouillons. Pour en savoir plus, sélectionnez le prospect.

1. Pour charger les points de contact d’un prospect sur la droite, sélectionnez son nom dans la liste de gauche. Pour revenir à la liste complète, sélectionnez **[!UICONTROL Afficher tous les prospects]**.
1. Pour lire l’objet et le corps complets d’un point de contact, développez-les.

### Vérifier les contrôles qualité

Le graphique **[!UICONTROL Contrôles de qualité]** évalue les brouillons de 0 à 100 sur cinq contrôles :

* **[!UICONTROL Correspondance des instructions de workflow]** : niveau de conformité du brouillon avec les instructions de point de contact, les affirmations factuelles étant étayées par les informations disponibles.
* **[!UICONTROL Correspondance d’instructions personnalisées]** : dans quelle mesure le brouillon suit-il vos instructions personnalisées en termes de ton, de libellé et de style d’écriture ?
* **[!UICONTROL Préparation à la copie]** : indique si l’objet et le corps contiennent la copie terminée pour le destinataire, avec la personnalisation résolue et le matériel interne exclu.
* **[!UICONTROL Style d&#39;écriture naturel]** : permet d&#39;éviter la langue mise en forme et les expressions conventionnelles.
* **[!UICONTROL Correction du formatage]** : indique si le brouillon évite les tirets EM et les listes rompues non demandés et inclut des liens de réunion correctement placés et formatés, le cas échéant.

Pour déterminer où les brouillons doivent être retravaillés, comparez **[!UICONTROL Tous les prospects]**, **[!UICONTROL Tous les contrôles réussis]** et **[!UICONTROL Marqués pour révision]**. Pour voir ce qu’une vérification mesure et comment chaque groupe a obtenu un score, pointez sur la vérification.

Chaque point de contact affiche **[!UICONTROL Réussite à toutes les vérifications]** ou **[!UICONTROL Modifications nécessaires]**. Pour un prospect marqué, une bannière identifie le nombre de vérifications à réviser et fournit des liens vers les étapes affectées.

1. Pour ouvrir le point de contact concerné, sélectionnez son lien d’étape dans la bannière.
1. Développez le point de contact marqué **[!UICONTROL Modifications nécessaires]**.
1. Dans le **[!UICONTROL Raisonnement]**, passez en revue le **[!UICONTROL devis du brouillon]**, le **[!UICONTROL Problème]** et le **[!UICONTROL correctif suggéré]**.
1. Modifiez ou réécrivez le brouillon, puis passez en revue le résultat avant de l’approuver.

### Ignorer la révision pour un prospect avec indicateur

Ne passez pas la révision uniquement après avoir lu les brouillons signalés et décidé qu’ils peuvent être envoyés tels quels. La révision ignorée remplace les vérifications marquées et marque le prospect **[!UICONTROL Approuvé et prêt à envoyer]**.

1. Select du prospect marqué et lecture des points de contact affectés.
1. Select **[!UICONTROL Ignorer la révision]** dans la bannière.
1. Vérifiez la confirmation et confirmez que vous souhaitez ignorer la révision.

L’action est enregistrée dans l’**[!UICONTROL activité]** du prospect. Pour l’annuler, sélectionnez **[!UICONTROL Annuler]** dans le message de confirmation.

### Réécrire les brouillons pour les prospects sélectionnés

Pour modifier les brouillons de plusieurs prospects sans redémarrer le workflow sortant, utilisez **[!UICONTROL Réécrire]**.

1. Dans **[!UICONTROL Vérifier les points de contact]**, sélectionnez les prospects à l’aide de leurs cases à cocher.
1. Select **[!UICONTROL Réécrire]**.
1. Pour les prospects disposant de brouillons existants, choisissez tous les points de contact ou des points de contact spécifiques. Ajoutez des instructions personnalisées si nécessaire, telles que `Focus on the prospect's recent funding round`.
1. Confirmez la réécriture, puis passez en revue les nouveaux brouillons et les résultats du contrôle qualité.

Pour les prospects dans **[!UICONTROL Non généré]**, la réécriture génère des brouillons pour tous les points de contact à l’aide des instructions de point de contact du workflow sortant. Vous pouvez sélectionner ces prospects en même temps que ceux qui ont déjà des brouillons. Votre sélection de points de contact et vos instructions personnalisées s’appliquent aux brouillons existants ; les autres prospects reçoivent des brouillons pour tous les points de contact.

Pour réécrire un seul e-mail dans l’éditeur, utilisez plutôt **[!UICONTROL Générer avec l’IA]**.

### Lire le raisonnement de l’IA

Pour chaque e-mail généré, **[!UICONTROL Raisonnement]** explique comment l’IA a conçu ce message, y compris les signaux, les attributs et les sources. Passez en revue ces informations et validez la personnalisation avant d’approuver.

### Modifier directement les e-mails

Pour les petits changements de libellé ou de ton :

1. Pour ouvrir l’éditeur, sélectionnez l’icône **[!UICONTROL Modifier]** sur le point de contact développé.
1. Modifiez l’objet ou le corps.
1. Sélectionnez **[!UICONTROL Enregistrer]**.

### Affiner les e-mails avec l’IA

Pour les modifications structurelles ou de mise en évidence, utilisez **[!UICONTROL Générer avec l’IA]**. L’IA réécrit l’email tout en conservant son contexte de personnalisation.

1. Dans l’éditeur d’e-mail, sélectionnez **[!UICONTROL Générer avec AI]**.

1. Saisissez une instruction claire, par exemple :
   * `Make it shorter and more direct. Keep it under 100 words.`
   * `Focus more on the prospect's role and how the solution helps them specifically.`
   * `Change the call-to-action to suggest a 15-minute introductory call instead.`
1. Passez en revue la révision et modifiez-la si nécessaire.
1. Sélectionnez **[!UICONTROL Enregistrer]**.

>[!TIP]
>
>Utiliser des modifications directes du libellé et du ton. Utilisez **[!UICONTROL Générer avec l’IA]** pour réécrire l’e-mail.

## Approuver et inscrire des prospects

La validation active le rythme d’un prospect. Le système n’envoie pas d’e-mails à un prospect tant que vous ne l’avez pas approuvé et inscrit.

Pour un prospect marqué, corrigez les brouillons avant approbation ou utilisez [Ignorer la révision](#skip-review-for-a-flagged-prospect) pour remplacer les contrôles marqués. La révision ignorée marque le prospect **[!UICONTROL approuvé et prêt à être envoyé]**.

1. Dans **[!UICONTROL Points de contact de révision]**, sélectionnez les prospects dont vous avez révisé les e-mails et qui sont prêts à les envoyer.

   Utilisez des cases à cocher individuelles ou la case à cocher Tout sélectionner. Vérifiez le nombre de prospects sélectionnés, désélectionnez ceux que vous n’êtes pas prêt à approuver ou effacez la sélection et recommencez.

1. Sélectionnez **[!UICONTROL Approuver et inscrire des prospects]** dans le coin inférieur droit.

La sélection des prospects n’approuve pas leurs e-mails et n’envoie pas de sensibilisation. Les exigences d’approbation et d’éligibilité s’appliquent aux sélections en bloc comme à chaque prospect.

Les e-mails approuvés sont envoyés en fonction des jours sélectionnés du workflow sortant, de la fenêtre d’envoi, de l’option des heures actives et du paramètre de fuseau horaire. Un point de contact à retard nul envoie immédiatement ; un point de contact sur deux suit son retard configuré. Les prospects en attente d’approbation restent disponibles dans les **[!UICONTROL points de contact de révision]**, regroupés sous **[!UICONTROL Réussite de toutes les vérifications]** ou **[!UICONTROL Indicateur de révision]**. Les prospects sans brouillons apparaissent sous **[!UICONTROL Non généré]**.

## Partage d’un workflow sortant

Chaque workflow sortant comporte un paramètre **[!UICONTROL Autorisations]**. Les workflows sortants sont **[!UICONTROL privés]** par défaut. Pour rendre un workflow sortant disponible pour l&#39;équipe, le propriétaire peut sélectionner **[!UICONTROL Partagé avec tout le monde]**.

>[!CAUTION]
>
>Le partage est permanent. Une fois qu&#39;un workflow sortant a été défini sur **[!UICONTROL Partagé avec tout le monde]**, il ne peut plus être redéfini sur **[!UICONTROL Privé]**.

Sur un workflow sortant partagé, les coéquipiers peuvent inscrire leurs propres prospects. Chaque personne ne peut gérer ou suspendre que les prospects auxquels elle est inscrite, y compris lors de l’utilisation d’actions en masse. Le propriétaire du workflow sortant peut seul modifier les paramètres au niveau du plan, tels que la fenêtre d’envoi et le fuseau horaire. Ces paramètres sont en lecture seule pour les autres utilisateurs. Pour modifier les points de contact sur un workflow sortant en cours d’exécution, dupliquez-le et modifiez la copie.

Lorsque vous inscrivez des prospects à un workflow sortant partagé, choisissez si l’e-mail est envoyé en tant qu’administrateur du workflow ou représentant affecté de chaque prospect.

Utilisez ces filtres pour que les workflows sortants partagés et les résultats restent ciblés :

* Sur **[!UICONTROL les prospects engagés]** et **[!UICONTROL les performances]**, utilisez **[!UICONTROL Inscrit par]** pour filtrer les prospects par l’utilisateur qui les a inscrits. Le filtre correspond par défaut aux prospects que vous avez inscrits.
* Dans l’onglet **[!UICONTROL Aperçu]** de la page Workflows sortants, utilisez **[!UICONTROL Inscrit par]** pour filtrer les résultats. Voir [Aperçu des workflows sortants](#review-the-outbound-workflows-overview).
* Sur l’onglet **[!UICONTROL Parcourir]**, utilisez le filtre de partage pour sélectionner **[!UICONTROL Partagé par moi]**, **[!UICONTROL Partagé avec moi]**, **[!UICONTROL Privé]** ou **[!UICONTROL Tous]**.

## Vérifier et envoyer les brouillons de réponses de l’IA

Lorsqu’un prospect répond à un e-mail de workflow sortant, vous pouvez réviser, modifier et envoyer un brouillon de réponse de l’IA à partir de la vue **[!UICONTROL Prospects engagés]** du workflow sans passer aux Tâches. Pour savoir comment le brouillon utilise le contexte de conversation et quels messages nécessitent une réponse personnelle, consultez [Répondre à un prospect avec une suggestion d&#39;agent](tasks.md#reply-to-a-prospect-with-an-agent-suggestion).

1. Ouvrez le workflow sortant et sélectionnez **[!UICONTROL Prospects engagés]**.
1. Sélectionnez la balise **[!UICONTROL Réponse du brouillon de l’IA à réviser]** en regard d’un prospect.

   L’icône d’informations de la balise indique que le prospect a répondu et qu’un brouillon est prêt. Vous pouvez également trouver le brouillon sous l’e-mail auquel il répond dans les points de contact du prospect, intitulé **[!UICONTROL Répondre à cet e-mail]**.

1. Lisez le message du prospect, qui s’affiche au-dessus de la réponse suggérée.
1. Modifiez le brouillon selon vos besoins.
1. Sélectionnez **[!UICONTROL Approuver et envoyer]** pour envoyer la réponse, ou **[!UICONTROL Rejeter la réponse]** pour la rejeter.

   Une confirmation s’affiche après l’une des actions.

Pour ouvrir la conversation par e-mail complète, sélectionnez **[!UICONTROL Afficher le thread]**.

Chaque brouillon affiche son statut : **[!UICONTROL En attente de révision]**, **[!UICONTROL Envoyé]**, **[!UICONTROL Rejeté]** ou **[!UICONTROL Annulé]**. Seul le propriétaire affecté du prospect peut approuver ou rejeter un brouillon. S’il n’est pas possible d’agir sur un brouillon, les boutons ne sont pas disponibles et un message en explique la raison.

## Gestion des réponses d’absence du bureau

Lorsqu’un prospect répond avec un message d’absence du bureau, le workflow sortant le gère automatiquement.

* **Reprise automatique** : activé par défaut. Si la réponse d’absence du bureau comprend une date de retour, le workflow sortant reprend le rythme à cette date. Si aucune date de retour n’est indiquée, le workflow sortant reprend après une mémoire tampon de reprise que votre équipe peut configurer.
* **Options manuelles** : un représentant peut toujours sélectionner **[!UICONTROL Reprendre maintenant]** ou planifier une date de reprise spécifique. Voir [Gestion des workflows sortants existants](#manage-existing-outbound-workflows).

### Demandes d’opt-out dans les réponses

Lorsqu&#39;un prospect demande à ne plus recevoir d&#39;e-mails, [!DNL Marketo Qualifier] le marque automatiquement comme désabonné. Ce statut est le même statut **[!UICONTROL Opt-out]** et le même badge que la sélection du lien d&#39;opt-out, et aucun autre point de contact n&#39;est envoyé. Toute mise à jour du statut du CRM configuré fonctionne comme pour un lien d’opt-out.

Seules les requêtes claires sont comptabilisées. Par exemple, la mention « Je ne suis pas la bonne personne » ou « Pas en ce moment » est traitée comme n’importe quelle autre réponse, et non comme un droit d’opposition. Aucune configuration n’est nécessaire ; les désinscriptions en réponse fonctionnent avec le lien d’exclusion configuré dans [Paramètres d’administration](admin-settings.md#configure-global-email-opt-out).

## Dupliquer un workflow sortant

Vous pouvez dupliquer un workflow sortant que vous avez créé ou qui est partagé avec vous. Dupliquez-le à partir de la liste des workflows sortants de l’onglet **[!UICONTROL Parcourir]** ou à partir de la vue détaillée du workflow.

La copie comprend l’objectif, le ciblage, les points de contact et les paramètres d’origine, mais pas ses prospects. La copie commence en tant que **[!UICONTROL brouillon]** avec des autorisations **[!UICONTROL privées]**, afin que vous puissiez la réviser et la modifier avant de l’ajouter ou de la partager. Le workflow d’origine et ses prospects ne sont pas affectés.

Pour modifier les points de contact d’un workflow sortant en cours d’exécution, dupliquez-le et modifiez la copie. Ajoutez des prospects à la copie ; les prospects déjà inscrits à l’original continuent à courir sans interruption. Chaque workflow a ses propres résultats en [Performances sortantes](performance.md).

## Gestion des workflows sortants existants

Sur la page **[!UICONTROL Workflows sortants]**, l’onglet **[!UICONTROL Parcourir]** répertorie tous les workflows sortants disponibles. Chaque carte affiche l’objectif, les points de contact configurés et les mesures de performances. Utilisez cette vue pour surveiller les workflows sortants, réviser les brouillons, ajouter des prospects ou dupliquer un workflow.

### Présentation des workflows sortants

Pour afficher les résultats sur les workflows sortants, sélectionnez l’onglet **[!UICONTROL Aperçu]** sur la page **[!UICONTROL Workflows sortants]**.

![Présentation des workflows sortants avec le filtre Inscrit par effacé pour afficher les résultats à l’échelle de l’organisation](assets/outbound-workflows-overview.png){width="800" zoomable="yes"}

Le filtre **[!UICONTROL Inscrit par]** vous est affecté par défaut pour chaque utilisateur, y compris les administrateurs. Pour afficher les résultats pour l’ensemble de l’organisation, effacez le filtre. Utilisez la période **[!UICONTROL Time period]** pour choisir la fenêtre de création de rapports.

La présentation comprend les mosaïques suivantes :

* **[!UICONTROL Prospects actifs]**
* **[!UICONTROL E-mails envoyés]**
* **[!UICONTROL Ouvertures d’e-mails]**
* **[!UICONTROL Clics par e-mail]**
* **[!UICONTROL Réponses aux e-mails]**
* **[!UICONTROL Réunions réservées]**

Le graphique **[!UICONTROL Activité au fil du temps]** montre l&#39;engagement des e-mails et les réunions réservées sur la période sélectionnée. **[!UICONTROL L’engagement du prospect]** affiche les prospects engagés, actifs et terminés.

Les vignettes, le graphique et le nombre de prospects engagés et actifs suivent le filtre **[!UICONTROL Inscrits par]** et la période sélectionnée. **[!UICONTROL Les prospects terminés]** sont un comptage à tout moment et ne suivent pas ces contrôles.

Pour le même filtre et la même période, les **[!UICONTROL prospects actifs]** et les **[!UICONTROL réunions réservées]** correspondent à l’onglet **[!UICONTROL Aperçu]** dans [Performances sortantes](performance.md#overview-tab). Les réunions réservées comptabilisent les réservations effectuées pendant la période sélectionnée, plutôt que les prospects dont le statut actuel est Réunion réservée.

## Boîte d’envoi d’e-mail

La [boîte d&#39;envoi d&#39;e-mails](email-outbox.md) répertorie les e-mails automatisés envoyés en votre nom et les réponses.

## Réservation de réunion

Votre page de réservation personnelle dans [!DNL Adobe Marketo Qualifier] permet aux prospects de planifier des heures avec vous en utilisant les heures d&#39;ouverture de votre calendrier Outlook ou Google connecté. Les heures apparaissent dans le fuseau horaire du prospect.

* **Liens de réservation**—Connectez votre calendrier et définissez votre disponibilité dans [Paramètres de profil](profile-settings.md#calendar-configuration). Marketo Qualifier crée votre lien de réservation et l’ajoute aux e-mails de workflow sortant. Vous n’avez pas besoin de créer, coller ou gérer une URL de planification.
* **Placement de cadence**—Marketo Qualifier insère votre lien de réservation aux points pertinents d’une cadence. Pour le placer vous-même, sélectionnez **[!UICONTROL Réservation de réunion]** dans l’éditeur d’e-mail et saisissez le texte de votre lien, ou laissez-le vide pour afficher **[!UICONTROL Réserver une réunion]**.
* **Pause de la réservation** : lorsqu’un prospect réserve une réunion, **[!UICONTROL Pause de la réservation de la réunion]** arrête les autres suivis. Voir [Étape 4 : Configurer les paramètres de workflow sortant](#step-4-configure-outbound-workflow-settings).

Les prospects saisissent leurs informations dans un formulaire de réservation court et choisissent une heure disponible. Les détails du formulaire sont enregistrés dans Marketo Qualifier et envoyés à [!DNL Marketo Engage]. Après la réservation, le prospect reçoit l’e-mail de confirmation configuré dans votre profil. Vous pouvez inclure un lien de réunion Microsoft Teams dans la confirmation.

Votre lien de réservation fonctionne partout où il est partagé. Si un prospect transfère votre e-mail et qu’un collègue effectue une réservation par le biais du lien, la réunion est réservée avec vous et comptabilisée pour vous.

Chaque réservation est enregistrée et liée au workflow sortant et à son représentant. La liste des réunions réservées rassemble le prospect, la date et l&#39;heure de la réunion et le représentant. Suivez les **[!UICONTROL réunions réservées]** sur la page [Performances sortantes](performance.md#meetings-booked).

Les réunions réservées sont également enregistrées sur la personne correspondante dans Marketo Engage via la [synchronisation d&#39;activité](integrations.md#configure-activity-sync-outbound-mapping).

## Bonnes pratiques relatives au workflow sortant

* **Définir un objectif spécifique.** Le ciblage, la cadence et les e-mails dérivent tous de l’objectif . Indiquez le résultat que vous souhaitez que le workflow sortant atteigne.
* **Finalisez les invites de point de contact avant la génération par prospect.** Consultez les instructions partagées avant de générer des brouillons. Pour affiner les brouillons existants pour plusieurs prospects, utilisez **[!UICONTROL Réécrire]**.
* **Utilisez le raisonnement comme contrôle de qualité.** Si le mauvais signal est mis en évidence ou si un signal approprié est manquant, modifiez l’e-mail ou réécrivez les brouillons sélectionnés avec des instructions plus claires.
* **Faire correspondre l&#39;outil d&#39;édition à la modification.** Utiliser des modifications directes du libellé et du ton. Utilisez **[!UICONTROL Générer avec l’IA]** pour restructurer ou recadrer.
* **Approuver uniquement ce que vous avez révisé.** Développez les points de contact, lisez le contenu et affinez-les si nécessaire avant l’inscription.
* **Commencer avec les brouillons marqués.** Select **[!UICONTROL Signalé pour révision]** et utiliser chaque **[!UICONTROL correctif suggéré]** pour résoudre les problèmes. Ne passez pas la révision uniquement après avoir lu les brouillons et décidé qu’ils peuvent être envoyés tels quels.

>[!MORELIKETHIS]
>
>* [Tâches](tasks.md)
>* [Centre De Connaissances](admin-settings.md#knowledge-center)
>* [Performances sortantes](performance.md)
