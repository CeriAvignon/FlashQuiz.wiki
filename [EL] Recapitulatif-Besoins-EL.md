				                                 
### 				BILAN DES BESOINS Groupe Edition 

CE DOCUMENT EST UNE TRACE ECRITE DE CE QUI A ETE CONVENU DANS NOTRE GROUPE. DES MODIFICATIONS 
PEUVENT ETRE PREVUES MAIS LES DECISIONS RELATIVES A CELLES-CI SERONT VUES COLLECTIVEMENT.
LA PLUPART DES ELEMENTS CI-DESSOUS ONT ETE DISCUTES AVEC CERTAINS MEMBRES REFERENTS DES AUTRES GROUPES A SAVOIR:

CHAMBON   BRICE

MOSHINA   ALEXANDRA

FOURNIE   LUC

HUOT      AMAURY

LEDOEUFF  SACHA

SARTORI   ADRIEN

GAUSSEN   JEAN-LOUP


--> Pour la classe Question (Abdeljalil Nioua, Kharmouch Anas) 

RESBDD                         RESBDD-05	           ROCK	               
envoie l'objet list à la BDD dans le cas d'un ajout.	
 
RESBDD	                        RESBDD-09	           ROCK	        Fonction: getQuestionById(int)   
Envoi id et reception du retour de la BDD. 

IG	IG-08		HUEBER	    
lorsque click sur "modifier question", créer une vue avec la
selection des questions à modifier, une vue avec un formulaire de modifications faites sur les questions, et  envoi de modifications que nous traiterons 

TVS	TVS-03		GAUSSEN	Voir QUESTION          
voir comment ils créent leurs questions 

TOUS	TOUTES		tous	             
Uniformiser les variables 

--> Pour la classe List (Snina Amine, Demogue Bruno) 
			 
RESBDD	RESBDD-06	GALY            
On envoie l'objet list à la BDD dans le cas d'un ajout.	
 
RESBDD	RESBDD-10	GALY	  getListById(int)    
 Envoi id et reception du retour de la BDD. 

IG	IG-08		HUEBER    ENVOI de la question 
lorsque click sur "ajout question" créer une vue qui affiche un bouton "ajouter à une liste" et "ajouter à une session" qui aura d'autres vues en conséquences pour nous envoyer l'id d'une liste et la ou les questions à ajouter.
 
TVS	TVS-02		GAUSSEN	  Voir SERIES	       
voir comment ils créent leurs séries.  

TOUS	TOUTES		tous	    
Uniformiser les variables 

	Spécifités pour DEMOGUE BRUNO: 	 
	--> getQuestionByIdList(int) : envoi id d'une liste, et attend la liste des questions qui y correspondent. 
	--> modifList(List)	: update sur les deux tables de l'objet List 
	--> deleteSessionList(int): supprime les liens listes-session. 
	--> deleteQUestionList(int): supprime les liens listes-question 
	--> deleteList(int): supprime la liste par son id 


--> Pour la classe Session (Le Veve Mathieu) 

RESBDD	RESBDD-11    MOSHINA	  Fonction: getSessionById(int, Session)    
Envoi id et une Session instanciée par défaut et reception d'une session remplie par la BDD. 

RESBDD	  Fonction: deleteSessionById(int) 
Envoi id et supprime la session liée. 

IG	IG-08	     HUEBER	       
lorsque click sur "ajout question" créer une vue qui affiche un bouton "ajouter à une liste" et "ajouter à  une session" qui aura d'autres vues en conséquences pour nous envoyer l'id d'une liste et la ou les questions à ajouter. 


  Spécifités pour LE VEVE Mathieu:
    --> IG: Il faudrait que vous prevoyiez un getter pour récupérer l'id de celui qui est connecté, que je puisse
    le récupérer pour :
    1. Initialiser ma session avec l'id de l'auteur (ce qui empêchera la session d'être modifiée par quiconque autre que id_author)

   --> RES-BDD : Il faudrait l'implémentation d'une fonction existSessionName(String name, int[] tabid) qui va aller chercher toutes les sessions ayant le meme nom "name", et à chaque match, remplir tabid (soit l'id de la session matchée), et à la fin du parcours BDD, renvoyée tabid. Si tabid vide c'est que la session name n'existe pas.
  
 POUR DE PLUS AMPLES INFORMATIONS, VEUILLEZ CONTACTER LE COORDINATEUR DU GROUPE LE VEVE MATHIEU.
 
