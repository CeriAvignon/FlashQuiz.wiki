# Composition de la base de donnée (Table : Attribut(s) de la table)
TABLE User_FQ :
	INT ID_User
	VARCHAR(32) First_Name
	VARCHAR(32) Last_Name
	VARCHAR(32) Login
	VARCHAR(32) Password
	INT Rank 					//Droit/Pouvoir, admin/utilisateur normal

TABLE Session_Metadata :
	INT ID_Session
	INT ID_User
	DATE Opening_Date
	DATE Closing_Date
	BOOL Type					//Session Live, ou Session Libre
	VARCHAR(48) Title
	VARCHAR(32) Password

TABLE Session_Content :
	INT ID_Session
	INT ID_List

TABLE List_Metadata :			//Infos générales des Lists (titre...)	/ Liste, certain apelle sa serie , je vous mets d'accord c'est Liste
	INT ID_List
	INT ID_User
	VARCHAR(32) Title

TABLE List_Content :			//Contenu (questions dans la List)
	INT ID_List
	INT ID_Question

TABLE Question :
	INT ID_Question
	INT Type					//radio, checkbox, etc
	TEXT Content
	INT ID_Media

TABLE Scores :
	INT ID_Session
	INT ID_User
	INT Score

TABLE Answer :# Composition de la base de donnée (Table : Attribut(s) de la table)
TABLE User_FQ :
	INT ID_User
	VARCHAR(32) First_Name
	VARCHAR(32) Last_Name
	VARCHAR(32) Login
	VARCHAR(32) Password
	INT Rank 					//Droit/Pouvoir, admin/utilisateur normal

TABLE Session_Metadata :
	INT ID_Session
	INT ID_User
	DATE Opening_Date
	DATE Closing_Date
	BOOL Type					//Session Live, ou Session Libre
	VARCHAR(48) Title
	VARCHAR(32) Password

TABLE Session_Content :
	INT ID_Session
	INT ID_List

TABLE List_Metadata :			//Infos générales des Lists (titre...)	/ Liste, certain apelle sa serie , je vous mets d'accord c'est Liste
	INT ID_List
	INT ID_User
	VARCHAR(32) Title

TABLE List_Content :			//Contenu (questions dans la List)
	INT ID_List
	INT ID_Question

TABLE Question :
	INT ID_Question
	INT Type					//radio, checkbox, etc
	TEXT Content
	INT ID_Media

TABLE Scores :
	INT ID_Session
	INT ID_User
	INT Score

TABLE Answer :
	INT ID_Answer
	INT ID_Question
	TEXT Content
	BOOl Correct

TABLE Media :
	INT ID_Media
	INT Type
	TEXT Content				//url, ou chemin local

TABLE VoterAnswer :
	INT ID_Session
	INT ID_Question
	INT ID_User
        TEXT Content_FreeAnswer
	INT ID_Answer
	INT ID_Question
	TEXT Content
	BOOl Correct

TABLE Media :
	INT ID_Media
	INT Type
	TEXT Content				//url, ou chemin local

TABLE VoterAnswer :
	INT ID_Session
	INT ID_Question
	INT ID_User
        TEXT Content_FreeAnswer