# WIP - Proposition pour les packages de l'application

ça devrait fonctionner __exactement__ comme l'application de conception web... (Non je n'étais pas parti pour le recopier ^^)


```
src
├─── Destop.java                    // Application PC
├─── Android.java                   // Application Android
│
├─── controller
│    ├─── Edit.java                  // contrôleurs EL
│    ├─── General.java               // Authentification, recherche session, stat utilisateur, sessions organisées
│    ├─── LocalServer.java
│    ├─── MainController.java
│    ├─── RemoteServer.java
│    ├─── SessionMaster.java         // TVS
│    ├─── SessionVoter.java          // TVS
│    ├─── Statistics.java            // TVS
│    ├─── UserInputInterpreter.java  // Utile pour les tests
│    └─── ...
│
│
├─── lib
│    ├─── display                   // utile pour les tests
│    │    ├─── Ansi.java            // Couleurs pour rendre les tests plus amusants :)
│    │    └─── Console.java         // Fonctions d'affichage pour les tests
│    │
│    ├─── net
│    │    ├─── RemoteServerSocket.java
│    │    ├─── Request.java
│    │    └─── SocketHandler.java
│    │
│    └─── server
│         ├─── ClientHandler.java
│         ├─── Clients.java
│         ├─── DB.java              // RES-BDD : connexion bdd externe (peut-être à déplacer dans lib/net?)
│         └─── Server.java          // RES-BDD : ouverture d'un serveur
│
├─── model
│    ├─── base                      // Commun à EL et TVS
│    │    ├─── Answer.java
│    │    ├─── ListBase.java
│    │    ├─── Media.java
│    │    ├─── QuestionBase.java
│    │    ├─── SessionBase.java
│    │    └─── User.java
│    ├─── db                         // RES-BDD
│    │    ├─── AnswerTable.java
│    │    ├─── ListTable.java
│    │    ├─── QuestionTable.java
│    │    ├─── SessionTable.java
│    │    ├─── UserAnswerTable.java
│    │    ├─── UserTable.java
│    │    └─── ...
│    ├─── el                         // EL
│    │    └─── ...
│    └─── session                    // TVS
│         ├─── Question.java
│         ├─── QuestionList.java
│         ├─── Session.java
│         ├─── VoterAnswer.java
│         └─── ...
│
└─── view                   // IG
     │─── View.java         // Fonctions statiques appellant la vue appropriée en fonction de la plateforme utilisée (utile pour les contrôleurs)
     │─── android
     │    └─── ...
     ├─── desktop
     │    └─── ...
     ├─── res
     │    └─── ...
     └─── settings
          └─── ...
```

### Ce qu'il reste à faire par groupe (a priori):

__IG__
- évidemment, les vues restantes
- nous fournir un exemple de code permettant:
	- d'appeler vos vues et de leur envoyer un/des objet(s) dont vous afficherez les informations
	- de mettre à jour les informations d'une vue
	- de recevoir les informations d'une vue, d'appeler une fonction à partir d'une vue

__EL et/ou TVS__
- s'accorder sur les modèles
- toute la partie contrôleur:
	- générale ie authentification, recherche de session ouverte, afficher stat, etc. (dans General.java) (__EL ou TVS__)
	- édition de liste (Edit.java) (__EL__)
	- déroulement de session: SessionMaster et SessionVoter (SessionServer a été intégrée à SessionMaster) (__TVS__)

__RES-BDD__
- les requêtes SQL qui vont avec les modèles (l'équivalent des fichiers 'trucTable' de web, cad si je me suis pas trompé vos fichiers ObjectHandler.java?)
- la connexion à une bdd externe
- la connexion PC/Android