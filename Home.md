# Baptiste Virmont - Aymeric Sudre Projet Remindr
## Documentation Technique du Projet Remindr
### Introduction :
La présente documentation technique a pour objectif de fournir une
compréhension approfondie des choix technologiques, de la structure du projet, ainsi
que des détails de mise en œuvre du projet "Remindr". Ce projet est une application
web de gestion de rappels et de groupes.
# Choix Technologiques
### Express.js
**Express.js** a été choisi comme framework pour le côté serveur de l'application
en raison de sa simplicité, de sa flexibilité. Il facilite la création d'API RESTful et la
gestion des routes.
### Handlebars
**Handlebars** est utilisé comme moteur de modèle pour la génération de pages
HTML dynamiques. Il offre une syntaxe simple et permet l'inclusion de données
dynamiques dans les vues.
### Prisma
**Prisma** est un ORM (Object-Relational Mapping) qui facilite l'interaction avec la
base de données **MySQL**. Il offre une syntaxe déclarative pour définir le schéma de la
base de données et génère du code client pour effectuer des opérations CRUD de
manière sécurisée.
### bcrypt
### bcrypt est utilisé pour le hachage sécurisé des mots de passe des utilisateurs
avant de les stocker en base de données, garantissant ainsi la sécurité des
informations sensibles.
### MySQL
**MySQL** est la base de données relationnelle choisie pour stocker les données
de l'application. Elle offre une performance élevée et une grande fiabilité.
# Structure du Projet
Le projet est organisé en modules distincts, avec une structure de dossiers suivante :
### - Controllers : 
Le contrôleur `printReminderController` affiche les détails d'un rappel,
`connexionController` gère l'authentification, `createGroupController` prend en
charge la création de groupes avec ajout d'utilisateurs, `deleteReminderController`
supprime des rappels, dashboardController récupère les données pour le tableau de
bord, `deconnexionController` gère la déconnexion, `editReminderController` modifie
des rappels, `groupsController` affiche la page de création de groupe,
`remindersController` gère l'affichage des rappels par groupe, `registerController`
gère l'inscription d'utilisateurs, `addReminderController` ajoute des rappels à des
groupes, et `registerControllerPage` affiche la page d'inscription.
### - Middleware : 
Le fichier `authMiddleware.js` contient le middleware permettant
l’authentification de l’utilisateur. Et si l’utilisateur n’est pas connecté, alors il est
redirigé sur la page de connexion.
### - Routers : 
Les fichiers `register.js`, `connexion.js`, `dashboard.js`, et `groups.js`
contiennent les définitions des routes pour les fonctionnalités d'inscription, de
connexion, de tableau de bord, et de gestion de groupes respectivement.
### - Views : 
Les fichiers `.handlebars` dans ce dossier représentent les vues de
l'application, utilisant le moteur de modèle Handlebars. Il y a aussi un dossier
`layouts` où il y a dedans un fichier `main.handlebars` permettant le bon
fonctionnement des handlebars.
### - Static: 
Ce dossier contient les ressources statiques telles que les fichiers CSS.
### - Prisma : 
Le fichier `schema.prisma` définit le schéma de la base de données utilisé
par Prisma.
### - index.js : 
Le fichier principal qui configure et lance le serveur Express.
### - env : 
Contient l’URL de la base de donnée avec l’utilisateur, le mot de passe, le port
sur lequel est la base de donnée et le nom de la base de donnée.
### - package.json : 
Contient toutes les versions des modules installés.
# Détails de Mise en Œuvre
## Gestion des Utilisateurs
- L'**inscription d'un nouvel utilisateur** est gérée par `registerRouter`. Le mot de passe
est haché à l'aide de bcrypt avant d'être stocké dans la base de données. Une fois
inscrit, l'utilisateur est redirigé sur la page de connexion.
- La **connexion d'un utilisateur** est gérée par `connexionRouter`. Le mot de passe
haché est comparé avec celui stocké en base de données pour authentifier
l'utilisateur. Une fois connecté on est redirigé sur le tableau de bord.
- La **déconnexion** est gérée par `dashboardRouter`, où la session de l'utilisateur est
détruite. Une fois déconnecté on est redirigé sur la page de connexion.
Tableau de Bord
- Un **middleware d'authentification**, `isAuthenticated`, est utilisé pour protéger
l'accès au tableau de bord. Si l'utilisateur n'est pas authentifié, il est redirigé vers la
page de connexion.
- Il y a un **header** permettant de revenir au tableau de bord, d’aller sur la page de
création de groupe et de se déconnecter.
- Les **groupes** dans lesquels l’utilisateur est présent (créateur ou non) sont affichés.
- Les **rappels** concernant l’utilisateur sont affichés aussi.
Groupes
- La **gestion des groupes** est gérée par `groupsRouter`. Il permet d'afficher la liste des
groupes, de créer un nouveau groupe, et d'ajouter un utilisateur à un groupe.
- Il y a une **page de création de groupe**, où l’on saisit le nom (qui doit être unique) et
les participants du groupe.
- Il y a un **header** permettant de revenir au tableau de bord et de se déconnecter.
Rappels
- La **gestion des rappels** est gérée par `rappelsRouter`. Il permet d'afficher la liste des
rappels et permet d’en créer.
- Pour **créer un rappel** il faut cliquer sur ajouter un rappel dans le tableau de bord et
puis on saisit la bio, le nom, etc...
- Il y a un **header** permettant de revenir au tableau de bord, d’aller sur la page de
création de groupe et de se déconnecter.
### Base de Données
- Le **schéma de la base de données** est défini dans le fichier `schema.prisma`. Il inclut
les tables **Users**, **Groups**, **Belong**, et **Reminds**, représentant respectivement les
utilisateurs, les groupes, les membres des groupes, et les rappels.
# Problèmes rencontrés
- On a eu des **problèmes** au niveau des routes (récupération de données,
redirections).
- Lors des **transferts de codes** (pas le projet entier) Baptiste -> Aymeric, le code ne
fonctionnait pas même si on faisait tout ce qu’il fallait (liaison etc..).