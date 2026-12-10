---
title: Notes de mise à jour d’[!DNL Adobe Marketo Qualifier]
description: Découvrez les nouveautés de [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '1228'
ht-degree: 8%
---
# Notes de mise à jour d’[!DNL Adobe Marketo Qualifier]

## Version à venir

La date de publication de ces mises à jour reste à déterminer.

* Écrivez des e-mails de point de contact dans le nouvel éditeur à l’aide d’une copie fixe, de sections écrites par l’IA ou des deux. Personnalisez les sujets et les corps avec des jetons CRM et Marketo et un texte de remplacement, insérez votre lien de réservation et prévisualisez l’e-mail d’un prospect avant d’ajouter des prospects. [En savoir plus](outbound-workflows.md#step-3-generate-and-review-touchpoints).
* Examinez les brouillons sur la page Examiner les points de contact . Déterminez quels prospects ont passé tous les contrôles, ont été marqués pour examen ou n’ont pas pu être générés et comparez les scores lors de cinq contrôles qualité. Utilisez des commentaires spécifiques pour corriger les brouillons, ignorer la révision lorsqu’un brouillon convient tel qu’il a été rédigé ou réécrire les brouillons pour les prospects sélectionnés. [En savoir plus](outbound-workflows.md#review-and-refine-generated-emails).
* Les onglets Aperçu des workflows sortants et Performances sortantes s&#39;ouvrent en fonction de vos propres résultats et affichent les mêmes prospects actifs et les mêmes numéros de réunion réservés pour le même filtre et la même période. Effacez le filtre pour afficher l’ensemble de l’organisation. Triez le tableau Campagnes dans Performances sortantes par n’importe quelle colonne. [En savoir plus](performance.md#overview-tab).

## Version de novembre 2026

* Afficher les détails de chaque contact lié au prospect dans la liste des prospects, filtrer les prospects par contact et champ de compte et personnaliser les e-mails envoyés aux prospects avec jetons de contact et de compte. [En savoir plus](prospects.md#show-contact-details-in-the-leads-list).
* Select des prospects en bloc lorsque vous les ajoutez à un workflow sortant ou approuvez leurs e-mails. Utilisez la touche Maj enfoncée pour sélectionner une plage lors de l’ajout de prospects. [En savoir plus](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Les réunions réservées, LinkedInMails et les appels téléphoniques des workflows sortants apparaissent désormais sous la forme d’activités dans [!DNL Marketo Engage], de sorte que les marketeurs peuvent les utiliser dans les listes intelligentes, les déclencheurs et les rapports. [En savoir plus](integrations.md#configure-activity-sync-outbound-mapping).
* Décrivez les comptes d’audience intelligente (Beta) avec vos propres champs de compte CRM, y compris les champs personnalisés et les valeurs de la liste de sélection de votre entreprise, telles que le secteur. [En savoir plus](smart-audience.md#describe-and-preview-accounts).
* Recherchez des membres de l’équipe dans l’onglet E-mails de la fonctionnalité Performances sortantes pour trouver rapidement les résultats des e-mails d’un représentant. [En savoir plus](performance.md#emails-tab).
* Les prospects réservent désormais des réunions sur votre propre page de réservation dans [!DNL Adobe Marketo Qualifier], avec les heures d’ouverture de votre calendrier Outlook ou Google indiquées dans leur fuseau horaire. Votre lien de réservation est ajouté aux e-mails de sensibilisation pour vous, chaque réservation est comptabilisée, y compris les réservations provenant des e-mails transférés, et les réunions réservées sont répertoriées au même endroit. [En savoir plus](outbound-workflows.md#meeting-booking).
* Les champs CRM qui renvoient à un autre enregistrement, comme Propriétaire, Créé par, Campagne et Compte parent, affichent désormais le nom de l’enregistrement dans les listes de prospects, sur les pages de prospects et dans la personnalisation des e-mails. Les administrateurs peuvent rendre les champs liés et numériques filtrables, de sorte que les représentants puissent filtrer les prospects par nom, filtrer les contacts en fonction des enregistrements liés de leur compte et filtrer par des nombres tels que Non. des employés. [En savoir plus](prospects.md#filter-and-find-prospects).
* Envoyez des prospects de [!DNL Marketo Engage] à [!DNL Marketo Qualifier] en ajoutant l’étape de flux **[!UICONTROL Envoyer à Marketo Qualifier]** à n’importe quel déclencheur ou campagne dynamique par lots, sans webhook ni informations d’identification d’API à configurer. Les leads qui correspondent à un workflow sortant sont recommandés à leur propriétaire pour révision. [En savoir plus](marketing-highlights-setup.md).
* Décrivez en langage clair les personnes que vous souhaitez cibler et transformez-les en filtres de prospect et de contact CRM, utilisez chaque filtre de prospects et de contacts dans le ciblage des workflows sortants et prévisualisez les prospects correspondants avant d’enregistrer. [En savoir plus](outbound-workflows.md#step-2-configure-targeting-filters).
* Filtrez les prospects par plusieurs valeurs à la fois dans les champs de texte tels que l’intitulé de la fonction et l’adresse électronique, avec jusqu’à cinq valeurs par filtre. [En savoir plus](prospects.md#filter-and-find-prospects).
* Examinez, modifiez et envoyez des réponses de brouillon AI aux réponses des prospects directement à partir d’un workflow sortant, ou rejetez les brouillons inadaptés. [En savoir plus](outbound-workflows.md#review-and-send-ai-draft-replies).
* Installez [!DNL Adobe Marketo Qualifier] dans Salesforce ou Microsoft Dynamics 365 et ajoutez les prospects aux workflows sortants ou aux campagnes Marketo à partir des vues de liste et des pages d’enregistrement Salesforce. [En savoir plus](crm-plugin-setup.md).
* Prise en main plus rapide avec l’audience intelligente (Beta) : une présentation guidée, des options d’ajout rapide lors de la création d’une audience, des listes plus claires avec un nombre d’enregistrements, une colonne Compte qui reste visible et des scores avec code de couleur. [En savoir plus](smart-audience.md).
* Recherchez et hiérarchisez les comptes et les prospects appropriés avec l’audience intelligente (Beta). Décrivez en langage simple les comptes souhaités, ajoutez des données CRM et des signaux de croissance, passez en revue les prospects notés et ajoutez-les à un workflow sortant. [En savoir plus](smart-audience.md).
* Filtrez les contacts par champs de compte, à côté des champs de contact et d’opportunité, pour trouver les contacts appropriés et cibler plus précisément les workflows sortants. [En savoir plus](prospects.md#filter-and-find-prospects).
* Les contacts affichent leur compte associé et le nom du propriétaire, et la page d’un prospect affiche désormais 90 jours d’activité marketing, contre 30 auparavant. [En savoir plus](prospects.md#review-prospect-details).

## 10-08-2026

Cette version comprend les éléments suivants :

* Réutiliser un workflow sortant ou modifier les points de contact d’un workflow en cours d’exécution, le dupliquer et modifier la copie. La copie démarre comme un brouillon privé sans prospects et le workflow d’origine reste inchangé. [En savoir plus](outbound-workflows.md#duplicate-an-outbound-workflow).
* Configurez les workflows sortants dans une disposition compacte avec une navigation entre l’objectif, le ciblage, les points de contact et les paramètres. [En savoir plus](outbound-workflows.md#create-an-outbound-workflow).
* Les demandes de désinscription effacées dans les réponses par e-mail sont automatiquement reconnues. Le prospect est marqué comme étant exclu et aucun autre point de contact n’est envoyé. [En savoir plus](outbound-workflows.md#opt-out-requests-in-replies).
* Préparez-vous aux réunions avec un seul résumé qui combine des recherches sur le Web et des études de cas clients spécifiques à des produits, avec des points de discussion classés par pertinence et des sources identifiées. [En savoir plus](prospects.md#generate-meeting-prep).
* Les e-mails générés sont vérifiés par rapport aux directives de qualité et réécrits si nécessaire avant que vous les examiniez. Vous révisez, modifiez et approuvez toujours chaque e-mail avant son envoi. [En savoir plus](outbound-workflows.md#review-and-refine-generated-emails).

## 09-22-2026

Cette version comprend les éléments suivants :

* Affichez [!DNL Marketo Sales Insights] et les données agentic dans le plug-in CRM incorporé et ajoutez des prospects à [!DNL Marketo Qualifier]. [En savoir plus](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Hiérarchisez les prospects CRM avec les meilleurs résultats, ma liste de surveillance, l’activité web, l’engagement par e-mail et l’activité de webinaire. [En savoir plus](admin-settings.md#prioritize-leads-in-the-crm-plugin).
* Obtenez des recommandations pour les prospects dont l&#39;activité [!DNL Marketo] correspond aux critères de ciblage d&#39;un workflow sortant. Le représentant propriétaire examine et approuve les prospects avant l’inscription et la diffusion. [En savoir plus](outbound-workflows.md#automatically-enroll-prospects-from-marketing-highlights).
* Passez en revue le contexte du prospect, exportez la liste des prospects et affichez les résumés de personne IA sur [!DNL Marketo Optimizer] instances Prime et Ultimate. [En savoir plus](prospects.md#review-prospect-context-and-export-the-list).
* Examinez et approuvez les e-mails de prospects générés provenant de la file d’attente des tâches et répondez avec des suggestions d’agent pendant un workflow sortant. [En savoir plus](tasks.md).

## 09-08-2026

Cette version comprend les éléments suivants :

* Définissez votre propre style de dessin d’e-mail une fois dans les paramètres de profil, et chaque e-mail généré le suit. [En savoir plus](profile-settings.md#email-drafting-context).
* Générez une préparation de réunion personnalisée ou basée sur des objectifs à partir de la page d&#39;un prospect, dans un nouvel onglet de recherche de réunion. [En savoir plus](prospects.md#generate-meeting-prep).
* Les administrateurs peuvent affecter un workflow sortant à un coéquipier et réinitialiser les paramètres de workflow sur leurs valeurs par défaut. [En savoir plus](outbound-workflows.md#create-an-outbound-workflow).
* Mappez des champs personnalisés lors de l’importation de prospects à partir d’un fichier CSV et utilisez ces valeurs dans les e-mails générés. [En savoir plus](prospects.md#build-your-prospect-list).
* Les e-mails générés utilisent toutes les données supplémentaires du prospect que vous importez et peuvent être écrits en mode natif dans sa langue. [En savoir plus](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Performances sortantes affiche le taux d’ouverture et le taux de clics par défaut, avec un bouton (bascule) pour les nombres bruts et le nombre total de prospects au niveau de l’organisation. [En savoir plus](performance.md).
* Les règles de synchronisation CRM mettent automatiquement à jour le statut du CRM lorsqu’un prospect se déplace dans un workflow sortant. [En savoir plus](admin-settings.md#configure-crm-sync-rules).
* Posez des questions sur le Chat IA sur vos données [!DNL Marketo Qualifier], CRM, [!DNL Marketo] et [!DNL Marketo Optimizer]. [En savoir plus](ai-assistant.md#ask-ai-chat-across-your-connected-data).

## 08-17-2026

[!DNL Marketo Qualifier] est désormais disponible en tant qu&#39;application autonome. Il prend en charge [!DNL Marketo Engage] et [!DNL Marketo Optimizer].

Cette version comprend les éléments suivants :

* Hiérarchisation des prospects et des comptes avec des résumés des activités générés par l’IA et une notation basée sur les signaux. [En savoir plus](prospects.md#review-prospect-details) sur les prospects ou les [comptes](accounts.md#account-insights).
* Workflows sortants pilotés par des objectifs avec cadences proposées par l’IA et brouillons d’e-mails. [En savoir plus](outbound-workflows.md).
* Une file d’attente de tâches unifiée pour les appels téléphoniques, LinkedInMails et les révisions d’e-mails. [En savoir plus](tasks.md).
* Réservation automatique des réunions via l&#39;intégration du calendrier. [En savoir plus](outbound-workflows.md#meeting-booking).
* Un centre de connaissances pour ancrer la sensibilisation à l’IA dans votre propre matériel de playbook. [En savoir plus](admin-settings.md#knowledge-center).
* Discutez avec l’IA pour poser des questions en langage naturel en fonction de vos données CRM, d’engagement et de centre de connaissances. [En savoir plus](ai-assistant.md).
* Rapports sur les performances des e-mails et des réservations de réunions. [En savoir plus](performance.md).
* Plug-ins de navigateur et d’e-mail pour accéder à votre CRM ou Outlook. [En savoir plus](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Prise en charge des intégrations Salesforce et Microsoft Dynamics 365. [En savoir plus](integrations.md).
