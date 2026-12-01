---
title: Gestion des intégrations
description: Découvrez comment connecter Outlook, gérer les connexions CRM, mapper les champs entrants, synchroniser les activités et configurer le processus de désinscription globale aux e-mails dans Adobe Marketo Qualifier.
feature: Agentic AI, Sales Insights, Account Journeys
role: User, Admin
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da701e37-3227-4187-b68a-914277252a79
    internal-label: Integrations
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
subfeature_v2:
  - id: d2fe5f36-5653-5902-937c-9d3026104284
    internal-label: CRM integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: f8c7c9fa4c2f55360bf4521a3dc6b901af985ac0
workflow-type: tm+mt
source-wordcount: '1770'
ht-degree: 0%
---

# Intégrations

Connectez Outlook pour envoyer des e-mails, reconnaître les réponses des prospects et planifier des réunions. Pour mettre les prospects, contacts, comptes, opportunités, activités et propriétaires à la disposition de Account Qualification Agent (AQA) et des workflows sortants, vous pouvez également connecter Adobe Marketo Qualifier à Salesforce ou Microsoft Dynamics 365. Marketo Qualifier lit les données CRM, peut écrire les activités de sensibilisation et le statut de désinscription dans le CRM et peut synchroniser les activités de sensibilisation avec Marketo. Il ne modifie pas les enregistrements CRM d’une autre manière.

Cet article explique comment connecter Outlook, gérer une connexion CRM, mapper des champs, synchroniser des activités et configurer le processus de désinscription aux e-mails. Pour connecter un CRM pour la première fois, consultez [Prise en main](getting-started.md#connect-your-crm).

Pour rendre les informations et les actions de Marketo Qualifier disponibles dans Salesforce ou Microsoft Dynamics 365, consultez [Configuration du plug-in CRM](crm-plugin-setup.md).

>[!IMPORTANT]
>
>La connexion Outlook est établie par représentant. Les paramètres CRM et de conformité décrits plus loin dans cet article s’appliquent à l’ensemble de l’organisation. Pour accéder à ces paramètres à l’échelle de l’organisation, vous devez appartenir aux groupes d’utilisateurs `Marketo Qualifier` et `Marketo Qualifier Admins`. Les utilisateurs standard peuvent utiliser les données et les filtres CRM configurés, mais ne peuvent pas modifier les paramètres.

## Connecter Outlook

Chaque représentant connecte son propre compte Outlook :

1. Sélectionnez **[!UICONTROL Connecter Outlook]**.
1. Connectez-vous avec votre compte Microsoft.
1. Examinez et approuvez l’accès demandé.

La connexion permet à Marketo Qualifier d’envoyer des messages depuis votre boîte aux lettres, de reconnaître le moment où un prospect répond et de planifier des réunions dans votre calendrier.

Lorsque vous vous connectez, vous approuvez l’accès qui permet à Marketo Qualifier de :

* Reconnaître les réponses des prospects.
* Créer et envoyer un e-mail en votre nom.
* Utilisez votre calendrier pour planifier des réunions.
* Lisez le fuseau horaire et les heures de travail de votre boîte aux lettres pour la planification.
* Restez connecté automatiquement afin que ces fonctionnalités continuent à fonctionner sans que vous ayez à vous reconnecter.

### Validations Outlook (si nécessaire)

Par défaut, aucune action de l’administrateur n’est requise. Chaque représentant approuve l&#39;accès pour lui-même lorsqu&#39;il se connecte à Outlook.

Si votre organisation a désactivé le consentement des utilisateurs pour les applications tierces dans Microsoft 365 ou Microsoft Entra, un administrateur Microsoft 365 ou Entra doit approuver Marketo Qualifier une seule fois pour l’ensemble de l’organisation. L&#39;administrateur termine cette approbation avant que les représentants ne connectent leurs comptes Outlook. Après l’approbation à l’échelle de l’organisation, chaque représentant peut connecter son compte.

### Gestion des données de boîte aux lettres par Marketo Qualifier

Marketo Qualifier lit uniquement les réponses aux e-mails qu’il a envoyés, et non le reste de votre boîte de réception. Il ne stocke pas les pièces jointes ou les e-mails entrants en dehors d’un engagement actif. Les informations d’identification de connexion stockées sont chiffrées.

## Ouvrir les paramètres CRM

Dans le volet de navigation de gauche, développez **[!UICONTROL Administration]** et sélectionnez **[!UICONTROL Paramètres d’administration]**. Les paramètres sont organisés en deux groupes :

| Groupe | Éléments |
| --- | --- |
| **[!UICONTROL Intégrations]** | **[!UICONTROL Connexions CRM]**, **[!UICONTROL Centre de connaissances]** |
| **[!UICONTROL Conformité]** | **[!UICONTROL Paramètres d’e-mail]** |

Pour le centre de connaissances, consultez [Créer un guide pratique du centre de connaissances](admin-settings.md#knowledge-center).

## Gestion des connexions CRM

Sélectionnez **[!UICONTROL Connexions CRM]**. La page contient des cartes pour **[!UICONTROL Salesforce]** et **[!UICONTROL Microsoft]** (Microsoft Dynamics 365). Chaque carte présente l’un des statuts suivants :

| Statut | Signification |
| --- | --- |
| **[!UICONTROL Connecté]** | La connexion est active et authentifiée. |
| **[!UICONTROL Inactif]** | Aucune connexion n&#39;est configurée pour ce CRM. |
| **[!UICONTROL Autorisations requises]** | La connexion est authentifiée, mais les portées requises sont manquantes. La carte répertorie les portées manquantes. |

>[!NOTE]
>
>Un seul CRM peut être actif à la fois. Lorsqu’un CRM est connecté, l’autre carte est désactivée. Déconnectez le CRM actif avant d’en connecter un autre.

Une carte non configurée affiche **[!UICONTROL Connexion]**. Une carte configurée affiche **[!UICONTROL Gérer]** et un menu **[!UICONTROL Plus]** avec **[!UICONTROL Modifier la configuration]** et **[!UICONTROL Déconnecter]**.

### Connexion ou modification d’une connexion

1. Pour créer une connexion, sélectionnez **[!UICONTROL Connexion]** sur la carte CRM. Pour mettre à jour une connexion existante, sélectionnez **[!UICONTROL Plus]** > **[!UICONTROL Modifier la configuration]**.
1. Saisissez les informations d’identification de votre administrateur CRM.

   >[!BEGINTABS]

   >[!TAB Salesforce]

   Saisissez l’**[!UICONTROL ID client (clé du client)]**, l’**[!UICONTROL URL de l’instance]** et le **[!UICONTROL secret client]**. Utilisez le formulaire d&#39;URL d&#39;instance canonique `https://{{mydomain}}.my.salesforce.com`.

   ![Informations d’identification Salesforce](assets/crm-salesforce-config.png){width="800" zoomable="yes"}

   >[!TAB Microsoft Dynamics]

   Saisissez l’**[!UICONTROL ID client (clé du client)]**, l’**[!UICONTROL ID client]**, l’**[!UICONTROL URL de l’instance Microsoft Dynamics]** et le **[!UICONTROL secret client]**. Utilisez le formulaire d&#39;URL d&#39;instance canonique `https://{{mydomain}}.crm.dynamics.com`.

   >[!ENDTABS]

1. Sélectionnez **[!UICONTROL Connexion]** (ou **[!UICONTROL Enregistrer]** lors de la modification).

Si Marketo Qualifier rejette les informations d’identification, il identifie la cause, telles que des informations d’identification non valides ou expirées, des autorisations manquantes ou un client Dynamics non reconnu. Corrigez la valeur et réessayez.

>[!IMPORTANT]
>
>N’envoyez pas de secrets clients par e-mail. Utilisez le canal sécurisé approuvé de votre organisation pour partager des informations d’identification avec toute personne qui les saisit dans Marketo Qualifier.

### Déconnecter une connexion

1. Sur la carte CRM connectée, sélectionnez **[!UICONTROL Plus]** > **[!UICONTROL Déconnecter]**.
1. Vérifiez l’avertissement. Pour confirmer, sélectionnez **[!UICONTROL Déconnecter]**.

>[!WARNING]
>
>Lorsque vous déconnectez un CRM, les workflows sortants sont suspendus pour tous les prospects de votre organisation et aucun nouveau prospect ne se synchronise à partir de votre CRM jusqu’à ce que vous vous reconnectiez.

## Mappage des champs CRM (mapping entrant) {#map-crm-fields-inbound-mapping}

Le mappage entrant contrôle les champs CRM que Marketo Qualifier importe et où ils apparaissent. Les champs sont regroupés en sections, chaque section appartenant à un type d&#39;entité.

![Mappage entrant](assets/crm-conn-salesforce.png){width="800" zoomable="yes"}

1. Sur la carte CRM connectée, sélectionnez **[!UICONTROL Gérer]**.
1. Dans l’onglet **[!UICONTROL Mappage entrant]**, sélectionnez **[!UICONTROL Ajouter une section]**.

   ![Ajouter une section](assets/crm-add-section.png){width="800" zoomable="yes"}

1. À l’étape **Sélectionner la section**, choisissez le type d’entité, puis sélectionnez **[!UICONTROL Suivant]** :

   | Entité | Où ses champs apparaissent |
   | --- | --- |
   | **[!UICONTROL Prospects]** | L’onglet **[!UICONTROL Personne]** d’un prospect. |
   | **[!UICONTROL Contacts]** | Enregistrement du contact. Les champs de contact mappés peuvent également être affichés sous forme de colonnes dans la liste **[!UICONTROL Leads]**. |
   | **[!UICONTROL Comptes]** | L’onglet **[!UICONTROL Compte]**. Voir [Comptes](accounts.md). |
   | **[!UICONTROL Opportunités]** | Détails de l’opportunité du compte. |

1. Saisissez un **[!UICONTROL nom de section]** et une **[!UICONTROL description]** facultative. Sélectionnez ensuite **[!UICONTROL Suivant]**.
1. À l’étape **[!UICONTROL Ajouter un champ]**, pour importer des champs CRM, recherchez et sélectionnez-les. Ensuite, pour continuer, sélectionnez **[!UICONTROL Suivant]**. Chaque champ affiche son **[!UICONTROL nom d&#39;affichage]**, son **[!UICONTROL nom de champ]** et son **[!UICONTROL type de données]**.
1. Pour les sections **[!UICONTROL Prospects]**, **[!UICONTROL Contacts]**, **[!UICONTROL Comptes]** et **[!UICONTROL Opportunités]**, activez **[!UICONTROL Filtrable]** pour chaque champ dont les représentants ont besoin sur la liste [Prospects](prospects.md#filter-and-find-prospects) ou dans [le ciblage des workflows sortants](outbound-workflows.md#step-2-configure-targeting-filters).

   Les types pris en charge incluent les champs liés à un autre enregistrement CRM, tels que Propriétaire, Créé par, Campagne ou Compte parent, ainsi que les champs numériques, tels que Non. des employés. Un champ ne peut pas être filtré si son type de données ne prend pas en charge le filtrage ou s’il est déjà utilisé dans une autre section.

   Les champs de compte filtrables permettent aux représentants de filtrer les contacts en fonction des attributs de leur compte associé, tels que le secteur, la région ou le type de compte. Ils peuvent combiner des filtres de compte, de contact et d’opportunité pour définir les contacts éligibles à un workflow sortant. Le filtrage des champs de compte est disponible pour Salesforce et Microsoft Dynamics 365.

   Les champs de compte et de contact filtrables sont également disponibles dans la liste **[!UICONTROL Leads]**. Les représentants peuvent combiner ces champs avec des filtres de prospect pour rechercher des prospects en fonction des détails de leur contact et compte lié. Les mêmes mappages de champs prennent en charge les listes de prospects et de contacts.

   Dans **[!UICONTROL Mes contacts d’opportunité]**, les champs d’opportunité filtrables apparaissent sous la forme de colonnes distinctes avec des libellés tels que **[!UICONTROL Étape (opportunité)]**. Le suffixe distingue les attributs d’opportunité des champs du contact associé.

1. À l’étape **[!UICONTROL Aperçu]**, confirmez votre sélection et sélectionnez **[!UICONTROL Ajouter]**.

Les champs liés à un autre enregistrement CRM affichent le nom de l’enregistrement lié dans les listes de prospects, sur les pages de prospects et dans les jetons de personnalisation CRM dans les e-mails.

Pour modifier une section ultérieurement, sélectionnez **[!UICONTROL Modifier]** sur la vignette de section. Pour supprimer une section, sélectionnez **[!UICONTROL Supprimer]** sur la vignette de section. Pour supprimer un champ individuel, sélectionnez l’action de suppression dans la ligne de champ. Confirmez chaque suppression.

## Configuration de la synchronisation des activités (mapping sortant) {#configure-activity-sync-outbound-mapping}

La synchronisation des activités écrit les activités de sensibilisation Marketo Qualifier dans votre CRM et [!DNL Marketo Engage]. Les activités E-mail envoyé, ouvert, sur lesquelles l’utilisateur a cliqué et a répondu incluent le nom du workflow sortant. Les réunions réservées, LinkedInMails et les appels téléphoniques des workflows sortants sont également enregistrés dans le **[!UICONTROL journal d’activité]** de la personne correspondante dans Marketo Engage :

| Activité | Quand est-ce enregistré ? |
| --- | --- |
| **[!UICONTROL Réunion Commerciale Réservée]** | Un prospect réserve une réunion via le lien de réservation d’un représentant. |
| **[!UICONTROL Activité LinkedIn de vente]** | Un représentant marque une tâche LinkedIn InMail comme terminée. |
| **[!UICONTROL Appel téléphonique commercial]** | Un représentant marque une tâche d’appel téléphonique terminée. |

Ces activités de vente incluent le nom du workflow sortant, le représentant et des détails tels que l’heure de la réunion, le contenu InMail ou les notes d’appel. Ils sont enregistrés automatiquement en arrière-plan, sans aucune action supplémentaire pour les représentants, et sont disponibles dans toutes les régions de production : Amérique du Nord, EMEA et Australie.

Les marketeurs peuvent utiliser les activités dans les déclencheurs et filtres de liste dynamique, les campagnes, la notation et les rapports. Par exemple, utilisez le filtre **[!UICONTROL Réunion de vente réservée]** pour rechercher les personnes qui ont réservé une réunion de vente à partir d&#39;un workflow sortant spécifique au cours des 30 derniers jours. Les activités de réunion comportent également un déclencheur **[!UICONTROL Réunion de vente de livres]** et un filtre **[!UICONTROL Réunion de vente non réservée]**.

Pour configurer la synchronisation des activités :

1. Sur la carte CRM connectée, sélectionnez **[!UICONTROL Gérer]**.
1. Ouvrez l’onglet **[!UICONTROL Mappage sortant]**.
1. Activer la **[!UICONTROL synchronisation des activités]**. Le paramètre est enregistré immédiatement.

Lorsque la synchronisation des activités est désactivée, Marketo Qualifier continue à utiliser les données CRM entrantes, mais ne synchronise pas les activités de sensibilisation au CRM ou à Marketo.

>[!NOTE]
>
>La synchronisation des activités nécessite un accès en écriture dans votre CRM. Si l’autorisation requise est manquante, le commutateur est désactivé et Marketo Qualifier vous invite à contacter votre administrateur. Pour octroyer l’accès en écriture aux activités, contactez votre administrateur CRM.

## Configurer les points forts marketing {#turn-on-marketo-engagement-filtering}

Les points forts marketing permettent aux représentants de trouver et de classer les prospects par engagement [!DNL Marketo] en direct, tel que les ouvertures d’e-mail et les clics. Voir [Filtrer par points forts marketing](prospects.md#filter-by-marketing-highlights).

Ajoutez l’étape de flux **[!UICONTROL Envoyer à Marketo Qualifier]** à un déclencheur ou à une campagne intelligente par lots dans [!DNL Marketo Engage] pour envoyer des leads qualifiés, sans webhook ni informations d’identification d’API à configurer. Voir [Configurer les points forts marketing](marketing-highlights-setup.md) pour connaître les conditions préalables et les étapes.

Les points forts marketing sont disponibles dans toutes les régions de production : Amérique du Nord, EMEA et Australie.

## Configuration du processus d’opt-out global des e-mails {#configure-global-email-opt-out}

Le paramètre d’opt-out ajoute un pied de page de désabonnement à chaque e-mail sortant. Les utilisateurs standard ne peuvent pas la désactiver pour un e-mail individuel.

1. Dans le volet de navigation de gauche, développez **[!UICONTROL Administration]** et sélectionnez **[!UICONTROL Paramètres d’administration]**.
1. Sélectionnez **[!UICONTROL Paramètres d’e-mail]** sous **[!UICONTROL Conformité]**.
1. Activer **[!UICONTROL Inclure le lien d&#39;opt-out dans chaque e-mail]**.
1. Dans **[!UICONTROL le modèle de message d&#39;opt-out]**, saisissez le texte du pied de page. Incluez le jeton `{opt_out_link}` où le lien de désabonnement cliquable doit apparaître.

   Par exemple : `If you'd prefer not to receive these emails, you can {opt_out_link}.`

Le paramètre et le modèle sont enregistrés automatiquement.

Lorsqu’un prospect sélectionne le lien, Marketo Qualifier cesse d’envoyer des e-mails à ce prospect et synchronise le statut d’opt-out avec le CRM connecté. Marketo Qualifier reconnaît également les demandes de désinscription claires dans la réponse par e-mail d’un prospect, telles que « veuillez arrêter de m’envoyer un e-mail » ou « désabonner », et marque le prospect comme étant automatiquement désabonné. Le même statut et le même badge **[!UICONTROL Opt-out]** s’appliquent, et aucun autre point de contact n’est envoyé. Aucune configuration supplémentaire n’est nécessaire. Les réponses qui ne demandent pas clairement à arrêter, comme « pas maintenant », ne sont pas traitées comme des opt-outs. Voir [Demandes d’opposition dans les réponses](outbound-workflows.md#opt-out-requests-in-replies).

## Étendue de l’accès CRM

Marketo Qualifier lit les entités CRM dont il a besoin et n’écrit qu’un ensemble défini de données :

* **Read**—Utilisateurs, contacts, mappages de propriétaires, prospects, comptes, opportunités et activités.
* **Écriture** : activités de sensibilisation consignées (lorsque la [synchronisation des activités](#configure-activity-sync-outbound-mapping) est activée) et statut d’opt-out.

Votre administrateur CRM prépare l’accès à l’API dans Salesforce ou Dynamics. Un administrateur Marketo Qualifier se connecte ensuite au CRM, mappe les champs entrants et choisit de synchroniser ou non les activités. La connexion initiale nécessite un accès en lecture seule. La synchronisation des activités et l’écriture différée du processus d’opt-out nécessitent l’accès en écriture correspondant.

>[!MORELIKETHIS]
>
>* [Commencer](getting-started.md)
>* [Comptes](accounts.md)
