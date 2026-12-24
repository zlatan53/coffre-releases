# Coffre

Coffre local pour Windows : mots de passe, photos et documents, chiffrés sur le disque (Argon2id et AES-256-GCM). L'appli ne se connecte jamais à Internet.

![Les mots de passe dans Coffre (données d'exemple)](images/mots-de-passe.png)

![Les photos dans Coffre (images d'exemple)](images/photos.png)

## Installer

Télécharger `CoffreSetup.exe` depuis la [dernière version](https://github.com/zlatan53/coffre-releases/releases/latest), puis le lancer.

L'installateur n'a pas de certificat payant : Windows peut afficher un avertissement au premier lancement (Informations complémentaires, puis Exécuter quand même).

La désinstallation ne touche pas au coffre : les fichiers restent chiffrés.

## À savoir

- Aucun audit externe. Un virus actif pendant que le coffre est ouvert peut tout lire.
- Ajouter un fichier le déplace : l'original est effacé après vérification de la copie.
