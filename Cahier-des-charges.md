# Cahier des charges

![Calendrier](https://github.com/GregoireAntoine/ProjetPython2021/blob/main/Image/Calendrier-mensuel-organisation.jpg)

Aymeric Ponjée HE201490

Grégoire Antoine HE201703

2TL1-3

30/11/2021

## Présentation du client
 
Le client est un professeur de l’EPHEC à Louvain-La-Neuve du département technologie de l’informatique. Celui-ci désir faciliter la vie des ces collègues ainsi que de ces étudiants. Il est toujours en recherche de nouvelles idées pour réussir le défi qu’il s’est lancé, rendre le transfert d’informations lors études supérieures plus facile.

## Présentation du projet

Après la crise du covid et les cours à distance monsieur Noël à décidé de créer une alternative beaucoup plus efficace que l’envoie de mail, l’utilisation de discord ainsi que de teams comme moyen de communication entre étudiant et professeur. Pour ce faire il a décider de mettre en place un service comprenant un système de messagerie, de calendrier, de partage de documents, d’interactions entre les ordinateurs pour recevoir des données de bases tels que l’heure ou la météo ou encore l’état des services du système. Et s’est dans le cadre de ce système que notre projet tient sa place. Il nous été expressément demandé de réaliser le système de calendrier qui sera intégré au système final.

## Objectifs du client 

L’objectif du client est de disposer d’un outil de calendrier complet et simple d’utilisation qu’il pourra intégrer dans un noyau central utilisant aussi d’autre module complémentaire au notre. Ce module permettra de ne plus utiliser les annonces moodle mais de tout centraliser sur un même système.

## Intervenants

### Client

Monsieur Noël professeur à L’EPHEC dans le département Technologie de l’informatique.

### Prestataire 

Grégoire Antoine et Aymeric Ponjée

## Utilisateurs

Le produit est destiné à l’usage de tous les étudiants de l’EPHEC ainsi qu’à tous les professeurs de cette dite école. 

### Professeurs

Droit d’ajout d’événement, droit de suppression d’événement, droit de modification d’événement et droit de partage d’événement, de n’importe quel utilisateur.

### Etudiants

Droit d’ajout d’événement, droit de suppression d’événement, droit de modification d’événement et droit de partage d’événement. La modification et la suppression d’événement ne sera possible que pour ceux créer par l’étudiant.




## Demande fonctionnelle 

1. Le calendrier doit s’afficher sous forme de tableau tel que nous le connaissons.
2. N’importe qui peut créer un événement et le partager aux personnes qu’il désir.
3. Seuls les professeurs ont un droit maximal sur tous les événements de tous les calendriers.
4. Les professeurs doivent pouvoir voir les événements présents dans le calendrier de chaque élève.
5. L’utilisateur doit pouvoir en cliquant sur une date du tableau voir les événements à cette date.
6. L’utilisateur doit lorsqu’il clique sur un événement en voir une brève description et voir qui en est l’initiateur. 
7. Lorsque l’initiateur d’un événement supprime un événement, le dit événement doit être supprimer pour chaque personne ayant été invité à y participer. 
8. Le calendrier devra tenir compte des conflits horaires en cas de superposition d’événement.

## Contraintes 

Le calendrier doit être le plus intuitif possible afin de maximiser le temps d’adaptations de chacun des utilisateurs.
Le calendrier doit pouvoir communiquer avec une base de données mongoDB, ce qui nécessite une connexion internet afin d’assurer à l’utilisateur que le calendrier est bien à jour.

## Enveloppe budgétaire

Etant donné que les projets est fait dans le cadre du cours de développement informatique 2, le travail sera fait pour la modique somme de quelques étoiles sur TLCA.

## Planification 
06/12/2021 :  Présentation CDC, explication MVP et Diagramme UML.

13/12/2021 : Création du MVP et commencement de la version final du projet.

20/12/2021 : Finalisation du projet et dépôt.
