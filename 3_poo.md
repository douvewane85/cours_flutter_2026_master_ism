# 📖 Chapitre 3 : Programmation Orientée Objet (POO) & Principes SOLID en Dart

La programmation orientée objet (POO) et les principes de conception SOLID constituent le socle de la modélisation logicielle moderne et professionnelle.

---

## 1. Classes et Constructeurs
Une classe définit les attributs (propriétés) et les comportements (méthodes) des objets.

- **Constructeurs Génériques** : Initialisent les valeurs.
- **Constructeurs Nommés** : Permettent de définir plusieurs façons de créer un objet (ex: `Wallet.epargne(...)`).
- **Encapsulation** : Utilisation du caractère `_` devant un nom de variable ou de classe pour la rendre privée à son fichier. Accès contrôlé par les mots-clés `get` et `set`.

```dart
class Compte {
  final String _rib;
  double _solde;

  // Constructeur principal
  Compte(this._rib, this._solde);

  // Constructeur nommé
  Compte.vide(String rib) : this(rib, 0.0);

  // Getter
  double get solde => _solde;
}
```

---

## 2. Héritage et Polymorphisme
- **Héritage (`extends`)** : Permet de créer une classe enfant héritant des attributs et méthodes d'une classe parente.
- **Redéfinition (`@override`)** : Permet à la classe enfant de réécrire le comportement d'une méthode de sa classe parente.

---

## 3. Classes Abstraites, Interfaces et Mixins
- **Classes Abstraites (`abstract`)** : Ne peuvent pas être instanciées directement. Elles servent à définir une interface commune (contrat).
- **Interfaces (`implements`)** : En Dart, il n'y a pas de mot-clé `interface`. Chaque classe standard ou abstraite définit implicitement une interface. Une classe qui implémente une autre doit réécrire *toutes* ses méthodes.
- **Mixins (`with`)** : Permettent d'injecter du code/des méthodes réutilisables dans une classe sans passer par l'héritage classique (résout le problème de l'héritage multiple).

---

## 4. Les Principes SOLID en Dart
Les principes **SOLID** sont 5 règles de conception fondamentales visant à rendre le code modulaire, compréhensible et facile à étendre.

### 1️⃣ Single Responsibility Principle (SRP)
> **Une classe ne doit avoir qu'une seule et unique responsabilité.**

Si une classe gère à la fois les calculs métiers et les affichages console, elle doit être divisée en deux.

### 2️⃣ Open/Closed Principle (OCP)
> **Le code doit être ouvert à l'extension, mais fermé à la modification.**

On doit pouvoir ajouter de nouvelles fonctionnalités (ex : un nouveau type de paiement) sans modifier le code existant en s'appuyant sur des interfaces.

### 3️⃣ Liskov Substitution Principle (LSP)
> **Une classe enfant doit pouvoir remplacer sa classe parente sans altérer le comportement du programme.**

Les sous-classes ne doivent pas rejeter des méthodes parentes avec des erreurs ou changer la logique attendue.

### 4️⃣ Interface Segregation Principle (ISP)
> **Mieux vaut plusieurs petites interfaces spécialisées qu'une seule interface générale.**

Une classe ne devrait pas être forcée d'implémenter des méthodes dont elle n'a pas l'utilité.

### 5️⃣ Dependency Inversion Principle (DIP)
> **Dépendre des abstractions (interfaces), pas des implémentations concrètes.**

Les services métiers de haut niveau ne doivent pas dépendre des services techniques (BDD, API) directement. On injecte les abstractions via le constructeur.

---

## ✏️ Exercices d'Application

### Exercice 1 : Encapsulation (POO)
Créer une classe `CompteBancaire` avec solde privé et méthode sécurisée de retrait (vérification de provision).

```dart
class CompteBancaire {
  double _solde;

  CompteBancaire(this._solde);

  double get solde => _solde;

  bool retirer(double montant) {
    if (montant > 0 && _solde >= montant) {
      _solde -= montant;
      return true;
    }
    return false;
  }
}
```

### Exercice 2 : Refactoring pour OCP (SOLID)
Refactorisez ce code violant l'OCP :
```dart
class FraisCalculateur {
  double calculer(double montant, String typeClient) {
    if (typeClient == "STANDARD") return montant * 0.01;
    if (typeClient == "VIP") return 0.0;
    return 0.0;
  }
}
```
*Correction :*
```dart
abstract class RegleFrais {
  double calculer(double montant);
}

class FraisStandard implements RegleFrais {
  @override
  double calculer(double montant) => montant * 0.01;
}

class FraisVip implements RegleFrais {
  @override
  double calculer(double montant) => 0.0;
}
```

---

## 🏆 Exercices Résumés

### Exercice Résumé 1 : Modélisation POO
**Sujet : Flotte de livraison**
1. Créez une classe abstraite `Vehicule` avec une méthode `livrer()`.
2. Définissez un mixin `Loggable` qui affiche un message horodaté.
3. Implémentez une classe `Scooter` héritant de `Vehicule` et utilisant le mixin `Loggable`.

### Exercice Résumé 2 : Modélisation SOLID
**Sujet : Système de Notifications**
Concevez un système de notification (Email, SMS) respectant SOLID (notamment le DIP) avec un gestionnaire `NotificationManager` auquel on injecte l'implémentation du canal désiré.
