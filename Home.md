# Images des differents diagrammes :

[Lien vers la video](https://youtu.be/oP5ed4fpYnM)


## Classe Email
![corrected_mail](https://github.com/user-attachments/assets/3efbe293-c20f-41e4-9852-bea106de1b0b)


Les relations entre Email et les classes Titre et Texte sont des compositions car leur cycle de vie est lié à celui de l'Email, si l'on supprime l'email, le titre et le texte de cet email disparaissent avec ce qui n'est pas le cas du reste.</br>
Soit le titre et le texte existent, soit ils n'existent pas, il ne peut pas y en avoir plusieurs.

Les adresses mail sont utilisées en tant qu'associations vu que l'email utilise simplement des données venant de la classe mais ne possède pas l'objet. Leur cycle de vie n'est pas non plus lié.<\br>
Une adresse peut être utilisée comme source ou comme destinataire dans plusieurs mail et plusieurs destinaires peuvent être sélectionnés  alors qu'une seule peut servir de source.

Les pièces jointes sont reliées par une agrégation car elles peuvent exister de manière indépendante d'un email comme un fichier sur un disque qui purrait être attaché à différents emails.<\br>
Il y a une relation Tout/Partie dans le sens où les pièces jointes appartient à l'email sans que leur cycle de vie y soit entièrement lié.<\br>
Il peut également n'y avoir aucune, ou plusieurs pièces jointes

## Classe Animal
[tp5_animal_uml_thomas_preat.pdf](https://github.com/user-attachments/files/18168021/
tp5_animal_uml_thomas_preat.pdf)
![image](https://github.com/user-attachments/assets/2f54b9d5-1a67-4232-9e7d-0bd6b73df910)


Tete, Corps et Pattes sont associés par composition à l'animal car ils ne peuvent pas exister indépendamment de l'animal, si il est détruit, sa tête est également détruite etc...(Peut être pas dans certains cas, mais on en conviendra que ça serait un peu morbide)<\br>
Il faut que l'animal possède une tête et un corps, mais certains animaux comme les serpents peuvent ne pas avoir de pattes, ou en avoir jusqu'à 1000 comme le scolopendre (il pourrait exister des exceptions mais dans ce cas ci j'ai préféré généraliser).

La relation entre Habitat et Animal est une aggrégation car un habitat peut exister indépendamment de l'animal qui lui "occupe" simplement cet habitat, il en fait partie sans être un morceaux constituant.<\br>
Un habitat n'est pas détruit si l'animal disparait et plusieurs animaux peuvent habiter le même lieu.

Les classes Carnivore et Herbivore héritent de la classe Animal car pour être un carnivore ou un herbivore il faut d'abord être un animal et ensuite spécifier son régime, ils partagent les caractéristiques communes de la classe Animal (nom, reproduction,etc) mais ajoutent des attributs spécifiques par rapport à leur régime.<\br>

## Classe Groupe (Classe/Prof/Eleve)
![corrected_class](https://github.com/user-attachments/assets/b3cc7d45-9dbe-4f1d-89db-582f1a9b6586)


Le lien d'héritage entre Personne, Eleve et Prof signifie que Eleve et Prof sont des spécialisations de la classe Personne. Un élève ou un professeur est avant tout une personne, ils partagent des caractéristiques communes (nom, prenom, etat_civil).<\br>
Cela permet d'éviter le doublage du code pour les classes qui héritent de la classe mère.<\br>
On leur ajoute ensuite leurs attributs propres : 'niveau' pour un élève et 'matiere' pour un professeur.

Les liens entre la classe Groupe et les classes Prof et Eleve sont des agrégations car il y a une relation Tout/Partie entre eux, un groupe utilise un professeur, mais le professeur ne va pas cesser d'exister si le groupe est supprimé.<\br>
Pour les élèves l'explication est pareille, un groupe va être composé d'élèves mais les élèves ne se volatilisent pas si leur groupe n'existe plus.</br>
Il ne peut y avoir qu'un seul professeur dans un groupe (compliqué de donner cours sinon) Un même prof peut aussi donner cours à plusieurs groupes<\br>
Les élèves, en revanche, ne peuvent être assignés qu'à un seul groupe, et un groupe doit avoir au moins 1 élève et un maximum de 30.

Le lien d'assoctiation entre la classe Personne et la classe Adresse a été choisit car Personne utilise simplement des données venant de Adresse mais ne possède pas l'objet. Leur cycle de vie n'est pas non plus lié.<\br>
Pour les cardinalités, une personne ne peut avoir qu'une seule adresse, mais plusieurs personnes peuvent habiter au même endroit et avoir la même adresse.
