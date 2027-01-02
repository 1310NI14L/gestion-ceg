# Gestion CEG

Application de gestion d’un Collège d’Enseignement Général.
Projet Java Avancé.

## Fonctionnalités (V1)
- Comptes et rôles : Directeur, Secrétaire, Enseignant
- Paramétrage : années, semestres, niveaux, classes, matières, enseignants
- Élèves, responsables et inscriptions
- Évaluations, notes, validation et réouverture
- Moyennes, rangs et bulletins PDF
- Notifications et journal des actions

## Technologies
- Java (Swing), NetBeans
- MySQL, MySQL Connector/J 9.4.0
- HikariCP, BCrypt

## Prérequis
- Git et un compte GitHub (acceptez l’invitation au dépôt)
- NetBeans 25
- JDK 21 (Temurin), enregistré dans NetBeans sous le nom exact `JDK21`
  (*Tools → Java Platforms → Add Platform*)
- Serveur MySQL 8

## Installation (une seule fois)
1. Cloner le dépôt et se placer sur sa branche :
   ```bash
   git clone https://github.com/1310NI14L/gestion-ceg.git
   cd gestion-ceg
   git checkout nom-de-votre-branche
   ```
2. Configurer son identité Git :
   ```bash
   git config user.name "Votre Nom"
   git config user.email "votre-email-github"
   ```
3. Dans NetBeans : *File → Open Project*, choisir `gestion-ceg`,
   puis *Clean and Build* (`Maj + F11`).
4. Quand les scripts seront disponibles : exécuter `sql/schema.sql`,
   puis `sql/donnees_test.sql`.
5. Copier `config.properties.example` en `config.properties` à la racine :
   ```properties
   db.url=jdbc:mysql://localhost:3306/gestion_ceg
   db.user=votre_utilisateur
   db.password=votre_mot_de_passe
   ```
6. Lancer `GestionCeg.java`.

## Équipe
| Branche | Responsabilité |
|---|---|
| `membre1-dao` | Base de données, modèles, DAO |
| `membre2-parametrage` | Authentification, rôles, paramétrage |
| `membre3-eleves` | Élèves, inscriptions, validation |
| `membre4-resultats` | Notes, moyennes, bulletins |

## Travailler avec Git

### Avant de commencer à coder
```bash
git checkout nom-de-votre-branche
git pull
git fetch origin
git merge origin/develop
```

### Après avoir codé
```bash
git status
git add .
git commit -m "feat: description courte"
git push
```
Vérifiez la liste de `git status` avant `git add .`.

### Partager son travail
1. Sur GitHub : *Pull requests → New pull request*.
2. **base : `develop`**, **compare : votre branche**.
3. Créer la demande, la faire relire, puis fusionner.
4. Ne pas supprimer sa branche.

### En cas de conflit
Ne pas utiliser `--force`. Prévenir l’équipe et résoudre le conflit
avec l’auteur du code concerné.

## Règles
- `main` : version stable. `develop` : assemblage.
- Personne ne pousse directement sur `main` ni sur `develop`.
- Le SQL n’existe que dans les DAO.
- Ne jamais envoyer `config.properties` ni de vraies données d’élèves.

## Messages de commit
`type: description courte`, avec `feat`, `fix`, `docs`, `refactor` ou `chore`.