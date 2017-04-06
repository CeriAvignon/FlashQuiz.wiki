# Package `model.base`

Classe                            | Description
----------------------------------|----------------------------------------
[Answer](#baseanswer)             | une réponse à une question
[ListBase](#baselistbase)         | (__abstraite__) une liste des questions
[Media](#basemedia)               | un média (image, vidéo)
[QuestionBase](#basequestionbase) | (__abstraite__) une question
[SessionBase](#basesessionbase)   | (__abstraite__) une session de vote
[User](#baseuser)                 | un utilisateur


---


# Answer

Une réponse est définie par le créateur de la série de questions. Elle correspond soit à la bonne réponse à une question, soit à une ou plusieurs bonnes réponses proposées dans le cas d'une question à choix multiples.

La classe __Answer__ est utilisée dans la classe [session.Question](wiki/%5BTVS%5D-Modèles#question), qui contient une liste de réponses (`List<Answer>`).

La classe __Answer__ ne doit pas être confondue avec la classe [session.VoterAnswer](wiki/%5BTVS%5D-Modèles#sessionvoteranswer), qui définit une réponse effectivement envoyée par un utilisateur lors d'une session de vote.

### Attributs

Type   | Nom     | Description
-------|---------|-----------------------------------------
int    | id      | identificateur de la réponse
String | content | la réponse
bool   | state   | indique si la réponse est vrai ou fausse

### Fonctions

Retourne | Nom    | Paramètres  | Description
---------|--------|-------------|-------------------------------
.        | Answer |             | Constructeur
void     | save   |             | Sauvegarde l'objet dans la bdd


---


# ListBase

__Abstraite__. Une série de questions.

### Attributs

Type   | Nom     | Description
-------|---------|-------------------------------
int    | id      | identificateur
String | name    | le nom de la série
String | creator | le nom du créateur de la série

### Fonctions

Retourne | Nom      | Paramètres | Description
---------|----------|------------|-------------
.        | ListBase |            | Constructeur


---


# Media

Un média (image, vidéo) dans l'énoncé d'une question.
__TODO__

### Attributs

Type   | Nom        | Description
-------|------------|--------------------------
int    | id         | l'identificateur du média
String | fileName   | nom fichier
String | type       | type du fichier
String | name       | nom du document

### Fonctions

Retourne | Nom   | Paramètres | Description
---------|-------|------------|-------------
.        | Media |            | Constructeur


---


# QuestionBase

__Abstraite__. Une question présente un énoncé et possède un type (parmi 0=Free, 1=Radio, 2=Checkbox, 3=Number, 4=OrderedList). On peut définir le temps maximal alloué pour une question (0 = infini).

### Attributs

Type   | Nom           | Description
-------|---------------|------------------------------------------------------------------------------
int    | id            | identificateur
String | statement     | l'énoncé de la question
int    | type          | le type de la question
int    | allocatedTime | le temps maximal alloué pour répondre à la question, en secondes (0 = infini)

### Fonctions

Retourne | Nom          | Paramètres | Description
---------|--------------|------------|-------------
.        | QuestionBase |            | Constructeur


---


# SessionBase

__Abstraite__. Cette classe regroupe les informations générales sur la session: son identifiant, son nom, ainsi que d'autres informations.

### Attributs

Type   | Nom                   | Description
-------|-----------------------|-----------------------------------------------
int    | id                    | l'identificateur de la session
String | name                  | le nom de la session
String | creatorName           | le nom du créateur de la session
String | password              | le mdp pour accéder à la session de vote
Date   | startingDate          | date du début de la session
bool   | isQuestionOrderRandom | indique si l'ordre des questions est aléatoire

### Fonctions

Retourne | Nom         | Paramètres | Description
---------|-------------|------------|-------------
.        | SessionBase |            | Constructeur


---


# User

Cette classe regroupe les informations générales d'un utilisateur.

### Attributs

Type   | Nom       | Description
-------|-----------|------------
int    | id        | identifiant
String | firstName | prénom
String | name      | nom
String | login     | pseudo

### Fonctions

Retourne | Nom  | Paramètres | Description
---------|------|------------|-------------------------------
.        | User |            | Constructeur
void     | save |            | Sauvegarde l'objet dans la bdd
