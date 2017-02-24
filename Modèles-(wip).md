# Liste des classes / Modèles

Les classes de données utilisées dans l'application sont présentées ici, accompagnées de la liste de leurs attributs et de leurs fonctions publiques. Les classes spécifiques à un groupe (EL ou TVS) sont présentées à la suite de la classe abstraite dont elles héritent. Modifiez ce document à votre guise et faîtes remonter les problèmes si vous en rencontrez. Tout ce qui est indiqué ici est discutable!

Classe                            | Description
----------------------------------|-----------------------------------------------------
[Answer](#answer)                 | une réponse à une question
[List](#list)                     | une liste des questions
[Media](#media)                   | un média (image, vidéo) dans l'énoncé d'une question
[Question](#question)             | une question
[SessionBase](#sessionbase)       | une session de vote (informations de base)
[Session](#session-el)            | une session de vote
[VoterAnswer](#voteranswer)       | une réponse à une question d'un votant __(TVS)__

## Note sur la visibilité des attributs et des fonctions

Tous les attributs et toutes les méthodes listées ci-dessous sont considérés comme __publiques__. Ce document présente les modèles utilisés dans l'application (plus précisément dans la partie _contrôleur_), et n'a pas vocation à détailler le fonctionnement interne des classes.

### Note sur les identificateurs

Les identificateurs correspondent à ceux dans la base de données ou aux fichiers enregistrés en local.


***


# Answer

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


# List

__Abstraite__. Une série de questions.

### Attributs

Type                            | Nom                   | Description
--------------------------------|-----------------------|------------------------------------------------
Integer                         | id                    | [identificateur](#note-sur-les-identificateurs)
String                          | name                  | le nom de la série
String                          | creator               | le nom du créateur de la série (pour l'instant)

### Fonctions


***


# List (EL)

Hérite de [List](#list).

### Attributs

Type                            | Nom                   | Description
--------------------------------|-----------------------|------------------------------------------------
Integer[]                       | questionsId           | la liste des id des questions associées

### Fonctions

Retourne                        | Nom                      | Paramètres                      | Description
--------------------------------|--------------------------|---------------------------------|------------
void                            | addQuestion              | Integer                         |


***


## List (TVS)

Hérite de [List](#list).

### Attributs

Type                            | Nom                   | Description
--------------------------------|-----------------------|------------------------------------------------
Vector\<[Question](#question)\> | questions             | les objets question associés

### Fonctions

Retourne                        | Nom                      | Paramètres                      | Description
--------------------------------|--------------------------|---------------------------------|------------
                                | List                     | String name, String creatorName, Int[] questionsId | Constructeur 
void                            | addQuestion              | [Question](#question)           |


***


# Media

Un média (image, vidéo) dans l'énoncé d'une question.

### Attributs

Type              | Nom        | Description
------------------|------------|--------------------------
Integer           | id         | l'identificateur du média
String            | fileName   | nom fichier
String            | type       | type du fichier
String            | name       | nom du document?

### Fonctions


***


# Question

__Abstraite__. Une question présente un énoncé et possède un type (parmi "Free", "Radio", "Checkbox", "Number", "OrdoredList"). Elle contient également une liste de [réponses](#answer) possibles, c'est à dire qui peuvent être fausses ou non ; au moins l'une de ces réponses doit être juste. De plus, on peut définir le temps maximal alloué pour une question.

### Attributs

Type                                  | Nom                | Description
--------------------------------------|--------------------|-----------------------------------------------------------------
Integer                               | id                 | [identificateur](#note-sur-les-identificateurs)
String                                | title              | le titre de la question
String                                | statement          | l'énoncé de la question
String                                | type               | le type de la question
Integer                               | allocatedTime      | le temps maximal alloué pour répondre à la question, en secondes

### Fonctions


***


# Question (EL)

Hérite de [Question](#question).

### Attributs

Type                                  | Nom                | Description
--------------------------------------|--------------------|-----------------------------------------------------------------
Integer[]                             | answers            | la liste des réponses possibles

### Fonctions

Retourne                    | Nom              | Paramètres                  | Description
----------------------------|------------------|-----------------------------|---------------------------------------
void                        | addAnswer        | Integer                     | Ajoute une nouvelle réponse

***


# Question (TVS)

Hérite de [Question](#question).

### Attributs

Type                                  | Nom                | Description
--------------------------------------|--------------------|-----------------------------------------------------------------
Vector\<[Answer](#answer)\>           | answers            | la liste des réponses possibles

### Fonctions

Retourne                    | Nom              | Paramètres                  | Description
----------------------------|------------------|-----------------------------|---------------------------------------
                            | Question         | ..., Int[] answersId        | Constructeur 
void                        | addAnswer        | [Answer](#answer)           | Ajoute une nouvelle réponse

***


# SessionBase

Cette classe regroupe les informations générales sur la session: son id, son nom, ainsi que son créateur (nom ou id d'utilisateur). Elle peut être instanciée.

### Attributs

Type                  | Nom                   | Description
----------------------|-----------------------|-----------------------------------------
Integer               | id                    | l'identificateur de la session
String                | name                  | le nom de la session
String                | creatorName           | le nom du créateur de la session
String                | password              | le mdp pour accéder à la session de vote
Date                  | startingDate          | date du début de la session
Boolean               | isQuestionOrderRandom | indique si l'ordre des questions est aléatoire

### Fonctions


***


# Session (EL)

Hérite de [SessionBase](#sessionbase).

### Attributs

Type                  | Nom              | Description
----------------------|------------------|-----------------------------------------
Integer[]             | lists            | les liste de questions utilisées

### Fonctions

Retourne                    | Nom              | Paramètres                  | Description
----------------------------|------------------|-----------------------------|---------------------------------------
void                        | addList          | Integer                     | Ajoute une nouvelle liste de questions


***


# Session (TVS)

Hérite de [SessionBase](#sessionbase).

### Attributs

Type                    | Nom              | Description
------------------------|------------------|-----------------------------------------
Vector\<[List](#list)\> | lists            | les liste de questions utilisées

### Fonctions

Retourne                    | Nom              | Paramètres                  | Description
----------------------------|------------------|-----------------------------|---------------------------------------
void                        | addList          | [List](#list)               | Ajoute une nouvelle liste de questions


***


# VoterAnswer

La réponse d'un votant à une question lors d'une session.

### Attributs

Type              | Nom        | Description
------------------|------------|------------------------------------------------------------------------------------------------------------
Integer           | questionId | l'identificateur de la question correspondante
String            | answer     | la réponse du votant, s'il s'agit d'un texte...
Vector\<Integer\> | answers    | la/les [réponse(s)](#answer) (sélectionnée(s) par le votant dans le cas d'une question à choix multiples)

### Fonctions


***


# TODO

La tâche principale est de faire coïncider le code avec ce qui a été présenté ci-dessus. La liste des tâches ci-dessous présente quelques détails, mais il peut en manquer (beaucoup).

- [ ] passer tous les attributs listés ici en publique
- [ ] Supprimer les accesseurs et les mutateurs de toutes les classes
- [ ] [Answer](#answer) : Ajouter l'attribut id
- [ ] [Question](#question) : Ajouter la fonction addAnswer()
- [ ] <strike>[Question](#question) : Ajouter les classes QuestionVoter & QuestionMaster</strike>
- [ ] [SessionBase](#sessionbase) : renommer currList en lists
- [ ] [SessionBase](#sessionbase) : retirer l'attribut currQuestion
- [ ] [SessionBase](#sessionbase) : déplacer l'attribut isQuestionOrderRandom de List dans SessionBase.
- [ ] [VoterAnswer](#voteranswer) : renommer la classe UserAnswer en VoterAnswer
- [ ] [VoterAnswer](#voteranswer) : renommer l'attribut _'userAnswer'_ en _'answer'_
- [ ] [VoterAnswer](#voteranswer) : ajouter une fonction du style _'isCorrect()'_ permettant de vérifier si la réponse du votant est correcte
- [ ] [Media](media) : à implémenter
- [ ] implémenter les constructeurs (par défaut) pour chaque groupe

Exemple de constructeurs par défaut pour EL: pré-remplissage des champs (Titre, énoncé, 1 réponse vraie ajoutée lors de la création d'une nouvelle question, etc.)
