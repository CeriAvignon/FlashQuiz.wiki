# VoterAnswerList & VotersAnswersList

Ces classes ci-dessous ont pour but de faciliter le rangement de réponses de votants (`VoterAnswer`).  
Elles héritent toutes deux d'un `HashMap`, ce qui signifie que l'on peut utiliser les méthodes des [`Map`](https://docs.oracle.com/javase/7/docs/api/java/util/Map.html).

La classe `VoterAnswerList` est un `Map` de `VoterAnswer`, chacune associée à une id (nombre entier), laissant libre d'ordonner les réponses par utilisateur ou par question par exemple.

La classe `VotersAnswersList` est un `Map` de `VoterAnswerList`, c'est à dire une liste de listes de réponses,  ordonnées par utilisateur (chaque `VoterAnswerList` correspond aux réponses d'un seul utilisateur). Cette classe permet de récupérer des listes de réponses triées par votant (`getAnswersByVoter`) ou bien par question (`getAnswersByQuestion`).

## VoterAnswerList

```java
class VoterAnswerList 
extends HashMap<Integer, VoterAnswer> 
implements Serializable
{
	// Constructeur
	VoterAnswerList();
	
	// Ajoute une réponse à la liste
	void addAnswer(int questionId, VoterAnswer voterAnswer);
	
	// Retourne la réponse avec une id donnée
	VoterAnswer getAnswer(int id);
}
```

## VotersAnswersList

```java
class VotersAnswersList 
extends HashMap<Integer, VoterAnswerList> 
implements Serializable
{
	// Constructeur
	VotersAnswersList();
	
	// Ajoute une réponse
	void addAnswer(int userId, int questionId, VoterAnswer voterAnswer);
	
	// Retourne les réponses d'un utilisateur (pour toutes les questions)
	VoterAnswerList getAnswersByVoter(int userId);
	
	// Retourne la réponse d'un utilisateur pour une question
	VoterAnswer getAnswerByVoterAndQuestion(int userId, int questionId);
	
	// Retourne les réponses des utilisateurs pour une question
	VoterAnswerList getAnswersByQuestion(int questionId);
}
```


## Comment les utiliser ?

### Général
```java
VotersAnswersList votersAnswersList = new VotersAnswersList();

// Ajoute la réponse de l'utilisateur 36 à la question d'id 12
votersAnswersList.addAnswer(36, 12, voterAnswer);

// Pour accéder à la réponse de l'utilisateur 36 à la question 12
VoterAnswer v2 = votersAnswersList.getAnswerByVoterAndQuestion(36, 12);

// Pour accéder aux réponses de l'utilisateur 36
VoterAnswerList answersUser36 = votersAnswersList.getAnswersByVoter(36);

// Pour accéder aux réponses envoyées pour la question 12 :
VoterAnswerList answersQuestion12 = votersAnswersList.getAnswersByQuestion(12);
```

### Parcours des réponses de la liste pour toutes les questions et tous les utilisateurs

```java
VotersAnswersList votersAnswersList();

...

// Parcours des réponses par utilisateur
for(Map.Entry<Integer, VoterAnswerList> entry : votersAnswersList.entrySet()) {
	int voterId = entry.getKey(); // id du votant
	VoterAnswerList voterAnswerList = entry.getValue(); // liste des réponses du votant
	
	// Parcours des réponses d'un utilisateur (par question)
	for(Map.Entry<Integer, VoterAnswer> entry2 : voterAnswerList.entrySet()) {
		int questionId = entry2.getKey();
		VoterAnswer voterAnswer = entry2.getValue();
		...
	}
}
```

A noter que dans `Map.Entry<Integer, ...>`, il s'agit bien d'un `Integer`, et non d'un `int` (car `int` est un  type primitif, et ne peut pas servir de clé. Détails [ici (Stack Overflow)](http://stackoverflow.com/a/1780390)).