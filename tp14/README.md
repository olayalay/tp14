# TP-14 - Application Android SOAP

Application Android avancée pour la gestion des comptes bancaires via un service web SOAP.

## Vue d'ensemble
- Application Android moderne développée en Kotlin.
- Intégration avec un service web SOAP pour la gestion des comptes (URL: http://10.0.2.2:8082/services/ws).
- Interface utilisateur intuitive permettant de consulter, ajouter et supprimer des comptes bancaires.
- Utilisation de coroutines pour les opérations asynchrones.

## Fonctionnalités principales
- Affichage dynamique de la liste des comptes
- Création de nouveaux comptes avec sélection du type (Courant/Épargne)
- Suppression de comptes avec confirmation
- Gestion des soldes en Dirhams Marocains
- Affichage des dates de création des comptes

## Instructions de compilation et d'exécution
1. Accédez au répertoire racine du projet (où se situent gradlew/gradlew.bat).

### Windows (PowerShell) :

\\\powershell
./gradlew.bat assembleDebug
./gradlew.bat installDebug
\\\`n
### Linux/macOS :

\\\ash
./gradlew assembleDebug
./gradlew installDebug
\\\`n
## Exécution des tests unitaires et d'instrumentation

\\\powershell
./gradlew.bat test
./gradlew.bat connectedAndroidTest
\\\`n
## Dépendances clés
- AndroidX AppCompat pour la compatibilité
- Material Design 3 pour l'interface utilisateur
- Ksoap2 pour les appels SOAP
- Coroutines Kotlin pour la programmation asynchrone
- RecyclerView pour l'affichage des listes

