
Les Variables en Kotlin
Auteur : Adam Drabo
-------------------------------------------------------
Table des matières

Introduction

. Différence entre val et var

. Types de déclarations

. Déclaration explicite

. Déclaration implicite

. Conventions de nommage
-------------------------------------------------------
Introduction:

Ce projet pédagogique a pour but d'expliquer le fonctionnement des variables en Kotlin. 
Une variable est un espace de stockage nommé en mémoire qui permet de conserver une donnée pour une utilisation ultérieure dans le programme.

Différence entre val et var:

Le langage Kotlin distingue deux types de variables selon leur capacité à être modifiées.

val (Valeur) : Déclare une variable immuable. Une fois la valeur assignée, elle ne peut plus être modifiée au cours de l'exécution (équivalent d'une constante).

var (Variable) : Déclare une variable mutable. Sa valeur peut être réassignée plusieurs fois.

Kotlin:

val nom = "Toto"   // Fixe
var age = 30       // Peut être modifié (ex: age = 25)
-------------------------------------------------------
Types de déclarations:

Déclaration explicite

Elle consiste à préciser manuellement le type de données après le nom de la variable. 
Cette pratique est utile pour garantir la clarté du code ou lorsque la valeur initiale n'est pas encore connue.

Kotlin
val pays : String = "Côte d'Ivoire"
var score : Int = 100
-------------------------------------------------------
Déclaration implicite
Kotlin utilise l'inférence de type : le compilateur analyse la valeur fournie pour déterminer automatiquement le type de la variable.

Kotlin
val ville = "Abidjan" // Type String détecté automatiquement
val prix = 15.5       // Type Double détecté automatiquement
Conventions de nommage
Pour maintenir un code propre et lisible, les standards suivants sont appliqués :

Camel Case : Les noms de variables commencent par une minuscule. Si le nom contient plusieurs mots, chaque mot suivant commence par une majuscule (ex: nombreUtilisateursConnectes).

Clarté : Le nom doit être explicite sur le contenu de la variable. Éviter les noms d'une seule lettre.

Constantes : Pour les valeurs globales connues à la compilation, on utilise des majuscules avec des tirets bas (ex: const val VALEUR_PI = 3.14).
-------------------------------------------------------

Installation et exécution

Prérequis
JDK (Java Development Kit)

IDE (IntelliJ IDEA, Android Studio ou autre)

Cloner le projet
git clone https://github.com/adamdrabo/VariablesKotlin.git