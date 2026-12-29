# TP Python – Structures de contrôle

## 1. Objectif
Ce programme permet de pratiquer les structures de contrôle en Python :
- `try / except` : gérer les erreurs.
- `if / else` : prendre une décision.
- `while` : répéter des instructions.
- `for` : parcourir une séquence.
- `enumerate()` : afficher les indices et les éléments d'une liste.
- `break` : arrêter une boucle.

## 2. Vérification de la note d'un étudiant

Le programme demande une note et vérifie si l'étudiant est admis ou refusé.

```python
seuil = 10

try:
    note = float(input("Entrez la note de l'étudiant : "))
except ValueError:
    print("Saisie invalide.")
    exit(1)

if note >= seuil:
    print("Admis")
else:
    print("Refusé")
```

## 3. Utilisation de la boucle while

Le programme demande un message jusqu'à ce que l'utilisateur tape le mot « stop ».

```python
mot_cle = "stop"
message = ""

while message.lower() != mot_cle:
    message = input("Tapez un message (ou 'stop' pour quitter) : ")
    if message.lower() != mot_cle:
        print(f"Vous avez saisi : {message}")

print("Boucle terminée, mot-clé détecté.")
```

## 4. Utilisation de la boucle for

Afficher les nombres de 1 à 5.

```python
for i in range(1, 6):
    print(f"Nombre {i}")
```

## 5. Utilisation de enumerate()

Parcourir une liste de fruits et afficher leur indice.

```python
fruits = ["pomme", "banane", "cerise"]

for index, fruit in enumerate(fruits):
    print(f"{index} -> {fruit}")
```

## 6. Gestion de plusieurs notes

Le programme demande plusieurs notes jusqu'à ce que l'utilisateur tape « stop ». Ensuite, il affiche le résultat de chaque étudiant.

```python
seuil = 10
notes = []

while True:
    entree = input("Entrez une note ou 'stop' : ").strip()

    if entree.lower() == "stop":
        break

    try:
        note = float(entree)
        notes.append(note)
    except ValueError:
        print("Valeur incorrecte, merci d'entrer un nombre.")

for index, note in enumerate(notes, start=1):
    statut = "Admis" if note >= seuil else "Refusé"
    print(f"Étudiant {index} : note {note} -> {statut}")
```

## 7. Conclusion

Ce TP permet de comprendre et de pratiquer les principales structures de contrôle en Python, notamment les conditions, les boucles, les listes et la gestion des erreurs.
