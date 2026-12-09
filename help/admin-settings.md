---
title: Paramètres d’administration
description: Découvrez comment gérer les champs CRM, la synchronisation des activités, le processus de désinscription aux e-mails et d'autres paramètres d'administration [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: Admin
internal-label: Administration
autotag-review: '2026-10-08T17:58:28.029Z'
TQID: 'https://experienceleague.adobe.com/2eccZWj1XY7qP20n6GcnBe6PZwNkp0ALhZfOhljwZF8'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
  - id: ace0d1fc-8e69-4e6a-a442-37fc40985eea
    internal-label: Account Qualification Agent
subfeature_v2:
  - id: bdb3c167-3513-52b9-948f-cab8397ca360
    internal-label: Knowledge center
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d869dc2cd17714a4ce23c39c625cb70dbbe00036
workflow-type: tm+mt
source-wordcount: '1565'
ht-degree: 0%
---

# Paramètres d’administration

Utilisez les **[!UICONTROL paramètres d’administration]** pour configurer les intégrations CRM, gérer le Centre de connaissances et configurer le processus d’opt-out aux e-mails.

Pour ouvrir la page d’administration, sélectionnez **[!UICONTROL Administration]** > **[!UICONTROL Paramètres d’administration]** dans le volet de navigation de gauche.

![Page de destination des paramètres d’administration affichant le CRM Salesforce connecté et le mappage des champs](assets/admin-settings-default.png){width="800" zoomable="yes"}

[!DNL Adobe Marketo Qualifier] Il se connecte à Salesforce ou Microsoft Dynamics 365. La connexion donne au Account Qualification Agent (AQA) une vue cohérente des prospects, comptes, contacts, activités et propriétaires. Marketo Qualifier peut également écrire des activités de sensibilisation et un statut d’opt-out dans le CRM et synchroniser les activités de sensibilisation avec Marketo.

Pour configurer les connexions CRM, le mappage des champs et la synchronisation des activités, accédez à **[!UICONTROL Administration]** > **[!UICONTROL Paramètres d’administration]** > **[!UICONTROL Connexions CRM]**. Les utilisateurs standard peuvent utiliser les données et les filtres CRM configurés, mais ne peuvent pas modifier ces paramètres. Pour connecter un CRM pour la première fois, consultez [Prise en main](getting-started.md#connect-your-crm).

>[!IMPORTANT]
>
>L&#39;accès aux **[!UICONTROL paramètres d&#39;administration]** nécessite l&#39;appartenance aux groupes d&#39;utilisateurs `Marketo Qualifier` et `Marketo Qualifier Admins`.

## CRM MCP et le plug-in intégré

Marketo Qualifier fonctionne avec votre CRM des manières suivantes :

* **Requêtes MCP CRM** : les requêtes Account Qualification Agent interrogent les données CRM actives afin que les réponses et les informations reflètent l’état actuel de vos enregistrements.
* **Plug-in incorporé** : le plug-in CRM affiche des informations [!DNL Marketo Sales Insights] (MSI) et des données agentiques dans votre CRM. Utilisez le plug-in pour ajouter un prospect à [!DNL Marketo Qualifier]. Pour l’installation et la configuration des actions Salesforce, consultez [Configuration du plug-in CRM](crm-plugin-setup.md).
* **Synchronisation des activités** : lorsqu’un administrateur active **[!UICONTROL Synchronisation des activités]**, les activités d’extension sont synchronisées avec le CRM et Marketo.

### Hiérarchiser les prospects dans le plug-in CRM

Le plug-in CRM fournit une page d’accueil par défaut où les représentants peuvent hiérarchiser les prospects sans quitter le CRM. Les onglets disponibles organisent le travail par source et par intention :

* **[!UICONTROL Meilleurs paris]** : recommandations de leads prêtes à l’action.
* **[!UICONTROL Ma liste de surveillance]**—Leads que vous suivez.
* **[!UICONTROL Activité Web]** : visites récentes de sites par des prospects connus.
* **[!UICONTROL Activité Web anonyme]**—Visites de visiteurs non identifiés.
* **[!UICONTROL Mon e-mail]** : engagement par e-mail associé à vos prospects.
* **[!UICONTROL Webinaire]** : inscription au webinaire et activité de participation.

Chaque lead peut inclure un aperçu d’e-mail [!DNL Marketo], un lien vers les détails du lead et des recherches sur LinkedIn. Les onglets et les données auxquels vous pouvez accéder dépendent de la configuration de votre plug-in CRM.

## Étendue de l’accès CRM

Marketo Qualifier lit les utilisateurs, les contacts, les mappages des propriétaires, les prospects, les comptes, les opportunités et les activités à partir du CRM. Il écrit uniquement les activités de sensibilisation consignées et le statut d’opt-out dans le CRM, et synchronise les activités de sensibilisation avec Marketo. Votre administrateur CRM prépare l’accès à l’API dans Salesforce ou Dynamics. Un administrateur Marketo Qualifier se connecte ensuite au CRM, mappe les champs entrants et choisit de synchroniser ou non les activités.

>[!NOTE]
>
>Les étapes d’identification de la section [Prise en main](getting-started.md#connect-your-crm) décrivent l’accès en lecture aux objets CRM. Pour accorder l’accès en écriture correspondant requis par votre configuration CRM, contactez votre administrateur CRM si vous activez la synchronisation des activités ou l’écriture différée d’opt-out.

## Mappage des champs CRM (mapping entrant)

Une fois le CRM connecté, sélectionnez **[!UICONTROL Gérer]** pour la connexion et ouvrez le **[!UICONTROL mappage entrant]**. Le mappage entrant contrôle les champs CRM que Marketo Qualifier extrait dans l’application.

1. Sélectionnez **[!UICONTROL Ajouter une section]**.
1. Saisissez un nom et une description de section.
1. Sélectionnez un type d’entité. Le système sélectionne **[!UICONTROL Prospects]** par défaut. **[!UICONTROL Contacts]**, **[!UICONTROL Comptes]** et **[!UICONTROL Opportunités]** sont également disponibles.
1. Pour importer des champs CRM, sélectionnez les champs.

   Chaque ligne de champ affiche son **[!UICONTROL nom d&#39;affichage]**, son **[!UICONTROL nom de champ]** et son **[!UICONTROL type de données]**.

1. Activez **[!UICONTROL Filtrable]** pour chaque champ de prospect, contact, compte ou opportunité que vous souhaitez rendre disponible en tant que filtre sur la liste **[!UICONTROL Prospects]** et dans le [ciblage des workflows sortants](outbound-workflows.md#step-2-configure-targeting-filters).

   Les types pris en charge comprennent les champs liés à un autre enregistrement CRM : Propriétaire, Campagne ou Compte parent, ou les champs numériques, tels que Non. des employés. Un champ peut être filtré si son type de données prend en charge le filtrage ou s’il est déjà utilisé dans une autre section.

1. Prévisualiser la section et sélectionner **[!UICONTROL Ajouter]**.

Les champs mappés apparaissent dans les zones correspondantes de Marketo Qualifier :

* Les champs de prospect apparaissent dans l’onglet **[!UICONTROL Personne]**.
* Les champs de contact mappés peuvent être affichés sous forme de colonnes dans la liste **[!UICONTROL Leads]**. Les champs de compte et de contact filtrables sont également disponibles en tant que filtres de leads, avec la même configuration que la liste **[!UICONTROL Contacts]**.
* Les champs Compte apparaissent dans l’onglet **[!UICONTROL Compte]**. Dans une section avec le type d&#39;entité **[!UICONTROL Comptes]**, filtrez les champs afin que les représentants puissent filtrer les contacts en fonction des attributs de leur compte associé, tels que le secteur, la région ou le type de compte.
* Les champs d’opportunité apparaissent dans la section **[!UICONTROL Opportunité de compte]**. Les champs d’opportunité filtrables apparaissent également comme leurs propres colonnes dans **[!UICONTROL Mes contacts d’opportunité]**, avec des libellés tels que **[!UICONTROL Étape (opportunité)]** pour les distinguer des champs de contact.

Les champs liés à un autre enregistrement CRM affichent le nom de l’enregistrement lié dans les listes de prospects, sur les pages de prospects et dans les jetons de personnalisation d’e-mail.

Le filtrage des champs de compte est disponible pour Salesforce et Microsoft Dynamics 365. Les représentants peuvent combiner des champs filtrables de compte, de contact et d&#39;opportunité pour rechercher des contacts et définir des critères de ciblage de workflow sortant.

## Configuration de la synchronisation des activités (mapping sortant)

La synchronisation des activités écrit les activités e-mail et le suivi des ventes des workflows sortants à la personne correspondante dans [!DNL Marketo Engage]. Outre le suivi de l’engagement par e-mail, il enregistre **[!UICONTROL Réunion de vente réservée]**, **[!UICONTROL Activité LinkedIn de vente]** et **[!UICONTROL Appel téléphonique de vente]** lorsque les représentants effectuent ces tâches.

Les activités comprennent le nom du workflow sortant, le représentant et les détails de la réunion ou de la tâche. Les marketeurs peuvent les utiliser dans les listes dynamiques, les campagnes, la notation et les rapports. Ils sont enregistrés automatiquement en arrière-plan et sont disponibles en Amérique du Nord, dans la zone EMEA et en Australie. Pour obtenir des détails sur les activités et un exemple de liste dynamique, consultez [Configurer la synchronisation des activités](integrations.md#configure-activity-sync-outbound-mapping).

1. Dans **[!UICONTROL Connexions CRM]**, sélectionnez **[!UICONTROL Gérer]** pour le CRM connecté.
1. Ouvrez **[!UICONTROL Mappage sortant]**.
1. Activez **[!UICONTROL La synchronisation des activités]** pour resynchroniser les activités de sensibilisation de Marketo Qualifier avec le CRM et Marketo.

Lorsque la synchronisation des activités est désactivée, Marketo Qualifier continue à utiliser les données CRM entrantes, mais ne synchronise pas les activités de sensibilisation avec votre CRM ou votre Marketo.

## Configuration des règles de synchronisation CRM

Marketo Qualifier peut automatiquement renvoyer les mises à jour de statut des prospects à Salesforce et Microsoft Dynamics lorsqu’un prospect se déplace dans un workflow sortant, de sorte que les représentants ne mettent plus à jour le CRM manuellement.

### À quoi servent les règles de synchronisation CRM

Une mise à jour peut cibler l’enregistrement **[!UICONTROL Lead]**, **[!UICONTROL Contact]**, **[!UICONTROL Compte]** ou **[!UICONTROL Opportunité]**, et pas seulement le prospect.

Les mises à jour se déclenchent à ces moments de workflow sortant :

* Ajouté à un workflow, répondu ou réunion réservée
* Supprimé par un représentant ou workflow terminé sans réponse
* Opt-out ou e-mail bounce

Les valeurs de champ peuvent être personnalisées avec des jetons dynamiques afin que la mise à jour du CRM reflète le parcours réel du prospect plutôt qu’une valeur statique. Les jetons fournissent des détails tels que le nom du représentant, le nom du workflow sortant, ainsi que la date et l’heure de la réunion.

Seules les valeurs compatibles avec le CRM sont écrites, un champ en échec ne bloque pas les autres, et les problèmes temporaires réessayent automatiquement. Chaque mise à jour est suivie afin que vous puissiez voir ce qui a été synchronisé et ce qui requiert une attention particulière.

### Configurer des règles de synchronisation CRM

Pour configurer des règles de synchronisation CRM :

1. Dans le volet de navigation de gauche, développez **[!UICONTROL Administration]** et sélectionnez **[!UICONTROL Paramètres administrateur]** > **[!UICONTROL Connexions CRM]**.
1. Sélectionnez **[!UICONTROL Gérer]** pour le CRM connecté, puis sélectionnez **[!UICONTROL Règles de synchronisation]**.
1. Sélectionnez l’entité et les champs CRM cibles, mappez-les aux moments du workflow ci-dessus, puis activez le bouton (bascule).

Une fois les règles de synchronisation CRM configurées, les équipes commerciales bénéficient d’un statut précis et à jour pour les prospects, les contacts, les comptes et les opportunités, ce qui réduit le décalage des données et le travail manuel.

## Créer un guide pratique pour le centre de connaissances {#knowledge-center}

Le **[!UICONTROL Centre de connaissances]** donne au Account Qualification Agent (AQA) accès à vos documents de vente. Marketo Qualifier utilise ces ressources pour générer des recherches, des informations sur les qualifications et des informations qui reflètent les ventes de votre entreprise. Seuls les administrateurs peuvent créer et gérer le playbook.

![Centre De Connaissances](assets/knowledge-center.png){width="800" zoomable="yes"}

1. Dans le volet de navigation de gauche, développez **[!UICONTROL Administration]**, sélectionnez **[!UICONTROL Paramètres d’administration]**, puis **[!UICONTROL Centre de connaissances]**.
1. Définissez les paramètres **[!UICONTROL Nom de la société]** et **[!UICONTROL URL de la société]** que Marketo Qualifier utilise pour rechercher votre société et rédiger des e-mails.
1. Chargez des pièces de théâtre commerciales, des profils client idéaux, des guides de positionnement et d’autres documents promotionnels au format PDF, PPTX ou DOCX.
1. Sélectionnez **[!UICONTROL Créer Un Playbook]**.

La page affiche le statut du playbook le plus récemment créé et fournit l’action suivante une fois le contenu chargé. Pour récupérer le dernier statut après une version, sélectionnez **[!UICONTROL Actualiser]**.

Chaque document chargé affiche également son statut de traitement, tel que **[!UICONTROL Prêt]**, et la date de sa dernière mise à jour.

>[!NOTE]
>
>Le traitement d’un playbook peut prendre jusqu’à 24 heures.

Lorsque le manuel est prêt, les représentants peuvent l’utiliser à deux endroits :

* **Invites d’e-mails sortants** : dans une invite de point de contact, nommez le document et décrivez le contexte à utiliser. Par exemple, saisissez `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`. Voir [Configurer les points de contact](outbound-workflows.md#step-3-generate-and-review-touchpoints).
* **Conversation IA** : dans votre question, reportez-vous au Centre de connaissances. Par exemple, saisissez `From the Knowledge Center, help me position the security solution for ABC Corp before tomorrow's call`. Voir la conversation [AI](ai-assistant.md).

Dans les deux cas, le contenu généré reflète le message de votre playbook plutôt que la recherche générique.

## Configuration du processus d’opt-out global des e-mails

1. Dans le volet de navigation de gauche, développez **[!UICONTROL Administration]** et sélectionnez **[!UICONTROL Paramètres d’administration]**.
1. Sélectionnez **[!UICONTROL Paramètres d’e-mail]** sous **[!UICONTROL Conformité]**.
1. Pour ajouter un pied de page de désabonnement aux e-mails sortants, activez **[!UICONTROL Inclure un lien de désinscription dans chaque e-mail]**.
1. Dans **[!UICONTROL le modèle de message d&#39;opt-out]**, saisissez le texte du pied de page. Incluez le jeton `{opt_out_link}` où apparaît le lien de désabonnement.

Les paramètres sont enregistrés automatiquement.

Lorsqu’un prospect sélectionne le lien, Marketo Qualifier cesse d’envoyer des e-mails à ce prospect et synchronise le statut de désinscription sur le CRM connecté. Marketo Qualifier reconnaît les demandes d’opt-out dans la réponse par e-mail d’un prospect, telles que « veuillez arrêter de m’envoyer un e-mail » ou « désabonner », et marque le prospect comme désabonné. Le même statut et le même badge **[!UICONTROL Opt-out]** s’appliquent, et aucun autre point de contact n’est envoyé. Aucune configuration supplémentaire n’est nécessaire. Les réponses qui ne demandent pas clairement à arrêter, comme « pas maintenant », ne sont pas traitées comme des opt-outs. Voir [Demandes d’opposition dans les réponses](outbound-workflows.md#opt-out-requests-in-replies).

## Référence : exemples de paramètres d’API

Votre équipe CRM peut utiliser ces exemples pour confirmer que l’accès en lecture renvoie les champs de prospect attendus.

### Exemple OData Dynamics

```text
$select=fullname,_ownerid_value,leadid,emailaddress1,jobtitle,statuscode,createdon,modifiedon,statecode
$filter=_ownerid_value eq '<crmUserId>' [AND additional filters]
$expand=Lead_ActivityPointers(...),parentaccountid(...)
$orderby=modifiedon desc
```

### Exemple SOQL Salesforce

```sql
SELECT Id, Salutation, FirstName, LastName, Name, Title, Company, Email,
  LeadSource, Status, OwnerId, LastModifiedDate, LastActivityDate, CreatedDate,
  (SELECT Id, Subject, ActivityDate, Status FROM Tasks ORDER BY ActivityDate DESC LIMIT 1),
  (SELECT Id, Subject, ActivityDateTime FROM Events ORDER BY ActivityDateTime DESC LIMIT 1)
FROM Lead
WHERE OwnerId = '<crmUserId>' AND IsDeleted = false
ORDER BY LastModifiedDate DESC
```

>[!MORELIKETHIS]
>
>* [Commencer](getting-started.md)
>* [Prospects](prospects.md)
