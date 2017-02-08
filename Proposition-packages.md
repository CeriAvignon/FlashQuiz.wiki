# WIP - Proposition pour les packages de l'application

ça devrait fonctionner __exactement__ comme l'application de conception web... (Non je n'étais pas parti pour le recopier ^^)


```cpp
src
├─── Client.java                    // Application PC
├─── Android.java                   // Application Android
│
├─── controller
│    ├─── Edit.java                 // EL
│    ├─── General.java              // Authentification, recherche session, stat utilisateur, sessions organisées
│    ├─── LocalServer.java
│    ├─── MainController.java
│    ├─── RemoteServer.java
│    ├─── SessionMaster.java        // TVS
│    ├─── SessionVoter.java         // TVS
│    └─── UserInputInterpreter.java
│
│
├─── lib
│    ├─── display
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
├─── model                          // Commun à EL et TVS
│    ├─── Answer.java
│    ├─── List.java
│    ├─── Media.java
│    ├─── Question.java
│    ├─── SessionBase.java
│    ├─── Session.java
│    ├─── User.java
│    ├─── UserAnswer.java
│    │
│    ├─── AnswerTable.java          // RES-BDD
│    ├─── ListTable.java
│    ├─── QuestionTable.java
│    ├─── SessionTable.java
│    ├─── UserAnswerTable.java
│    ├─── UserTable.java
│    └─── ...
│
├─── view                   // IG
     │─── android
     └─── desktop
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


### Exemple d'utilisation

```
Terminal 1                        | Terminal 2                        
----------------------------------|-------------------------------------------
$ make                            | $ make
Bonjour!                          | Bonjour!
----------------------------------|-------------------------------------------
λ os                              | λ
Demandé à démarrer un serveur sur |
le port 9090...                   |
Serveur démarré!                  |
----------------------------------|-------------------------------------------
#0 nouvelle connexion établie     | λ js
                                  | Demandé à rejoindre le serveur sur 
                                  | le port 9090...
                                  | Reçu: Bienvenue #0!
----------------------------------|-------------------------------------------
λ                                 | λ capitalize Une chaîne de caractères
                                  | Reçu: UNE CHAÎNE DE CARACTÈRES
----------------------------------|-------------------------------------------
λ send-to-all Un message          | Reçu: Un message
----------------------------------|-------------------------------------------
#0 connexion terminée             | λ q
                                  | A la prochaine!
----------------------------------|-------------------------------------------
λ q                               | 
A la prochaine!                   |
```