# Déroulement d'une session

## Session utilisateur

```
- Initialisation de la session (après avoir entré un mot de passe, s'il y a)
- Réception de la série de questions de la part du serveur
- Attente de la connexion des autres participants...
- Démarrage de la session + démarrage timer général (s'il y a)
- Question: [boucle: tant qu'il reste des questions non votées]
	- Réception du numéro de la question de la part du serveur
	- Affichage énoncé + lancement timer question
	- Attente de la confirmation d'envoi de la réponse de l'utilisateur...
	- Envoi de la réponse au serveur
	- [Attente de la fin de la question...]
	- Affiche le résultat (si la réponse envoyée était correcte ou non)
	- Attente du signal du serveur avant le passage à la question suivante
- Affichage des statistiques générales (utilisateur) de la session
- Fin de session
```


## Créateur de la session

```
- Création/Ouverture d'une session associée à une série de questions
- Réception de la série de questions de la part du serveur
- Attente de la connexion de participants...
- Démarrage de la session + démarrage timer général (s'il y a)
- Question: [boucle: tant qu'il reste des questions non votées]
	- Réception du numéro de la question de la part du serveur
	- Affichage énoncé + lancement timer question
	- Attente... (attend la fin du timer, que tous les votants ont envoyé leur réponse, ou que le créateur
	de la session force le passage)
	- Réception des statistiques des participants traitées par le serveur
	- Affichage des statistiques
	- Attente avant le passage à la question suivante
- Affichage des statistiques générales de la session
- Fin de session
```

## Serveur

```
- Ouverture de la session
- Attente de connexion des participants... (avec mdp)
- Démarrage de la session de vote [première question] (n'accepte plus de participants,
n'apparaît plus dans la liste des sessions ouvertes)
- Question: [boucle: tant qu'il reste des questions non votées]
	- Envoi l'id de la question suivante aux participants et au créateur de la session (aléatoire ou défini)
	- Attente de la fin de la question (tous les votants ont envoyé leur réponse, le créateur de la session
	a forcé la fin de question (ici il n'y a pas de timer)) et réception des réponses des votants
	- Pour chaque réponse reçue, vérifie si elle est correcte ou non
	- Mise à jour des statistiques
- Sauvegarde des résultats dans la bdd (ou après chaque question?)
- Envoi des statistiques générales de la session à Session_Creator
- Envoi des statistiques pour la session aux Session_Voter
```
