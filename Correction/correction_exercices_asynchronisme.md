# 🔑 Correction des Exercices : Programmation Asynchrone

Ce document contient les corrections détaillées des exercices d'application du Chapitre 5 : **Futures**, **Streams**, et **Isolates**.

---

## 🎯 Section 1 : Les Futures (async/await)

### 💻 Solution de l'Exercice 1.1 : Simulation de Chargement d'Utilisateur

**Rappel de l'énoncé :** Créer une fonction `Future<String> chargerNomUtilisateur(String id)` simulant un délai d'une seconde. Gérer les erreurs en cas d'identifiant vide.

```dart
import 'dart:async';

// Fonction asynchrone retournant un Future<String>
Future<String> chargerNomUtilisateur(String id) async {
  // Simulation de la latence du support de stockage (1 seconde)
  await Future.delayed(Duration(seconds: 1));
  
  if (id.trim().isEmpty) {
    // Si l'identifiant est invalide, on jette une exception
    throw ArgumentError("L'identifiant ne peut pas être vide");
  }
  
  return "Utilisateur_$id";
}

void main() async {
  print("--- Début du chargement des profils ---");

  // Cas de test 1 : Identifiant correct
  try {
    print("⏳ Tentative de chargement du profil USR-101...");
    String nom = await chargerNomUtilisateur("USR-101");
    print("✅ Profil chargé : $nom");
  } catch (e) {
    print("❌ Erreur interceptée : $e");
  }

  // Cas de test 2 : Identifiant vide (erreur provoquée)
  try {
    print("\n⏳ Tentative de chargement d'un profil sans identifiant...");
    String nomVide = await chargerNomUtilisateur("");
    print("✅ Profil chargé : $nomVide");
  } catch (e) {
    print("❌ Erreur interceptée (comportement attendu) : $e");
  }

  print("\n--- Fin du programme ---");
}
```

---

### 💻 Solution de l'Exercice 1.2 : Enchaînement de Tâches Asynchrones

**Rappel de l'énoncé :** Vérifier le stock en ligne (attente 500ms) puis calculer le prix TTC (attente 300ms) de manière séquentielle.

```dart
// Simule la vérification asynchrone des stocks (500 ms)
Future<bool> verifierStock(String article) async {
  await Future.delayed(Duration(milliseconds: 500));
  return article.toLowerCase() == "ordinateur";
}

// Simule le calcul du prix TTC avec tva 20% (300 ms)
Future<double> calculerPrixTtc(double prixHorsTaxe) async {
  await Future.delayed(Duration(milliseconds: 300));
  return prixHorsTaxe * 1.20;
}

void main() async {
  String articleDemande = "Ordinateur";
  double prixBrut = 650000.0;

  print("Début du traitement de la commande de l'article : $articleDemande");

  // 1. Appel asynchrone de la vérification de stock
  bool enStock = await verifierStock(articleDemande);

  if (enStock) {
    print("  -> Article '$articleDemande' disponible en stock.");
    
    // 2. Appel asynchrone du calcul du prix
    double prixFinal = await calculerPrixTtc(prixBrut);
    print("  -> Prix TTC calculé : $prixFinal CFA (TVA 20% incluse).");
  } else {
    print("  -> Désolé, l'article '$articleDemande' est en rupture.");
  }
  
  print("Fin du traitement.");
}
```

---

## 🎯 Section 2 : Les Streams

### 💻 Solution de l'Exercice 2.1 : Compte à Rebours (Générateur Asynchrone)

**Rappel de l'énoncé :** Émettre le compte à rebours de secondes en secondes. À 0, afficher un message spécifique.

```dart
// Déclaration d'un générateur asynchrone (async*) qui retourne un flux (Stream)
Stream<int> decompteAlerte(int depart) async* {
  for (int i = depart; i >= 0; i--) {
    // Attente synchrone non bloquante de 1 seconde
    await Future.delayed(Duration(seconds: 1));
    // Emission de l'élément dans le flux
    yield i;
  }
}

void main() async {
  print("--- Initialisation du décompte de sécurité ---");
  
  // Récupération du flux
  Stream<int> decompteStream = decompteAlerte(3);

  // Consommation asynchrone du stream à l'aide de await-for
  await for (int seconde in decompteStream) {
    if (seconde == 0) {
      print("🚨 0 seconde : Alerte déclenchée !");
    } else {
      print("⏱️ Compte à rebours : $seconde...");
    }
  }

  print("--- Décompte terminé ---");
}
```

---

### 💻 Solution de l'Exercice 2.2 : Capteur de Température en Temps Réel (StreamController Broadcast)

**Rappel de l'énoncé :** Créer un capteur avec contrôleur de type broadcast, écouteur simple de lecture et écouteur de seuil critique ($>100^\circ\text{C}$). Fermer proprement.

```dart
import 'dart:async';

class CapteurMoteur {
  // Déclarer un contrôleur de diffusion générale (broadcast)
  final StreamController<double> _controller = StreamController<double>.broadcast();

  // Encapsuler et exposer le flux en lecture seule
  Stream<double> get fluxTemperature => _controller.stream;

  // Méthode pour ajouter des mesures
  void nouvelleLecture(double temp) {
    _controller.add(temp);
  }

  // Fermeture du canal
  void eteindre() {
    print("Arrêt du capteur moteur...");
    _controller.close();
  }
}

void main() {
  final capteur = CapteurMoteur();

  // ÉCOUTEUR A : Journaliseur simple de température
  final abonnementSimple = capteur.fluxTemperature.listen((temp) {
    print("🌡️ [Journal] Température moteur lue : $temp°C");
  });

  // ÉCOUTEUR B : Alerte de surchauffe (seulement si temp > 100°C)
  final abonnementAlerte = capteur.fluxTemperature.listen((temp) {
    if (temp > 100.0) {
      print("🚨 [URGENT] Moteur en surchauffe ! Température de danger : $temp°C");
    }
  });

  // Simulation d'envoi de mesures
  print("Démarrage des tests du moteur...");
  capteur.nouvelleLecture(45.0);
  capteur.nouvelleLecture(92.0);
  capteur.nouvelleLecture(105.0); // Déclenchera l'alerte de l'Écouteur B
  capteur.nouvelleLecture(88.0);

  // Fermeture asynchrone après 1 seconde pour simuler la fin de session
  Future.delayed(Duration(seconds: 1), () {
    abonnementSimple.cancel();
    abonnementAlerte.cancel();
    capteur.eteindre();
  });
}
```

---

## 🎯 Section 3 : Les Isolates (Calculs CPU Intensifs)

### 💻 Solution de l'Exercice 3.1 : Calcul de Somme Massive (Isolate.run)

**Rappel de l'énoncé :** Calculer la somme de 1 à $N$ (calcul lourd) sur un Isolate secondaire en utilisant `Isolate.run()` de façon non-bloquante.

```dart
import 'dart:isolate';

// Fonction synchrone effectuant un calcul lourd sur le CPU
int calculerSommeSommaire(int limite) {
  int total = 0;
  for (int i = 1; i <= limite; i++) {
    total += i;
  }
  return total;
}

void main() async {
  print("1. [Main] Démarrage du programme.");

  // Valeur très élevée (2 milliards) pour simuler un calcul lourd qui figerait l'Event Loop
  int limite = 2000000000;
  print("2. [Main] Lancement du calcul de 1 à $limite en arrière-plan...");

  // Exécution du calcul lourd sur un Isolate séparé
  // Isolate.run prend en charge la gestion du cycle de vie du thread secondaire
  int resultat = await Isolate.run(() => calculerSommeSommaire(limite));

  print("3. [Main] Calcul terminé !");
  print("   Résultat final : $resultat");
  print("4. [Main] Fin du programme.");
}
```

---

### 💻 Solution de l'Exercice 3.2 : Recherche de Mots Clés dans une Grande Liste

**Rappel de l'énoncé :** Créer une liste de 1 million de mots et compter de façon asynchrone via `Isolate.run()` les occurrences d'une chaîne cible.

```dart
import 'dart:isolate';

// Fonction effectuant le comptage lourd (recherche linéaire)
int compterOccurrences((List<String> mots, String cible) parametres) {
  List<String> listeMots = parametres.$1;
  String motCible = parametres.$2;
  
  int compteur = 0;
  for (String mot in listeMots) {
    if (mot == motCible) {
      compteur++;
    }
  }
  return compteur;
}

void main() async {
  print("Initialisation de la base de données de mots...");
  
  // Générer une liste d'un million d'éléments en répétant des mots clés
  List<String> baseMots = List<String>.generate(1000000, (index) {
    if (index % 100 == 0) return "flutter";
    if (index % 250 == 0) return "dart";
    return "code";
  });

  print("Lancement du scan dans un Isolate séparé...");

  // Passage du Record (baseMots, "dart") comme argument à Isolate.run
  int occurrences = await Isolate.run(() => compterOccurrences((baseMots, "dart")));

  print("Scan terminé !");
  print("Nombre d'occurrences de 'dart' trouvées : $occurrences");
}
```
