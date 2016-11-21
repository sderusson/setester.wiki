Chaque utilisateur à un coefficient  
Chaque proposition, débat, argument, justification, lobby à un coefficient  

Les coefficients donnent un poids plus important aux personnes et permettent de faire évoluer une proposition en débat, argument, justification ou lobby.  

##proposition
Un vote est pondéré du poids du votant. un vote + signifie que l'on ajoute le poids du votant au coefficient
Le passage d'une proposition en débat, argument, justification ou lobby se déclenche par dépassement d'un coefficient et inversement une proposition peut être détruite parce qu'elle atteint 0.
Un argument est associé a une justification obligatoirement, jusqu'à sa publication l'argument et la justification ont le même vote, puis après publication une justification évolue à part entière.  

coefficient de passage = 10   
Le coefficient de passage est régulièrement recalculé en fonction du nombre d'utilisateurs et de l'activité du site moyen sur 10 jours glissants.  
On utilisera une constance à 10 pour commencer.  

coefficient de creation = coefficient de passage divisé par 2  

##utilisateur
Le poids du votant augmente lorsqu'une proposition atteint le score suffisant pour être publié et inversement lorsqu'une proposition est supprimée l'auteur de la proposition perd un point.  
Le poids d'une personne ne peut pas dépasser le poids nécessaire pour une publication, il faudra au moins 1 votes pour qu'une proposition soit publiée.  

Minimum = 0 l'utilisateur ne peut plus intervenir, son score remonte automatiquement après 24h à 1.  

Maximum = coefficient de publication de la proposition, moins le coefficient de creation, moins 1  pour qu'un vote soit obligatoire avant la publication d'une proposition.  

Le coefficient de l'utilisateur diminue automatiquement avec le temps d'inactivité, jusqu'à 1. Tous les 30 jours d'inactivité l'utilisateur perd un point de coefficient.  

##exemple
Un utilisateur A de coefficient 2 crée un argument avec sa justification.  
L'argument n'est pas encore publié et ne se trouve qu'au stade de proposition.  
Si le coefficient de création d'une proposition est 4 alors ici le coefficient initiale de la proposition sera 4+2 (coefficient de A) = 6.  
Si le coefficient de publication des arguments est 10 alors il suffit qu'une personne B ayant le coefficient 4 vote pour cette proposition pour qu'elle devienne un argument et soit publiée avec sa justification.  
A l'inverse si plusieurs personnes votent négativement et que la proposition atteint le coefficient de 0 alors l'utilisateur A verra son coefficient personnel diminuer à 1.  
