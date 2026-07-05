# 📖 Chapitre 4 : Fonctionnalités de Dart Moderne (Records, Patterns, Extensions)

Dart 3+ apporte des fonctionnalités modernes de productivité et de sécurité de pointe.

---

## 1. Les Records (Enregistrements)

Les **Records** sont des collections anonymes, immuables et fortement typées. Ils permettent de regrouper plusieurs valeurs dans un seul objet léger sans avoir à définir une classe formelle.

Contrairement aux collections classiques (`List`, `Map`), les Records ont une taille fixe et peuvent contenir des types différents pour chaque élément de manière totalement sécurisée.

### A. Syntaxe et Types de Records
Un Record peut comporter des champs **positionnels** (identifiés par leur position), des champs **nommés** (identifiés par leur nom), ou un mélange des deux.

- **Record positionnel** : `(double, String)`
- **Record nommé** : `({int id, String nom})`
- **Record mixte** : `(int, {String adresse, bool estActif})`

```dart
void main() {
  // Déclaration de variables de type Record
  (double, String) coordonnees = (48.8566, "Paris");
  ({int code, String message}) statut = (code: 200, message: "OK");

  print("Coordonnées : $coordonnees");
  print("Statut : $statut");
}
```

---

### B. Accéder aux champs d'un Record
L'accès aux valeurs d'un Record dépend de la manière dont les champs ont été déclarés :
- **Champs positionnels** : On y accède via un symbole dollar suivi de l'index basé sur 1 (ex: `.$1`, `.$2`, `.$3`).
- **Champs nommés** : On y accède directement par leur nom de propriété (ex: `.nomPropriete`).

```dart
void main() {
  // 1. Accès positionnel
  var point = (10, 20, "Point A");
  print("X : ${point.$1}"); // Affiche 10
  print("Label : ${point.$3}"); // Affiche Point A

  // 2. Accès nommé
  var utilisateur = (id: 42, role: "Admin");
  print("ID de l'utilisateur : ${utilisateur.id}"); // Affiche 42
  print("Rôle de l'utilisateur : ${utilisateur.role}"); // Affiche Admin
}
```

---

### C. Destructuration (Pattern Destructuring)
L'une des forces des Records est la possibilité d'extraire (destructurer) leurs valeurs directement dans des variables locales en une seule ligne.

```dart
void main() {
  // Destructuration de champs positionnels
  var (x, y) = (150.0, 300.0);
  print("X : $x, Y : $y");

  // Destructuration de champs nommés
  var (id: identifiant, nom: client) = (id: 101, nom: "Alice");
  print("Client $client (ID: $identifiant)");
}
```

---

### D. Égalité des Records
Les Records possèdent une égalité structurelle (par valeur). Deux Records sont considérés comme égaux (`==`) s'ils ont exactement la même forme (mêmes types dans le même ordre, et mêmes clés nommées) et si leurs valeurs associées sont égales.

```dart
void main() {
  var r1 = (1, "A");
  var r2 = (1, "A");
  var r3 = (cle: 1, valeur: "A");
  var r4 = (valeur: "A",cle: 1);
  var r5 = (valeur: "B",cle: 1);

  print(r1 == r2); // true (mêmes types et valeurs aux mêmes positions)
  print(r1 == r3); // false (l'un est positionnel, l'autre est nommé)
  print(r3 == r4); // true 
  print(r5 == r4); // false 
}
```

---

### E. Utilisation pratique : Retourner plusieurs valeurs d'une fonction
Avant Dart 3, pour qu'une fonction retourne plusieurs valeurs, il fallait soit créer une classe ad-hoc, soit retourner une `Map` ou une `List` (perte de sécurité des types). Les Records résolvent ce problème élégamment.

```dart
// Fonction de retrait DAB retournant un statut, un nouveau solde, et un message
(bool success, double nouveauSolde, String message) effectuerRetrait({
  required double soldeActuel,
  required double montant,
}) {
  double frais = 100.0;
  double total = montant + frais;
  
  if (soldeActuel < total) {
    return (false, soldeActuel, "Solde insuffisant (Frais: $frais CFA)");
  }
  
  return (true, soldeActuel - total, "Retrait effectué avec succès");
}

void main() {
  // Récupération sécurisée et destructuration du retour
  var (ok, solde, msg) = effectuerRetrait(soldeActuel: 50000.0, montant: 10000.0);
  
  if (ok) {
    print("Succès ! $msg. Nouveau solde : $solde CFA");
  } else {
    print("Échec : $msg");
  }
}
```

---

## 2. Pattern Matching (Dart 3+)

Le Pattern Matching permet d'inspecter, de comparer et de destructurer des structures de données complexes de manière concise, notamment avec des expressions `switch` modernes et compactes.

```dart
String interpreterCode(int code) => switch (code) {
  200 => "Succès : Requête traitée avec succès",
  404 => "Erreur : Ressource introuvable",
  500 => "Erreur : Problème interne du serveur",
  _ => "Code de statut inconnu"
};

String interpreterCode(int code) => {
   switch (code){
    case  200 : return  "Succès : Requête traitée avec succès"; 
    case  404 : return "Erreur : Ressource introuvable";
    case 500 :  return "Erreur : Problème interne du serveur";
    default :   return "Code de statut inconnu"
   }
};


void main() {
  print(interpreterCode(404)); // Erreur : Ressource introuvable
}
```

---

## 3. Extension Methods (Méthodes d'Extension)

Les méthodes d'extension permettent d'ajouter de nouvelles fonctionnalités (méthodes, getters, setters, opérateurs) à des classes existantes sans modifier leur code source et sans utiliser l'héritage. C'est particulièrement puissant pour étendre les types système intégrés (comme `String`, `double`, `List`) ou des classes provenant de packages tiers.

### A. Syntaxe de base et Fonctionnement
La syntaxe générale est la suivante :
```dart
extension NomDeLExtension on TypeCible {
  // Déclaration de getters, setters, méthodes ou opérateurs
}
```

Une fois l'extension déclarée dans un fichier (ou importée), toutes les variables du `TypeCible` disposent automatiquement de ces nouveaux membres, comme s'ils avaient été déclarés dans la classe d'origine.

---

### B. Ce que l'on peut ajouter dans une Extension
Une extension ne se limite pas à des méthodes classiques. On peut y déclarer :
1. **Des getters / setters** : pour créer de nouvelles propriétés d'accès.
2. **Des opérateurs** : pour surcharger des opérations (addition, comparaison, etc.).
3. **Des méthodes génériques** : pour étendre des types contenant des paramètres génériques (comme `List<T>`).

#### Exemple 1 : Getters, Setters et Méthodes sur `double` (Formatage)
```dart
extension FormateurMonetaire on double {
  // Getter : ajoute une propriété de formatage simple
  String get enCfa => "${this.toStringAsFixed(0)} CFA";
  
  // Méthode : convertit le solde dans une autre devise avec un taux
  double versDevise(double taux) => this * taux;
}

void main() {
  double solde = 75000.0;
  
  // Utilisation du getter d'extension
  print("Mon solde actuel : ${solde.enCfa}"); // 75000 CFA
  
  // Utilisation de la méthode d'extension
  double soldeEnEuros = solde.versDevise(0.0015);
  print("En Euros : ${soldeEnEuros.toStringAsFixed(2)} €");
}
```

---

### C. Extensions Génériques
Les extensions génériques permettent d'ajouter des méthodes à des classes génériques (comme `List<T>`, `Set<T>`, `Map<K, V>`) pour n'importe quel type `T`, ou de cibler uniquement un sous-ensemble de types spécifiques grâce aux contraintes de généricité (`extends`).

#### 1. Extension générique globale (Sans contrainte)
Elle est utilisable sur n'importe quel conteneur, peu importe le type d'objet qu'il renferme.

**Exemple :** Extension `ListUtils<T>` sur `List<T>` pour échanger deux éléments de place (`swap`) et récupérer le deuxième élément.

```dart
extension ListUtils<T> on List<T> {
  // Getter pour obtenir le deuxième élément en toute sécurité
  T? get deuxieme {
    if (this.length < 2) return null;
    return this[1];
  }

  // Méthode pour échanger deux éléments dans une liste
  void swap(int index1, int index2) {
    if (index1 >= 0 && index1 < this.length && index2 >= 0 && index2 < this.length) {
      T temp = this[index1];
      this[index1] = this[index2];
      this[index2] = temp;
    }
  }
}

void main() {
  List<String> noms = ["Alice", "Bob", "Charlie"];
  print("Avant swap : $noms");
  noms.swap(0, 1);
  print("Après swap : $noms"); // ["Bob", "Alice", "Charlie"]
  print("Deuxième élément : ${noms.deuxieme}"); // Alice

  List<num> nums = [1, 10.5, 15];  noms.swap(0, 1);
   nums.swap(0, 1);
}
```

#### 2. Extension générique contrainte (Ciblage de sous-types)
En utilisant le mot-clé `extends`, on peut restreindre la portée d'une extension. Elle ne sera disponible que pour les collections contenant des types spécifiques (ex : uniquement des listes de nombres).

**Exemple :** Extension `SommeNumerique<T extends num>` sur `List<T>` pour calculer la somme et la moyenne d'une liste de nombres (`int` ou `double`). Cette extension ne sera pas visible ni appelable sur une `List<String>`.

```dart
extension SommeNumerique<T extends num> on List<T> {
  // Calcule la somme totale des nombres de la liste
  double get somme {
    double total = 0.0;
    for (T nombre in this) {
      total += nombre.toDouble();
    }
    return total;
  }

  // Calcule la moyenne des nombres
  double get moyenne {
    if (this.isEmpty) return 0.0;
    return this.somme / this.length;
  }
}

void main() {
  List<int> notes = [15, 12, 18, 10];
  List<double> prix = [49.99, 15.50, 9.99];
  List<String> cours = ["Dart", "Flutter"];

  // Valide : Disponible sur List<int> et List<double> car int et double héritent de num
  print("Somme des notes : ${notes.somme}"); // 55.0
  print("Moyenne des prix : ${prix.moyenne.toStringAsFixed(2)} CFA"); // 25.16 CFA

  // Erreur de compilation : "cours.somme" n'existe pas car String n'hérite pas de num !
  // print(cours.somme); 
}
```

---

### D. Résolution des conflits de noms
Si deux fichiers définissent deux extensions différentes avec la même méthode pour le même type, ou si une méthode d'extension a le même nom qu'une méthode intégrée de la classe, le conflit est résolu ainsi :

1. **Priorité intégrée** : La méthode d'origine de la classe a toujours la priorité.
2. **Appel explicite** : Vous pouvez appeler l'extension comme s'il s'agissait d'une classe en lui passant l'objet en paramètre :

```dart
// Déclaration de deux extensions différentes sur String dans le même espace
extension ValidateurEmail on String {
  bool valider() => this.contains('@');
}

extension ValidateurNumero on String {
  bool valider() => double.tryParse(this) != null;
}

void main() {
  String saisie = "test@example.com";
  
  // Appel explicite en nommant l'extension à appliquer pour résoudre l'ambiguïté :
  bool estEmail = ValidateurEmail(saisie).valider();
  bool estNumero = ValidateurNumero(saisie).valider();

  print("Est un e-mail ? $estEmail"); // true
  print("Est un numéro ? $estNumero"); // false
}
```

---

## ✏️ Exercice d'Application
**Objectif** : Écrire une méthode d'extension sur la classe `String` appelée `isValidEmail` qui renvoie un booléen.

```dart
extension EmailValidator on String {
  bool get isValidEmail => contains('@') && contains('.');
}

void main() {
  String emailCorrect = "test@example.com";
  print("Email valide ? ${emailCorrect.isValidEmail}"); // true
}
```

---

## 🏆 Exercice Résumé
**Parseur de Réponse Serveur**
Écrivez une fonction qui simule le retour d'une API sous forme de Record `(int statusCode, String? responseBody)`. Utilisez un `switch` expression pour formater la réponse en une chaîne finale descriptive (gérant le cas d'une valeur nulle pour le corps de la réponse).

```dart
String interpreterReponse((int, String?) reponse) {
  return switch (reponse) {
    (200, String corps) => "Succès (200) : $corps",
    (200, null) => "Succès (200) : Corps vide",
    (404, _) => "Erreur (404) : Page introuvable",
    (int code, String? corps) => "Erreur ($code) : ${corps ?? 'Aucun détail disponible'}"
  };
}

void main() {
  var reponse1 = (200, "Données utilisateur chargées");
  var reponse2 = (200, null);
  var reponse3 = (500, "Erreur de base de données");

  print(interpreterReponse(reponse1));
  print(interpreterReponse(reponse2));
  print(interpreterReponse(reponse3));
}
```
