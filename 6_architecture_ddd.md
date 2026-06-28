# 📖 Chapitre 6 : Architecture Logique et DDD (Domain-Driven Design)

Pour concevoir des applications de grande envergure, il est crucial d'organiser le code de façon logique et modulaire.

---

## 1. L'Architecture en Couches (Layered Architecture)
Le découpage en couches permet de séparer les aspects visuels, logiques et techniques de l'application.

```mermaid
graph TD
    UI[Couche Présentation: UI Flutter, CLI] --> Application[Couche Application: Contrôleurs, Cas d'usage]
    Application --> Domain[Couche Domaine: Modèles logiques, Règles métiers]
    Domain --> Data[Couche Données: Base de données, Requêtes API]
```

- **Présentation** : Interface utilisateur (écrans, widgets, menus console). Elle capture les actions de l'utilisateur.
- **Application** : Orchestre les opérations (cas d'usage du système).
- **Domaine** : Le cœur de l'application (les entités métiers et leurs règles). Cette couche ne doit dépendre d'aucune technologie externe.
- **Données (Data)** : Gère le stockage (BDD SQLite, Firebase, fichiers, requêtes API réseau).

---

## 2. Concepts clés du DDD (Domain-Driven Design)
Le DDD recentre le développement sur le métier de l'application (le Domaine).

- **Entity (Entité)** : Objet caractérisé par une identité unique qui persiste dans le temps, même si ses autres attributs changent (ex : un `Utilisateur` identifié par son `ID`).
- **Value Object (Objet Valeur)** : Objet caractérisé uniquement par ses attributs, sans identité propre. Il est immuable. Si on modifie sa valeur, on instancie un nouvel objet (ex : `Adresse`, `Argent`).
- **Aggregate Root (Racine d'Agrégat)** : Entité principale qui contrôle l'accès et maintient la cohérence d'un groupe d'objets liés (ex : la classe `Commande` contient des `LigneCommande`).
- **Repository (Dépôt)** : Interface (contrat) permettant de charger ou sauvegarder des agrégats sans exposer le fonctionnement de la base de données sous-jacente.

---

## ✏️ Exercice d'Application
**Objectif** : Structurer l'arborescence des dossiers d'un projet pour une application de commerce électronique (`ECommerceApp`) en suivant l'architecture en couches.

---

## 🏆 Exercice Résumé
Modélisez en Dart une structure DDD simplifiée de panier d'achat :
- Un Value Object immuable `Prix` (montant, devise).
- Une Entity `Produit` (id unique, libellé, prix).
- Une interface de Repository `ProduitRepository`.
