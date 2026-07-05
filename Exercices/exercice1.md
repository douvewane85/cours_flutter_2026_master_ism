# 📌 Séquence 1 : Développement Procédural du Wallet (Moderne & Asynchrone)

## 🎯 Objectif
L'objectif de cette première séquence est de réaliser un prototype fonctionnel du **Menu Distributeur** en mode console. Tout le code sera écrit de manière procédurale (sans classes complexes, en utilisant des fonctions simples et des collections), mais en intégrant les fonctionnalités de **Dart Moderne** et de l'**Asynchronisme**.

---

## 🛠️ Concepts à mobiliser
- **Variables & Constantes** : `var`, `final`, `const`, `dynamic`.
- **Structures de contrôle** : Boucle interactive `while`, instructions conditionnelles `if-else` et expressions `switch` modernes (Pattern Matching).
- **Fonctions** : Paramètres nommés `{}` et requis `required`.
- **Collections** : `List` pour stocker les données, `Map` pour modéliser les enregistrements clés-valeurs, `spread operator (...)`.
- **Dart Moderne (Dart 3+)** :
  - **Records (Enregistrements)** : Pour retourner plusieurs valeurs d'une fonction (ex: le statut de réussite et un message descriptif : `(bool success, String message)`).
  - **Extension Methods** : Pour étendre les types primitifs, par exemple formater un montant double en chaîne CFA (`double.enCfa`).
- **Asynchronisme** : 
  - **Futures (async/await)** : Pour simuler des temps d'accès réseau/base de données (latence d'une seconde) lors des opérations d'écriture et de lecture.

---

## ⚙️ Spécifications et Règles de Gestion (RG)

### Le Menu Interactif
Le programme doit tourner en boucle asynchrone et afficher les options suivantes :
```text
** Menu Distributeur (Asynchrone) **
1 - Créer Wallet
2 - Faire Dépôt
3 - Faire Retrait
4 - Lister les Transactions
0 - Quitter
```

### Règles de Gestion :
- **RG 1.1 (Création - Champs obligatoires)** : 
  - Demander : numéro de téléphone, nom du client, solde initial et code secret.
  - Tous ces champs sont obligatoires.
  - Le solde initial doit être supérieur ou égal à 0 ($\ge 0$).
- **RG 1.2 (Création - Unicité)** :
  - Le numéro de téléphone doit être unique (pas deux clients avec le même numéro).
  - Le code secret doit également être unique dans le système.
- **RG 2.1 (Dépôt)** :
  - Saisir le numéro de téléphone associé au wallet (doit exister dans le système).
  - Le montant à déposer doit être strictement positif ($> 0$).
- **RG 3.1 (Retrait - Validation)** :
  - Saisir le numéro de téléphone (doit exister) et valider le code secret associé.
  - Le montant à retirer doit être strictement positif ($> 0$).
  - Le solde disponible doit être suffisant pour couvrir le retrait plus les frais associés (Solde $\ge$ Montant Retrait + Frais).
- **RG 3.2 (Retrait - Frais)** :
  - Appliquer **1%** de frais sur le montant du retrait.
  - Les frais sont **plafonnés à 5 000 CFA maximum** par transaction.
- **RG 4.1 (Lister)** :
  - Permettre de lister l'historique complet de toutes les transactions (Dépôts, Retraits et Frais) ou filtrer par numéro de téléphone.

---

## 📝 Travail demandé

1. **Variables Globales** : Déclarez les collections nécessaires pour enregistrer les portefeuilles (sous forme de `List<Map<String, dynamic>>`) et l'historique des opérations (`List<Map<String, dynamic>>`).
2. **Méthode d'Extension** : Créez une méthode d'extension sur la classe `double` nommée `FormateurMonnaie` fournissant un getter `enCfa` qui retourne le montant suivi de `"CFA"` (ex: `15000.0.enCfa` renvoie `"15000 CFA"`).
3. **Fonctions Métier Asynchrones** : Écrivez les fonctions de logique suivantes sous forme de Futures simulant 1 seconde de latence (avec `Future.delayed`) et retournant un Record `(bool success, String message)` :
   - `Future<(bool, String)> insererWallet({required String telephone, required String nom, required double solde, required String code})`
   - `Future<(bool, String)> deposerArgent({required String telephone, required double montant})`
   - `Future<(bool, String)> retirerArgent({required String telephone, required String code, required double montant})`
4. **Interface CLI Asynchrone** :
   - Implémentez la fonction `Future<void> main() async` contenant la boucle interactive.
   - Utilisez un **switch expression** pour parser le choix utilisateur issu de la console.
   - Appelez les fonctions asynchrones avec le mot-clé `await` et affichez les messages de retour (les Records) en les destructurant.
   - Pensez à importer la bibliothèque `import 'dart:io';` pour utiliser `stdin.readLineSync()` et `stdout.write()`.
