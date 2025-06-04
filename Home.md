# Installation de SabreDAV MCE

## Pré-requis

SabreDAV est écrit en PHP et fonctionne sur des versions entre la 7.0 et la 7.4


## Versions

Les releases sont disponibles dans le dossier [releases](https://github.com/messagerie-melanie2/SabreDAVM2/releases) de ce dépot.


# Configuration

La configuration de l'application se fait dans le répertoire config/. 

La configuration générale se fait dans le fichier config/config.php.  Les baseURI sont à modifier si le service n'est pas situé à la racine (ex: example.com/sabredav baseURI = "sabredav/caldav.php").  Pour un passage en production debugExceptions et useBrowser doivent être passés à false. 

La configuration des logs se fait dans le fichier config/logs.php

La configuration de l'ORM est expliqué dans ce [wiki](https://github.com/messagerie-melanie2/ORM-M2/wiki)
