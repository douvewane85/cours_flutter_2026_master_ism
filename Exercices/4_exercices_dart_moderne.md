# 📝 Exercices d'Application : Dart Moderne

Ce document contient deux exercices d'application pour chacun des concepts clés du Chapitre 4 : **Records**, **Pattern Matching**, et **Extension Methods**. Les corrections sont disponibles séparément.

---

## 🎯 Section 1 : Les Records (Enregistrements)

### 💻 Exercice 1.1 : Système de Géolocalisation
**Énoncé :**
1. Créez une fonction nommée `obtenirPosition` qui ne prend pas de paramètre et retourne un Record contenant :
   - Deux coordonnées géographiques positionnelles (`double` latitude, `double` longitude).
   - Une étiquette nommée (`String nomVille`).
2. Dans la fonction `main()`, appelez cette fonction, destructurez le Record pour extraire les valeurs et affichez-les dans la console.

**Code de départ à compléter :**
```dart
// Déclarez la fonction obtenirPosition ici

void main() {
  // Appelez et destructurez ici
}
```

---

### 💻 Exercice 1.2 : Validation d'Inscription
**Énoncé :**
1. Créez une fonction `validerMotDePasse` qui prend un `String motDePasse` en paramètre et vérifie s'il fait au moins 8 caractères.
2. La fonction doit retourner un Record nommé : `({bool estValide, String? messageErreur})`.
   - Si le mot de passe est valide, `estValide` est `true` et `messageErreur` est `null`.
   - Sinon, `estValide` est `false` et `messageErreur` vaut `"Le mot de passe doit faire au moins 8 caractères."`.
3. Dans la fonction `main()`, testez cette fonction avec deux mots de passe différents et affichez le résultat de manière lisible.

**Code de départ à compléter :**
```dart
// Déclarez la fonction validerMotDePasse ici

void main() {
  // Testez la fonction ici
}
```

---

## 🎯 Section 2 : Pattern Matching

### 💻 Exercice 2.1 : Calculateur de Mention (Switch Expression)
**Énoncé :**
1. Écrivez une fonction `obtenirMention` qui prend un `double note` (entre 0 et 20) et renvoie la mention associée en utilisant un **switch expression** moderne.
2. Règles des mentions :
   - De 16 à 20 : "Très Bien"
   - De 14 à 15.99 : "Bien"
   - De 12 à 13.99 : "Assez Bien"
   - De 10 à 11.99 : "Passable"
   - Moins de 10 : "Ajourné"
3. Dans la fonction `main()`, affichez la mention obtenue pour les notes `15.5` et `8.0`.

**Code de départ à compléter :**
```dart
// Déclarez obtenirMention ici

void main() {
  // Affichez les mentions de test ici
}
```

---

### 💻 Exercice 2.2 : Analyseur de Profil Utilisateur
**Énoncé :**
1. Définissez une fonction `analyserRole` qui prend un Record `(String nom, String role)` et renvoie un message personnalisé selon le rôle.
2. Utilisez un `switch` expression avec pattern matching sur le Record :
   - Si le rôle est `"admin"`, retourner `"Accès total accordé à l'administrateur [nom]"`.
   - Si le rôle est `"moderateur"`, retourner `"Accès modérateur accordé à [nom]"`.
   - Pour tout autre rôle, retourner `"Accès limité pour l'utilisateur [nom]"`.
3. Testez la fonction dans le `main()` avec différents profils.

**Code de départ à compléter :**
```dart
// Déclarez analyserRole ici

void main() {
  // Testez avec plusieurs profils
}
```

---

## 🎯 Section 3 : Extension Methods (Méthodes d'Extension)

### 💻 Exercice 3.1 : Masquage de Données Sensibles (Extension sur String)
**Énoncé :**
1. Créez une méthode d'extension nommée `Masquage` sur la classe `String`.
2. Ajoutez un getter appelé `masquerCle` qui retourne la chaîne de caractères où seuls les 3 premiers et les 3 derniers caractères sont visibles, le milieu étant remplacé par des étoiles `***`.
   *Exemple : `"4532789012345678"` devient `"453***678"`.
   *Note : Si la chaîne fait moins de 6 caractères, retournez-la inchangée.*
3. Dans la fonction `main()`, appliquez ce getter sur un numéro de carte bancaire factice `"4532789012345678"` et affichez-le.

**Code de départ à compléter :**
```dart
// Déclarez l'extension ici

void main() {
  // Testez le masquage ici
}
```

---

### 💻 Exercice 3.2 : Récupération Sécurisée (Extension Générique sur List)
**Énoncé :**
1. Créez une extension générique `SecuriteListe<T>` sur la classe `List<T>`.
2. Ajoutez une méthode `T? recupererIndexSecurise(int index)` qui :
   - Vérifie si l'index est valide (supérieur ou égal à 0 et inférieur à la taille de la liste).
   - Si l'index est valide, retourne l'élément correspondant.
   - Sinon, retourne `null` au lieu de lever une exception d'index hors limites.
3. Dans le `main()`, testez sur une liste de chaînes avec un index valide (ex: 1) et un index hors limites (ex: 5).

**Code de départ à compléter :**
```dart
// Déclarez l'extension générique ici

void main() {
  // Testez avec des index valides et hors limites
}
```
