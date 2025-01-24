**Voici la page dédiée au différentes commandes présentes dans le plugin.**
> Cette liste sera mise à jour régulièrement, dès que le temps me le permet.

### Les Commandes Admins
Voici une liste exhaustive des commandes uniquement crées pour les administrateurs du serveur. Ils ont la permission pour ces commandes grâce au nœud de permission _**hunger.admin**_
* /admin npc <district/arene> : permet de placé un pnj au coordonnées du joueur, qui ouvrira différents gui pour le fonctionnement du plugin.
* /admin arene<numero> <numero_de_spawn> : permet d'initialisé les spawns des arenes, exemple d'utilisation : _/admin arene1 1_. Dans cet exemple, le premier spawn de l'arène 1 a été initialisé.
* /admin setcapitole : permet d'initialisé le spawn principale du serveur.
* /admin setspawn : permet d'initialisé le spawn du serveur ou les joueurs seront téléporté pour le première connexion, temps qu'il n'ont pas sélectionné de district avec le pnj qui devras être mis a cet endroit. Lors de la sélection du district, le joueur sera téléporté au capitole.
* /admin info <joueur> : donne les informations d'un joueur qui doit c'etre connecté au moins une fois au serveur et qui dois avoir choisis un district.
* /admin district <numéro de district> : Téleportation admin au différents districts
* /admin setdistrict <numéro de district> : permet de configurer les spawns des districts.
* /admin resetarene : réinitialise le monde arene

***

### Les Commandes Joueurs
Voici une liste exhaustive des commandes uniquement crées pour les administrateurs du serveur. Ils ont la permission pour ces commandes sans leurs donnée un **noeud de permission défini.**
* /money : affiche la monnaie du joueur.
* /district : téléporte le joueur à son district.
* /queue <leave> : sort le joueur de la file d'attente dans lequel il se trouve.
