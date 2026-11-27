Nous avons commencé par récupérer le projet depuis GitHub et l'ouvrir sur notre machine. Le projet est composé de deux dossiers principaux : Client, qui contient la partie frontend développée avec React et Vite, et Server, qui contient la partie backend développée avec Express.
Ensuite, nous avons créé un Dockerfile pour chaque partie de l'application afin de préparer leur exécution dans des conteneurs Docker.

Pour le dossier Server, nous avons utilisé l'image Node.js Alpine comme base. Nous avons installé les dépendances du projet, copié les fichiers nécessaires et configuré le démarrage du serveur sur le port 9000 avec la commande npm start.

Pour le dossier Client, nous avons suivi une démarche similaire. Après l'installation des dépendances, nous avons généré la version de production de l'application React. Nous avons ensuite installé Serve pour permettre l'affichage de cette version sur le port 3000.

Une fois les deux Dockerfiles prêts, nous avons construit les images Docker du client et du serveur.


Pour permettre aux différents conteneurs de communiquer entre eux, nous avons créé un réseau Docker nommé mern-network. Ce réseau permet notamment au serveur d'accéder à la base de données MongoDB et facilite la communication entre les différents composants de l'application.



Nous avons ensuite lancé un conteneur à partir de l'image officielle MongoDB et nous l'avons connecté au réseau créé précédemment.

Cette étape permet de mettre en place la base de données qui sera utilisée par le backend de notre application.



Après avoir démarré MongoDB, nous avons lancé les conteneurs du serveur et du client en les reliant au même réseau Docker.

Nous avons configuré les ports pour pouvoir accéder aux services depuis notre machine : le port 9000 pour le serveur et le port 3000 pour le client.

Nous avons vérifié le démarrage du serveur, qui affichait le message « Server running on port 9000 ». Ensuite, nous avons ouvert le navigateur à l'adresse localhost:3000 pour vérifier que l'application frontend était accessible.



Dans cette partie, nous avons utilisé Docker Compose pour simplifier la gestion de notre application. Au lieu de lancer chaque conteneur séparément, nous avons regroupé leur configuration dans un seul fichier nommé docker-compose.yml.

Avant de passer à cette étape, nous avons supprimé les conteneurs et le réseau créés manuellement.

Dans le fichier docker-compose.yml, nous avons défini les trois services nécessaires au fonctionnement de l'application : MongoDB, le serveur et le client. Nous avons également configuré un réseau commun avec le driver bridge pour assurer leur communication.

Pour permettre au serveur de se connecter à la base de données, nous avons ajouté la variable d'environnement MONGO_URI avec l'adresse de connexion MongoDB. Le nom du service mongodb est utilisé comme nom d'hôte pour établir cette connexion.

Enfin, nous avons lancé l'ensemble des services avec Docker Compose. Les images ont été construites automatiquement et les trois conteneurs ont démarré.



Après le lancement, nous avons vérifié l'état des conteneurs et constaté que les trois services (mongodb, server et client) étaient bien actifs avec le statut Up.

Nous avons également testé l'application depuis le navigateur en accédant à localhost:3000. L'application était accessible, ce qui confirme le bon fonctionnement de notre configuration Docker et Docker Compose.

À travers ce TP, nous avons appris à créer des images Docker, à exécuter plusieurs conteneurs sur un même réseau et à utiliser Docker Compose pour gérer plus facilement une application MERN.