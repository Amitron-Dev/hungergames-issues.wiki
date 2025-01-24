**Cette page va servir à utiliser plus facilement le plugin et a préparé chaque chose pour le fonctionnement du plugin**

## La configuration
Étape importante pour configurer le plugin. Elle est par défaut configurer avec une config par défaut qui fonctionne pour le serveur

>[!TIP]
>Les choses les plus importantes se trouve dans la catégorie "settings" de la configuration.

Les coordonnées peuvent être rentrée manuellement mais les commandes IG pour cela sont répertoriées si dessous.
Par défaut la configuration est déjà mise en place et la plus part des paramètre son déjà mis en place pour l'utilisation.

## Les mondes
### Dans la configuration
Dans ce plugin, la gestion des mondes est importante. Il faut bien penser a vérifié dans la configuration si chaque monde a bien été affecté. La plus part se mettent à jour automatique mais avant utilisation il est préférable de vérifié chaque `world: "nomdumonde"` pour évité tout problèmes.
Pour aller plus rapidement, faites un `CTRL + F` et tappez `world` pour être sûr de vérifié tout les mondes.

> [!WARNING]
> Si il y a un problème avec la réinitialisation des maps, supprimez le dossier `arene_temp`.

### Le fonctionnement de la réinitialisation des arènes
**Lorsque tout les mondes on bien été écrit au bon endroit dans la configuration** du plugin, il est **impératif que pour éviter tout problème : mettre la variable `"backup"` dans la catégorie `"stock"` en _false_**
Vous pourrez la trouvé en faisant `CTRL + F` et en écrivant `backup:`. Vous pourrez ensuite redémarré le serveur Minecraft. Cette opération est nécessaire pour refaire la sauvegarde de la map.

Pour faire des tests, vous pourrez utiliser la commande `/admin resetarene` qui réinitialiseras les arènes pour tester le reset.

## Les positions
Il est important de savoir que chaque position a une unique commande pour la répertorier plus facilement. Les voici : 

`/admin arene<numero de l'arene> <numero du spawn>` : Configure le spawn des joueurs par arènes. (5 arènes de 12 spawns) 
> [!IMPORTANT]
> **Chaque arène ne doivent pas toute est configurée mais chaque arène doit avoir les 12 spawns**

`/admin setspawn` : Permet de configuré le spawn où les joueurs arriverons lors de leurs première connexion. Cette position ne devras pas être le capitole du serveur, mais bien un autre endroit où il y aura uniquement le pnj qui permettras de choisir un district.

`/admin setcapitole` : cette commande permet de configurée le spawn principal du plugin.

`/admin setdistrict <numéro de district>` : Permet de configuré les spawns des différents district.

## Les Pnj
Les pnj servirons pour sélectionner un district et rejoindre les arènes

Ils peuvent apparaitre en faisant la commande `/admin npc district` pour faire spawn le sélécteur de district et `/admin npc arene` pour faire spawn le connecteur d'arène.

## Pour plus d'informations
### Sur la liste des commandes
Pour avoir plus d'informations sur la liste des différentes commandes présentes sur le plugin, allez sur la page juste [ici](https://github.com/Amitron-Dev/hungergames-issues/wiki/Les-Commandes-Principales)
