# 📖 Chapitre 2 : Fonctions & Collections en Dart

---

## 1. Les Fonctions en Dart

Les fonctions sont des blocs de code réutilisables permettant d'organiser et de modulariser un programme. En Dart, ce sont des objets de première classe (first-class objects) : elles peuvent être assignées à des variables, passées en paramètres ou retournées par d'autres fonctions.

---

### 1️⃣ Définition des Fonctions
Une fonction est définie par sa signature (type de retour, nom, paramètres) et son corps. Si la fonction ne retourne rien, son type de retour est `void`. Dart permet d'utiliser la syntaxe fléchée `=>` pour écrire des fonctions courtes contenant une seule expression.

#### Exemple 1 : Addition classique (Syntaxe standard)
```dart
int additionner(int a, int b) {
  return a + b;
}

void main() {
  int resultat = additionner(5, 7);
  print("Somme : $resultat");
}
```

#### Exemple 2 : Formatage de texte (Syntaxe fléchée)
```dart
String formaterMessage(String code, String texte) => "[$code] : $texte";

void main() {
  String alerte = formaterMessage("WARN", "Le solde est bas");
  print(alerte);
}
```

---

### 2️⃣ Paramètres Obligatoires
Par défaut, en Dart, les paramètres positionnels d'une fonction sont requis. Pour les paramètres nommés (définis entre `{}`), on doit utiliser le mot-clé `required` pour les rendre obligatoires.

#### Exemple 1 : Paramètres obligatoires positionnels
```dart
double calculerSurfaceRectangle(double longueur, double largeur) {
  return longueur * largeur; // Les deux arguments doivent obligatoirement être fournis
}

void main() {
  double surface = calculerSurfaceRectangle(10.0, 5.0);
  print("Surface : $surface m²");
}
```

#### Exemple 2 : Paramètres obligatoires nommés
```dart
void authentifierClient({required String identifiant, required String codeSecret}) {
  print("Tentative de connexion pour $identifiant avec le code $codeSecret...");
}

void main() {
  // L'appel oblige à expliciter le nom des arguments
  authentifierClient(identifiant: "Alice", codeSecret: "1234");
}
```

---

### 3️⃣ Paramètres Positionnels vs Nommés

| Caractéristique | Paramètres Positionnels | Paramètres Nommés |
| :--- | :--- | :--- |
| **Syntaxe** | `void fn(int a, int b)` | `void fn({int? a, int? b})` |
| **Ordre** | Strictement important | Non important |
| **Facultatif** | Entourés de `[ ]` (ex: `[int? c]`) | Facultatifs par défaut ou avec valeurs d'initialisation |
| **Lisibilité** | Moins lisible si beaucoup d'arguments | Très lisible (chaque valeur est préfixée par son nom) |

#### Exemple 1 : Paramètre positionnel optionnel (avec `[]`)
```dart
String saluerClient(String prenom, [String? nomFamille]) {
  if (nomFamille != null) {
    return "Bonjour $prenom $nomFamille";
  }
  return "Bonjour $prenom";
}

void main() {
  print(saluerClient("John")); // Sans paramètre optionnel
  print(saluerClient("John", "Doe")); // Avec paramètre optionnel
}
```

#### Exemple 2 : Paramètres nommés avec valeurs par défaut (avec `{}`)
```dart
void configurerFenetre({double largeur = 800.0, double hauteur = 600.0, String titre = "DAB"}) {
  print("Fenêtre '$titre' créée en $largeur x $hauteur");
}

void main() {
  // On ne modifie que la hauteur et le titre, la largeur reste à 800.0
  configurerFenetre(titre: "Mon Application", hauteur: 450.0);
}
```

---

### 4️⃣ Fonctions Anonymes
Une fonction anonyme (parfois appelée lambda ou fermeture) n'a pas de nom. Elle est directement définie au sein d'une expression et s'avère très pratique pour être passée à des méthodes de collections.

#### Exemple 1 : Utilisation directe dans une boucle de collection
```dart
void main() {
  List<String> fruits = ["Pomme", "Poire", "Fraise"];
  // La fonction passée à forEach est anonyme : (fruit) { ... }
  fruits.forEach((fruit) {
    print("Fruit du panier : $fruit");
  });
}
```

#### Exemple 2 : Stockage d'une fonction anonyme dans une variable
```dart
void main() {
  var triple = (int n) => n * 3; // Fonction anonyme stockée dans une variable
  print(triple(5)); // Affiche 15
}
```

---

### 5️⃣ Fonctions Callbacks
Un callback est une fonction passée en paramètre à une autre fonction, destinée à être rappelée (exécutée) lorsque certaines actions ou conditions se produisent.

#### Exemple 1 : Simulation d'un clic de bouton
```dart
void creerBouton(String label, void Function() auClic) {
  print("Bouton '$label' affiché.");
  // Simulation du clic de l'utilisateur
  auClic(); // Appel du callback
}

void main() {
  creerBouton("Valider", () {
    print("Action de validation déclenchée !");
  });
}
```

#### Exemple 2 : Filtrage personnalisé de données
```dart
void filtrerNombres(List<int> liste, bool Function(int) condition) {
  for (int n in liste) {
    if (condition(n)) {
      print("Élément retenu : $n");
    }
  }
}

void main() {
  List<int> valeurs = [12, 5, 18, 9, 21];
  // Callback qui définit le filtre (nombres supérieurs à 10)
  filtrerNombres(valeurs, (n) => n > 10);
}
```

---

## 2. Les Collections en Dart

Dart propose trois types majeurs de structures pour regrouper des objets : `List`, `Set`, et `Map`.

---

### 1️⃣ Les Listes (`List`)
Une `List` est un groupe ordonné d'éléments indexés par des entiers (commençant par `0`). Les doublons y sont autorisés.

#### Méthodes de Création (Constructeurs) :
- **Littéral (Crochets)** : Le moyen le plus courant d'initialiser une liste.
  ```dart
  var nombres = [1, 2, 3];
  ```
- **`List.empty({bool growable = false})`** : Crée une liste vide. Par défaut, elle est de taille fixe (non modifiable).
  ```dart
  var listeModifiable = List<int>.empty(growable: true); // []
  ```
- **`List.filled(int length, E fill, {bool growable = false})`** : Crée une liste d'une taille définie, remplie d'une valeur par défaut.
  ```dart
  var listeFrais = List<double>.filled(3, 0.0); // [0.0, 0.0, 0.0]
  ```
- **`List.generate(int length, E generator(int index), {bool growable = true})`** : Génère une liste à partir d'une fonction génératrice.
  ```dart
  var impairs = List<int>.generate(4, (index) => (index * 2) + 1); // [1, 3, 5, 7]
  ```
- **`List.from(Iterable elements)`** : Crée une liste contenant tous les éléments d'une autre collection.
  ```dart
  var copie = List<int>.from([10, 20]); // [10, 20]
  ```

#### Méthodes les plus utilisées :
- **`.add(element)`** : Ajoute un élément à la fin de la liste.
- **`.remove(element)`** : Supprime le premier élément égal de la liste.
- **`.map((e) => ...)`** : Transforme chaque élément et retourne un nouvel itérable.
- **`.where((e) => condition)`** : Filtre les éléments de la liste.
- **`.contains(element)`** : Indique si l'élément est présent.

#### Exemple :
```dart
void main() {
  List<int> notes = [12, 15, 8];
  notes.add(20); // [12, 15, 8, 20]
  
  // map : doubler toutes les notes
  var notesDoublees = notes.map((n) => n * 2).toList(); // [24, 30, 16, 40]
  
  // where : ne garder que les notes supérieures à 10
  var admis = notes.where((n) => n >= 10).toList(); // [12, 15, 20]
  
  print("Admis : $admis");
}
```

---

### 2️⃣ Les Ensembles (`Set`)
Un `Set` est une collection d'éléments uniques non ordonnés. Toute tentative d'ajouter un doublon est ignorée.

#### Méthodes de Création (Constructeurs) :
- **Littéral (Accolades)** :
  ```dart
  var symboles = {"EUR", "USD", "CFA"};
  ```
- **Littéral vide** : Attention, `{}` sans type crée un dictionnaire (`Map`). Spécifiez le type ou utilisez le constructeur.
  ```dart
  var monSetVide = <String>{};
  var monSetVide2 = Set<String>();
  ```
- **`Set.from(Iterable elements)`** : Construit un ensemble à partir de n'importe quelle collection en supprimant automatiquement les doublons.
  ```dart
  var nombresUniques = Set<int>.from([1, 2, 2, 3, 3]); // {1, 2, 3}
  ```

#### Méthodes les plus utilisées :
- **`.add(element)`** : Ajoute l'élément s'il n'est pas déjà présent.
- **`.intersection(autreSet)`** : Retourne les éléments communs aux deux sets.
- **`.difference(autreSet)`** : Retourne les éléments présents dans le premier mais pas dans le second.
- **`.contains(element)`** : Recherche ultra-rapide ($O(1)$) de présence.

#### Exemple :
```dart
void main() {
  Set<String> inscrits = {"Alice", "Bob"};
  inscrits.add("Alice"); // Ignoré car Alice existe déjà
  inscrits.add("Charlie"); // {"Alice", "Bob", "Charlie"}

  Set<String> presents = {"Bob", "Charlie", "David"};

  // Intersection (qui est inscrit ET présent ?)
  var presentsInscrits = inscrits.intersection(presents); // {"Bob", "Charlie"}
  print("Présents inscrits : $presentsInscrits");
}
```

---

### 3️⃣ Les Dictionnaires (`Map`)
Une `Map` relie des clés uniques à des valeurs. Une valeur peut être dupliquée, mais sa clé doit rester unique.

#### Méthodes de Création (Constructeurs) :
- **Littéral (Paires Clé: Valeur)** :
  ```dart
  var config = {"serveur": "localhost", "port": 8080};
  ```
- **Littéral vide** :
  ```dart
  var dictionnaireVide = <String, dynamic>{};
  var dictionnaireVide2 = Map<String, dynamic>();
  ```
- **`Map.fromIterables(Iterable keys, Iterable values)`** : Associe une liste de clés avec une liste de valeurs de tailles identiques.
  ```dart
  var cles = ["nom", "code"];
  var valeurs = ["Alice", "1234"];
  var identifiants = Map.fromIterables(cles, valeurs); // {"nom": "Alice", "code": "1234"}
  ```
- **`Map.fromEntries(Iterable<MapEntry> entries)`** : Crée une map à partir d'itérables d'entrées.
  ```dart
  var infos = Map.fromEntries([MapEntry("solde", 500.0), MapEntry("devise", "EUR")]);
  ```

#### Méthodes les plus utilisées :
- **`map[cle] = valeur`** : Ajoute ou modifie un couple clé-valeur.
- **`.containsKey(cle)`** : Vérifie si la clé existe dans la Map.
- **`.remove(cle)`** : Supprime l'élément associé à la clé.
- **`.putIfAbsent(cle, () => ...)`** : Ajoute l'élément uniquement si la clé n'existe pas.

#### Exemple :
```dart
void main() {
  Map<String, double> soldes = {"Alice": 50000.0, "Bob": 15000.0};
  
  // Mettre à jour ou ajouter
  soldes["Charlie"] = 25000.0; 

  // Vérification
  if (soldes.containsKey("Alice")) {
    print("Le solde d'Alice est : ${soldes["Alice"]} CFA");
  }

  // Suppression
  soldes.remove("Bob");
}
```

---

### Spread Operator (`...`)
Permet de fusionner des collections simplement.

```dart
void main() {
  var listeA = [1, 2];
  var listeB = [0, ...listeA, 3]; // [0, 1, 2, 3]
  print(listeB);
}
```

---

### 🔄 Parcourir les Collections : Boucle `for-in`
La boucle `for-in` permet de parcourir de manière simple et lisible tous les éléments d'une `List` ou d'un `Set`.

#### Syntaxe de base :
```dart
for (var element in collection) {
  // traitement
}
```

#### Exemple :
```dart
void main() {
  List<String> fruits = ["Banane", "Orange", "Mangue"];
  for (String fruit in fruits) {
    print("Fruit : $fruit");
  }
}
```

---

## 3. Étude Comparative des Collections

| Collection | Ordonnée ? | Doublons autorisés ? | Complexité Recherche | Cas d'utilisation typique |
| :--- | :--- | :--- | :--- | :--- |
| **`List`** | **Oui** | **Oui** | $O(N)$ (Sauf si triée et recherche dichotomique) | Représenter des listes ordonnées, listes de cartes UI, files d'attente d'éléments. |
| **`Set`** | **Non** | **Non** | **$O(1)$** (Trés rapide) | Gérer des éléments uniques (ex: adresses IP d'un réseau, IDs de transaction, filtres sans doublon). |
| **`Map`** | **Non** (selon insertion) | Clés uniques / Valeurs dupliquées | **$O(1)$** (Par clé) | Représenter des structures de données complexes associatives (ex : objets JSON, sessions, configurations de clés). |

### 🛠️ Scénarios réels de choix :
- **Scénario A** : Vous stockez l'historique chronologique des transactions d'un compte.
  *👉 Choix : **`List`**, car l'ordre chronologique des transactions importe et deux retraits peuvent avoir exactement le même montant.*
- **Scénario B** : Vous devez stocker la liste des codes secrets de tous vos clients DAB pour vérifier qu'aucun nouveau client ne choisit un code déjà pris.
  *👉 Choix : **`Set`**, car vous devez valider l'unicité du code rapidement sans parcourir toute la base.*
- **Scénario C** : Vous devez associer chaque numéro de téléphone à son objet portefeuille correspondant.
  *👉 Choix : **`Map`**, car la clé (téléphone) permet d'accéder instantanément au compte de l'utilisateur.*

---

## ✏️ Exercice d'Application
**Objectif** : Écrire une fonction fléchée `estPair` et l'utiliser avec la méthode `.where` pour filtrer une liste de nombres.

```dart
bool estPair(int n) => n % 2 == 0;

void main() {
  List<int> nombres = [1, 2, 3, 4, 5, 6];
  var pairs = nombres.where(estPair).toList();
  print(pairs); // [2, 4, 6]
}
```

---

## 🏆 Exercice Résumé
**Gestionnaire de Panier d'Achat**
Écrivez un programme qui stocke des articles sous forme de `List<Map<String, dynamic>>` et calcule le total TTC en appliquant une taxe par défaut de 18% sur le total.

```dart
List<Map<String, dynamic>> panier = [];

void ajouterArticle({required String nom, required double prix}) {
  panier.add({'nom': nom, 'prix': prix});
}

double calculerTotal({double tva = 0.18}) {
  double totalHorsTaxe = 0.0;
  for (var article in panier) {
    totalHorsTaxe += article['prix'] as double;
  }
  return totalHorsTaxe * (1 + tva);
}

void main() {
  ajouterArticle(nom: 'Livre Dart', prix: 29.99);
  ajouterArticle(nom: 'Souris sans fil', prix: 15.50);
  
  double total = calculerTotal();
  print('Total TTC du panier : ${total.toStringAsFixed(2)} CFA');
}
```
