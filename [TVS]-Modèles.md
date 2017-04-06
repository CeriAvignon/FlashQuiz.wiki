# [TVS] Liste des modèles

Nos modèles se trouvent dans le package `model.session`.

La liste des attributs hérités sont rappelés au début de la liste des attributs.

Classe                        | Description
------------------------------|--------------------------------------
[Question](#question)         | une question
[QuestionList](#questionlist) | une liste de questions
[Session](#session)           | une session de vote
[VoterAnswer](#voteranswer)   | la réponse d'un votant à une question

## Récupérateurs

Un certain nombre de `setObject` sont mis à disposition.

Ils prennent en argument un tableau d'id, récupèrent les objets correspondants dans la base de données, et modifient l'attribut approprié de la classe.

## Utilisation

```java
import model.base.*;    // importe les modèles de base
import model.session.*; // importe les modèles spécifiques à TVS

Question question = new Question(); // Constructeur vide

// Tous les attributs sont publiques
question.statement = "Une question";
question.type = "0"; // texte libre

Answer[] answers;
question.answers = answers;
System.out.println(question.statement); // affiche l'énoncé de la question

question.save(); // sauvegarde l'objet dans la bdd

...

Question question12 = new Question(12); // récupère la question d'id 1 dans la bdd
```


---


# Question

Hérite de [base.QuestionBase](Modèles-de-base#questionbase).

Contient une liste de [réponses (base.Answer)](Modèles-de-base#answer) possibles, c'est à dire qui peuvent être fausses ou non ; au moins l'une de ces réponses doit être juste.

### Attributs

Type                      | Nom           | Description
--------------------------|---------------|-----------------------------------------------------------------
int                       | id            | __(hérité)__ identificateur 
String                    | statement     | __(hérité)__ l'énoncé de la question
int                       | type          | __(hérité)__ le type de la question
int                       | allocatedTime | __(hérité)__ le temps maximal alloué pour répondre à la question, en secondes (0 = infini, par défaut)
[Answer](Modèles-de-base#answer)[] | answers       | la liste des réponses possibles pour la question

### Fonctions

Retourne | Nom        | Paramètres      | Description
---------|------------|-----------------|----------------------------------------------------------------
.        | Question   |                 | Constructeur
.        | Question   | int id          | Constructeur. Constructeur. Récupère les infos dans la bdd
void     | setAnswers | int[] answersId | [Récupère](#récupérateurs) les objets correspondants dans la bdd
void     | save       |                 | Sauvegarde l'objet dans la bdd


---


# QuestionList

Hérite de [base.ListBase](Modèles-de-base#listbase).

### Attributs

Type                                  | Nom       | Description
--------------------------------------|-----------|---------------------------------------------
int                                   | id        | __(hérité)__ identificateur
String                                | name      | __(hérité)__ le nom de la série de questions
String                                | creator   | __(hérité)__ le nom du créateur
Map\<Integer, [Question](#question)\> | questions | la liste de questions

### Fonctions

Retourne | Nom          | Paramètres        | Description
---------|--------------|-------------------|-----------------------------------------------------------------
.        | QuestionList |                   | Constructeur
.        | QuestionList | int id            | Constructeur. Récupère les infos dans la bdd
void     | setQuestions | int[] questionsId | [Récupère](#récupérateurs) les objets correspondants dans la bdd
void     | save         |                   | Sauvegarde l'objet dans la bdd


---


# Session

Hérite de [base.SessionBase](#sessionbase).

### Attributs

Type              | Nom                   | Description
------------------|-----------------------|------------------------------------------------------------
int               | id                    | __(hérité)__ l'identificateur de la session
String            | name                  | __(hérité)__ le nom de la session
String            | creatorName           | __(hérité)__ le nom du créateur de la session
String            | password              | __(hérité)__ le mdp pour accéder à la session de vote
Date              | startingDate          | __(hérité)__ date du début de la session
bool              | isQuestionOrderRandom | __(hérité)__ indique si l'ordre des questions est aléatoire
QuestionList[]    | lists                 | les listes de questions utilisées lors de la session
VotersAnswersList | votersAnswersList     | les listes de réponses du/des votant(s) lors de la session

### Fonctions

Retourne | Nom      | Paramètres     | Description
---------|----------|----------------|----------------------------------------------------------------
.        | Session  |                | Constructeur
.        | Session  | int id         | Constructeur. Récupère les infos dans la bdd
void     | setLists | int[] listsIds | [Récupère](#récupérateurs) les objets correspondants dans la bdd
void     | save     |                | Sauvegarde l'objet dans la bdd


---


# VoterAnswer

La réponse d'un votant à une [question](#question) lors d'une [session](#session). Seul un des deux attributs content/answersId doit être utilisé à la fois (dépend du type de la [question](#question)).

### Attributs

Type    | Nom        | Description
--------|------------|--------------------------------------------------------------------------------------------------------------------------------------
String  | content    | la réponse du votant, s'il s'agit d'un texte...
int[]   | answersId  | la/les [réponse(s)](Modèles-de-base#answer) sélectionnée(s) par le votant dans le cas d'une question à choix (radio ou checkbox)

### Fonctions
Retourne | Nom    | Paramètres | Description
---------|--------|------------|---------------------------------------------
.        | Answer |            | Constructeur
.        | Answer | int id     | Constructeur. Récupère les infos dans la bdd
void     | save   |            | Sauvegarde l'objet dans la bdd
