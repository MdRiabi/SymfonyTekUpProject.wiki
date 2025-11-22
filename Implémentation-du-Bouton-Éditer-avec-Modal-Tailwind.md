
Description
Actuellement, le bouton "Éditer" dans la liste des utilisateurs ( list.html.twig ) n'est pas fonctionnel. Cette implémentation va créer une popup modale moderne avec Tailwind CSS qui s'affichera lors du clic sur le bouton "Éditer", permettant de modifier les informations d'un utilisateur sans quitter la page de liste.

Approche Technique

Au lieu de créer une page séparée userEdit.html.twig, nous allons intégrer une modal popup directement dans  list.html.twig
. Cette approche offre une meilleure expérience utilisateur (UX) car:

- Pas de rechargement de page
- Modification rapide et fluide
- Design moderne avec animations Tailwind


Proposed Changes
Backend - Controller
[MODIFY]  AdminUserManagementController.php
Ajouter deux nouvelles routes:

Route GET /admin/users/{id}/edit-data - Retourne les données JSON de l'utilisateur pour pré-remplir le formulaire modal
Route POST /admin/users/{id}/edit - Traite la soumission du formulaire d'édition et met à jour l'utilisateur
Backend - Form


[NEW]  UserEditType.php
Créer un nouveau type de formulaire similaire à 
UserCreationType
 mais sans le champ mot de passe (car on ne veut pas forcer la modification du mot de passe à chaque édition). Les champs incluront:

Nom, Prénom, Email
Adresse, Titre du poste, Département, Équipe
Matricule, Capacité hebdomadaire
Rôle, Manager, Statut actif
Compétences, Message
Frontend - Templates
[MODIFY] 
list.html.twig
Modifications à apporter:

Bouton Éditer (ligne 61): Ajouter un attribut data-user-id et un gestionnaire d'événement JavaScript

<a href="#" 
   class="text-blue-600 hover:text-blue-900 mr-3" 
   onclick="openEditModal({{ user.id }}); return false;">
   Éditer
</a>
Modal HTML: Ajouter une structure de modal Tailwind moderne à la fin du fichier (avant {% endblock %}):

Overlay sombre avec effet de transition
Card centrée avec design glassmorphism
Header avec titre et bouton de fermeture
Formulaire avec tous les champs utilisateur
Footer avec boutons "Annuler" et "Enregistrer"
Animations d'entrée/sortie fluides
JavaScript: Ajouter un script pour:

openEditModal(userId) - Charge les données via AJAX et affiche la modal
closeEditModal() - Ferme la modal avec animation
submitEditForm() - Soumet le formulaire via AJAX et rafraîchit la page