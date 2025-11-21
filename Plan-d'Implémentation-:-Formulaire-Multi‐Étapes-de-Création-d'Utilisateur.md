Étapes du Formulaire

Étape 1 : Informations Générales


Email (requis)
Rôle (requis)
Étape 2 : Profil de l'Utilisateur


Nom (requis)
Prénom (requis)
Adresse
Titre du Poste
Département
Équipe

Étape 3 : Détails Techniques


Matricule
Capacité Hebdomadaire (en heures)
Manager / N+1
Est Actif (checkbox)


Étape 4 : Compétences & Photo

Compétences (multi-select)
Photo de Profil (upload)

Étape 5 : Mot de Passe

Mot de passe (requis, min 6 caractères)
Confirmation du mot de passe

Étape 6 : Récapitulatif

Affichage de toutes les informations saisies
Bouton de confirmation finale


les changement dans le projet :

1. Backend - Contrôleur

AdminUserManagementController.php
Ajout de la méthode 
createUser()

Route : /admin/users/create (nom: admin_create_user)

Utilise le formulaire UserCreationType existant

Hash automatique du mot de passe avec UserPasswordHasherInterface

Définit la date de création automatiquement

Redirige vers la liste des utilisateurs après création réussie

Affiche un message de succès







2. Frontend - Template Wizard

createUser.html.twig
Création d'un formulaire wizard complet avec les fonctionnalités suivantes :