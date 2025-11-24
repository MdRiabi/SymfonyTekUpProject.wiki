
# **Objectif**

Implémenter la page de configuration des notifications (_notifications.html.twig ) conformément à la maquette fournie.

## Changements Proposés

**### 1. Création de l'Entité UserNotificationSetting**

Créer une nouvelle entité pour stocker les préférences de notification de chaque utilisateur.

Fichier: src/Entity/UserNotificationSetting.php
Relation: OneToOne avec  Utilisateur  (inversedBy="notificationSetting")

Champs (Participant):

       notifyMentioned (bool, default: true)
       notifyWatcher (bool, default: true)
       notifyAssigned (bool, default: true)
       notifyResponsible (bool, default: true)
       notifyShared (bool, default: false)
       Champs (Alertes Date):
       notifyStartDate (bool, default: true)
       startDateDelay (string, default: "1_day") - Enum: "1_day", "3_days", "1_week"
       notifyEndDate (bool, default: true)
       endDateDelay (string, default: "1_day")
       notifyOverdue (bool, default: true)
       overdueFrequency (string, default: "daily") - Enum: "daily", "weekly"


Champs (Non Participant):

       notifyNewWorkPackage (bool, default: false)
       notifyStatusChanges (bool, default: false)
       notifyDateChanges (bool, default: false)
       notifyPriorityChanges (bool, default: false)
       notifyNewComments (bool, default: false)


**### 2. Mise à jour de l'Entité  Utilisateur**

Ajouter la relation OneToOne avec UserNotificationSetting.

**### 3. Création du Formulaire NotificationSettingType**

Créer un formulaire Symfony pour gérer ces paramètres.

Fichier: src/Form/Admin/NotificationSettingType.php Utiliser des CheckboxType et ChoiceType.
Appliquer les classes CSS Tailwind pour correspondre au design (checkboxes bleues, labels clairs).


**### 4. Mise à jour du Contrôleur  AdminUserManagementController**

Ajouter une méthode pour gérer la soumission de ce formulaire.

Route: /admin/profile/update-notifications
Méthode: updateNotifications

**### Logique:**

Récupérer ou créer l'entité UserNotificationSetting pour l'utilisateur.
Traiter le formulaire.
Sauvegarder en base.
Rediriger avec message flash.

**### 5. Mise à jour de la Vue  _notifications.html.twig**

Implémenter l'interface utilisateur en utilisant le formulaire.

Structure en 3 sections comme sur l'image.
Intégration des listes déroulantes conditionnelles (visuellement à côté des checkboxes).
