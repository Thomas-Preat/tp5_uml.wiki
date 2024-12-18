# Images des differents diagrammes :

[Lien vers la video](https://youtu.be/6Upnsdn6FTw)


## Classe Email
![new_uml_mail](https://github.com/user-attachments/assets/87d7bdf5-0cc9-4422-87fc-52d1f62c4fbe)

Les relations entre Email et les classes Titre et Texte sont des compositions car leur cycle de vie est lié à celui de l'Email, si l'on supprime l'email, le titre et le texte de cet email disparaissent avec ce qui n'est pas le cas du reste.<\br>
Soit le titre et le texte existent, soit ils n'existent pas, il ne peut pas y en avoir plusieurs.

Les adresses mail sont utilisées en tant qu'associations vu que l'email utilise simplement des données venant de la classe mais ne possède pas l'objet. Leur cycle de vie n'est pas non plus lié.<\br>
Une adresse peut être utilisée comme source ou comme destinataire dans plusieurs mail et plusieurs destinaires peuvent être sélectionnés  alors qu'une seule peut servir de source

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
[tp5_classe_uml_thomas_preat.pdf](https://github.com/user-attachments/files/18168269/tp5_classe_uml_thomas_preat.pdf)
![image](https://github.com/user-attachments/assets/ef5efaa2-3d0d-4ba8-8dfc-22d378d0e32d)

