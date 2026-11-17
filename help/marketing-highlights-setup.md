---
title: Configurer les points forts marketing
description: Découvrez comment envoyer des prospects de Marketo Engage vers Marketo Qualifier à l’aide d’une étape de flux de campagne intelligente et obtenez des recommandations de points forts marketing à examiner.
feature: Agentic AI, Sales Insights, Account Journeys
role: Admin
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da701e37-3227-4187-b68a-914277252a79
    internal-label: Integrations
subfeature_v2:
  - id: 7b0925d9-0dc0-5c75-a54d-2bcc31c6ebe4
    internal-label: Marketing highlights
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: adcfe279f38ca319589612820351c48af750bad9
workflow-type: tm+mt
source-wordcount: '1011'
ht-degree: 2%
---

# Configurer les points forts marketing

Envoyez des prospects de [!DNL Adobe Marketo Engage] à [!DNL Adobe Marketo Qualifier] en ajoutant l’étape de flux **[!UICONTROL Envoyer à Marketo Qualifier]** à une campagne dynamique. Les représentants voient les prospects et l’activité qui les ont envoyés sur **[!UICONTROL Prospects]** > **[!UICONTROL Faits saillants marketing]**.

L’étape de flux fonctionne avec les deux types de campagnes intelligentes :

* **Les campagnes de déclenchement** envoient l’engagement au fur et à mesure, comme les ouvertures d’e-mail et les clics, les clics sur les liens, les remplissages de formulaires et les visites de pages web.
* **Les campagnes par lots** envoient les prospects admissibles à chaque exécution de la campagne.

Lorsqu’un prospect correspond aux critères de ciblage d’un workflow sortant, Marketo Qualifier le recommande à son propriétaire dans le CRM connecté. Le représentant propriétaire examine et approuve le prospect avant l’inscription et la sensibilisation. Les leads ne sont pas inscrits automatiquement.

Les points forts marketing sont disponibles dans toutes les régions de production : Amérique du Nord, EMEA et Australie.

## Avant de commencer {#before-you-begin}

Confirmez ces conditions préalables avant d’ajouter l’étape de flux :

* Un administrateur Marketo a activé **[!UICONTROL Envoyer à Marketo Qualifier]** pour votre instance Marketo Engage dans **[!UICONTROL Admin]**.
* Marketo Qualifier est [connecté à Salesforce ou Microsoft Dynamics 365](getting-started.md#connect-your-crm), de sorte que chaque prospect peut être associé à son propriétaire CRM.

>[!IMPORTANT]
>
>L’étape de flux **[!UICONTROL Envoyer à Marketo Qualifier]** ne nécessite pas de webhook, d’URL de point d’entrée ou d’informations d’identification d’API. Vous n’avez pas besoin d’accéder au Adobe Developer Console pour l’utiliser. Si l’étape de flux n’est pas disponible, contactez votre administrateur Marketo.

## Envoyer des leads avec une campagne intelligente {#send-leads-with-a-smart-campaign}

Utilisez une campagne dynamique existante ou créez-en une pour les prospects et les activités à envoyer.

1. Dans Marketo Engage, ouvrez une campagne intelligente ou sélectionnez **[!UICONTROL Activités marketing]** > **[!UICONTROL Nouveau]** > **[!UICONTROL Campagne intelligente]** pour en créer une.
1. Dans l’onglet **[!UICONTROL Liste dynamique]**, définissez les prospects admissibles.

   * Pour une campagne de déclencheurs, ajoutez des déclencheurs pour les activités que vous souhaitez envoyer, telles que **[!UICONTROL Page web des visites]**, **[!UICONTROL Lien des clics sur la page web]** ou **[!UICONTROL Lien des clics dans l’e-mail]**.
   * Pour une campagne par lots, ajoutez des filtres pour les prospects à envoyer.

1. Dans l’onglet **[!UICONTROL Flux]**, ajoutez l’étape de flux **[!UICONTROL Envoyer à Marketo Qualifier]**.
1. Activez la campagne de déclenchement ou exécutez ou planifiez la campagne par lots.
1. Dans Marketo Qualifier, ouvrez **[!UICONTROL Prospects]** > **[!UICONTROL Faits saillants marketing]** pour passer en revue les prospects et leur activité.

   L’activité indique comment un prospect est arrivé ; par exemple, **[!UICONTROL Ajouté depuis une campagne par lots]**.

Les leads qui correspondent aux critères de ciblage d&#39;un workflow sortant ne sont recommandés qu&#39;à leur propriétaire CRM. Pour consulter les recommandations, ouvrez **[!UICONTROL Tâches]** > **[!UICONTROL Suggestions d’agent]**. Voir [Obtenir des recommandations à partir des points forts marketing](outbound-workflows.md#automatically-enroll-prospects-from-marketing-highlights) et [des suggestions d’agent](tasks.md#agent-suggestions).

## Configurations webhook existantes {#existing-webhook-setups}

Les instructions suivantes décrivent la configuration précédente de webhook. Ils ne sont pas requis pour l’étape de flux **[!UICONTROL Envoyer à Marketo Qualifier]**. Si votre entreprise utilise déjà un webhook, contactez votre administrateur Marketo et Adobe avant de modifier cette configuration.

+++Instructions de configuration du Webhook

Ces instructions nécessitent l’accès à Adobe Developer Console et à **[!UICONTROL Admin]** dans Marketo Engage.

### Partie A : création d’informations d’identification d’API {#part-a-create-api-credentials}

Ces informations d’identification permettent à [!DNL Marketo] de s’authentifier en toute sécurité auprès de Marketo Qualifier.

Pour créer les informations d’identification :

1. Accédez à [Adobe Developer Console](https://developer.adobe.com/console/) et connectez-vous avec votre Adobe ID.
1. Sélectionnez **[!UICONTROL Créer un projet]** ou ouvrir un projet existant.
1. Pour renommer le projet, sélectionnez **[!UICONTROL Modifier le projet]**, saisissez un nom identifiable tel que `Marketo Qualifier Marketing Highlights`, puis sélectionnez **[!UICONTROL Enregistrer]**.
1. Sélectionnez **[!UICONTROL Ajouter une API]**, sélectionnez **[!UICONTROL API Experience Platform]**, puis **[!UICONTROL Suivant]**.
1. Choisissez **[!UICONTROL OAuth de serveur à serveur]** comme type d&#39;authentification, puis sélectionnez **[!UICONTROL Suivant]**.

   **[!UICONTROL OAuth de serveur à serveur]** permet à [!DNL Marketo] d&#39;appeler l&#39;API Marketo Qualifier directement depuis son serveur, sans nécessiter la connexion d&#39;une personne.

1. Saisissez un nom d’identification de 45 caractères ou moins, tel que `Marketo Qualifier Marketing Highlights Creds`.
1. Pour associer le profil de produit, sélectionnez-le, puis sélectionnez **[!UICONTROL Enregistrer l’API configurée]**.
1. Sous **[!UICONTROL Informations d’identification connectées]**, ouvrez les informations d’identification **[!UICONTROL OAuth de serveur à serveur]**. Sélectionnez **[!UICONTROL Récupérer le secret client]**, puis copiez les **[!UICONTROL ID client]** et **[!UICONTROL Secret client]**. Vous utilisez ces valeurs dans [Partie C](#part-c-configure-the-marketo-webhook).

>[!WARNING]
>
>Gardez le secret client privé. Traitez-le comme un mot de passe et ne l’envoyez pas par e-mail. Utilisez le canal sécurisé approuvé de votre organisation pour le partager avec la personne qui configure le webhook.

### Partie B : rassembler votre point d’entrée et vos identifiants {#part-b-gather-your-endpoint-and-identifiers}

Vous avez besoin de trois valeurs pour [Partie C](#part-c-configure-the-marketo-webhook) :

* **URL du point d’entrée** : adresse du webhook Marketo Qualifier pour votre région.
* **ID d’organisation IMS** : identifiant de votre organisation dans le système Adobe Identity Management (IMS), sous la forme `{ORG_ID}@AdobeOrg`.
* **Nom du sandbox** : nom de votre sandbox AEP tel qu’il apparaît dans l’URL de Marketo Qualifier (valeur `sname`) et non pas nom d’affichage affiché dans l’interface utilisateur. Utilisez la valeur d’URL en minuscules, par exemple `prod`, et non `Prod`.

| Région | URL du point d’entrée Webhook |
| --- | --- |
| Amérique du Nord | `https://5r6xakp9k3.execute-api.us-east-1.amazonaws.com/prod/external/marketo/signals` |
| EMEA | `https://pc72i8q1k3.execute-api.eu-west-1.amazonaws.com/prod/external/marketo/signals` |
| APAC / Australie | `https://5cxxxyqlai.execute-api.ap-southeast-2.amazonaws.com/prod/external/marketo/signals` |

{style="table-layout:auto"}

Si vous n’êtes pas sûr de votre région, de votre ID d’organisation IMS ou du nom du sandbox, votre contact Adobe peut les confirmer.

### Partie C : configuration du webhook Marketo {#part-c-configure-the-marketo-webhook}

Pour créer le webhook :

1. Dans [!DNL Marketo], sélectionnez **[!UICONTROL Admin]** > **[!UICONTROL Webhooks]**.
1. Sélectionnez **[!UICONTROL Nouveau Webhook]**.
1. Définissez **[!UICONTROL URL]** sur l’URL du point d’entrée pour votre région à partir de [Partie B](#part-b-gather-your-endpoint-and-identifiers).
1. Définissez le **[!UICONTROL type de requête]** sur `POST`.
1. Définissez **[!UICONTROL Encodage du jeton de requête]** sur `JSON`. Ce paramètre est obligatoire.
1. Collez le modèle de payload ci-dessous dans **[!UICONTROL Modèle]**. Utilisez le **[!UICONTROL jeton d’insertion]** de [!DNL Marketo] pour correspondre aux noms de champ de votre instance.

   >[!NOTE]
   >
   >Avec l’encodage JSON, n’entourez pas les jetons de chaîne de guillemets. [!DNL Marketo] les ajoute automatiquement.

   ```json
   {
     "leadId": {{lead.Id:default=0}},
     "email": {{lead.Email Address:default=}},
     "fullName": {{lead.Full Name:default=}},
     "company": {{company.Company Name:default=}},
     "title": {{lead.Job Title:default=}},
     "department": {{lead.Department:default=}},
     "country": {{lead.Country:default=}},
     "score": {{lead.Lead Score:default=0}},
     "rating": {{lead.Lead Rating:default=}},
     "leadStatus": {{lead.Lead Status:default=}},
     "leadSource": {{lead.Lead Source:default=}},
     "isCustomer": {{lead.Is Customer:default=false}},
     "industry": {{company.Industry:default=}},
     "annualRevenue": {{company.Annual Revenue:default=0}},
     "numEmployees": {{company.Num Employees:default=0}},
     "campaignId": {{campaign.id:default=0}},
     "campaignName": {{campaign.name:default=}},
     "programName": {{program.name:default=}},
     "occurredAt": {{system.dateTime:default=}},
     "munchkinId": {{system.munchkinId:default=}},
     "triggerName": {{trigger.Trigger Name:default=}},
     "crmId": {{lead.SFDC ID:default=}},
     "crmType": {{lead.SFDC Type:default=}},
     "crmOwnerEmail": {{lead.Lead Owner Email Address:default=}},
     "crmOwnerFirstName": {{lead.Lead Owner First Name:default=}},
     "crmOwnerLastName": {{lead.Lead Owner Last Name:default=}},
     "attributes": {
       "asset": {{trigger.Name:default=}},
       "link": {{trigger.Link:default=}},
       "subject": {{trigger.Subject:default=}},
       "webPage": {{trigger.Web Page:default=}},
       "category": {{trigger.Category:default=}},
       "details": {{trigger.Details:default=}},
       "sentBy": {{trigger.Sent By:default=}},
       "receivedBy": {{trigger.Received By:default=}},
       "referrer": {{trigger.Referrer:default=}},
       "searchEngine": {{trigger.Search Engine:default=}},
       "searchQuery": {{trigger.Search Query:default=}},
       "imDescription": {{lead.Last Interesting Moment Desc:default=}},
       "imType": {{lead.Last Interesting Moment Type:default=}},
       "imDate": {{lead.Last Interesting Moment Date:default=}},
       "imSource": {{lead.Last Interesting Moment Source:default=}},
       "chatAgentName": {{trigger.Agent Name:default=}},
       "chatAgentEmail": {{trigger.Agent Email:default=}},
       "chatConversationStatus": {{trigger.Conversation Status:default=}},
       "chatConversationSummary": {{trigger.Conversation Summary:default=}},
       "chatGoalName": {{trigger.Goal name:default=}},
       "chatMeetingStatus": {{trigger.meeting status:default=}},
       "chatScheduledFor": {{trigger.Scheduled For:default=}},
       "chatDocumentName": {{trigger.Document Name:default=}},
       "chatDocumentUrl": {{trigger.Document URL:default=}},
       "chatPageUrl": {{trigger.Page URL:default=}}
     }
   }
   ```

1. Sélectionnez **[!UICONTROL Actions Webhook]** > **[!UICONTROL Définir l’en-tête personnalisé]**, puis ajoutez les en-têtes suivants, à l’aide des valeurs des [parties A](#part-a-create-api-credentials) et [parties B](#part-b-gather-your-endpoint-and-identifiers) :

   | Header | Valeur |
   | --- | --- |
   | `Content-Type` | `application/json` |
   | `x-client-id` | Votre identifiant client |
   | `x-client-secret` | Votre Secret Client |
   | `x-gw-ims-org-id` | Votre identifiant imsOrg |
   | `x-sandbox-name` | Nom de votre sandbox |

   {style="table-layout:auto"}

1. Sélectionnez **[!UICONTROL Enregistrer]**.

### Partie D : ajout du webhook à un déclencheur de campagne intelligente {#part-d-add-the-webhook-to-a-trigger-smart-campaign}

Ajoutez une étape de flux **[!UICONTROL Appeler le Webhook]** à une campagne intelligente de déclenchement, existante ou nouvelle. La liste dynamique se déclenche sur cette campagne et détermine les activités à envoyer à Marketo Qualifier.

Pour ajouter le webhook :

1. Ouvrez une campagne intelligente de déclencheur existante ou créez-en une (**[!UICONTROL Activités marketing]** > **[!UICONTROL Nouveau]** > **[!UICONTROL Campagne intelligente]**).
1. Dans l’onglet **[!UICONTROL Liste dynamique]**, ajoutez le ou les déclencheurs des activités que vous souhaitez envoyer, par exemple **[!UICONTROL Lien des clics dans l’e-mail]**, **[!UICONTROL Remplissage du formulaire]** ou **[!UICONTROL Page web des visites]**.
1. Dans l’onglet **[!UICONTROL Flux]**, ajoutez une étape **[!UICONTROL Appeler Webhook]** et sélectionnez le webhook que vous avez créé dans [Partie C](#part-c-configure-the-marketo-webhook).
1. Activez la campagne intelligente.

L’activité de cette campagne intelligente se propage désormais dans Marketo Qualifier. Les représentants voient et filtrent cette activité sur **[!UICONTROL Prospects]** > **[!UICONTROL Faits saillants marketing]**.

+++

>[!MORELIKETHIS]
>
>* [Gérer les intégrations](integrations.md)
>* [Prospects](prospects.md)
>* [Commencer](getting-started.md)
