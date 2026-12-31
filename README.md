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

## Installation
1. Cloner le dépôt :
   ```bash
   git clone https://github.com/1310NI14L/gestion-ceg.git
   ```
2. Exécuter `sql/schema.sql`, puis `sql/donnees_test.sql`.
3. Copier `config.properties.example` en `config.properties` et le remplir :
   ```properties
   db.url=jdbc:mysql://localhost:3306/gestion_ceg
   db.user=votre_utilisateur
   db.password=votre_mot_de_passe
   ```
4. Ouvrir le projet dans NetBeans, vérifier les bibliothèques de `lib/`, puis lancer `Main.java`.

## Équipe
| Branche | Responsabilité |
|---|---|
| `membre1-dao` | Base de données, modèles, DAO |
| `membre2-parametrage` | Authentification, rôles, paramétrage |
| `membre3-eleves` | Élèves, inscriptions, validation |
| `membre4-resultats` | Notes, moyennes, bulletins |

## Conventions
- `main` : version stable. `develop` : assemblage.
- Personne ne pousse directement sur `main`.
- Chacun travaille sur sa branche et ouvre une *pull request* vers `develop`.
- Le SQL n’existe que dans les DAO.
- Ne jamais envoyer `config.properties` ni de vraies données d’élèves.

## Messages de commit
`type: description courte`, avec `feat`, `fix`, `docs` ou `refactor`.
Exemple : `feat: ajout du DAO des élèves`