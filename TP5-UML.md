# Justification et explications des diagrammes UML
## Diagramme UML : Animal et ses relations
Ce diagramme modélise une hiérarchie simple basée sur une classe principale Animal. Voici les points importants :
![Capture d'écran 2025-01-02 234003](https://github.com/user-attachments/assets/7bca9351-7a32-418b-9b2d-dc1e454b675a)

### Classes et relations
- La classe Animal est la classe de base. Elle contient un attribut habitat (de type Habitat) pour indiquer où vit l'animal.
- Animal est spécialisé en deux sous-classes :
Carnivore
Herbivore
- Ces sous-classes héritent de la méthode manger() et peuvent la personnaliser selon leur régime alimentaire.
### Composition
Animal est composé de plusieurs parties essentielles :
- Une Tête (1..1).
- Un Corps (1..1).
- Une liste de Membres (1..n), représentant par exemple les pattes.
### Cardinalités
- Chaque Animal a exactement une tête et un corps.
-Un animal peut avoir plusieurs membres (minimum 1).
### Justification
Ce modèle respecte une organisation claire, où chaque partie de l'animal est bien définie et reflète une relation logique :
- La composition est utilisée pour signifier que Tête, Corps, et Membres sont essentiels pour un animal.
- L'héritage simplifie l'extension avec de nouveaux types d'animaux.
## Diagramme UML : Email et Fichiers joints
Ce diagramme représente un système d'envoi d'e-mails contenant potentiellement des fichiers joints.
![Capture d'écran 2025-01-02 235603](https://github.com/user-attachments/assets/c85c834b-f587-40f1-af0e-6a79ed3aaaaa)

### Classes et relations
La classe Email contient les informations principales d’un message :  
- titre
- texte
- expéditeur
- destination
Email est associé à FichierJoint, qui représente les fichiers attaché  
- Chaque fichier joint possède un nom, un type et une taille.
### Cardinalités
- Un email peut contenir entre 0 et plusieurs fichiers joints (0..n).
### Justification
- Le modèle est simple et extensible, permettant de gérer des emails avec ou sans fichiers attachés.
- La relation entre Email et FichierJoint est une association normale car les fichiers attachés ne sont pas nécessaires à tous les emails.
## Diagramme UML : Classe et ses relations
Ce diagramme illustre une organisation en classe (éducation).
![Capture d'écran 2025-01-03 004410](https://github.com/user-attachments/assets/5cc7feaf-45ca-4856-82c1-dc1b49df1db8)
### Classes et relations
- Classe contient des élèves (Eleve) et un professeur (Professeur).
- Un professeur est unique pour chaque classe (1..1).
- Une classe peut avoir jusqu'à 30 élèves (0..30).
- Chaque élève et chaque professeur a un dossier personnel (DossierPersonnel), contenant des informations comme etatCivil et coordonnees.
### Cardinalités
- Chaque élève et chaque professeur a exactement un dossier personnel (1..1).
- Une classe doit avoir un professeur, mais peut exister sans élèves (par exemple, en préparation).
### Justification
- Ce modèle met l'accent sur la composition pour refléter le lien fort entre une classe et ses membres (élèves, professeur).
- La cardinalité limite le nombre d’élèves, rendant le modèle réaliste.
## Implémentation en Python
Les diagrammes UML ont été traduits en classes Python avec les relations et cardinalités respectées.  
[lien vers le code animal](https://github.com/CryptoGot/DevII/blob/main/DevII/TP5/animal.py)  
[lien vers le code Email](https://github.com/CryptoGot/DevII/blob/main/DevII/TP5/Email.py)  
[lien vers le code Classe](https://github.com/CryptoGot/DevII/blob/main/DevII/TP5/Classe.py)  
## Points clés :
- Héritage : Utilisé pour Animal, Carnivore, et Herbivore.
- Composition : Implémentée pour les parties d’un animal (Tête, Corps, Membres) et pour l’association entre Eleve et DossierPersonnel.
- Cardinalités : Respectées grâce à des validations dans les constructeurs ou lors de l'ajout d'éléments (exemple : limiter à 30 élèves par classe).
## Vidéo
[lien vers la vidéo](https://ephec-my.sharepoint.com/:v:/g/personal/he202289_students_ephec_be/EfA2UPwhMuhOiCugQvgUr9cBvSYEHxyOQnlHXo5dOFXXjw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=dtS4Px)

