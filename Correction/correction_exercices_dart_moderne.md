# 🔑 Correction des Exercices : Dart Moderne

Ce document contient les solutions détaillées des exercices d'application du Chapitre 4 : **Records**, **Pattern Matching**, et **Extension Methods**.

---

## 🎯 Section 1 : Les Records (Enregistrements)

### 💻 Solution de l'Exercice 1.1 : Système de Géolocalisation

**Rappel de l'énoncé :** Retourner un Record `(double, double, {String nomVille})` et le destructurer dans le `main()`.

```dart
// Déclaration de la fonction retournant un Record mixte (positionnel et nommé)
(double, double, {String nomVille}) obtenirPosition() {
  // 14.6937 est la latitude, -17.4479 est la longitude de Dakar
  return (14.6937, -17.4479, nomVille: "Dakar");
}

void main() {
  // Appel de la fonction et destructuration directe dans des variables locales
  var (latitude, longitude, nomVille: ville) = obtenirPosition();
  
  // Affichage des valeurs extraites
  print("Nom de la Ville : $ville");
  print("Coordonnées GPS : Latitude $latitude / Longitude $longitude");
}
```

---

### 💻 Solution de l'Exercice 1.2 : Validation d'Inscription

**Rappel de l'énoncé :** Valider un mot de passe et retourner un Record nommé `({bool estValide, String? messageErreur})`.

```dart
// Déclaration de la fonction avec un type de retour Record nommé
({bool estValide, String? messageErreur}) validerMotDePasse(String motDePasse) {
  if (motDePasse.length >= 8) {
    // Si valide, pas de message d'erreur (null)
    return (estValide: true, messageErreur: null);
  } else {
    // Si invalide, on remplit le message d'erreur
    return (
      estValide: false,
      messageErreur: "Le mot de passe doit faire au moins 8 caractères."
    );
  }
}

void main() {
  // Test 1 : Mot de passe trop court
  var resultat1 = validerMotDePasse("dart");
  print("Test 1 ('dart') :");
  print("  -> Valide : ${resultat1.estValide}");
  print("  -> Message : ${resultat1.messageErreur}");

  // Test 2 : Mot de passe valide
  var resultat2 = validerMotDePasse("apprendre_dart_3");
  print("\nTest 2 ('apprendre_dart_3') :");
  print("  -> Valide : ${resultat2.estValide}");
  print("  -> Message : ${resultat2.messageErreur}");
}
```

---

## 🎯 Section 2 : Pattern Matching

### 💻 Solution de l'Exercice 2.1 : Calculateur de Mention (Switch Expression)

**Rappel de l'énoncé :** Associer des plages de notes à des mentions en utilisant un switch expression moderne.

```dart
String obtenirMention(double note) {
  // Utilisation d'un switch expression avec opérateurs relationnels et logiques
  return switch (note) {
    >= 16 && <= 20 => "Très Bien",
    >= 14 && < 16 => "Bien",
    >= 12 && < 14 => "Assez Bien",
    >= 10 && < 12 => "Passable",
    >= 0 && < 10 => "Ajourné",
    _ => "Note invalide (doit être entre 0 et 20)" // Cas par défaut obligatoire
  };
}

void main() {
  List<double> notesATester = [18.5, 15.5, 13.0, 11.2, 7.5, 25.0];
  
  for (double note in notesATester) {
    print("Note : ${note.toStringAsFixed(1)} / 20 -> Mention obtenue : ${obtenirMention(note)}");
  }
}
```

---

### 💻 Solution de l'Exercice 2.2 : Analyseur de Profil Utilisateur

**Rappel de l'énoncé :** Matcher sur un Record `(String nom, String role)` pour renvoyer des messages de droits d'accès personnalisés.

```dart
String analyserRole((String nom, String role) profil) {
  // Switch expression effectuant du pattern matching sur la forme et la valeur du Record
  return switch (profil) {
    (String nom, "admin") => "Accès total accordé à l'administrateur $nom.",
    (String nom, "moderateur") => "Accès modérateur accordé à $nom (droits de modération uniquement).",
    (String nom, String roleAutre) => "Accès limité ($roleAutre) pour l'utilisateur $nom.",
  };
}

void main() {
  var profils = [
    ("Alice", "admin"),
    ("Bob", "moderateur"),
    ("Charlie", "visiteur"),
  ];

  for (var profil in profils) {
    print(analyserRole(profil));
  }
}
```

---

## 🎯 Section 3 : Extension Methods (Méthodes d'Extension)

### 💻 Solution de l'Exercice 3.1 : Masquage de Données Sensibles (Extension sur String)

**Rappel de l'énoncé :** Créer une extension `Masquage` sur `String` avec un getter `masquerCle` pour remplacer le milieu par `***`.

```dart
// Déclaration de l'extension sur le type natif String
extension Masquage on String {
  // Getter d'extension
  String get masquerCle {
    // Si la clé est trop courte pour être masquée de manière cohérente, on la renvoie telle quelle
    if (this.length <= 6) return this;
    
    String debut = this.substring(0, 3);
    String fin = this.substring(this.length - 3);
    return "$debut***$fin";
  }
}

void main() {
  String carteBancaire = "4532789012345678";
  String codeCourt = "12345";
  
  // Appel des membres d'extension comme s'ils appartenaient à la classe String d'origine
  print("Numéro original : $carteBancaire");
  print("Numéro masqué   : ${carteBancaire.masquerCle}"); // 453***678
  
  print("\nCode court original : $codeCourt");
  print("Code court masqué   : ${codeCourt.masquerCle}"); // 12345 (inchangé)
}
```

---

### 💻 Solution de l'Exercice 3.2 : Récupération Sécurisée (Extension Générique sur List)

**Rappel de l'énoncé :** Créer une extension générique sur `List<T>` avec une méthode qui renvoie `T?` de façon sécurisée (sans jeter d'exception).

```dart
// Déclaration d'une extension générique sur le type générique List<T>
extension SecuriteListe<T> on List<T> {
  // Méthode retournant un type optionnel (T?) pour gérer l'absence d'élément sans crash
  T? recupererIndexSecurise(int index) {
    if (index >= 0 && index < this.length) {
      return this[index]; // Index valide
    }
    return null; // Index hors limites -> Retourne null au lieu de planter
  }
}

void main() {
  List<String> serveurs = ["Serveur principal", "Serveur secondaire"];
  
  // Test 1 : Récupération d'un index existant (1)
  String? s1 = serveurs.recupererIndexSecurise(1);
  print("Serveur à l'index 1 : ${s1 ?? 'Introuvable'}"); // Serveur secondaire
  
  // Test 2 : Récupération d'un index inexistant (5)
  String? s2 = serversIndexTest(serveurs, 5);
  print("Serveur à l'index 5 : ${s2 ?? 'Introuvable (accès sécurisé)'}"); // Introuvable
}

// Fonction utilitaire pour le test d'affichage
String? serversIndexTest(List<String> list, int index) {
  return list.recupererIndexSecurise(index);
}
```
