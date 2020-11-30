
Bienvenu sur le wiki !

Je peux ajouter des modèles si vous me transmettez vos json, mais je ne pense pas que Shelly ce soit amusez a changer l'encodage JSON pour chaque modèle différent.

# Description
Ce plugin écrit en LUA permet d'avoir la consommation instantanée d'un shelly1PM sur Domoticz.

# Modèles pris en charge
* shelly 1PM

# Configuration
**Il faut ajouter un Matériel pour chaque Shelly que vous voulez ajouter.**

Tout d'abord vous devez créer un Matériel, type http/https poller.
* Nom : Ce que vous voulez, moi j'ai mis Cumulus
* Type : Http/https poller
* Délai d'inactivité : désactivé
* Méthode : GET
* ContentType : application/json
* Headers : (laissez vide)
* URL : http://192.168.1.24/status (cela ne sert à rien mais il faut quand même rentrer une ip, autant que ca soit celui du shelly)
* Commande : (laissez vide)
* Rafraichir : 5 (ce sont des secondes, Domoticz appelera le script toutes les 5 secondes, donc update de l'affichage en fonction du réglage)
* Identifiant : (aucun)
* Mot de passe : (aucun)

Ensuite sur la page matériel avec le matériel que vous venez de créer cliquez sur "créer un capteur virtuel"
* Nom : Cumulus
* Type : Utilisation (électrique)

Maintenant rendez vous page "mesures", puis cliquez sur modifier, et note l'idx attribué au capteur virtuel.

Il ne reste plus qu'a créer le fichier shelly1PM.lua dans le dossier : 
pour domoticz sur raspberry pi = /home/pi/domoticz/scripts/lua_parsers/ 
pour domoticz dans container = /opt/domoticz/scripts/lua_parsers/

et copier/coller le code en modifiant l'ip par celui de votre shelly, et l'idx = XX par celui de votre capteur virtuel.




