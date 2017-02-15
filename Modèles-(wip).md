# Modèles (wip)

Les différentes classes sont présentées, accompagnées de la liste de leurs attributs et de leurs fonctions. A la fin se trouve une partie des tâches restantes à réaliser sur les classes.

Classe                            | Description
----------------------------------|-----------------------------------------------------
[Answer](#answer)                 | une réponse à une question
[Question](#question)             | une question
[List](#list)                     | la liste des questions
[SessionBase](#sessionbase)       | la session de vote (informations de base)
[Session](#session)               | la session de vote
[UserAnswer](#useranswer)         | une réponse à une question d'un votant
[Media](#media)                   | un média (image, vidéo) dans l'énoncé d'une question

## Note sur la visibilité des attributs et des fonctions

Tous les attributs et toutes les méthodes listées ci-dessous sont considérés comme __visibles__. Ce document présente les modèles utilisés dans l'application (plus précisément dans la partie _contrôleur_), et n'a pas vocation à détailler le fonctionnement interne des classes.

### Note sur les identificateurs

Les identificateurs correspondent à ceux dans la base de données ou aux fichiers enregistrés en local.


***


# Answer

[Code](https://github.com/CeriAvignon/FlashQuiz/blob/TVS/src/votingsession/Answer.java)

Une réponse est définie par le créateur de la série de questions. Elle correspond soit à la bonne réponse à une question, soit à une ou plusieurs bonnes réponses proposées dans le cas d'une question à choix multiples.

La classe __Answer__ est utilisée dans la classe [Question](#question), qui contient un vecteur de réponses (Vector\<Answer\>).

La classe __Answer__ ne doit pas être confondue avec la classe [VoterAnswer](#voteranswer), qui définit une réponse effectivement envoyée par un utilisateur lors d'une session de vote.

### Attributs

Type    | Nom     | Description
--------|---------|--------------------------------------------------------------
Integer | id      | [identificateur](#note-sur-les-identificateurs) de la réponse
String  | content | la réponse
Boolean | state   | indique si la réponse est vrai ou fausse

### Fonctions


***


# Question

[Code](https://github.com/CeriAvignon/FlashQuiz/blob/TVS/src/votingsession/Question.java)

Une question présente un énoncé et possède un type (parmi "Free", "Radio", "Checkbox", "Number", "OrdoredList"). Elle contient également une liste de [réponses](#answer) possibles, c'est à dire qui peuvent être fausses ou non ; au moins l'une de ces réponses doit être juste. De plus, on peut définir le temps maximal alloué pour une question.

### Attributs

Type                                  | Nom                | Description
--------------------------------------|--------------------|-----------------------------------------------------------------
Integer                               | id                 | [identificateur](#note-sur-les-identificateurs)
String                                | title              | le titre de la question
String                                | statement          | l'énoncé de la question
String                                | type               | le type de la question
Vector\<[Answer](#answer)\>           | answers            | la liste des réponses possibles
Integer                               | allocatedTime      | le temps maximal alloué pour répondre à la question, en secondes

### Fonctions

Retourne                    | Nom              | Paramètres                  | Description
----------------------------|------------------|-----------------------------|---------------------------------------
void                        | addAnswer        | [Answer](#answer)           | Ajoute une nouvelle réponse à la liste

### Attributs à rajouter

2 classes dérivées de Question seraient à ajouter:
__QuestionVoter__ (classe Question propre à un utilisateur de type "votant") et __QuestionMaster__ (propre à un chef de session), avec chacune un attribut particulier:

Type                                  | Nom                | Description
--------------------------------------|--------------------|-------------------------------------------------------
[VoterAnswer](#voteranswer)           | voterAnswer        | __QuestionVoter__ : la/les réponse(s) du votant
Vector\<[VoterAnswer](#voteranswer)\> | votersAnswers      | __QuestionMaster__ : la liste des réponses des votants


***


# List

[Code](https://github.com/CeriAvignon/FlashQuiz/blob/TVS/src/votingsession/List.java)

La série de questions.


### Attributs

Type                            | Nom                   | Description
--------------------------------|-----------------------|------------------------------------------------
Integer                         | id                    | [identificateur](#note-sur-les-identificateurs)
String                          | name                  | le nom de la série
User                            | creator               | le créateur de la série
Integer[]                       | questionsId           | la liste des id des questions
Vector\<[Question](#question)\> | questions             | la liste des questions associées
Boolean                         | isQuestionOrderRandom | indique si l'ordre des questions est aléatoire

### Fonctions

Retourne                        | Nom                      | Paramètres                      | Description
--------------------------------|--------------------------|---------------------------------|------------
void                            | addQuestion              | [Question](#question)           |


***


# Session

[Code](https://github.com/CeriAvignon/FlashQuiz/blob/TVS/src/votingsession/Session.java)

Cette classe regroupe les informations générales sur la session: son id, son nom, ainsi que son créateur (nom ou id d'utilisateur).

### Attributs

Type                  | Nom              | Description
----------------------|------------------|-----------------------------------------
Integer               | id               | l'identificateur de la session
String                | name             | le nom de la session
String                | nameCreator      | le nom du créateur de la session
String                | password         | le mdp pour accéder à la session de vote
Date                  | startingDate     | date du début de la session
[List](#list)         | list             | la liste des questions

### Fonctions


***


# UserAnswer

[Code](https://github.com/CeriAvignon/FlashQuiz/blob/TVS/src/votingsession/UserAnswer.java)

La réponse d'un votant à une question lors d'une session.

### Attributs

Type              | Nom        | Description
------------------|------------|------------------------------------------------------------------------------------------------------------
Integer           | questionId | l'identificateur de la question correspondante
String            | answer     | la réponse du votant, s'il s'agit d'un texte...
Vector\<Integer\> | answers    | la/les [réponse(s)](#answer) (sélectionnée(s) par le votant dans le cas d'une question à choix multiples)

### Fonctions


***


# Media

Un média (image, vidéo) dans l'énoncé d'une question.

### Attributs

Type              | Nom        | Description
------------------|------------|--------------------------
Integer           | id         | l'identificateur du média
String            | fileName   | nom fichier
String            | type       | type du fichier
String            | name       | nom du document

### Fonctions


***


# TODO

Il y a probablement d'autres choses à modifier, et qui ne sont pas listées ci-dessous. Il faut vérifier la concordance entre le code et les spécifications notées plus haut.

- [ ] Supprimer les accesseurs et les mutateurs de toutes les classes
- [ ] [Answer](#answer) : Ajouter l'attribut id
- [ ] [Question](#question) : Ajouter la fonction addAnswer()
- [ ] [Question](#question) : Ajouter les classes QuestionVoter & QuestionMaster
- [ ] [Session](#session) : renommer l'actuelle SessionBase en Session
- [ ] [Session](#session) : renommer currList en list
- [ ] [Session](#session) : retirer l'attribut currQuestion
- [ ] [VoterAnswer](#voteranswer) : renommer la classe UserAnswer en VoterAnswer
- [ ] [VoterAnswer](#voteranswer) : renommer l'attribut _'userAnswer'_ en _'answer'_
- [ ] [VoterAnswer](#voteranswer) : ajouter une fonction du style _'isCorrect()'_ permettant de vérifier si la réponse du votant est correcte
- [ ] [Media](media) : à implémenter
- [ ] __EL:__ Ajouter les constructeurs par défaut de toutes les classes. Par exemple le constructeur par défaut de la classe Question définit le titre en "Titre", l'énoncé en ("Enoncé"), avec une réponse (Answer) créée automatiquement, évaluée comme vrai et dont les champs sont remplis automatiquement...
