# Erreur ADC out of range
Cette erreur signifie que la machine détecte une température étrange. C'est généralement dû à une thermistance qui n'est pas connectée. 
## Mode Impression 3D
Lorsque cette erreur apparaît, il se peut que les fils de la thermistance soient endommagés, que les contacts de la quickcard ne soient pas efficaces, où que la thermistance ne soit juste pas connecté. Inspecter rigoureusement tout le circuit de thermistance. Dans le cas où aucun problème apparent n'est détecté, il est possible que la thermistance soit abîmé, ou que la configuration pour la thermistance ne coressponde pas à vôtre modèle. Il faut alors soit changer la thermistance soit la configuration.
**Attention** une thermistance mal configurée, mal placée, ou abîmée peut avoir des conséquences désastreuses et entraîner une reconfiguration thermique de la machine.


## Modes CNC
Dans ces modes, il n'y a pas d'éléments de chauffe à asservir. Si l'erreur intervient, c'est généralement que le treshold **min_temp** dans la section **[extruder]** est configurée trop haute. Il en va de même dans la section **[bed]**. Il est aussi bon de régler **min_extrude_temp** à la baisse.

# Can't connect to MCU
Se connecter en ssh à la machine, lancer ``ls /dev/serial/by-id`` et récupérer l'ID du MCU dans le terminal. Il faudra ensuite mettre à jour cette ID dans **printer.cfg**, section **[mcu]**. Si le dossier ``by-id`` n'existe pas, cela signifie que la carte n'a pas été flashé correctement, il faut alors redémarrer le processus de flash. 