Welcome to the SymfonyTekUpProject wiki!
**1 # ### ## **### # implémentation de flux complet d'authentification avec redirection automatique vers le tableau de bord admin****
1. Configuration de Sécurité (config/packages/security.yaml)
✅ Changé le provider de users_in_memory à users_in_database (UtilisateurRepository)
✅ Configuré la redirection automatique post-connexion vers /admin
✅ Configuré la redirection post-dé****connexion vers /signin
✅ Protégé la route /admin avec ROLE_ADMIN
2. Contrôleur Admin (src/Controller/Admin/AdminController.php)
✅ Créé le contrôleur avec route /admin
✅ Ajouté la vérification du rôle ROLE_ADMIN
✅ Affichage du template admin
3. Template Admin Dashboard (templates/layout/admin.html.twig)
✅ Design moderne avec Tailwind CSS
✅ Navbar avec email utilisateur et bouton déconnexion
✅ 4 sections d'administration (Projets, Utilisateurs, Compétences, Rapports)
4. Utilisateur Admin Créé
✅ Créé via Fixture Doctrine
✅ Email: admin@example.com
✅ Mot de passe: admin123456
✅ Rôle: Admin
5. Données Initiales (src/DataFixtures/AppFixtures.php)
✅ Rôle Admin
✅ Rôle User
✅ Rôle Chef de Projet
6. Entity Utilisateur Mise à Jour
✅ Méthode getRoles() mappée pour convertir le rôle BDD en ROLE_ADMIN
7. Routes de Sécurité
✅ Route /signin pour le formulaire de connexion
✅ Route /logout pour la déconnexion
✅ Route /admin protégée par ROLE_ADMIN


1 commande pour les testes :
php bin/console server:run
# ou
symfony serve

2. Accéder à la page de connexion:
http://localhost:8000/signin

3. Se connecter avec:

Email: admin@example.com
Mot de passe: admin123456

