# 📖 Chapitre 1 : Syntaxe et Structures de Base en Dart

## 1. Introduction à Dart
Dart est un langage de programmation moderne, fortement typé, développé par Google. Il est optimisé pour le développement d'applications clientes rapides (notamment avec le framework Flutter).

### Types de compilation :
- **JIT (Just-In-Time)** : Utilisé pendant le développement. Il permet le rafraîchissement rapide du code (*Hot Reload*).
- **AOT (Ahead-Of-Time)** : Compile le code directement en code machine natif pour la production, garantissant des performances maximales.

---

## 2. Les types en Dart
En Dart, tout est un objet (héritant de la classe `Object`). Les principaux types intégrés sont :

- **Nombres** : 
  - `int` : Représente les nombres entiers (ex: `10`, `-5`).
  - `double` : Représente les nombres à virgule flottante (ex: `3.14`, `-0.5`).
  - `num` : Type parent de `int` et `double`. Une variable de type `num` peut contenir un entier ou un décimal.
- **Chaînes de caractères** :
  - `String` : Représente une séquence de caractères UTF-16 (ex: `"Alice"`, `'Dart'`). Supporte l'interpolation avec `$` (ex: `"Hello $nom"`).
- **Booléens** :
  - `bool` : Représente uniquement deux valeurs littérales : `true` et `false`.
- **Objets & Génériques** :
  - `Object` : Classe de base pour tous les types non nullables.
  - `Null` : Type représentant l'absence de valeur.
  - `void` : Utilisé pour indiquer qu'une fonction ne retourne aucune valeur.

---

## 3. Variables et Déclarations
- **`var`** : Permet le typage implicite (inférence). Dart devine le type lors de la première assignation. Le type ne peut plus être modifié par la suite.
- **`final`** : Utilisé pour les variables dont la valeur ne change pas après initialisation. La valeur est déterminée au moment de l'exécution (*Runtime*).
- **`const`** : Déclare des constantes de compilation. La valeur doit être connue à l'avance lors de la compilation (*Compile-time*).
- **`dynamic`** : Désactive le contrôle de type à la compilation. À utiliser avec prudence car cela augmente les risques d'erreurs en production.

```dart
void main() {
  var nom = "Alice";      // Inférence de type (String)
  final date = DateTime.now(); // Déterminé à l'exécution
  const pi = 3.14159;     // Figé à la compilation
  dynamic valeur = 10;
  valeur = "Dix";         // Autorisé avec dynamic
}
```

---

## 4. Sound Null Safety
Dart intègre la sécurité des valeurs nulles par défaut (*Sound Null Safety*). Cela signifie que le compilateur garantit qu'une variable ne peut pas causer d'erreur de pointeur nul (`NullPointerException`) si son type n'est pas explicitement marqué comme autorisant `null`.

- **Type Nullable (`?`)** : Autorise une variable à contenir la valeur `null` (ex : `String? nom`).
- **Coalescence des nuls (`??`)** : Fournit une valeur de repli si l'expression de gauche est nulle (ex : `String nomDefaut = nomSaisi ?? "Anonyme";`).
- **Assertion non-nulle (`!`)** : Force la conversion d'un type nullable en non-nullable. À utiliser uniquement si vous êtes absolument sûr que la valeur n'est pas nulle (sinon, cela générera un crash à l'exécution).
- **Initialisation tardive (`late`)** : Promet à Dart qu'une variable non-nullable sera initialisée plus tard, mais impérativement avant sa première utilisation.

```dart
void main() {
  String? prenom; // prenom vaut null par défaut
  print(prenom ?? "Aucun prénom fourni"); // Affiche "Aucun prénom fourni"
  
  late String configuration;
  configuration = "Config chargée";
  print(configuration); // Valide, pas d'erreur
}
```

---

## 5. Structures de Contrôle
Les structures décisionnelles et de boucle en Dart sont similaires aux autres langages de la famille du C (Java, C++, JS).

- **Conditions** : `if`, `else if`, `else`.
- **Sélection** : `switch-case` pour aiguiller les choix.
- **Boucles classiques** : `for` standard, `while`, `do-while`.

---

## ✏️ Exercice d'Application
**Objectif** : Écrire un script qui convertit des températures de Celsius en Fahrenheit.
*Formule : $F = C \times 1.8 + 32$*

**Code à compléter :**
```dart
void main() {
  double celsius = 25.0;
  // Calculer fahrenheit
  double fahrenheit = (celsius * 1.8) + 32;
  print('$celsius°C vaut $fahrenheit°F');
}
```

---

## 🏆 Exercice Résumé
**Calculateur d'Impôt Simple**
Déclarez un revenu brut. Calculez le montant de l'impôt selon ces règles :
- Revenu inférieur ou égal à 10 000 CFA $\rightarrow$ 0% d'impôt.
- De 10 001 à 30 000 CFA $\rightarrow$ 15% d'impôt.
- Supérieur à 30 000 CFA $\rightarrow$ 30% d'impôt.
Affichez le détail dans la console.
