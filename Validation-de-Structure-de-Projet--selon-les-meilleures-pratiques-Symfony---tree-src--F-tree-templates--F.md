Structure de Projet :



D:\TEKUP\PHP\PROJECTMAN\GESTION-PROJETS\SRC

│   Kernel.php
│

├───Command
│       CreateAdminUserCommand.php
│

├───Controller

│   │   .gitignore
│   │   DefaultController.php
│   │   ProfileController.php
│   │
│   ├───Admin
│   │       AdminController.php
│   │       DashboardController.php
│   │       RequestManagementController.php
│   │       UserController.php
│   │
│   ├───Api
│   ├───Dashboard
│   │       DashboardController.php
│   │
│   ├───Project
│   │       ProjectController.php
│   │       TaskController.php
│   │
│   ├───Security
│   │       RegistrationController.php
│   │       RegistrationRequestController.php
│   │       SecurityController.php
│   │
│   └───User
├───DataFixtures
│       AppFixtures.php
│
├───Entity
│       .gitignore
│       AccountRequest.php
│       Competence.php
│       Indisponibilite.php
│       Projet.php
│       RisqueProbleme.php
│       Role.php
│       Tache.php
│       Utilisateur.php
│
├───EventListener
├───Form
│   │   RequestAccountFormType.php
│   │
│   ├───Admin
│   │       UserCreationType.php
│   │
│   ├───Project
│   │       ProjectType.php
│   │
│   ├───Task
│   └───User
├───Repository
│       .gitignore
│       AccountRequestRepository.php
│       CompetenceRepository.php
│       IndisponibiliteRepository.php
│       ProjetRepository.php
│       TacheRepository.php
│       UtilisateurRepository.php
│
├───Security
│   └───Voter
│           ProjectVoter.php
│           TaskVoter.php
│
└───Service
        CalculationService.php
        NotificationService.php
        ProjectService.php
        TaskService.php
        UserService.php


D:\TEKUP\PHP\PROJECTMAN\GESTION-PROJETS\TEMPLATES

│   base.html.twig
│

├───admin
│   │   admin.html.twig
│   │   dashboard.html.twig
│   │
│   ├───project
│   │       edit.html.twig
│   │       index.html.twig
│   │       new.html.twig
│   │       show.html.twig
│   │
│   ├───requests
│   │       manage.html.twig
│   │
│   ├───task
│   │       edit.html.twig
│   │       index.html.twig
│   │       new.html.twig
│   │       show.html.twig
│   │
│   └───users
│           create_from_request.html.twig
│           list.html.twig
│
├───client
│   │   dashboard.html.twig
│   │
│   └───projects
│           list.html.twig
│
├───Default
│       index.html.twig
│
├───form
│       fields.html.twig
│
├───project_manager
│   │   dashboard.html.twig
│   │
│   ├───projects
│   │       create.html.twig
│   │       edit.html.twig
│   │       show.html.twig
│   │
│   └───tasks
│           list.html.twig
│
├───security
│       RequestAccount.html.twig
│       Signin.html.twig
│
└───team_member
    │   dashboard.html.twig
    │
    └───tasks
            my_tasks.html.twig



