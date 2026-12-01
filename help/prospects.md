---
title: Prospects dans [!DNL Adobe Marketo Qualifier]
description: Découvrez comment créer votre liste de prospects à partir de sources CRM, importées et ajoutées manuellement, filtrer les prospects et consulter les détails des prospects dans [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/zf2H5rq1JlIT26LqLPMrm2Mq3tSIrLOiTEw6BXb1w2U'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da87d43a-78d4-4b1e-bb4a-743cbd343472
    internal-label: Prospects
subfeature_v2:
  - id: 6aa13f53-6e49-5228-b98a-64c9ebe5af74
    internal-label: Contacts
  - id: 4143255e-1853-5eb6-a189-dece7126669f
    internal-label: Leads
  - id: 78e1f6f5-7122-5e4d-81c3-d3a90e954414
    internal-label: People lists
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 2185b47c53a2382dc2e6baa8bf62bb3118c4410a
workflow-type: tm+mt
source-wordcount: '1339'
ht-degree: 0%
---

# Prospects

Pour afficher les prospects et les contacts auxquels vous pouvez accéder, sélectionnez **[!UICONTROL Prospects]** dans le volet de navigation de gauche. Utilisez la liste pour consulter le statut de chaque prospect et sa dernière activité.

Les champs CRM liés à des enregistrements tels que Propriétaire, Créé par, Campagne ou Compte parent affichent le nom de l&#39;enregistrement lié.

![Tableau des prospects affichant le statut du prospect et la dernière activité pour la gestion des prospects](./assets/prospects.png){width="800" zoomable="yes"}

* **[!UICONTROL Leads]** les leads qui vous sont affectés dans le CRM connecté, y compris les détails du contact lié de chaque lead le cas échéant.
* **[!UICONTROL Contacts]** Contacts qui vous sont affectés dans le CRM connecté, y compris leur compte associé. Les coordonnées comprennent également le nom du propriétaire. Ces détails sont disponibles pour Salesforce et Microsoft Dynamics 365.
* **[!UICONTROL Faits saillants marketing]** Prospects envoyés à partir de campagnes dynamiques Marketo Engage ou par lots, y compris l’engagement tel que les ouvertures d’e-mail ou les clics.
* **[!UICONTROL Liste des personnes]** Prospects que vous importez ou ajoutez manuellement.

## Afficher les détails de contact dans la liste des leads

La liste **[!UICONTROL Leads]** peut afficher les détails du contact lié de chaque lead à côté des champs de lead. Ces détails comprennent le nom, l’adresse e-mail, l’intitulé de la fonction, le téléphone, le propriétaire, les dates de création et de mise à jour et les champs mappés par votre administrateur.

1. Dans la liste **[!UICONTROL Leads]**, ouvrez **[!UICONTROL Afficher les paramètres]**.
1. Afficher et réorganiser les colonnes de contact dont vous avez besoin.
1. Pour teinter les colonnes de contact afin qu&#39;elles soient faciles à distinguer des colonnes de prospect, sélectionnez **[!UICONTROL Mettre en surbrillance les colonnes des contacts]**.

Les colonnes de contact qui partagent un nom avec une colonne de prospect sont étiquetées avec leur source, par exemple **[!UICONTROL Titre de la tâche (Contact)]**.

Les coordonnées des contacts associés sont disponibles pour Salesforce et Microsoft Dynamics 365. Dans Salesforce, les coordonnées sont disponibles pour les prospects qui ont été convertis en contact.

## Consulter le contexte du prospect et exporter la liste

La liste des prospects résume si un contexte supplémentaire est disponible pour une diffusion personnalisée. Un résumé situé au-dessus de la liste indique le nombre de prospects dans chaque état, et la colonne Contexte affiche l&#39;état de chaque prospect :

* **[!UICONTROL Appliqué]** Le contexte disponible a été appliqué au prospect.
* **[!UICONTROL Partiel]** Seule une partie du contexte disponible a été appliquée.
* **[!UICONTROL Manquant]** Aucun contexte supplémentaire n&#39;est disponible.

Pour télécharger la liste actuelle des prospects au format CSV, sélectionnez **[!UICONTROL Exporter CSV]**.

## Création de votre liste de prospects

La liste des prospects regroupe des personnes provenant de plusieurs sources :

* **Les prospects CRM**—[!DNL Adobe Marketo Qualifier] importent automatiquement les prospects et les contacts affectés à l’utilisateur connecté. Voir [Intégrations](integrations.md).
* **Prospects importés**—Prospects importés à partir d&#39;un fichier CSV.
* **Prospects ajoutés manuellement** : prospects individuels ajoutés dans Marketo Qualifier.

Pour ajouter des prospects qui ne proviennent pas de votre CRM :

1. Sur la page **[!UICONTROL Prospects]**, sélectionnez **[!UICONTROL Liste de personnes]**.

   ![Liste de personnes](assets/prospects-people-list.png){width="800" zoomable="yes"}

1. Sélectionnez **[!UICONTROL + Ajouter des personnes]**, puis sélectionnez **[!UICONTROL Importer CSV]** ou **[!UICONTROL Ajouter une personne]**.

   * Pour un import CSV, chargez un fichier CSV au format `firstname,email`.
     Vous devez indiquer votre prénom et votre adresse e-mail. Le nom est facultatif. Le modèle CSV n’inclut pas la colonne d’ID de prospect CRM, mais vous pouvez ajouter la colonne et ses valeurs au fichier avant l’importation. Si l’importation échoue, consultez le message d’erreur pour les champs ou valeurs à corriger, puis chargez à nouveau le fichier.
     Mappez des champs CSV personnalisés ou supplémentaires, et pas seulement les champs standard. Marketo Qualifier enregistre ces valeurs pour chaque prospect et les rend disponibles ultérieurement, y compris pour la [génération d’e-mails](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
   * Pour ajouter une personne manuellement, saisissez ses détails dans le formulaire.

1. Sélectionnez **[!UICONTROL Enregistrer]**.

## Filtrer et rechercher des prospects

Pour affiner la liste, sélectionnez **[!UICONTROL Filtrer]**. Vous pouvez filtrer par :

* Statut du workflow sortant
* Création par
* Titre du traitement
* Compte
* Source
* Dernière mise à jour

Sur les listes **[!UICONTROL Leads]** et **[!UICONTROL Contacts]**, les filtres de texte tels que **[!UICONTROL Titre de la fonction]** et **[!UICONTROL E-mail]** acceptent jusqu’à cinq valeurs avec l’opérateur Contient. Saisissez une valeur et appuyez sur Entrée, puis ajoutez la valeur suivante. Les résultats incluent les prospects correspondant à l’une des valeurs. Par exemple, un filtre de titre de poste qui contient `manager` et `director` renvoie les prospects dont le titre contient l’un des mots. Ce filtrage est disponible pour Salesforce et Microsoft Dynamics 365 et les mêmes filtres peuvent être utilisés dans le [ciblage des workflows sortants](outbound-workflows.md#step-2-configure-targeting-filters).

Les administrateurs peuvent également rendre les champs CRM mappés disponibles en tant que filtres. Dans **[!UICONTROL Paramètres d’administration]**, activez **[!UICONTROL Filtrable]** pour chaque champ que les utilisateurs utilisent pour rechercher des prospects. Voir [Mapper les champs CRM](integrations.md#map-crm-fields-inbound-mapping).

Les champs pris en charge comprennent les champs liés à un autre enregistrement CRM et les champs numériques. Filtrez les champs liés par le nom de l’enregistrement ; par exemple, **[!UICONTROL Campagne]** contient `Webinar` ou **[!UICONTROL Créé par]** est `Jane`. Utilisez des champs numériques, tels que **[!UICONTROL Non. des employés]**, pour limiter les prospects en fonction de la taille de l&#39;entreprise ou d&#39;autres nombres. Combinez ces conditions avec d&#39;autres filtres CRM ou utilisez-les dans le [ciblage des workflows sortants](outbound-workflows.md#step-2-configure-targeting-filters).

Sur la liste **[!UICONTROL Leads]**, vous pouvez filtrer par champs à partir du contact et du compte lié d’un lead et les combiner avec des filtres de lead. Votre administrateur choisit les champs de contact et de compte filtrables, en utilisant les mêmes mappages de champs que la liste **[!UICONTROL Contacts]**.

Dans **[!UICONTROL Mes contacts d’opportunité]**, vous pouvez également filtrer les contacts par champs à partir des opportunités associées, telles que l’étape, le type et la date de fermeture. Les champs d’opportunité ont des libellés tels que **[!UICONTROL Étape (opportunité)]**, qui les distinguent des champs de contact. Votre administrateur contrôle les champs d’opportunité disponibles en tant que filtres.

Vous pouvez également filtrer les contacts par champs du compte associé, tel que le secteur, la région ou le type de compte. Votre administrateur choisit les champs de compte filtrables. Combinez des filtres de compte, de contact et d’opportunité pour rechercher, par exemple, des contacts ayant un rôle spécifique dans des comptes d’un secteur spécifique. Le filtrage des champs de compte est disponible pour Salesforce et Microsoft Dynamics 365. Les mêmes champs peuvent être utilisés dans le [ciblage des workflows sortants](outbound-workflows.md#step-2-configure-targeting-filters).

Les champs de compte peuvent inclure des enregistrements liés, tels que le **[!UICONTROL Créé par]** du compte. Le filtrage des contacts en fonction des enregistrements liés de leur compte est disponible dans les vues **[!UICONTROL Tous]**, **[!UICONTROL Mes contacts]** et **[!UICONTROL Mes contacts d’opportunité]**.

### Filtrer par points forts marketing

Examinez et hiérarchisez les prospects envoyés depuis [!DNL Marketo Engage], y compris l’activité d’e-mail, les visites web et les remplissages de formulaires. Les campagnes Trigger envoient l’engagement dès que cela se produit, et les campagnes par lots envoient des prospects admissibles chaque fois qu’elles s’exécutent.

Pour filtrer les prospects par points forts marketing :

1. Sélectionnez **[!UICONTROL Filtrer]**.
1. Ajoutez un filtre Points forts marketing et définissez le type d’activité, la campagne ou d’autres attributs pour vous concentrer sur l’engagement qui compte.

Chaque prospect affiche sa dernière activité [!DNL Marketo] ainsi que son historique récent. L’activité peut afficher le mode d’arrivée d’un prospect, par exemple **[!UICONTROL Ajouté depuis une campagne par lots]**.

L’option Points forts marketing est disponible dans toutes les régions de production. Pour envoyer des prospects avec l’étape de flux **[!UICONTROL Envoyer à Marketo Qualifier]**, voir [Configurer les points forts marketing](marketing-highlights-setup.md).

## Consulter les détails du prospect

Pour ouvrir le profil d’un prospect, sélectionnez-le. Consultez les informations pertinentes avant de contacter le prospect :

* **Résumé de la personne par l’IA** : instantané écrit par l’IA du prospect ou du contact et de son engagement récent. Utilisez le résumé pour comprendre rapidement la personne avant de passer en revue les activités individuelles. Les résumés des personnes par IA sont disponibles sur les instances exécutant [!DNL Marketo Optimizer] Prime ou Ultimate.
* **Liste des activités**—Liste chronologique qui affiche les 90 derniers jours d&#39;activité marketing.
* **Vue Chronologie** : chronologie visuelle qui affiche les 90 derniers jours d’engagement marketing sur l’ensemble des canaux.
* **Contenu consulté** : pages web et ressources consultées par le prospect. Pour ouvrir un élément, sélectionnez-le.

### Générer la préparation de la réunion

Outre le résumé de la personne IA debout, vous pouvez générer une préparation de réunion adaptée à un appel spécifique à venir à partir de l’onglet **[!UICONTROL Recherche de réunion]**, en regard de **[!UICONTROL Recherche de compte]**.

La préparation de réunion associe les recherches sur le Web sur le prospect et son entreprise à des données issues d’études de cas sur des clients pairs qui utilisent le produit que vous vendez. Les points de discussion des études de cas peuvent inclure des résultats clients mesurables. Les sources sont regroupées en un seul mémoire, qui classe les points de discussion par pertinence. Chaque point de discussion permet de déterminer s’il provient d’études de cas, de recherches sur le Web ou des deux. Si aucune preuve d&#39;étude de cas pertinente n&#39;est disponible, la préparation de la réunion utilise la recherche sur le Web.

* **Basé sur un objectif** : si le prospect est inscrit à un workflow sortant en cours d’exécution, sélectionnez-le. La préparation correspond à l’objectif de ce workflow sortant, tel que réserver une réunion ou réengager le prospect.
* **Invite personnalisée** : saisissez la rubrique pour laquelle vous souhaitez vous préparer, par exemple `Focus on renewal risk` ou `Prepare for a technical deep dive with their IT leader`. La préparation correspond à votre invite. L’option d’invite personnalisée est disponible lorsque le prospect ne se trouve pas dans un workflow sortant en cours d’exécution.

Le brief continue de suivre l’objectif du workflow sortant ou l’invite personnalisée que vous choisissez. La manière dont vous générez la préparation des réunions ne change pas.

>[!MORELIKETHIS]
>
>* [Comptes](accounts.md)
>* [Workflows Sortants](outbound-workflows.md)
>* [Conversation IA](ai-assistant.md)
