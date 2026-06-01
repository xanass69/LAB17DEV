# LAB17DEV

Lab 17 : ReceiverDemo - Apprentissage des BroadcastReceivers
Ce projet est une démonstration pratique de l'utilisation des BroadcastReceivers sous Android, couvrant les types statiques et dynamiques, ainsi que les broadcasts personnalisés.

Objectifs du Lab
Apprendre à créer et utiliser les BroadcastReceiver.

Utiliser un Receiver dynamique pour détecter le changement de mode avion (ACTION_AIRPLANE_MODE_CHANGED).

Utiliser un Receiver statique pour BOOT_COMPLETED (démarrage du téléphone).

Envoyer et recevoir un Broadcast personnalisé depuis une Activity.

Comprendre le cycle de vie (onReceive), les permissions et les restrictions Android modernes (Android 14/15/16).

Architecture du Projet
1. AirplaneModeReceiver (Dynamique)
Détecte si le mode avion est activé ou désactivé. Il est enregistré dynamiquement dans MainActivity pour respecter les bonnes pratiques de gestion des ressources système.

2. BootReceiver (Statique)
Déclaré dans le AndroidManifest.xml. Il nécessite la permission RECEIVE_BOOT_COMPLETED. Il affiche un Toast lorsque l'appareil a fini de démarrer.

3. CustomEventReceiver (Personnalisé)
Démontre comment une application peut envoyer ses propres événements internes via sendBroadcast.

Fonctionnalités
Activer/Désactiver Receiver Avion : Permet d'enregistrer ou de désenregistrer le récepteur de mode avion en temps réel.

Envoyer Custom Broadcast : Déclenche un événement interne capturé par le CustomEventReceiver.

Restrictions Android Modernes
Enregistrement Dynamique : Depuis Android 14, il est obligatoire de spécifier si un receiver dynamique est exporté ou non (Context.RECEIVER_NOT_EXPORTED).

Broadcasts Implicites : La plupart des broadcasts système ne peuvent plus être reçus via un enregistrement statique dans le Manifest (d'où l'usage du mode dynamique pour le mode avion)

<img width="257" height="313" alt="17dvv1" src="https://github.com/user-attachments/assets/ed924198-2560-42ec-a60c-42faa61c5b79" />
<img width="258" height="290" alt="17dvv12" src="https://github.com/user-attachments/assets/ecf7dc51-c8c0-4e61-be45-fc13004bc5e4" />
