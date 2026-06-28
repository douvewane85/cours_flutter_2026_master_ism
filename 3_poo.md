# 📖 Chapitre 3 : Programmation Orientée Objet (POO) & Principes SOLID en Dart

La programmation orientée objet (POO) et les principes de conception SOLID constituent le socle de la modélisation logicielle moderne et professionnelle.

---

## 1. Les Attributs en Dart (Propriétés)
Les attributs définissent l'état d'un objet. Dart propose un ensemble de modificateurs et de mots-clés pour contrôler précisément leur accès, leur cycle de vie et leur portée.

### 🔒 Attributs Publics vs Privés (Encapsulation)
Contrairement à Java ou C#, Dart n'a pas de mots-clés de visibilité comme `public`, `private` ou `protected`. 
- **Attribut Public** : Accessible depuis n'importe quel fichier. C'est le comportement par défaut.
- **Attribut Privé** : Préfixé par un underscore `_` (ex: `_solde`). Il est alors **privé au niveau du fichier** (de la bibliothèque). Il ne peut pas être lu ni modifié directement depuis un autre fichier. On passe par des **getters** et **setters** publics pour contrôler et sécuriser l'accès.

```dart
class CompteBancaireSimple {
  String titulaire; // Public : accessible partout
  double _solde;    // Privé : utilisable uniquement dans ce fichier

  CompteBancaireSimple(this.titulaire, this._solde);

  // Getter public pour lire la valeur privée _solde
  double get solde => _solde;

  // Setter public pour modifier la valeur de manière contrôlée
  set solde(double nouveauSolde) {
    if (nouveauSolde >= 0) {
      _solde = nouveauSolde;
    }
  }
}

void main() {
  var c = CompteBancaireSimple("Alice", 1000.0);
  c.solde = 1500.0; // Utilise le setter
  print("Titulaire : ${c.titulaire}, Solde : ${c.solde} CFA"); // Utilise le getter
}
```

### ⏳ Attributs d'Instance, Final et Late (Cycle de vie)
- **Attribut d'Instance (Standard)** : Déclaré avec son type. Il peut être réaffecté à tout moment et doit être initialisé à la déclaration ou dans le constructeur (sauf s'il est nullable).
- **Attribut Final (`final`)** : Ne peut être assigné qu'**une seule fois**. Sa valeur est évaluée au moment de l'exécution (*runtime*). Une fois définie (par déclaration ou via le constructeur), elle devient immuable.
- **Attribut Late (`late`)** : Permet de déclarer une variable non nullable sans l'initialiser immédiatement. Dart s'attend à ce qu'elle soit initialisée plus tard, mais **avant sa première lecture** (sinon, une erreur à l'exécution est levée). `late` permet également une initialisation paresseuse (*lazy*) : la valeur n'est calculée que lorsqu'on y accède pour la première fois.

```dart
class Utilisateur {
  String nom;               // Instance standard : modifiable
  final String identifiant; // Final : figé après construction
  late String jetonSession; // Late : sera initialisé plus tard

  Utilisateur(this.nom, this.identifiant);

  void connecter() {
    jetonSession = "JWT-session-token-xyz"; // Initialisation tardive
  }
}

void main() {
  var u =  Utilisateur("Charlie", "USR-456");
  u.nom = "Charles"; // Modifiable
  u.connecter();
  print("Utilisateur : ${u.nom} (${u.identifiant}), Session : ${u.jetonSession}");
}
```

### 🏷️ Attributs Statiques (`static`)
Un attribut statique appartient à **la classe elle-même** et non à une instance particulière. Tous les objets de cette classe partagent la même et unique variable en mémoire. On y accède directement via le nom de la classe.

- Souvent combiné avec `const` pour définir des constantes globales propres à la classe.
- Idéal pour stocker des compteurs globaux ou des paramètres de configuration partagés.

```dart
class Configuration {
  // Constante de classe statique
  static const String version = "1.0.0";

  // Variable de classe partagée par toutes les instances
  static int compteurConnexions = 0;

  void nouvelleConnexion() {
    compteurConnexions++; // Incrémente la valeur commune
  }
}

void main() {
  print("Version de l'application : ${Configuration.version}"); // Accès sans instanciation
  
  var client1 = Configuration();
  var client2 = Configuration();
  client1.nouvelleConnexion();
  client2.nouvelleConnexion();
  
  print("Nombre total de connexions : ${Configuration.compteurConnexions}"); // Affiche 2
}
```

---

## 2. Les Getters et Setters (Propriétés)
En Dart, les getters et setters permettent de définir des propriétés. Une propriété ressemble à un attribut standard pour le code appelant (il y accède avec la syntaxe `.nomPropriete`), mais elle exécute en réalité du code de fonction sous le capot.

Cela permet de :
- Encapsuler et valider les modifications de données.
- Créer des propriétés calculées en temps réel (qui ne stockent pas de valeur directement mais la déduisent d'autres variables).
- Créer des attributs en lecture seule (en fournissant un getter mais pas de setter).

On les définit avec les mots-clés `get` et `set` :
```dart
Type get nomPropriete => ... ;
set nomPropriete(Type valeur) { ... }
```

### Exemple 1 : Propriété calculée (Lecture seule)
Dans cet exemple, la classe `Client` stocke séparément le prénom et le nom, mais expose une propriété calculée `nomComplet` en lecture seule grâce à un getter.

```dart
class ClientComplet {
  String prenom;
  String nom;

  ClientComplet(this.prenom, this.nom);

  // Getter : propriété calculée en temps réel
  String get nomComplet => "$prenom $nom";
}

void main() {
  var client = ClientComplet("Jean", "Dupont");
  // On accède à nomComplet comme s'il s'agissait d'un attribut classique
  print("Nom complet du client : ${client.nomComplet}");
}
```

### Exemple 2 : Validation avec Setter
Dans cet exemple, la température d'un moteur est encapsulée. Le setter valide que la température ne dépasse pas un seuil critique.

```dart
class Moteur {
  double _temperature = 20.0; // Température interne privée

  // Getter pour lire la température
  double get temperature => _temperature;

  // Setter pour modifier et valider la température
  set temperature(double nouvelleValeur) {
    if (nouvelleValeur < -50.0) {
      print("Erreur : Température trop basse pour le moteur.");
    } else if (nouvelleValeur > 120.0) {
      print("🚨 ALERTE : Surchauffe moteur ! Température limitée à 120.0.");
      _temperature = 120.0;
    } else {
      _temperature = nouvelleValeur;
    }
  }
}

void main() {
  var moteur = Moteur();
  
  // Lecture de la valeur initiale
  print("Température initiale : ${moteur.temperature}°C");
  
  // Modification valide
  moteur.temperature = 90.0;
  print("Nouvelle température : ${moteur.temperature}°C");

  // Modification invalide (surchauffe)
  moteur.temperature = 150.0;
  print("Température finale : ${moteur.temperature}°C");
}
```

---

## 3. Classes et Constructeurs
Une classe définit les attributs (propriétés) et les comportements (méthodes) des objets. En Dart, l'initialisation des objets est extrêmement riche et propose plusieurs types de constructeurs.

### A. Raccourci de constructeur (Generative Constructor)
Dart permet d'initialiser directement les attributs dans la signature du constructeur sans avoir besoin d'écrire un corps de constructeur verbeux.

```dart
class Client {
  String nom;
  String telephone;

  // Syntaxe raccourcie standard
  Client(this.nom, this.telephone);
}

void main() {
  var client = Client("Alice", "771234567");
  print("Client : ${client.nom}, Tél : ${client.telephone}");
}
```

### B. Constructeurs avec paramètres nommés (Named Arguments Constructor)
Comme pour les fonctions, les constructeurs en Dart peuvent accepter des arguments nommés définis entre des accolades `{}`. Cela apporte une grande clarté lors de l'instanciation de l'objet, en éliminant les risques de confusion dans l'ordre des arguments.
- On utilise le mot-clé `required` devant les paramètres obligatoires.
- On peut affecter des valeurs par défaut pour les paramètres facultatifs.

```dart
class Portefeuille {
  String telephone;
  String nom;
  double solde;
  String devise;

  // Constructeur avec paramètres nommés
  Portefeuille({
    required this.telephone,
    required this.nom,
    this.solde = 0.0, // Valeur par défaut
    this.devise = "CFA", // Valeur par défaut
  });
}

void main() {
  // L'ordre des arguments n'importe plus lors de la création de l'objet
  var p = Portefeuille(
    nom: "Alice",
    telephone: "771234567",
    solde: 25000.0,
  );
  print("Portefeuille créé : ${p.nom} a ${p.solde} ${p.devise}");
}
```

### C. Liste d'initialisation (Initializer List)
La liste d'initialisation s'exécute **avant** le corps du constructeur et avant même l'appel au constructeur parent. Elle est idéale pour :
- Initialiser des variables `final` à partir de calculs.
- Valider des conditions (assertions).

```dart
class Compte {
  final String rib;
  double solde;

  // Liste d'initialisation (après les deux points :)
  Compte(this.rib, double soldeInitial)
      : solde = soldeInitial,
        assert(soldeInitial >= 0, "Le solde ne peut pas être négatif");



}

void main() {
  var compte = Compte("SEN-1234-A", 150000.0);
  print("Compte RIB : ${compte.rib}, Solde : ${compte.solde} CFA");
  
  // Tenter de créer un compte avec un solde négatif lèvera une assertion en mode debug :
  // var compteErreur = Compte("SEN-9999-B", -500.0);
}
```

### D. Constructeurs de redirection (Redirecting Constructor)
Parfois, un constructeur sert simplement à déléguer le travail à un autre constructeur de la même classe en lui fournissant des valeurs par défaut.

```dart
class ClientVip {
  String nom;
  double limiteDecouvert;

  // Constructeur principal
  ClientVip(this.nom, this.limiteDecouvert);

  // Constructeur de redirection
  ClientVip.vipStandard(String nom) : this(nom, 500000.0);
}

void main() {
  var vip = ClientVip.vipStandard("Bob");
  var clientVip= ClientVip("Bob",100000000);
  print("VIP : ${vip.nom}, Limite de Découvert : ${vip.limiteDecouvert} CFA");
}
```

### E. Constructeurs Constantes (`const`)
Si votre classe produit des objets qui ne changeront jamais (immuables), vous pouvez déclarer un constructeur `const`. Tous les attributs de la classe doivent être marqués comme `final`. Cela permet à Dart de réutiliser la même instance en mémoire pour économiser les ressources.

```dart
class Point {
  final double x;
  final double y;

  // Constructeur const
 // const Point(this.x, this.y);
  Point._interne();
}

void main() {
  // Ces deux variables pointent vers la même adresse en mémoire
  const p1 = Point(1.0, 2.0);
  const p2 = Point(1.0, 2.0);
  print("Identiques en mémoire ? ${identical(p1, p2)}"); // true
}
```

### F. Constructeurs Usines (`factory`)
Le mot-clé `factory` définit un constructeur qui **ne crée pas obligatoirement une nouvelle instance** de la classe. Un constructeur factory peut :
- Retourner une instance existante récupérée d'un cache.
- Retourner une instance d'une sous-classe (polymorphisme).
- Réaliser des préparations complexes avant de retourner l'objet.

```dart
class Logger {
  final String nom;
  static final Map<String, Logger> _cache = {};

  // Constructeur factory
  factory Logger(String nom) {
    // Retourne l'objet s'il est déjà en cache, sinon le crée
    return _cache.putIfAbsent(nom, () => Logger._interne(nom));
  }

  // Constructeur privé nommé pour l'initialisation interne
  Logger._interne(this.nom);
}

void main() {
  var log1 = Logger("UI");
  var log2 = Logger("UI");
  print("log1 et log2 pointent vers la même instance ? ${identical(log1, log2)}"); // true
}
```

---

## 4. Héritage et Polymorphisme
L'héritage permet de créer des relations hiérarchiques entre les classes.

- **Héritage (`extends`)** : Une classe enfant hérite des propriétés et méthodes d'une classe parente. Dart ne supporte pas l'héritage multiple (une classe ne peut étendre qu'une seule classe).
- **Appel au constructeur parent (`super`)** : Le constructeur enfant doit appeler le constructeur de la classe parente pour l'initialiser correctement.
- **Redéfinition (`@override`)** : Permet à la classe enfant de réécrire le comportement d'une méthode dont elle a hérité.

```dart
class Appareil {
  final String marque;
  Appareil(this.marque);

  void allumer() => print("Démarrage de l'appareil.");
}

class Telephone extends Appareil {
  final String numero;

  // Appel au constructeur parent avec super(marque) dans la liste d'initialisation
  Telephone(String marque, this.numero) : super(marque);

  @override
  void allumer() {
    super.allumer(); // Appelle le comportement d'origine de la classe Appareil
    print("Affichage de l'écran d'accueil du téléphone ($numero).");
  }
}

void main() {
  var tel = Telephone("Google Pixel", "0612345678");
  tel.allumer();
}
```

---

## 5. Classes Abstraites, Interfaces et Mixins

### A. Classes Abstraites (`abstract`)
Une classe abstraite sert de modèle et ne peut pas être instanciée directement. Elle contient généralement des signatures de méthodes abstraites (sans corps) que les classes dérivées doivent implémenter.

### B. Les Interfaces (`implements`)
En Dart, il n'y a pas de mot-clé `interface`. Chaque classe définit implicitement son interface.
- Lorsqu'une classe utilise `implements`, elle doit **réécrire obligatoirement la totalité** des propriétés et des méthodes de la classe cible, même si ces méthodes possédaient déjà un code concret dans la classe d'origine.

```dart
abstract class Connectable {
  void seConnecter();
}

class Ordinateur implements Connectable {
  @override
  void seConnecter() {
    print("Connexion réseau établie via câble Ethernet.");
  }
}

void main() {
  Connectable machine = Ordinateur();
  machine.seConnecter();
}
```

### C. Les Mixins (`with`)
Les mixins permettent d'injecter du code réutilisable dans des classes sans relation d'héritage. 
- On définit un mixin avec le mot-clé `mixin`.
- On peut restreindre l'usage d'un mixin à certaines classes à l'aide du mot-clé `on` (ex : un mixin qui ne peut s'appliquer qu'à des objets de type `Vehicule`).

```dart
mixin Volant {
  void voler() => print("Je m'envole dans les airs !");
}

class Drone with Volant {} // Drone bénéficie de la méthode voler()

void main() {
  var d = Drone();
  d.voler();
}
```

---

## 6. Les Principes SOLID en Dart
Les principes **SOLID** sont 5 règles de conception fondamentales visant à rendre le code modulaire, compréhensible et facile à étendre.

### 1️⃣ Single Responsibility Principle (SRP)
*Une classe ne doit s'occuper que d'une seule et unique tâche.*

### 2️⃣ Open/Closed Principle (OCP)
*Ouvert à l'extension, fermé aux modifications.*

### 3️⃣ Liskov Substitution Principle (LSP)
*Les sous-classes doivent être substituables à leur classe mère.*

### 4️⃣ Interface Segregation Principle (ISP)
*Préférer plusieurs petites interfaces spécialisées.*

### 5️⃣ Dependency Inversion Principle (DIP)
*Dépendre des abstractions, pas des détails concrets.*

```dart
abstract class Stockage { 
  void save(String data); 
}

class BaseDonneesMock implements Stockage {
  @override
  void save(String data) => print("Sauvegardé dans la BDD : $data");
}

class ServiceMetier {
  final Stockage stockage; // Dépend de l'interface d'abstraction
  
  ServiceMetier(this.stockage); // Injection de dépendance
  
  void executer(String info) {
    stockage.save(info);
  }
}

void main() {
  var bdd = BaseDonneesMock();
  var service = ServiceMetier(bdd); // Injection
  service.executer("Transaction 1");
}
```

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

void main() {
  var compte = CompteBancaire(100.0);
  bool succes = compte.retirer(40.0);
  print("Retrait réussi ? $succes. Solde restant : ${compte.solde} CFA");
}
```

### Exercice 2 : Refactoring pour OCP (SOLID)
Refactoriser un calculateur de frais pour qu'il respecte l'OCP.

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

void main() {
  RegleFrais regle = FraisStandard();
  print("Frais appliqués pour 5000 CFA : ${regle.calculer(5000.0)} CFA");
}
```

---

## 🏆 Exercices Résumés

### Exercice Résumé 1 : Modélisation POO
**Sujet : Flotte de livraison**
1. Créez une classe abstraite `Vehicule` avec une méthode `livrer()`.
2. Définissez un mixin `Loggable` qui affiche un message horodaté.
3. Implémentez une classe `Scooter` héritant de `Vehicule` et utilisant le mixin `Loggable`.

```dart
abstract class Vehicule {
  void livrer();
}

mixin Loggable {
  void logAction(String action) {
    print("[LOG - ${DateTime.now()}] Action : $action");
  }
}

class Scooter extends Vehicule with Loggable {
  @override
  void livrer() {
    logAction("Démarrage de la livraison par scooter.");
    print("Le colis est livré !");
  }
}

void main() {
  var scoot = Scooter();
  scoot.livrer();
}
```

### Exercice Résumé 2 : Modélisation SOLID
**Sujet : Système de Notifications**
Concevez un système de notification (Email, SMS) respectant SOLID (notamment le DIP) avec un gestionnaire `NotificationManager` auquel on injecte l'implémentation du canal désiré.

```dart
abstract class ServiceNotification {
  void envoyer(String msg);
}

class EmailNotification implements ServiceNotification {
  @override
  void envoyer(String msg) => print("Email envoyé : $msg");
}

class SmsNotification implements ServiceNotification {
  @override
  void envoyer(String msg) => print("SMS envoyé : $msg");
}

class NotificationManager {
  final ServiceNotification service; // Dépend de l'interface

  NotificationManager(this.service);

  void notifier(String message) {
    service.envoyer(message);
  }
}

void main() {
  ServiceNotification canal = SmsNotification();
  NotificationManager manager = NotificationManager(canal);
  manager.notifier("Votre code secret DAB a été mis à jour.");
}
```
