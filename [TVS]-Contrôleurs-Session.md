# Explications sur les contrôleurs associés à la session de vote

Les déroulements votant et chef de session étant complémentaires, je vous conseille de lire les deux parties SessionVoter et SessionMaster pour avoir une idée du travail à réaliser.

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

Pour ajouter des commandes, il faut ajouter des entrées dans la fonction 'interpreter' du contrôleur UserInputInterpreter. Là, appelez la fonction désirée du contrôleur approprié.


# Requêtes

Le client (votant) et le serveur (chef de session) communiquent par requêtes.

L'objet Request, défini dans lib/net/Request, associe un String et un objet (indéfini) Object. La chaîne de caractères représente l'action, le nom de la fonction à appeler. L'objet quant à lui peut être de n'importe quel type: une question, une réponse, une liste, ou même un vecteur... La seule restriction est que lors du traitement de la requête (dans les fonctions `interpreter` des contrôleurs LocalServer et RemoteServer), l'objet doit être interprété correctement. (Une autre condition est que pour qu'une instance puisse être envoyée, la classe de l'instance doit implémenter la classe Serializable, ce qui est fait dans les modèles, donc osef).

On pourrait traduire l'objet Request par: 

> Exécute l'action A sur l'objet O.

On peut envoyer une requête à l'aide de la fonction `sendRequest(String,Object)`, définie dans lib/net/SocketHandler, et qui va se charger de créer l'objet Request et d'envoyer la requête.

Les requêtes sont traitées de manière __asynchrone__.

Donc en résumé:
- la fonction `interpreter ` de LocalServer traite les requêtes envoyées par le client (votant)
- la fonction `interpreter ` de RemoteServer traite les requêtes envoyées par le serveur (chef de session)


# Exemple

Pour un peu plus de précisions, on peut suivre l'enchaînement des appels pour effectuer l'action 'capitalize'. L'utilisateur tape 'capitalize ' suivi d'une chaîne de caractères, que le serveur lui renverra en majuscules.

### UserInputInterpreter

Entrée dans la fonction *interpreter*:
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
	...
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
	...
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

Le travail se déroule dans les classes SessionVoter, RemoteServer et UserInputInterpreter.

Ajouter la classe abstraite `SessionVoter`.

Deux attributs à y ajouter:
```java
private static Vector<VoterAnswer> answers;
private static Session session;
```
(private ne semble pas dérangeant pour l'instant).

Maintenant commençons le déroulement.

Lors de la connexion à la session, on peut recevoir un objet Session, contenant la liste des questions. On ajoute donc une entrée dans la fonction `interpreter` de RemoteServer:
```java
case "setSession":
	// interprète l'objet reçu en tant que 'Session'
	session = (Session) object;
	break;
```

C'est à SessionMaster d'envoyer la requête 'setSession' lors de la connexion au moment qui lui semble le plus opportun.

Pour envoyer une réponse à une question, on pourrait ajouter dans l'interpreteur de UserInputInterpreter:
```java
case "sendAnswer":
	RemoteServer.sendRequest("sendAnswer",answer);
	break;
```


# SessionMaster

Le travail se déroule dans les classes SessionMaster, LocalServer et UserInputInterpreter.

Ajouter la classe abstraite SessionMaster.

Deux attributs à y ajouter:
```java
// pas certain de la visibilité
private static Session session;
private static Vector<VoterAnswer>; // ce sera peut-être un ConcurrentHashMap, on verra...
```

Pour envoyer une requête à tous les votants connectés, il faut utiliser: (la classe abstraite Clients est définie dans lib/server/):
```java
Clients.sendRequestToAll(String,Object);
```

Par exemple, pour envoyer à tous les participants la session contenant la liste de toutes les questions, on peut ajouter l'entrée suivante dans UserInputInterpreter:
```java
case "send-session":
	Clients.sendRequestToAll("setSession",session);
	break;
```

Une particularité de la fonction `interpreter` de LocalServer est qu'elle reçoit en paramètre supplémentaire un objet ClientHandler. Il représente l'utilisateur qui a envoyé la requête, et permet de lui renvoyer des requêtes. Cet object ClientHandler doit donc être envoyé à toutes les fonctions par la suite (comme dans l'[exemple](#localserver) plus haut).