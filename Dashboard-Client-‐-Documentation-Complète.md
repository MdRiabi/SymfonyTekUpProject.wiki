# Architecture# 

## Structure des Fichiers

templates/

├── base.html.twig     # Template racine (commun)

└── client/

    ├── base_client.html.twig              # Template client (hérite de base.html.twig)

    └── DashboardClient/
        ├── index.html.twig                # Vue d'ensemble

        ├── project_list.html.twig         # Liste des projets

        ├── project_submission.html.twig   # Formulaire de soumission

        ├── project_detail.html.twig       # Détail et suivi de projet

        └── messaging.html.twig            # Messagerie intégrée

Hiérarchie d'Héritage

<img width="1726" height="505" alt="image" src="https://github.com/user-attachments/assets/ed89f42f-6efd-4657-ae0c-d156efeb7d5c" />

