Étape 1 : L'utilisateur soumet sa demande

    Route : /request-account
    Controller : src/Controller/Security/RegistrationRequestController.php
    Méthode submitRequest()
    Template : templates/security/RequestAccount.html.twig
    Form : src/Form/RequestAccountType.php
    Entité : src/Entity/AccountRequest.php

Logique : Le contrôleur valide le formulaire, crée une entité AccountRequest avec le statut PENDING, et l'enregistre en base de données.


Étape 2 : L'admin voit la notification sur son dashboard

    Route : /admin (ou /admin/dashboard)
    Controller : src/Controller/Admin/DashboardController.php
    Méthode dashboard()
    Template : templates/admin/dashboard.html.twig

Logique : Dans le DashboardController, vous utiliserez l'AccountRequestRepository pour compter le nombre de demandes avec le statut PENDING.



Étape 3 : L'admin gère les demandes

    Route : /admin/requests
    Controller : src/Controller/Admin/RequestManagementController.php
    Méthode manage() pour lister les demandes.
    Méthode approve() pour afficher le formulaire de création de compte.
    Template : templates/admin/requests/manage.html.twig (le tableau des demandes).

Logique : La méthode manage() récupère toutes les AccountRequest avec le statut PENDING et les passe au template. Le bouton "Approuver" dans le tableau pointera vers la route approve




Étape 4 : L'admin crée le compte à partir de la demande

    Route : /admin/requests/{id}/approve
    Controller : src/Controller/Admin/RequestManagementController.php
    Méthode approve(AccountRequest $accountRequest, Request $request, ...)
    Template : templates/admin/users/create_from_request.html.twig
    Form : src/Form/Admin/UserCreationType.php



Logique :
Le contrôleur récupère la AccountRequest correspondante.
Il crée un formulaire UserCreationType associé à une nouvelle entité User.
Il pré-remplit le formulaire avec les données de la AccountRequest.
À la soumission, il utilise le UserService pour créer l'utilisateur (hachage du mot de passe) et le NotificationService pour envoyer l'email.
Il met à jour le statut de la AccountRequest à APPROVED.
Il redirige vers la page de gestion des demandes.





Étape 5 : L'utilisateur reçoit l'e-mail

    Service : src/Service/NotificationService.php
    Méthode sendWelcomeEmail(User $user, string $plainPassword)
    Template : templates/email/welcome.html.twig

Logique : Le NotificationService utilise le composant Symfony Mailer pour construire et envoyer l'e-mail en utilisant le template welcome.html.twig.