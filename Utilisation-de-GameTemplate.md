Préparez le cahier des charges pour votre mini-jeu, 
Listez les valeurs qui peuvent être changées ou doivent être mises en place. (Spawn(s), minPlayer, nombre de Team{couleur, spawn, nombre de joueur maxi}, etc..)

## Configuration:
### Modèle (fr.ilicos.gameTemplate.mode.config.Config): 
Rajouter toutes les propriétés que vous avez défini précédemment en enum, rentrez en paramètre le modèle de commandes correspondant.
### Validation de configuration :
Vos jeux vont nécessiter certaines données pour pouvoir être lancé, par exemple, pour un jeu en équipe, chaque équipe aura un spawn, vous ne pouvez donc valider le lancement d’une partie si toutes les teams ne possèdent pas de spawn. De base, toutes les valeurs sont nécéssaires, elle sont considéré comme non valides si elles sont nulles, si vous avez besoin d'autre particularité, Overridez la méthode isValid.
### Commandes de configuration (fr.ilicos.gameTemplate.commandExecutor.**ConfigCommandExecutor**)
Dans onPlayerCommand, toutes les commandes de configuration sont ajoutées automatiquement. Si vous désirez rajouter une commande, ça se passe dans le constructeur.
### Application de la configuration (fr.ilicos.gameTemplate.**MainManager**)
Dans le cas où certaines données s’avéreraient être mieux placées dans des variables static, la fonction applyConfig a été prévue à cet effet
## Game:
### Condition de démarrage (fr.ilicos.gameTemplate.mode.game.**GameMode**):
Si vous nécessitez d’autres conditions que le minimum de player en ligne pour démarrer une partie, vous pouvez modifier la fonction readyToBeginGame.
### Le jeu… (fr.ilicos.gameTemplate.mode.game.**Game**):
Tout le coeur du jeu doit se situer dans la classe Game. Tout les joueurs ont une instance PlayerContainer, il est préférable pour toutes actions relatives à un joueur d’écrire directement sur fr.ilicos.gameTemplate.player.PlayerContainer et les fonctions et de les appeler.


Si vous rencontrez des problèmes ou si vous avez quelques suggestions, n’hésitez pas!