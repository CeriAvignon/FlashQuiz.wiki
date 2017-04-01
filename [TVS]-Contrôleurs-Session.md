# Explications sur les contrôleurs associés à la session de vote

## Maj:
- __11.03.17:__ La liste des attributs de SessionM&V a été ajouté plus bas. De plus, ces deux contrôleurs ont maintenant chacun une fonction `interpreter` qui traiteront les requêtes à la place de LocalServer et de RemoteServer, que vous n'aurez donc pas à modifier (mais dont vous pourrez utiliser les fonctions, comme `sendRequest`). Attention, l'exemple plus bas n'a pas été mis à jour (il utilise toujours les contrôleurs LocalServer et SessionServer).
- __16.03.17:__ Ajout de la liste (+- complète) des fonctions des contrôleurs.
---

Les déroulements votant et chef de session étant complémentaires, je vous conseille de lire les deux parties SessionVoter et SessionMaster pour avoir une idée du travail à réaliser.

Vous trouverez plus bas une explication sur les requêtes, ainsi qu'un exemple de d'enchaînement de fonctions entre le serveur et le contrôleur.


# SessionVoter

### Attributs
```java
private static VoterAnswerList voterAnswers; // la liste des réponses du votant aux questions
private static List<QuestionList> lists; // liste des listes de questions
private static Integer currListId;
private static Integer currQuestionId;
```

### Fonctions

- [ ] __initialize__*(<List>QuestionList lists)*

> Initialise les principaux attributs de la session côté votant.  
> Affiche une vue en attendant le numéro de la première question.  
> Appelé par requête par SessionMaster (donc entrée à ajouter dans interpreter).

- [ ] __startQuestion__*(Integer listId, Integer questionId)*

> Démarre la question avec l'identifiant indiqué.  
> Démarre le timer si la question n'accorde qu'un temps limité.  
> Appelle la vue correspondant au type de question.  
> Appelée par requête par SessionMaster (donc entrée à ajouter dans interpreter).

- [ ] __sendVoterAnswer__*(VoterAnswer  voterAnswer)*

> Envoie une réponse à la question courante à SessionMaster (en appelant l'action `setVoterAnswer`).  
> Affiche une vue en attendant la fin de la question.

- [ ] __endQuestion__*()*

> Met fin à la question. Arrête le timer s'il n'est pas déjà arrêté.  
> Affiche le résultat pour le votant (réponse correcte ou non).  
> Peut être appelée par SessionMaster (donc entrée à ajouter dans interpreter).

- [ ] __endSession__*()*

> Affiche les statistiques finales du votant (pour l'ensemble des questions).  
> La vue doit afficher un bouton pour quitter la session.  
> Sauvegarder les réponses de l'utilisateur, et le résultat total de la session dans la bdd locale?


### Exemple pour `initialize` :

Dans `interpreter` :

```java
case "initialize":
	initialize((<List>QuestionList) object); // interprète l'objet reçu en tant que 'List'
	break;
```

```java
public static void initialize(<List>QuestionList lists)
{
	this.lists = lists;
	// appeller la vue "attente début session"
}
```

Pour appeler la fonction sendVoterAnswer, on pourrait ajouter dans l'interpreteur de UserInputInterpreter:
```java
case "sendVoterAnswer":
	SessionVoter.sendVoterAnswer(voterAnswer); // voterAnswer préalablement rempli
	break;
```
La fonction sendVoterAnswer ne serait rien de moins que :

```java
public static sendVoterAnswer(VoterAnswer voterAnswer)
{
	RemoteServer.sendRequest("setVoterAnswer", voterAnswer);
	// Appel de la vue d'attente de la fin de question
}
```



# SessionMaster

### Attributs

```java
private static String name; // nom de la session
private static String password; // mot de passe pour accéder à la session
private static List<QuestionList> lists; // liste des listes de questions
private static Boolean questionOrderIsRandom;

private static VotersAnswersList votersAnswers; // liste des réponses de tous les votants (pour toutes les questions de toutes les listes)

private static List<Integer> questionsUnvoted; // liste des index des questions de la liste courante encore non votées
private static Integer currListId;
private static Integer currQuestionId;
```

### Actions

- [ ] __initialize__*(String name, String password, Integer[] listsIds, Boolean questionOrderIsRandom)*

> Définit les principaux attributs de la session.  
> Récupère les questions associées aux listes de questions dont on a reçu les ids.  
> Met les questions dans le désordre si questionOrderIsRandom est à vrai.  
> Démarre le serveur et attend la connexion de participants (clients).

- [ ] __start__*()*

> Le serveur n'accepte plus de nouvelle connexion.  
> Débute la première question.

- [ ] __startNextQuestion__*()*

> Envoie la prochaine question aux participants et démarre le timer (si la question a un temps limité).  
> Affiche l'énoncé de la question.

- [ ] __setVoterAnswer__*(ClientHandler client, VoterAnswer answer)*

> Attention! Problème : en l'état, on ne peut accéder à l'id de l'utilisateur ayant envoyé la requête (`client`), or on en a besoin pour sauvegarder sa réponse. Je vais faire quelques modifs.  
> Récupère la réponse d'un utilisateur pour la question courante.  
> ((vue) Met à jour la liste des votants ayant répondu?)  
> Si tous les votants ont répondu, appelle __endQuestion()__.  
> Appelée par requête par SessionVoter (donc entrée à ajouter dans interpreter).

- [ ] __forceEndQuestion__*()*

> Force la fin de la question courante.  
> Envoie le signal de fin de question à tous les participants (qui n'ont pas encore envoyé leur réponse?).  
> Appelle __endQuestion()__.

- [ ] __endQuestion__*()*

> Affiche les statistiques générales de la question (après avoir évalué les réponses des votants, donc).  
> (% de bonnes réponses ou % de chaque réponse pour QCM)  
> Si toutes les questions ont été passées, affiche un bouton du style "clore la session" (indiquer à la vue de le faire).

- [ ] __endSession__*()*

> Envoie tous les résultats à la BDD.  
> Affiche les statistiques générales de la session (pour tous les votants).


Pour envoyer une requête à tous les votants connectés, il faut utiliser:
```java
LocalServer.sendRequestToAll(String, Object);
```

Une particularité de la fonction `interpreter` de LocalServer est qu'elle reçoit en paramètre supplémentaire un objet ClientHandler. Il représente l'utilisateur qui a envoyé la requête, et permet de lui renvoyer des requêtes. Cet object ClientHandler doit donc être envoyé à toutes les fonctions par la suite (comme dans l'[exemple](#localserver) plus bas).

---

# Requêtes

Le client (votant) et le serveur (chef de session) communiquent par requêtes.

L'objet Request, défini dans lib/net/Request, associe un String et un objet (indéfini) Object. On pourrait traduire l'objet Request par: 

> Exécute l'action A sur l'objet O.

La chaîne de caractères représente l'action, le nom de la fonction à appeler. L'objet quant à lui peut être de n'importe quel type: une question, une réponse, une liste, ou même un vecteur... La seule restriction est que lors du traitement de la requête (dans les fonctions `interpreter` des contrôleurs LocalServer et RemoteServer OU SessionMaster et SessionServer), l'objet doit être interprété correctement. (Une autre condition est que pour qu'une instance puisse être envoyée, la classe de l'instance doit implémenter la classe Serializable, ce qui est fait dans les modèles, donc osef).



On peut envoyer une requête à l'aide de la fonction `sendRequest(String,Object)`, définie dans lib/net/SocketHandler, et qui va se charger de créer l'objet Request et d'envoyer la requête.

Les requêtes sont traitées de manière __asynchrone__.

Donc:
- la fonction `interpreter` de LocalServer (ou SessionMaster) traite les requêtes envoyées par le client (votant)
- la fonction `interpreter` de RemoteServer (ou SessionVoter) traite les requêtes envoyées par le serveur (chef de session)


# Exemple

Pour un peu plus de précisions, on peut suivre l'enchaînement des appels pour effectuer l'action 'capitalize'. L'utilisateur tape 'capitalize ' suivi d'une chaîne de caractères, que le serveur lui renverra en majuscules.

### UserInputInterpreter

C'est l'invite de commande.

Ce contrôleur n'en est en fait pas un: il permet uniquement de remplacer les vues manquantes, et ne servira que pendant les phases de test. Il faudra l'utiliser pour créer/remplir/envoyer des objets (VoterAnswer par exemple), démarrer le serveur, rejoindre une session, etc.

Pour ajouter des commandes, il faut ajouter des entrées dans la fonction 'interpreter'. Là, appelez la fonction désirée du contrôleur approprié.

Donc, on ajoute une entrée dans la fonction `interpreter`:
```java
case "capitalize":
	// appelle la fonction capitalize de RemoteServer sur le reste de la ligne tapée par l'utilisateur
	RemoteServer.capitalize(input.replaceFirst("capitalize ",""));
	break;
```

### RemoteServer

C'est le contrôleur qui gère nos intéractions avec le serveur distant. Ici on est du point de vue du client/votant.

```java
public static void capitalize(String line) {
	// demande au serveur distant d'effectuer l'action 'capitalize' sur l'objet 'line'
	server.sendRequest("capitalize", line);
}
```

### LocalServer

C'est le contrôleur du serveur qui reçoit notre requête (pdv serveur/chef de session):

Entrée dans la fonction *interpreter*, qui va interpréter correctement notre objet en effectuant une conversion explicite d'Object à String:
```java
case "capitalize":
	// appelle la fonction 'capitalize' de ce contrôleur (LocalServer) sur un objet de type String
	capitalize(client,(String) object);
	break;
```

Et la fonction *capitalize*:
```java
public static void capitalize(ClientHandler client, String message) {
	// renvoie au client une requête 'printReceived' avec son message mis en majuscules
	client.sendRequest("printReceived",message.toUpperCase());
}
```

L'objet ClientHandler correspond à l'utilisateur qui a envoyé la requête. Cet objet doit être passé à toutes les fonctions qui traiteront sa requête et qui auront besoin de l'identifier ou de lui renvoyer une requête.

### RemoteServer (2)

Enfin, on retourne dans __RemoteServer__ pour traiter la réponse envoyée par le serveur:

On ajoute une entrée dans la fonction *interpreter*:
```java
case "printReceived":
	// appelle la fonction 'printReceived' sur un objet de type String
	printReceived((String) object);
	break;
```

Et la fonction *printReceived*:
```java
public static void printReceived(String s) {
	Console.printAsync(Ansi.GREEN + "Reçu: " + Ansi.RESET + s);
}
```

Ce qu'il faut bien remarquer, c'est que les requêtes traitées par les fonctions `interpreter` de LocalServer et RemoteServer peuvent appeler des fonctions d'autres contrôleurs. Donc, lorsque vous recevez une requête ayant à voir avec la session de vote, vous pouvez mettre la fonction qui la traite dans les contrôleurs appropriés, comme SessionMaster ou SessionVoter (mais l'entrée associée reste dans `interpreter`).

---

Je vous remet ici une utilisation basique du programme:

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