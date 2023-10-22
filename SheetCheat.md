**Cheat Sheet Minecraft pour LogiScool Uccle**

**Introduction :**

Ce document compile des astuces visant à faciliter certaines tâches et résume les commandes pour éviter d'avoir à les rechercher.

**Préparation :**

Avant le début du stage, plusieurs étapes sont à suivre :
- **Serveur :**
  - *Première connexion :* Assurez-vous que la connexion au serveur fonctionne correctement. Le serveur est hébergé sur MineStrator. Une fois connecté, vous aurez accès au serveur.
  - *Administration :* En cliquant sur "Gérer mon serveur", un terminal apparaîtra. Entrez la commande "OP [votre pseudo sans les accolades]" pour devenir administrateur.

- **Organisation :**
  - *Groupe Unique :* À leur arrivée, les élèves peuvent choisir leur emplacement, que ce soit au milieu d'un océan, en sous-sol ou simplement au spawn. Laissez-les choisir, cela n'affecte pas le projet.
  - *Plusieurs Groupes :* Pour éviter les conflits, il est conseillé de ne pas établir de base au spawn. Installez les groupes à environ 5000 blocs de distance les uns des autres.

- **Premier Jour :**
  - *Connexions :* Au début du stage, assurez-vous que tous les élèves sont connectés. Résolvez rapidement les problèmes de mot de passe et les restrictions parentales. Lors de la connection, **directement tester une connections au serveur**, les restrictions paretnales peuvent empêcher la connections au serveur multijoueur.

- **Trucs et Astuces :**
  - *Problèmes d'Accès au Serveur :* Vérifiez d'abord le statut du serveur MineStrator. Si le serveur n'est pas en panne, l'anti-DDOS est peut-être activé. Attendez quelques instants que cela se résolve.
  - *Gestion des Punitions :* Créez une prison en bedrock à un endroit inaccessible pour calmer les élèves indisciplinés. Après 5 minutes, téléportez-les à la base puis remettez-les en mode créatif.
  - *Pause et Fin de Cours :* Utilisez la commande "/kick @a" pour faire sortir tous les joueurs. Ils peuvent se reconnecter en cliquant sur "Revenir au menu du jeu".

**Liste de Commandes Utiles :**

- **Changement de Mode de Jeu :**
  - */gamemode creative [pseudo] :* Change le mode de jeu du joueur en mode créatif. Remplacez [pseudo] par le nom du joueur pour un joueur spécifique.

- **Téléportation :**
  - */teleport [pseudo] [destination] :* Téléporte le joueur spécifié à la destination spécifiée. Vous pouvez utiliser les coordonnées (x, y, z) ou le nom du joueur comme destination.

- **Gestion des Objets :**
  - */give [pseudo] [objet] [quantité] :* Donne à un joueur spécifique un certain objet en quantité spécifiée.

- **Contrôle de l'Environnement :**
  - */time set [valeur] :* Change l'heure du jour dans le jeu.
  - */weather [clear/rain/thunder] :* Change la météo dans le monde.

- **Réglages du Jeu :**
  - */gamerule doDaylightCycle false :* Arrête le cycle jour/nuit dans le jeu.
  - */gamerule keepInventory true :* Les joueurs conservent leur inventaire après leur mort.
  - */spawnpoint [pseudo] :* Définit le point d'apparition d'un joueur.

- **Actions sur les Joueurs :**
  - */kill [pseudo] :* Tue le joueur spécifié.
  - */kick [pseudo] [raison] :* Éjecte un joueur du serveur avec une raison spécifiée.
  - */clear [pseudo] :* Efface l'inventaire d'un joueur spécifié.

- **Pour Cibler Plusieurs Joueurs :**
  - *@p :* Cible le joueur le plus proche.
  - *@a :* Cible tous les joueurs.
  - *@r :* Cible un joueur aléatoire.
  - *@e :* Cible toutes les entités (joueurs, monstres, animaux, objets, etc.).
  - *@s :* Cible l'entité exécutant la commande.