# Explications sur les contrôleurs associés à la session de vote

## Maj:
- __11.03.16:__ La liste des attributs de SessionM&V a été ajouté plus bas. De plus, ces deux contrôleurs ont maintenant chacun une fonction `interpreter` qui traiteront les requêtes à la place de LocalServer et de RemoteServer, que vous n'aurez donc pas à modifier (mais dont vous pourrez utiliser les fonctions, comme `sendRequest`). Attention, l'exemple plus bas n'a pas été mis à jour (il utilise toujours les contrôleurs LocalServer et SessionServer).

---

Les déroulements votant et chef de session étant complémentaires, je vous conseille de lire les deux parties SessionVoter et SessionMaster pour avoir une idée du travail à réaliser.

Mais d'abord, un mot sur l'utilisation des requêtes.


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


# SessionVoter

__Attributs:__
```java
private static java.util.List<VoterAnswer> voterAnswers;
private static List list;
private static Integer currQuestionId;
```

Lors de la connexion à la session, on peut recevoir un objet Session, contenant la liste des questions. On ajoute donc une entrée dans la fonction `interpreter` de SessionVoter:
```java
case "setList":
	// interprète l'objet reçu en tant que 'List'
	list = (model.sessionvoting.List) object;
	break;
```

C'est à SessionMaster d'envoyer la requête 'setList' au moment qui lui semble le plus opportun (lors de la connexion à la session par exemple).

Pour envoyer une réponse à une question, on pourrait ajouter dans l'interpreteur de UserInputInterpreter:
```java
case "sendVoterAnswer":
	RemoteServer.sendRequest("setVoterAnswer", voterAnswer);
	break;
```
L'objet voterAnswer ayant été créé et rempli.

# SessionMaster

__Attributs:__
```java
private static Session session;
private static ListVoterAnswers votersAnswers; // liste des réponses de tous les votants pour toutes les questions
private static model.sessionvoting.List list;
private static Boolean isQuestionOrderRandom;
private java.util.List<Integer> questionsUnvoted;
private String name; // nom de la session
private String password; // mot de passe pour accèder à la session
private static Integer currQuestionId;
```

Pour envoyer une requête à tous les votants connectés, il faut utiliser:
```java
LocalServer.sendRequestToAll(String, Object);
```

Une particularité de la fonction `interpreter` de LocalServer est qu'elle reçoit en paramètre supplémentaire un objet ClientHandler. Il représente l'utilisateur qui a envoyé la requête, et permet de lui renvoyer des requêtes. Cet object ClientHandler doit donc être envoyé à toutes les fonctions par la suite (comme dans l'[exemple](#localserver) plus haut).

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