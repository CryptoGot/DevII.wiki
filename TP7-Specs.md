# Documentation - Classe Fraction
Cette documentation détaille l'implémentation de la classe `Fraction` dans le cadre du TP7. L'objectif est de démontrer la maîtrise des spécifications, de la programmation défensive, et de la gestion des exceptions en Python.
## Commentaires sur l'implémentation
- La classe `Fraction` gère automatiquement la simplification des fractions lors de leur création ou modification.
- Les opérations mathématiques sont implémentées avec une surcharge des opérateurs (`+`, `-`, `*`, `/`, `==`, etc.).
- La méthode `_simplify` utilise la fonction `gcd` pour assurer que chaque fraction est simplifiée.
- Les exceptions (`TypeError`, `ValueError`, `ZeroDivisionError`) permettent de gérer les cas particuliers de manière robuste.
## Historique des modifications
- **Version initiale :** Implémentation des méthodes de base et des opérations.
- **Version révisée :**
  - Ajout des annotations de type.
  - Respect des règles PEP8.
  - Ajout d'une gestion robuste des cas limites.
## Classe spécifiée
[lien vers les specs](https://github.com/CryptoGot/DevII/blob/main/DevII/TP7/fraction.py)
## Classe implémentée
[lien vers l implémentation](https://github.com/CryptoGot/DevII/blob/main/DevII/TP7/fraction.py)
## Code test
[lien vers le code test](https://github.com/CryptoGot/DevII/blob/main/DevII/TP7/main.py)
## Vidéo
[lien vers la vidéo démonstration](https://ephec-my.sharepoint.com/:v:/g/personal/he202289_students_ephec_be/EWEJTM3p1htNlHriWHPDGYEBhuAiN9crbXxHZC_PAy-DKw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=FX0euF)