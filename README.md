# TRANSFÈ

Logiciel de gestion des envois et des retraits d'argent d'une maison de transfert fictive, réalisé en Java avec une interface graphique.

Toutes les données utilisées dans ce projet sont fictives.

## Principe
Un expéditeur dépose un montant dans une agence et reçoit un code de retrait. Le bénéficiaire retire la somme dans une autre agence en présentant ce code. Chaque agence tient une caisse en gourdes et en dollars.

Garantie centrale du logiciel : un code de retrait ne peut être payé qu'une seule fois, même si deux guichets le présentent au même instant.

## Fonctionnalités
Avancement par priorité  :
### Priorité 1
- Émettre un transfert (parties, montant, devise, frais calculés, code généré)
- Payer un transfert sur présentation du code
- Consulter la caisse d'une agence
- Lister et filtrer les transferts
### Priorité 2
- Plusieurs guichets simultanés dans plusieurs agences
- Annulation et remboursement
- Expiration après 30 jours simulés
- Grille de frais interchangeable (forfait, pourcentage, paliers)
- Validation par le superviseur au-dessus d'un seuil paramétrable
### Priorité 3
- Tableau de bord (volume par agence et par jour, solde de caisse, délai émission-retrait)
- Clôture journalière avec rapprochement de la caisse et des opérations
- Journal d'audit consultable

## Architecture
Trois paquets séparés. Le noyau ne dépend jamais de l'interface graphique.
|Paquet|Rôle|
|-|-|
|`transfe.date`|Persistance : lecture et écriture des fichiers CSV|
|`transfe.engine`|Noyau : transferts, caisses, opérations, calcul des frais|
|`transfe.gui`|Interface graphique|

```
transfe/
├── src/main/java/transfe/
│   ├── data/
│   ├── engine/
│   └── gui/
├── README.md
└── .gitignore
```
## Technologies
- Java 17 ou ultérieur
- Interface graphique : Swing ou JavaFX
- Tests : JUnit 5
= Journalisation : Log4j 2 (version 2.17.1 ou ultérieure)
= Graphiques : JFreeChart
= Documentation : Javadoc sur les classes publiques du noyau
= Persistance : fichiers CSV, sans base de données

## Données d'entrée
Format CSV des transferts à importer :
```
date;agence_emission;expediteur;beneficiaire;montant;devise
2026-11-02;AG01;EXP014;BEN102;5000;HTG
```
## Journalisation
Chaque opération est journalisée au niveau INFO et chaque refus au niveau WARN. Le code de retrait n'apparaît jamais en clair : seuls ses quatre derniers caractères sont écrits dans le journal.

