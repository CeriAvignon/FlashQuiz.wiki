# Composition de la base de donnée (Table : Attribut(s) de la table)
TABLE User_FQ :
* 	INT ID_User
*  	VARCHAR(32) First_Name
*  	VARCHAR(32) Last_Name
* 	VARCHAR(32) Login
*  	VARCHAR(32) Password
*  	INT Rank

***

TABLE Session_Metadata :
* 	INT ID_Session
* 	INT ID_User
* 	DATE Opening_Date
* 	DATE Closing_Date
* 	BOOL Type
* 	VARCHAR(48) Title
* 	VARCHAR(32) Password

***

TABLE Session_Content :
* 	INT ID_Session
* 	INT ID_List

***

TABLE List_Metadata :
* 	INT ID_List
* 	INT ID_User
* 	VARCHAR(32) Title

***

TABLE List_Content :
* 	INT ID_List
* 	INT ID_Question

***

TABLE Question :
* 	INT ID_Question
* 	INT Type
* 	TEXT Content
* 	INT ID_Media

***

TABLE Scores :
* 	INT ID_Session
* 	INT ID_User
* 	INT Score

***

TABLE Answer :
* 	INT ID_Answer
* 	INT ID_Question
* 	TEXT Content
* 	BOOl Correct

***

TABLE Media :
* 	INT ID_Media
* 	INT Type
* 	TEXT Content

***

TABLE VoterAnswer :
* 	INT ID_Session
* 	INT ID_Question
* 	INT ID_User
*         TEXT Content_FreeAnswer