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

## Fonctionnalités Implémentées

### Sidebar Collapsible

La sidebar peut être réduite ou agrandie pour optimiser l'espace de travail.

États de la Sidebar

<img width="847" height="298" alt="image" src="https://github.com/user-attachments/assets/b67933b4-2018-45d6-a33d-91c06bdc3b02" />

_### Navigation_

<img width="1276" height="846" alt="image" src="https://github.com/user-attachments/assets/99e446f1-b1ec-43f7-bac5-8c4e6fea2362" />


### Système de Notifications

Un système complet de notifications avec badges et centre de notifications.

Composants

  **1 Badges de Notification**

          + Affichage sur les icônes de menu (Projets, Messagerie)
          + Animation pulse pour attirer l'attention
          + Compteur de notifications non lues

 ** 2 Centre de Notifications (Topbar)**

          + Dropdown avec liste des notifications
          + Types de notifications :
                      ✅ Projet approuvé (vert)
                      💬 Nouveau message (bleu)
                      📋 Mise à jour de projet (orange)
          + Marquage comme lu/non lu
          + Lien vers "Voir toutes les notifications"

### Topbar Personnalisé Client

Le topbar a été adapté spécifiquement pour les clients.

Éléments du Topbar

<img width="987" height="450" alt="image" src="https://github.com/user-attachments/assets/c932db65-b60c-468a-a2c1-20f6f6fb9be4" />


Différences Admin vs Client


<img width="977" height="372" alt="image" src="https://github.com/user-attachments/assets/76e23663-cfab-4086-bfc7-8ff4d0d4aa25" />




## Pages Implémentées

   _** 1 Vue d'Ensemble (index.html.twig)**_

Fonctionnalités :

           4 cartes de statistiques (Projets actifs, Terminés, Messages, En attente)
           Liste des projets récents avec progression
           Timeline des activités récentes
           Call-to-action "Nouveau Projet"



 _** 2 Liste des Projets (project_list.html.twig)**_

Fonctionnalités :

          Filtres par statut et tri
          Recherche de projets
          Grille responsive de cartes de projets
          Pagination


_**  3 Formulaire de Soumission (project_submission.html.twig)**_

Structure en 4 sections :

          Section 1 : Informations Générales

                                  Titre du projet
                                  Type de projet (Web, Mobile, Desktop, API, Design)
                                  Catégorie (E-commerce, Corporate, SaaS, etc.)

          Section 2 : Description

                                  Description détaillée
                                  Objectifs principaux
                                  Fonctionnalités clés (ajout dynamique)

          Section 3 : Planning et Budget

                                  Date de début/fin souhaitée
                                  Budget estimé (fourchettes)
                                  Priorité (Basse, Moyenne, Haute, Urgente)

          Section 4 : Documents

                                  Upload de fichiers (drag & drop)
                                  Notes additionnelles


Actions :

           Annuler
           Enregistrer comme brouillon
           Soumettre le projet



_**  4 Détail du Projet (project_detail.html.twig)**_

          Colonne Principale (2/3)

                     En-tête avec titre, statut, progression
                     Informations du projet (Chef, Dates, Budget, Priorité)
                     Phases du projet avec progression
                     Documents et fichiers téléchargeables

          Colonne Latérale (1/3)

                     Timeline des activités
                     Équipe projet (avec avatars)
                     Statistiques (Tâches, Heures, Jours restants, Messages)




_**  5 Messagerie (messaging.html.twig)**_


Layout en 2 colonnes :

                 Colonne Gauche (1/3) : Liste des Conversations

                            Recherche de conversations
                            Liste avec :
                                       Avatar du contact
                                       Nom et projet associé
                                       Dernier message
                                       Timestamp
                                       Badge de messages non lus


                 Colonne Droite (2/3) : Zone de Chat

                                       Header avec infos du contact
                                       Actions (Appel, Vidéo, Menu)
                                       Zone de messages scrollable
                                       Messages reçus (gauche, fond blanc)
                                       Messages envoyés (droite, fond bleu)
                                       Support des fichiers joints
                                       Indicateur de frappe
                                       Zone de saisie avec :
                                                            Pièces jointes
                                                            Images
                                                            Emojis
                                                            Bouton d'envoi









