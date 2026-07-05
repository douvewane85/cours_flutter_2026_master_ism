# 🔑 Correction de l'Exercice 1 : Développement Procédural du Wallet (Moderne & Asynchrone)

Ce document présente la correction complète et détaillée de l'Exercice 1 (prototype distributeur de portefeuille en mode console, implémenté de manière procédurale mais exploitant le **Dart Moderne** et l'**Asynchronisme**).

---

## 💻 Code de la Correction Complète

```dart
import 'dart:io';
import 'dart:async';

// ==========================================
// 1. Variables Globales (Simulant une base de données)
// ==========================================
final List<Map<String, dynamic>> wallets = [];
final List<Map<String, dynamic>> transactions = [];

// ==========================================
// 2. Méthode d'Extension (Dart Moderne)
// ==========================================
extension FormateurMonnaie on double {
  // Getter d'extension pour formater un montant double en chaîne CFA
  String get enCfa => "${toStringAsFixed(0)} CFA";
}

// ==========================================
// 3. Fonctions Métier Asynchrones (Retournant des Records)
// ==========================================

/// RG 1.1 et 1.2 : Création de portefeuille
Future<(bool success, String message)> insererWallet({
  required String telephone,
  required String nom,
  required double solde,
  required String code,
}) async {
  // Simulation de la latence d'écriture en BDD (1 seconde)
  await Future.delayed(Duration(seconds: 1));

  // Validations RG 1.1
  if (telephone.trim().isEmpty || nom.trim().isEmpty || code.trim().isEmpty) {
    return (false, "Erreur : Tous les champs sont obligatoires.");
  }
  if (solde < 0) {
    return (false, "Erreur : Le solde initial doit être supérieur ou égal à 0.");
  }

  // Validations RG 1.2 : Unicité téléphone et code secret
  for (var wallet in wallets) {
    if (wallet['telephone'] == telephone) {
      return (false, "Erreur : Ce numéro de téléphone est déjà associé à un portefeuille.");
    }
    if (wallet['code'] == code) {
      return (false, "Erreur : Ce code secret est déjà utilisé.");
    }
  }

  // Ajout du portefeuille
  wallets.add({
    'telephone': telephone,
    'nom': nom,
    'solde': solde,
    'code': code,
  });

  return (true, "Portefeuille créé avec succès pour $nom (Solde initial : ${solde.enCfa}).");
}

/// RG 2.1 : Effectuer un dépôt
Future<(bool success, String message)> deposerArgent({
  required String telephone,
  required double montant,
}) async {
  // Simulation de la latence (1 seconde)
  await Future.delayed(Duration(seconds: 1));

  if (montant <= 0) {
    return (false, "Erreur : Le montant du dépôt doit être strictement positif.");
  }

  // Recherche du portefeuille
  Map<String, dynamic>? cible;
  for (var wallet in wallets) {
    if (wallet['telephone'] == telephone) {
      cible = wallet;
      break;
    }
  }

  if (cible == null) {
    return (false, "Erreur : Aucun portefeuille trouvé pour le numéro $telephone.");
  }

  // Mise à jour du solde
  cible['solde'] = (cible['solde'] as double) + montant;

  // Enregistrement de l'historique
  transactions.add({
    'telephone': telephone,
    'type': 'DEPOT',
    'montant': montant,
    'date': DateTime.now(),
  });

  return (true, "Dépôt de ${montant.enCfa} effectué avec succès. Nouveau solde : ${(cible['solde'] as double).enCfa}.");
}

/// RG 3.1 et 3.2 : Effectuer un retrait avec calcul de frais
Future<(bool success, String message)> retirerArgent({
  required String telephone,
  required String code,
  required double montant,
}) async {
  // Simulation de la latence (1 seconde)
  await Future.delayed(Duration(seconds: 1));

  if (montant <= 0) {
    return (false, "Erreur : Le montant du retrait doit être strictement positif.");
  }

  // Recherche et validation du portefeuille
  Map<String, dynamic>? cible;
  for (var wallet in wallets) {
    if (wallet['telephone'] == telephone) {
      cible = wallet;
      break;
    }
  }

  if (cible == null) {
    return (false, "Erreur : Portefeuille introuvable.");
  }

  // Validation du code secret
  if (cible['code'] != code) {
    return (false, "Erreur : Code secret incorrect. Retrait refusé.");
  }

  // Calcul des frais (RG 3.2 : 1% plafonné à 5000 CFA)
  double frais = montant * 0.01;
  if (frais > 5000.0) {
    frais = 5000.0;
  }

  double totalRequis = montant + frais;
  double soldeActuel = cible['solde'] as double;

  // Vérification de la provision (RG 3.1)
  if (soldeActuel < totalRequis) {
    return (
      false,
      "Erreur : Provision insuffisante. Solde : ${soldeActuel.enCfa}, Requis : ${montant.enCfa} + ${frais.enCfa} (Frais)."
    );
  }

  // Débit du portefeuille
  cible['solde'] = soldeActuel - totalRequis;

  // Enregistrement de l'historique (Retrait + Frais séparés ou groupés)
  transactions.add({
    'telephone': telephone,
    'type': 'RETRAIT',
    'montant': montant,
    'date': DateTime.now(),
  });
  transactions.add({
    'telephone': telephone,
    'type': 'FRAIS',
    'montant': frais,
    'date': DateTime.now(),
  });

  return (
    true,
    "Retrait de ${montant.enCfa} réussi (Frais appliqués : ${frais.enCfa}). Nouveau solde : ${(cible['solde'] as double).enCfa}."
  );
}

/// RG 4.1 : Lister les transactions
Future<void> listerTransactions({String? telephoneFiltre}) async {
  // Simulation de la latence (1 seconde)
  await Future.delayed(Duration(seconds: 1));

  print("\n--- Historique des Transactions ---");
  bool contientTransactions = false;

  for (var tx in transactions) {
    if (telephoneFiltre == null || tx['telephone'] == telephoneFiltre) {
      contientTransactions = true;
      String typeStr = tx['type'];
      double mont = tx['montant'];
      String tel = tx['telephone'];
      
      // Utilisation d'un switch expression pour formater la ligne
      String logLine = switch (typeStr) {
        'DEPOT' => "🟢 DEPOT de ${mont.enCfa} sur le numéro $tel",
        'RETRAIT' => "🔴 RETRAIT de ${mont.enCfa} depuis le numéro $tel",
        'FRAIS' => "💸 FRAIS de ${mont.enCfa} appliqués sur le numéro $tel",
        _ => "❓ TRANSACTION INCONNUE"
      };
      
      print("[${tx['date']}] $logLine");
    }
  }

  if (!contientTransactions) {
    print("Aucune transaction enregistrée.");
  }
}

// ==========================================
// 4. Interface Menu Console (CLI Asynchrone)
// ==========================================
Future<void> main() async {
  bool continuer = true;

  while (continuer) {
    print("\n==============================================");
    print("** Menu Distributeur (Moderne & Asynchrone) **");
    print("==============================================");
    print("1 - Créer un Wallet");
    print("2 - Effectuer un Dépôt");
    print("3 - Effectuer un Retrait");
    print("4 - Lister toutes les Transactions");
    print("5 - Filtrer les Transactions par Téléphone");
    print("0 - Quitter");
    stdout.write("Votre choix : ");
    
    String? choixInput = stdin.readLineSync();
    if (choixInput == null) continue;
    int? choix = int.tryParse(choixInput);

    if (choix == null) {
      print("Choix invalide. Veuillez saisir un nombre.");
      continue;
    }

    // Gestion du menu à l'aide d'un switch expression asynchrone détourné
    switch (choix) {
      case 1:
        // Créer un Wallet
        stdout.write("Nom du client : ");
        String nom = stdin.readLineSync() ?? "";
        stdout.write("Téléphone : ");
        String tel = stdin.readLineSync() ?? "";
        stdout.write("Solde Initial : ");
        double solde = double.tryParse(stdin.readLineSync() ?? "") ?? 0.0;
        stdout.write("Code Secret (Unique) : ");
        String code = stdin.readLineSync() ?? "";

        print("\n⏳ Envoi des informations au serveur...");
        // Appel asynchrone et destructuration directe du Record de retour
        var (success, msg) = await insererWallet(
          telephone: tel,
          nom: nom,
          solde: solde,
          code: code,
        );
        print(success ? "✅ $msg" : "❌ $msg");
        break;

      case 2:
        // Faire un Dépôt
        stdout.write("Téléphone du destinataire : ");
        String tel = stdin.readLineSync() ?? "";
        stdout.write("Montant du dépôt : ");
        double montant = double.tryParse(stdin.readLineSync() ?? "") ?? 0.0;

        print("\n⏳ Traitement du dépôt en cours...");
        var (success, msg) = await deposerArgent(telephone: tel, montant: montant);
        print(success ? "✅ $msg" : "❌ $msg");
        break;

      case 3:
        // Faire un Retrait
        stdout.write("Téléphone du compte : ");
        String tel = stdin.readLineSync() ?? "";
        stdout.write("Code secret : ");
        String code = stdin.readLineSync() ?? "";
        stdout.write("Montant à retirer : ");
        double montant = double.tryParse(stdin.readLineSync() ?? "") ?? 0.0;

        print("\n⏳ Traitement du retrait en cours...");
        var (success, msg) = await retirerArgent(telephone: tel, code: code, montant: montant);
        print(success ? "✅ $msg" : "❌ $msg");
        break;

      case 4:
        // Lister toutes les transactions
        print("\n⏳ Récupération de l'historique global...");
        await listerTransactions();
        break;

      case 5:
        // Filtrer par téléphone
        stdout.write("Entrez le numéro de téléphone à filtrer : ");
        String tel = stdin.readLineSync() ?? "";
        print("\n⏳ Récupération de l'historique pour le numéro $tel...");
        await listerTransactions(telephoneFiltre: tel);
        break;

      case 0:
        continuer = false;
        print("Merci d'avoir utilisé notre service distributeur ! Au revoir.");
        break;

      default:
        print("Option inconnue. Veuillez choisir parmi les options du menu.");
    }
  }
}
```
