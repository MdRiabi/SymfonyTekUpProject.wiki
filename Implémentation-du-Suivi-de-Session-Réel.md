
# Objectif
Permettre le suivi réel des sessions utilisateurs (Navigateur, OS, IP, Expiration, Dernière connexion) au lieu d'utiliser des données statiques.

## Changements Proposés
### 1. Création de l'Entité UserSession

Créer une nouvelle entité pour stocker les informations de session.

Fichier: src/Entity/UserSession.php
Champs:

   id (int)
   user (ManyToOne -> Utilisateur)
   sessionId (string) - Pour identifier la session actuelle
   ipAddress (string)
   userAgent (string) - Pour déduire Navigateur et OS
   lastActiveAt (datetime)
   createdAt (datetime)

### 2. Création du SessionListener

Un écouteur d'événements pour créer ou mettre à jour la session à chaque requête.

Fichier: src/EventListener/SessionListener.php

Événements:
kernel.request: Pour mettre à jour lastActiveAt et créer la session si elle n'existe pas.
security.interactive_login: Pour forcer la création lors de la connexion.

### 3. Mise à jour du Contrôleur

Modifier 
AdminUserManagementController
 pour récupérer les sessions actives de l'utilisateur.

Fichier: 
src/Controller/Admin/AdminUserManagementController.php
Méthode: 
profile()
 - Injecter les sessions actives dans la vue.

### 4. Mise à jour de la Vue

Modifier le template pour afficher les vraies données.

Fichier: 
templates/admin/users/profile_sections/_session.html.twig

Logique:

Boucler sur les sessions réelles.
Parser le userAgent pour afficher Navigateur et OS (via une extension Twig ou méthode dans l'entité).
Afficher l'IP et la date de dernière activité.
Identifier la session actuelle.