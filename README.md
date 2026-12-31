# SOCIAL QUIZ — projet Android (prototype)

Application Android avec interface française, quiz solo hors ligne, catégories réseaux sociaux / culture web, correction et explication des réponses, création/saisie de code de salon (interface de démonstration).

## État réel du projet
- Le mode solo fonctionne hors ligne avec une banque de questions historiques et générales.
- Les écrans de création/rejoindre un salon sont présents, mais ne connectent pas encore plusieurs téléphones.
- Les questions d'actualité ne sont pas automatiquement mises à jour : il faut une source éditoriale/API, une date et une URL de référence pour chaque question.
- Aucun compte, suivi publicitaire ou paiement n'est inclus. L'application est conçue comme gratuite.

## Générer l'APK
1. Installer Android Studio et le SDK Android (API 35).
2. Ouvrir ce dossier `SOCIAL_QUIZ` dans Android Studio.
3. Laisser Gradle synchroniser le projet.
4. Choisir **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. L'APK de test sera dans `app/build/outputs/apk/debug/app-debug.apk`.

Ce dossier n'inclut pas le SDK Android ni un Gradle Wrapper binaire. L'environnement de génération utilisé pour préparer ces fichiers ne contient pas Android SDK/Gradle ; l'APK n'a donc pas été compilé ici.

## Activer le vrai multijoueur
Créer un projet Firebase, activer Authentication (pseudonyme anonyme ou compte) et Cloud Firestore / Realtime Database, ajouter la configuration Android `google-services.json`, puis développer les règles de sécurité et la logique de salon (2 à 20 participants, état de manche, horodatage serveur, anti-triche). Ne jamais laisser les règles de base de données en accès public.

## Actualités
Pour intégrer l'actualité récente, prévoir une petite console d'administration qui ajoute les questions, les quatre réponses, la bonne réponse, l'explication, la catégorie, la date de publication et l'URL de la source. Vérifier les droits de réutilisation des contenus et ne pas recopier des articles ou publications entiers.

## Compiler l'APK avec GitHub depuis un téléphone

1. Crée un compte sur https://github.com/ si nécessaire.
2. Dans GitHub, crée un nouveau dépôt (repository) nommé `SOCIAL-QUIZ`. Pour un dépôt public, ne mets aucune donnée personnelle ou clé secrète dans le code.
3. Décompresse cette archive sur ton téléphone si possible, puis téléverse le contenu du dossier `SOCIAL_QUIZ` dans le dépôt en conservant les dossiers et sous-dossiers. Le dossier `.github/workflows` doit être présent à la racine du dépôt.
4. Ouvre l'onglet **Actions** du dépôt et autorise les workflows si GitHub le demande.
5. Ouvre le workflow **Build SOCIAL QUIZ APK**. Appuie sur **Run workflow** (ou attends le lancement automatique après l'envoi sur `main`).
6. Quand l'exécution est terminée avec une coche verte, ouvre-la et récupère l'archive **SOCIAL-QUIZ-APK** dans **Artifacts**. Décompresse-la pour obtenir `app-debug.apk`.

Le workflow compile la version Android de démonstration. Les salons multijoueurs ne sont pas encore reliés à un serveur. Ce fichier APK n'est pas une version iPhone : la compilation iOS et la publication App Store nécessitent un environnement Apple/macOS et le processus de validation Apple.
