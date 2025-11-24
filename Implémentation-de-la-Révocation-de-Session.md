
# Objectif
Permettre à l'utilisateur de révoquer (déconnecter) une session active spécifique depuis son tableau de bord.

## Changements Proposés

### 1. Mise à jour de l'Entité 

UserSession
Ajouter un champ pour marquer la session comme révoquée.

Fichier: 
src/Entity/UserSession.php
Champ: isRevoked (boolean, default: false)

### 2. Mise à jour du  SessionListener

Modifier l'écouteur pour vérifier si la session actuelle est révoquée.

Fichier: 
src/EventListener/SessionListener.php
Logique:
Si 
UserSession
 trouvée ET isRevoked === true:
Invalider la session Symfony ($session->invalidate()).
Supprimer le token de sécurité (déconnexion forcée).
Rediriger vers la page de connexion (optionnel, ou laisser le flow standard gérer l'accès refusé).

### 3. Contrôleur AdminUserManagementController

Ajouter une méthode pour gérer l'action de révocation.

Route: /admin/profile/revoke-session/{id}
Méthode: revokeSession(UserSession $userSession)
Logique:
Vérifier que la session appartient bien à l'utilisateur connecté.
Set isRevoked(true).
Flush.
Message flash succès.
Redirection vers le profil.

### 4. Vue  _session.html.twig

Mettre à jour le bouton "Révoquer".

Utiliser un formulaire POST (pour la sécurité) vers la nouvelle route.
Filtrer l'affichage pour ne pas montrer les sessions révoquées (ou les montrer différemment).

### Flux

   -Utilisateur clique sur "Révoquer".
   -isRevoked passe à true en BDD.
   -Au prochain clic/action sur l'appareil concerné :
         -SessionListener détecte isRevoked.
         -La session est détruite.
         -L'utilisateur est déconnecté sur cet appareil.