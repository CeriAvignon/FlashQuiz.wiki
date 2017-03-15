SETTERS

void sendQuestion(Question question) {}  
Envoie une question seule à la BDD  
Si l'ID de la question est 0 : insère en tant que nouvelle question;  
Sinon : met à jour la question avec l'ID correspondant.

void sendList(List list) {}  
Envoie une liste à la BDD (une liste contient ses questions)  
Si l'ID de la liste est 0 : insère en tant que nouvelle liste;  
Sinon : met à jour la liste avec l'ID correspondant.  
Itère sur les questions pour les faire passer une par une à sendQuestion().  

void sendSession(Session session) {}  
Envoie une Session à la BDD (une session contient ses listes)  
Si l'ID de la session est 0 : insère en tant que nouvelle session;  
Sinon : met à jour la session avec l'ID correspondant.  
Itère sur les listes pour les faire passer une par une à sendList().  

GETTERS  

Question getQuestion(int id) {}  
Récupère la question avec l'ID id.  
Si rien n'est trouvé, lance une erreur NoEntity.  

List getList(int id) {}  
Récupère la liste avec l'ID id.  
Si rien n'est trouvé, lance une erreur NoEntity.  

Session getSession(int id) {}  
Récupère la session avec l'ID id.  
Si rien n'est trouvé, lance une erreur NoEntity. 

Méthodes à faire pour les autres groupes:
Getters "byId" et modifier les getters actuels pour qu'ils retournent tous les objets de la table concernée. (pour EL)
Getters pour obtenir la liste de tous les id d'un objet demandé. (pour IG)