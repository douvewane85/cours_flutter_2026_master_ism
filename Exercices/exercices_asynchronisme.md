# 📝 Exercices d'Application : Programmation Asynchrone

Ce document contient deux exercices d'application pour chacun des concepts clés du Chapitre 5 : **Futures**, **Streams**, et **Isolates**. Les corrections sont disponibles séparément.

---

## 🎯 Section 1 : Les Futures (async/await)

### 💻 Exercice 1.1 : Simulation de Chargement d'Utilisateur
**Énoncé :**
1. Créez une fonction asynchrone `chargerNomUtilisateur` qui prend un `String id` en paramètre et retourne un `Future<String>`.
2. Cette fonction doit :
   - Attendre 1 seconde (simuler une latence de base de données avec `Future.delayed()`).
   - Si `id` est vide, lever une exception (`ArgumentError("L'identifiant ne peut pas être vide")`).
   - Sinon, retourner `"Utilisateur_$id"`.
3. Dans la fonction `main()`, appelez cette fonction de façon asynchrone avec un identifiant valide puis avec un identifiant vide. Gérez correctement les erreurs avec des blocs `try-catch`.

**Code de départ à compléter :**
```dart
// Déclarez la fonction chargerNomUtilisateur ici

void main() async {
  // Testez avec un ID valide et gérez les erreurs
  
  // Testez avec un ID vide et gérez les erreurs
}
```

---

### 💻 Exercice 1.2 : Enchaînement de Tâches Asynchrones
**Énoncé :**
1. Modélisez le processus d'achat en ligne avec deux fonctions asynchrones :
   - `Future<bool> verifierStock(String article)` : attend 500 millisecondes et retourne `true` (simule un article en stock).
   - `Future<double> calculerPrixTtc(double prixHorsTaxe)` : attend 300 millisecondes et retourne le prix TTC avec une TVA de 20%.
2. Dans la fonction `main()`, exécutez ces deux opérations en séquence : vérifiez d'abord si l'article `"Ordinateur"` est disponible. Si c'est le cas, calculez et affichez le prix TTC pour une valeur brute de `650000.0`.

**Code de départ à compléter :**
```dart
// Déclarez les fonctions verifierStock et calculerPrixTtc ici

void main() async {
  // Enchaînez les appels de façon asynchrone ici
}
```

---

## 🎯 Section 2 : Les Streams

### 💻 Exercice 2.1 : Compte à Rebours (Générateur Asynchrone)
**Énoncé :**
1. Créez une fonction génératrice asynchrone `decompteAlerte` qui prend un `int depart` (en secondes) et renvoie un `Stream<int>`.
2. La fonction doit émettre la valeur courante du décompte chaque seconde (avec `yield`).
3. Dans la fonction `main()`, écoutez ce Stream à l'aide de la boucle `await for` et affichez chaque seconde. Quand le décompte atteint `0`, affichez `"Alerte déclenchée !"`.

**Code de départ à compléter :**
```dart
// Déclarez la fonction decompteAlerte ici (indice : utilisez async*)

void main() async {
  // Consommez le Stream ici
}
```

---

### 💻 Exercice 2.2 : Capteur de Température en Temps Réel (StreamController Broadcast)
**Énoncé :**
1. Créez une classe `CapteurMoteur` qui gère un `StreamController<double>.broadcast()`.
   - Exposez le flux via un getter `Stream<double> get fluxTemperature`.
   - Ajoutez une méthode `void nouvelleLecture(double temp)` pour émettre la température.
   - Ajoutez une méthode `void eteindre()` pour fermer le contrôleur.
2. Dans la fonction `main()`, instanciez le capteur et créez deux abonnements indépendants :
   - **Écouteur A** : Affiche simplement la température lue (ex: `"Température : 85°C"`).
   - **Écouteur B** : Affiche un message d'alerte critique uniquement si la température dépasse 100°C.
3. Émettez plusieurs relevés (ex: 45.0, 95.0, 105.0) et veillez à éteindre le capteur proprement à la fin.

**Code de départ à compléter :**
```dart
// Créez la classe CapteurMoteur ici

void main() {
  // Instanciez, abonnez-vous aux flux et émettez des données
}
```

---

## 🎯 Section 3 : Les Isolates (Calculs CPU Intensifs)

### 💻 Exercice 3.1 : Calcul de Somme Massive (Isolate.run)
**Énoncé :**
1. Écrivez une fonction synchrone `calculerSommeSommaire(int limite)` qui calcule et retourne la somme de tous les entiers de 1 à `limite`.
   *Utilisez une valeur élevée comme limite (ex: 2 000 000 000) pour simuler une charge CPU importante.*
2. Dans la fonction `main()`, lancez ce calcul dans un **Isolate secondaire** en utilisant `Isolate.run()` afin de ne pas bloquer le thread principal de votre application.
3. Affichez des messages dans le `main()` pour montrer que l'exécution se fait de manière non bloquante.

**Code de départ à compléter :**
```dart
// Écrivez la fonction de calcul synchrone ici

void main() async {
  // Lancez le calcul sur un Isolate ici
}
```

---

### 💻 Exercice 3.2 : Recherche de Mots Clés dans une Grande Liste
**Énoncé :**
1. Écrivez une fonction synchrone `compterOccurrences` qui prend en paramètre un Record `(List<String> mots, String cible)` et compte combien de fois la chaîne `cible` apparaît dans la liste `mots`.
2. Dans la fonction `main()`, créez une liste de 1 000 000 de mots (par exemple en répétant des mots clés).
3. Lancez la fonction de comptage dans un nouvel Isolate à l'aide de `Isolate.run()`. Récupérez le nombre total d'occurrences et affichez-le.

**Code de départ à compléter :**
```dart
// Déclarez la fonction de comptage ici

void main() async {
  // Initialisez la liste et lancez le traitement asynchrone
}
```
