# 📖 Chapitre 5 : Programmation Asynchrone (Futures & Streams) en Dart

Dart s'exécute sur un seul thread (Event Loop). L'asynchronisme permet d'exécuter des opérations d'attente (I/O, réseau, lecture de fichiers) sans figer le programme.

---

## 1. Les Futures (async/await)
Un **`Future<T>`** représente le résultat d'une opération asynchrone qui se terminera dans le futur, fournissant une valeur de type `T` ou une erreur.

- **`async`** : Marque une fonction qui effectue des opérations asynchrones.
- **`await`** : Suspend l'exécution de la fonction asynchrone jusqu'à ce que le Future se termine (sans bloquer l'Event Loop globale).

```dart
Future<String> fetchDonnees() async {
  await Future.delayed(Duration(seconds: 2)); // Simule une attente de 2s
  return "Données reçues";
}

void main() async {
  print("Début");
  String result = await fetchDonnees();
  print(result);
  print("Fin");
}
```

---

## 2. Les Streams
Un **`Stream<T>`** représente une source de plusieurs événements asynchrones délivrés au fil du temps (ex : flux de capteurs, socket réseau, clics utilisateur).

- **`StreamController`** : Outil pour créer et alimenter un Stream.
- **`Stream.listen()`** : Permet de s'abonner pour écouter les données émises par le Stream.

```dart
import 'dart:async';

void main() {
  final controller = StreamController<int>();
  
  // Écoute du stream
  controller.stream.listen((donnee) {
    print("Reçu : $donnee");
  });

  // Émission de données dans le flux
  controller.add(10);
  controller.add(20);
  controller.close();
}
```

---

## ✏️ Exercice d'Application
**Objectif** : Écrire une fonction asynchrone simulant le téléchargement d'un fichier de logs en 1.5 seconde.

```dart
Future<String> telechargerLogs() async {
  await Future.delayed(Duration(milliseconds: 1500));
  return "LOG: System OK";
}
```

---

## 🏆 Exercice Résumé
**Capteur de Température en Temps Réel**
Créez une fonction asynchrone génératrice `Stream<int> detecteur()` qui émet une nouvelle température toutes les secondes pendant 5 secondes, en utilisant `yield` et `async*`. Écoutez ce Stream dans la fonction `main()`.
