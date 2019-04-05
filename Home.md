# ownCloud revu par MITICA SA - Wiki

## Descriptif

### Qu'est-ce que ownCloud ?

ownCloud est un logiciel libre permettant d'accéder à une plateforme de stockage et de partage de fichier en ligne. Contrairement à d'autres services du même genre, le stockage de donnée sur ownCloud se fait dans l'infrastructure de l'entreprise, et donc la protection de ces dernières dépend de la politique de sécurité de ladite entreprise.

### Qu'est-ce que MITICA SA apporte à ownCloud ?

MITICA développe un outil fonctionnant coinjointement avec ownCloud permettant l'archivage de fichier ayant dépassé une certaine ancienneté. Ce dernier est présent sous la forme d'un script s'exécutant au démarrage du serveur hébergeant le service.

### Comment est implémenté ownCloud ?

Le logiciel est implémenté au moyen d'une machine virtuel de serveur LAMP sur lequel est déjà installé ownCloud disponible gratuitement sur le site https://www.bitnami.com.

## Développement

### Problèmes rencontrés
- Impossibilité de joindre le serveur depuis l'extérieur
- Le serveur nous dirigeait pas dans le bon répertoire
### Résolutions des problèmes
Il nous était impossible de nous connecter depuis l'extérieur car le firewall bloquait toutes les connexion entrante et sortante. Il nous a donc fallu rajouter des règles sur le firewall du serveur pour le port 80 et 443.

Pour la résolution du répertoire par défaut, il nous a fallu modifier le fichier apache.conf dans /etc/apache2 et rajouter ces lignes: `<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>`