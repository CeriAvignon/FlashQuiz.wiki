# Services liés à la gestion des réponses d'un utilisateur lors d'une session.

- boolean verifyAnswer(VoterAnswer voterAns) : Vérifie si la réponse donnée est correcte. Appelée lorsque l'utilisateur valide sa réponse en cliquant sur le bouton d'envoi de réponse. (Utile pour le groupe IG)

- void setAllocatedTime(int timeLeft) : Définie le temps qui sera disponible pour répondre à une réponse. S'il est nul le temps disponible est infini (il faut que l'administrateur de la session passe manuellement à la question suivante). (Utile pour le déroulement)

- boolean isQuestionEnded() : Appelée en boucle lors d'une phase de réponse pour vérifier si une des trois conditions de fin de question a été remplie: temps écoulé, réponse envoyée, ou question passée (par l'utilisateur ou l'admin). (Utile pour le déroulement)

# Services liés au calcul des statistiques d'un utilisateur.

- double[] statResultUser(int resTrue, int resFalse) : Calcul le pourcentage de réponses correctes et de réponses fausses d'un utilisateur, puis renvoie un tableau à deux éléments: la 1er contient le pourcentage de réponses justes, le 2eme le pourcentage de réponses fausses. (Utile pour le groupe IG)

# Services liés au calcul des statistiques d'une session.

- double[] statMult(String[] prop, String[] resTrue, String[] resFalse) : Calcule le pourcentage de réponses correctes pour des questions de type QCM. Le 1er argument contient la liste des réponses, le 2eme et 3eme contiennent, respectivement, une liste des réponses qui sont correctes et la liste des réponses fausses. (Utile pour le groupe IG)

- double[] statResult(int resTrue, int resFalse) : %TODO%


