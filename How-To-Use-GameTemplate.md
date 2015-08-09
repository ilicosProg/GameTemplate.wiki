# Utilisation de GameTemplate

Préparer le cahier des charges pour votre mini-jeu, 
Lister les valeurs qui peuvent être changée ou doivent être mise en place. (Spawn(s), minPlayer, nombre de Team{couleur, spawn, nombre de joueur maxi}, etc..)

## Configuration:
### Modèle (fr.ilicos.gameTemplate.mode.config.Config): 
Rajouter toutes les propriétés que vous avez défini précédemment, modifier serialize() && deserialize(), rajouter getter et setter pour ces propriétés ajoutées. 
### Validation de configuration :
Vos jeux vont nécessiter certaines données pour pouvoir être lancé, par exemple, pour un jeu en équipe, chaque équipe aura un spawn, vous ne pouvez donc valider le lancement d’une partie si toutes les teams ne possèdent pas de spawn. Modifier getInvalidValues().
### Commandes de configuration (fr.ilicos.gameTemplate.commandExecutor.**ConfigCommandExecutor**)
Dans onPlayerCommand, ajouter toute les commandes pour mettre à jour les valeurs de la configuration
### Application de la configuration (fr.ilicos.gameTemplate.**MainManager**)
Dans le cas où certaines données s’avéreraient être mieux placées dans des variables static, la fonction applyConfig a été prévue à cet effet
## Game:
### Condition de démarrage (fr.ilicos.gameTemplate.mode.game.**GameMode**):
Si vous nécessitez d’autres conditions que le minimum de player en ligne pour démarrer une partie, vous pouvez modifier la fonction readyToBeginGame.
### Le jeu… (fr.ilicos.gameTemplate.mode.game.**Game**):
Tout le coeur du jeu doit se situer dans la classe Game. Tout les joueurs ont une instance PlayerContainer, il est préférable pour toutes actions relatives à un joueur d’écrire directement sur fr.ilicos.gameTemplate.player.PlayerContainer et les fonctions et de les appeler.


Si vous rencontrez des problèmes ou si vous avez quelques suggestions, n’hésitez pas!