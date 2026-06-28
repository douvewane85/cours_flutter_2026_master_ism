# 📖 Chapitre 4 : Fonctionnalités de Dart Moderne (Null Safety, Records, Patterns)

Dart 3+ apporte des fonctionnalités modernes de productivité et de sécurité.

---

## 1. Sound Null Safety
Dart empêche les crashs de type *Null Pointer Exception* dès la compilation. Par défaut, les variables ne peuvent pas être nulles.

- **Type Nullable (`?`)** : Autorise une variable à contenir la valeur `null`.
- **Coalescence des nuls (`??`)** : Fournit une valeur par défaut si l'expression de gauche est nulle.
- **Assertion non-nulle (`!`)** : Force la conversion d'un type nullable en non-nullable (à utiliser avec précaution car cela peut lever une exception si la valeur est effectivement nulle).
- **Initialisation tardive (`late`)** : Promet à Dart qu'une variable sera initialisée avant d'être accédée.

```dart
String? nom; // Vaut null par défaut
String nomFinal = nom ?? "Inconnu";
```

---

## 2. Records
Les **Records** sont des collections anonymes, immuables et fortement typées. Ils permettent de regrouper et retourner plusieurs valeurs d'une fonction sans créer de classe intermédiaire.

```dart
// Déclaration d'un Record de retour
(bool, String) verifierSaisie(String valeur) {
  if (valeur.isEmpty) return (false, "Vide");
  return (true, "Valide");
}

void main() {
  var (statut, msg) = verifierSaisie("Test"); // Destructuration
  print(statut); // true
}
```

---

## 3. Pattern Matching (Dart 3+)
Permet d'inspecter et déstructurer des objets complexes dans des structures conditionnelles, notamment avec des expressions `switch` compactes.

```dart
String interpreterCode(int code) => switch (code) {
  200 => "Succès",
  404 => "Introuvable",
  _ => "Erreur inconnue"
};
```

---

## 4. Extension Methods
Permettent d'ajouter des méthodes à des classes existantes sans modifier leur code d'origine.

```dart
extension Validateur on String {
  bool get estUnNumero => double.tryParse(this) != null;
}
```

---

## ✏️ Exercice d'Application
**Objectif** : Écrire une méthode d'extension sur la classe `String` appelée `isValidEmail` qui renvoie un booléen.

```dart
extension EmailValidator on String {
  bool get isValidEmail => contains('@') && contains('.');
}
```

---

## 🏆 Exercice Résumé
**Parseur de Réponse Serveur**
Écrivez une fonction qui simule le retour d'une API sous forme de Record `(int statusCode, String? responseBody)`. Utilisez un `switch` expression pour formater la réponse en une chaîne finale descriptive.
