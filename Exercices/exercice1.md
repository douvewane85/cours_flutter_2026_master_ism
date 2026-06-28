# 📌 Séquence 1 : Développement Procédural du Wallet

## 🎯 Objectif
L'objectif de cette première séquence est de réaliser un prototype fonctionnel du **Menu Distributeur** en mode console. Tout le code sera écrit de manière procédurale (sans classes complexes, en utilisant des fonctions simples et des collections).

---

## 🛠️ Concepts à mobiliser
- **Variables & Constantes** : `var`, `final`, `const`, `dynamic`.
- **Structures de contrôle** : Boucle interactive `while`, instructions conditionnelles `if-else` et `switch`.
- **Fonctions** : Paramètres nommés `{}` et requis `required`.
- **Collections** : `List` pour stocker les données, `Map` pour modéliser les enregistrements clés-valeurs, `spread operator (...)`.

---

## ⚙️ Spécifications et Règles de Gestion (RG)

### Le Menu Interactif
Le programme doit tourner en boucle et afficher les options suivantes :
```text
** Menu Distributeur **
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
  - Le solde initial doit être obligatoirement supérieur ou égal à 0 ($\ge 0$).
- **RG 1.2 (Création - Unicité)** :
  - Le numéro de téléphone doit être unique (pas deux clients avec le même numéro).
  - Le code secret doit également être unique dans le système.
- **RG 2.1 (Dépôt)** :
  - Saisir le numéro de téléphone associé au wallet (doit exister dans le système).
  - Le montant à déposer doit être strictement positif ($> 0$).
- **RG 3.1 (Retrait - Validation)** :
  - Saisir le numéro de téléphone (doit exister).
  - Le montant à retirer doit être strictement positif ($> 0$).
  - Le solde disponible doit être suffisant pour couvrir le retrait plus les frais associés (Solde $\ge$ Montant Retrait + Frais).
- **RG 3.2 (Retrait - Frais)** :
  - Appliquer **1%** de frais sur le montant du retrait.
  - Les frais sont **plafonnés à 5 000 CFA maximum** par transaction.
- **RG 4.1 (Lister)** :
  - Permettre de lister l'historique complet de toutes les transactions (Dépôts, Retraits et Frais) ou filtrer par numéro de téléphone.

---

## 📝 Travail demandé
1. Créez les variables globales nécessaires pour stocker les portefeuilles (`wallets`) et l'historique des opérations (`transactions`).
2. Implémentez la fonction `main()` contenant la boucle de saisie utilisateur et l'aiguillage (`switch`) vers les différentes fonctionnalités.
3. Écrivez les fonctions suivantes en validant rigoureusement toutes les règles de gestion :
   - `void creerWallet()`
   - `void faireDepot()`
   - `void faireRetrait()`
   - `void listerTransactions()`
4. Assurez-vous d'importer la bibliothèque `import 'dart:io';` pour utiliser `stdin.readLineSync()` et `stdout.write()`.
