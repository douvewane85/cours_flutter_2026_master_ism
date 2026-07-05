# 📌 Séquence 2 : Système de Gestion Académique (POO, SOLID, Dart Moderne & Asynchronisme)

## 🎯 Objectif
L'objectif de cette séquence est de réaliser une application console de gestion des étudiants d'une classe. Ce projet permettra de combiner tous les concepts clés de Dart vus jusqu'à présent : **Programmation Orientée Objet (POO)**, **Principes SOLID**, **Dart Moderne (Records, Patterns, Extensions)**, et **Asynchronisme (Futures, Streams, Isolates)**.

---

## ⚙️ Spécifications du Modèle de Données

Vous devez implémenter les classes suivantes en respectant les concepts de la POO :
1. **Classe `Note`** :
   - Attributs : `String matiere`, `double valeur`.
   - Contrôle d'accès : La valeur de la note doit être comprise entre `0.0` et `20.0`.
2. **Classe Abstraite `Personne`** :
   - Attributs : `final String id` (identifiant unique), `String nom`, `int age`.
   - L'âge doit être strictement positif ($> 0$).
3. **Classe `Etudiant`** :
   - Hérite de `Personne` (via `extends` et appel à `super`).
   - Attributs : Possède une liste privée de notes (`List<Note> _notes`).
   - Propose un getter public pour accéder à la liste des notes en lecture seule.
   - Propose des getters/setters ou des méthodes pour ajouter une note et calculer la moyenne individuelle de l'étudiant.

---

## 🛠️ Concepts Avancés à Mobiliser

### 1. Programmation Orientée Objet (POO) & SOLID
- **Encapsulation** : Attributs privés préfixés par `_` et accès contrôlés via des getters/setters publics.
- **Héritage** : Spécialisation de la classe `Personne` en `Etudiant`.
- **DIP (Dependency Inversion)** : La logique de gestion doit être isolée dans un service ou dépôt dépendant d'une interface d'abstraction (ex : `ServiceGestionAcademique`).

### 2. Dart Moderne (Records, Patterns & Extensions)
- **Records (Tuples)** : Les méthodes d'opérations doivent retourner un Record `(bool success, String message)` pour encapsuler le résultat.
- **Extension Methods** : Écrire une méthode d'extension sur la classe `double` (ou sur la classe `Etudiant`) pour formater les moyennes ou ajouter des utilitaires.
- **Pattern Matching (Switch Expression)** : Utiliser un `switch` expression pour attribuer une appréciation à chaque note :
  - `>= 16 && <= 20` $\rightarrow$ "Excellent"
  - `>= 14 && < 16` $\rightarrow$ "Bien"
  - `>= 12 && < 14` $\rightarrow$ "Assez Bien"
  - `>= 10 && < 12` $\rightarrow$ "Passable"
  - `< 10` $\rightarrow$ "Insuffisant"

### 3. Asynchronisme (Futures, Streams & Isolates)
- **Futures (async/await)** : Simuler une attente de chargement d'une seconde (accès BDD simulé) lors de l'enregistrement ou de la récupération des données.
- **Streams (Broadcast)** : Utiliser un `StreamController.broadcast()` pour diffuser un événement de log à chaque fois qu'une note est ajoutée à un étudiant (écouteurs multiples : affichage console et journalisation).
- **Isolates (`Isolate.run()`)** : Déporter le calcul de la moyenne de la classe ou le tri des étudiants pour trouver le meilleur dans un Isolate séparé afin de ne pas bloquer l'Event Loop.

---

## ⚙️ Spécifications du Menu Interactif (CLI)

Le programme doit tourner en boucle asynchrone et proposer les fonctionnalités suivantes :
```text
** Menu Gestion Académique **
1. Ajouter un étudiant
2. Afficher les étudiants
3. Ajouter une note à un étudiant
4. Afficher les notes d'un étudiant avec appréciation
5. Supprimer un étudiant
6. Afficher le meilleur étudiant de la classe
7. Afficher la moyenne générale de la classe
8. Quitter
```

---

## 📝 Travail demandé

1. Implémentez les modèles métiers (`Note`, `Personne`, `Etudiant`) avec encapsulation rigoureuse et assertions de validation dans les constructeurs (ex: note entre 0 et 20).
2. Déclarez une interface `RepositoryEtudiant` et son implémentation en mémoire `InMemoryRepository` contenant la liste des étudiants.
3. Écrivez un service asynchrone qui expose le flux de notifications des notes (Broadcast Stream) et implémente les cas d'utilisation métier.
4. Dans le fichier `main()`, implémentez la boucle interactive console en gérant le menu avec un `switch` expression moderne et en utilisant `await` pour chaque opération métier asynchrone.
