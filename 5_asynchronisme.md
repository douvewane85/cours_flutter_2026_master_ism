# 📖 Chapitre 5 : Programmation Asynchrone (Event Loop, Futures & Streams) en Dart

La programmation asynchrone est cruciale pour le développement d'applications fluides. Elle permet d'effectuer des tâches d'attente (comme les requêtes réseau, les accès fichiers ou base de données) sans figer l'interface utilisateur ou le thread principal.

---

## 1. Le Modèle d'Exécution de Dart : L'Event Loop

Pour comprendre l'asynchronisme en Dart, il faut d'abord comprendre comment le code est exécuté. Contrairement à d'autres langages qui utilisent le multi-threading partagé (comme Java ou C++), Dart s'exécute par défaut dans un **Isolate** possédant un **seul thread** et un espace mémoire propre.

Le thread principal tourne en boucle constante : c'est **l'Event Loop** (la boucle d'événements).

### A. Comment fonctionne l'Event Loop ?
L'Event Loop gère et traite en continu les tâches provenant de deux files d'attente (queues) :
1. **Microtask Queue (File des Micro-tâches)** : Haute priorité. Utilisée pour des tâches internes très courtes qui doivent s'exécuter immédiatement après le code synchrone en cours, avant que le contrôle ne soit redonné au reste de la machine.
2. **Event Queue (File des Événements)** : Priorité standard. Elle contient toutes les actions externes (clics, événements I/O, timers, retours de requêtes HTTP, initialisations de Futures).


![Event Loop Schema](images/event_loop.png)


> [!IMPORTANT]
> Tant qu'une tâche s'exécute de façon synchrone sur le thread principal, l'Event Loop est bloquée. C'est pourquoi toute opération longue (I/O, réseau) doit être gérée de manière asynchrone pour ne pas "geler" l'application.

---

## 2. Les Futures (async/await)

Un **`Future<T>`** est un conteneur représentant une promesse de valeur. Il indique qu'une opération asynchrone a été lancée et produira plus tard soit une valeur de type `T` (réussite), soit une erreur (échec).

### A. Les états d'un Future
- **Uncompleted (Non terminé)** : L'opération est en cours d'exécution.
- **Completed with Value (Terminé avec succès)** : Retourne le résultat attendu.
- **Completed with Error (Terminé en échec)** : L'opération a échoué et génère une exception.

### B. Syntaxes de gestion : `then` vs `async`/`await`
Dart propose deux manières de récupérer la valeur d'un Future :

#### 1. L'ancienne syntaxe : `then()`, `catchError()` (Callbacks)
```dart
Future<double> fetchSolde() {
  return Future.delayed(Duration(seconds: 1), () => 15000.0);
}

void main() {
  print("Début requête...");
  fetchSolde().then((solde) {
    print("Solde récupéré : $solde CFA");
  }).catchError((erreur) {
    print("Une erreur est survenue : $erreur");
  }).whenComplete(() {
    print("Opération terminée.");
  });
  print("Cette ligne s'affiche AVANT le solde car l'appel est asynchrone.");
}
```

#### 2. La syntaxe moderne : `async` / `await` (Recommandée)
Elle permet d'écrire du code asynchrone avec la même structure visuelle que du code synchrone. On utilise des blocs `try-catch` pour la gestion des erreurs.

```dart
Future<double> fetchSolde() async {
  await Future.delayed(Duration(seconds: 1)); // Simule une attente I/O
  return 15000.0;
}

void main() async {
  print("Début requête...");
  try {
    double solde = await fetchSolde(); // Attend le résultat sans bloquer l'Event Loop
    print("Solde récupéré : $solde CFA");
  } catch (e) {
    print("Erreur : $e");
  } finally {
    print("Opération terminée.");
  }
}
```

---

## 3. Les Streams (Flux de données)

Un **`Stream<T>`** est une source d'événements asynchrones délivrés de manière continue dans le temps. C'est l'équivalent d'un tuyau dans lequel des valeurs de type `T` s'écoulent une par une (contrairement au `Future` qui ne retourne qu'une seule valeur finale).

### A. Les deux types de Streams
1. **Single-Subscription Stream (Abonnement unique)** : Conçu pour délivrer des événements dans un ordre strict (ex : téléchargement de fichier). Il ne tolère qu'**un seul écouteur**. Une tentative d'écoute multiple lèvera une exception.
2. **Broadcast Stream (Diffusion générale)** : Conçu pour être écouté par plusieurs parties de l'application en même temps (ex : événements de clics sur l'écran, flux d'audit de sécurité, mises à jour en direct).

### B. Créer et manipuler des Streams
Il existe deux méthodes pour produire des Streams en Dart :
- **`async*` et `yield`** : Générateur de flux.
- **`StreamController`** : Gestion manuelle des événements.

#### Exemple 1 : Générateur de Stream avec `async*` et `yield`
```dart
// async* indique une fonction génératrice de Stream
Stream<int> decompte(int secondes) async* {
  for (int i = secondes; i >= 0; i--) {
    await Future.delayed(Duration(seconds: 1));
    yield i; // yield pousse la valeur dans le Stream
  }
}

void main() async {
  print("Démarrage du décompte...");
  Stream<int> flux = decompte(3);
  
  // Consommer le Stream avec une boucle await-for
  await for (int valeur in flux) {
    print("Temps restant : $valeur secondes");
  }
  print("Décollage ! 🚀");
}
```

### C. Le StreamController : Contrôle manuel des Flux

Le **`StreamController`** est l'outil de choix pour créer et contrôler manuellement un flux de données. Il fonctionne comme un double canal :
- **L'Entrée (`Sink`)** : Permet à l'émetteur de pousser des données ou des erreurs dans le contrôleur (ex: `controller.sink.add(donnee)`).
- **La Sortie (`Stream`)** : Permet aux récepteurs de s'abonner et d'écouter les données qui transitent (ex: `controller.stream.listen(...)`).

#### 1. StreamController Standard vs Broadcast
- **Standard (Abonnement unique)** :
  - Autorise **un seul écouteur**.
  - Conserve les événements dans une mémoire tampon (buffer) si aucun écouteur n'est abonné, pour les lui envoyer au moment de sa connexion.
- **Broadcast (Multi-abonnement)** :
  - Autorise **plusieurs écouteurs en simultané**.
  - Ne garde **aucune donnée en mémoire** : un écouteur connecté tardivement ne verra pas les événements passés, il ne verra que les événements futurs.

#### 2. Émettre et intercepter des erreurs
Un Stream peut diffuser deux types d'événements :
- **Des événements de données** (via `add()`).
- **Des événements d'erreur** (via `addError()`).
Pour intercepter une erreur sans crasher l'application, l'écouteur doit spécifier le paramètre nommé `onError` lors de l'appel à `.listen()`.

#### 3. Gestion du cycle de vie et Fuites de mémoire (Memory Leaks)
> [!CAUTION]
> Ne pas fermer un `StreamController` ou ne pas se désabonner d'un Stream actif peut maintenir des objets inutilisés en mémoire vive et bloquer le Garbage Collector, provoquant des **fuites de mémoire** importantes. 
> Pensez toujours à appeler **`controller.close()`** lorsque l'émission est terminée.

---

#### Exemple 2 : Gestion complète avec `StreamController` (Broadcast, Erreurs et Fermeture)
Dans cet exemple, nous modélisons un système de transactions. Le contrôleur diffuse les montants de retraits. S'il y a un retrait anormal, il émet une erreur de flux. Deux écouteurs indépendants reçoivent ces données en direct.

```dart
import 'dart:async';

class DistributeurTransactions {
  // 1. Déclarer un contrôleur broadcast pour autoriser plusieurs écouteurs simultanés
  final StreamController<double> _controller = StreamController<double>.broadcast();

  // Exposer uniquement le flux en lecture seule (Encapsulation)
  Stream<double> get fluxTransactions => _controller.stream;

  // Méthode de dépôt / retrait
  void executerTransaction(double montant) {
    if (montant <= 0) {
      // Émission d'une erreur dans le flux en cas de montant négatif ou nul
      _controller.addError(ArgumentError("Le montant doit être strictement supérieur à 0"));
    } else {
      // Émission de la donnée
      _controller.add(montant);
    }
  }

  // Fermeture propre pour libérer la mémoire
  void fermerDistributeur() {
    print("Fermeture du distributeur...");
    _controller.close();
  }
}

void main() {
  final DAB = DistributeurTransactions();

  // ÉCOUTEUR 1 : Journal de bord client
  final abonnementClient = DAB.fluxTransactions.listen(
    (montant) {
      print("📱 [NOTIFICATION CLIENT] Retrait de $montant CFA enregistré.");
    },
    onError: (erreur) {
      print("❌ [CLIENT ERROR] Échec de la transaction : $erreur");
    },
    onDone: () => print("📱 [NOTIFICATION CLIENT] Flux fermé."),
  );

  // ÉCOUTEUR 2 : Service d'Audit Sécurité
  final abonnementAudit = DAB.fluxTransactions.listen(
    (montant) {
      if (montant > 50000.0) {
        print("🚨 [AUDIT ALERT] Retrait suspect élevé de $montant CFA !");
      }
    },
    onError: (erreur) {
      print("🚨 [AUDIT ALERT] Tentative de transaction invalide interceptée !");
    },
    onDone: () => print("🚨 [AUDIT ALERT] Surveillance terminée."),
  );

  // Simulation d'actions utilisateurs
  DAB.executerTransaction(15000.0);  // OK -> Reçu par 1 & 2
  DAB.executerTransaction(75000.0);  // OK -> Reçu par 1 & 2 (Alerte Audit)
  DAB.executerTransaction(-500.0);   // ERREUR -> Interceptée par onError sur 1 & 2

  // Simulation d'un délai d'attente avant la fermeture
  Future.delayed(Duration(seconds: 1), () {
    // Désabonner les écouteurs pour libérer les ressources
    abonnementClient.cancel();
    abonnementAudit.cancel();
    
    // Fermer le contrôleur
    DAB.fermerDistributeur();
  });
}
```

---

## 4. Gérer les calculs lourds : Les Isolates

Parce que Dart est mono-thread, un calcul lourd sur le CPU (par exemple, décoder une image de 50 Mo ou chiffrer des données massives) bloquera l'Event Loop et figera l'application, même si vous utilisez des `Future`.

Pour résoudre ce problème, Dart permet de créer des **Isolates** secondaires (des threads de travail indépendants) en utilisant `Isolate.run()`.

```dart
import 'dart:isolate';

// Fonction de calcul lourd s'exécutant sur un Isolate séparé
int calculLourdFactorielle(int n) {
  int total = 1;
  for (int i = 1; i <= n; i++) {
    total *= i;
  }
  return total;
}

void main() async {
  print("Début du calcul en arrière-plan...");
  
  // Lance la fonction sur un nouvel Isolate sans figer le thread principal
  int resultat = await Isolate.run(() => calculLourdFactorielle(15));
  
  print("Résultat du calcul lourd : $resultat");
}
```
