# Services TVS

Le groupe TVS propose les services ci-dessous (susceptibles d'évoluer).  
Ils se répartissent dans trois contrôleurs différents: [`SessionMaster`](#actions-du-contrôleur-sessionmaster), [`SessionVoter`](#actions-du-contrôleur-sessionvoter) et [`Statistics`](#actions-du-contrôleur-statistics).

Les actions des contrôleurs correspondent à des fonctions appelées par les vues (__IG__).  
Elles s'utilisent ainsi: SessionMaster.nomAction(...)

Ce document ne présente pas l'ensemble des fonctions de nos contrôleurs. La liste complète peut se trouver [ici](wiki/%5BTVS%5D-Contrôleurs-Session).


## Actions du contrôleur `SessionMaster`

- [ ] __initialize__*(String name, String password, Integer[] listsIds, Boolean questionOrderIsRandom)*

> Définit les principaux attributs de la session.  
> Récupère les questions associées aux listes de questions dont on a reçu les ids.  
> Met les questions dans le désordre si questionOrderIsRandom est à vrai.  
> Démarre le serveur et attend la connexion de participants (clients).

- [ ] __startSession__*()*

> Le serveur n'accepte plus de nouvelle connexion.  
> Débute la première question.

- [ ] __startNextQuestion__*()*

> Envoie la prochaine question aux participants et démarre le timer (si la question a un temps limité).  
> Affiche l'énoncé de la question.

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



## Actions du contrôleur `SessionVoter`

- [ ] __initialize__*(String name, QuestionList list)*

> Initialise les principaux attributs de la session côté votant.
> Affiche une vue en attendant le numéro de la première question.

- [ ] __startQuestion__*(Integer questionId)*

> Démarre la question avec l'identifiant indiqué.  
> Démarre le timer si la question n'accorde qu'un temps limité.  
> Appelle la vue correspondant au type de question.  
> Appelée par requête par SessionMaster (donc entrée à ajouter dans interpreter).

- [ ] __sendAnswer__*(Answer answer)*

> Envoie une réponse à la question courante à SessionMaster (en appelant l'action setVoterAnswer).  
> Affiche une vue en attendant la fin de la question.

- [ ] __endQuestion__*()*

> Met fin à la question. Arrête le timer s'il n'est pas déjà arrêté.  
> Affiche le résultat pour le votant (réponse correcte ou non).  
> Peut être appelée par SessionMaster (donc entrée à ajouter dans interpreter).

- [ ] __endSession__*()*

> Affiche les statistiques finales du votant (pour l'ensemble des questions).  
> La vue doit afficher un bouton pour quitter la session.  
> Sauvegarder les réponses de l'utilisateur, et le résultat total de la session dans la bdd locale?



## Actions du contrôleur `Statistics`

> A définir.



## Ancien

```
## Services liés à la gestion des réponses d'un utilisateur lors d'une session.

- [ ] __Boolean verifyAnswer__*(VoterAnswer voterAns)*

> Vérifie si la réponse donnée est correcte. Appelée lorsque l'utilisateur valide sa réponse en cliquant sur le bouton d'envoi de réponse. (Utile pour le groupe IG)

- [ ] __void setAllocatedTime__*(int timeLeft)*

> Définie le temps qui sera disponible pour répondre à une réponse. S'il est nul le temps disponible est infini (il faut que l'administrateur de la session passe manuellement à la question suivante). (Utile pour le déroulement)

- [ ] __Boolean isQuestionEnded__*()*

> Appelée en boucle lors d'une phase de réponse pour vérifier si une des trois conditions de fin de question a été remplie: temps écoulé, réponse envoyée, ou question passée (par l'utilisateur ou l'admin). (Utile pour le déroulement)

## Services liés au calcul des statistiques d'un utilisateur.

- [ ] __double[] statResultUser__*(int resTrue, int resFalse)*

> Calcul le pourcentage de réponses correctes et de réponses fausses d'un utilisateur, puis renvoie un tableau à deux éléments: la 1er contient le pourcentage de réponses justes, le 2eme le pourcentage de réponses fausses. (Utile pour le groupe IG)

## Services liés au calcul des statistiques d'une session.

- [ ] double[] statMult(String[] prop, String[] resTrue, String[] resFalse)

> Calcule le pourcentage de réponses correctes pour des questions de type QCM. Le 1er argument contient la liste des réponses, le 2eme et 3eme contiennent, respectivement, une liste des réponses qui sont correctes et la liste des réponses fausses. (Utile pour le groupe IG)

- [ ] double[] statResult(int resTrue, int resFalse)

> %TODO%
```