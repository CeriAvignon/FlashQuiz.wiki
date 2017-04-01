# Besoins TVS

## IG
- [ ] une classe (non instanciable - abstraite) regroupant des fonctions statiques qui permettront d'appeler la vue correspondante de la plateforme appropriée. Par exemple:

```java
public abstract class View 
{
	public enum Platform = {android, desktop};
	public Platform platform;

	public static void login() {
		switch(platform) {
			case Platform.android:
				Login login = new view.android.Login();
				break;
			case Platform.desktop:
				Login login = new view.desktop.Login();
				break;
			default:
				// erreur
		}
	}

	public static void displayQuestion(Question question)
	{
		// ...
	}
	// ...
}
```

Ainsi, les contrôleurs n'auront pas à se soucier de la plateforme.  
Les fonctions prendront en paramètres les objets dont les informations doivent être affichées.


## RES-BDD

Requêtes:  
(l'ordre des paramètres n'a pas d'importance)  
Les contrôleurs en auront sûrement besoin d'autres.

- [ ] VoterAnswer getVoterAnswer(int userId, int questionId, int sessionId)
- [ ] VoterAnswer getVoterAnswerByVoterId(int userId)
- [ ] VoterAnswer getVoterAnswerByVoterIdAndSessionId(int userId, int sessionId)
- [ ] QuestionList getQuestionListById(int questionListId)
- [ ] QuestionList[] getQuestionListsById(int questionListIds[])