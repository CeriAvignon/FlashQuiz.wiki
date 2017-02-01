# WIP - Proposition d'organisation des packages pour l'application:

```
src
├───┐ client
│   ├─── Client.java
│   ├──┐ controller
│   │  ├─── Edit.java
│   │  ├─── General.java
│   │  ├─── MainController.java
│   │  ├─── SessionMaster.java
│   │  └─── SessionVoter.java
│   ├──┐ view-android
│   │  └─── ...
│   └──┐ view-desktop
│      └─── ...
│
├───┐ lib
│   └──┐ net
│      ├─── Request.java
│      └─── SocketStreams.java
│
├───┐ model
│   ├─── Answer.java
│   ├─── List.java
│   ├─── Media.java
│   ├─── Question.java
│   ├─── SessionBase.java
│   ├─── Session.java
│   ├─── User.java
│   ├─── UserAnswer.java
│   └─── ...
│
└───┐ server
    │
    ├──┐ controller
    │  ├─── MainController.java
    │  ├─── SessionMaster.java
    │  └─── SessionVoter.java
    │
    ├──┐ lib
    │  ├───┐ context
    │  │   ├─── ClientHandler.java
    │  │   └─── DB.java
    │  │
    │  └─── SessionServer.java
    │
    ├──┐ model
    │  ├──┐ table
    │  │  ├─── AnswerTable.java
    │  │  ├─── ListTable.java
    │  │  ├─── QuestionTable.java
    │  │  ├─── SessionTable.java
    │  │  ├─── UserAnswerTable.java
    │  │  ├─── UserTable.java
    │  │  └─── ...
    │  │
    │  └─── SessionServer.java
    │
    └─── Server.java
```
