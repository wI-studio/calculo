# Calculo

Calculatrice Android (WebView + page HTML embarquée), packagée en ZIP dans ce dépôt.

## Contenu du dépôt
| Fichier | Rôle |
|---|---|
| `Calculo-android (1).zip` | **Version courante (2.1)** — décompressée et compilée par le workflow **Build APK** |
| `Calculo-android.zip` | Archive de la version 1.0, conservée à titre d'historique |
| `.github/workflows/build.yml` | Build de l'APK release signé, déclenché manuellement |

Après chaque build, le workflow publie aussi l'APK sur la branche **`apk-latest`**
(fichier unique `Calculo.apk`, historique remplacé à chaque run) — c'est de là que
le site `wI-studio.github.io` récupère la version à publier.

## Nouveautés de la version 2.1
- **Annuler ↶** (bouton ou `Ctrl+Z`) : annule `AC` ou le dernier `=`
- **Copie** : tape sur le résultat pour le copier dans le presse-papier
- **Répétition du `=`** : enchaîne la dernière opération (`2+3=` → `5`, `=` → `8`)
- Nouvelles touches scientifiques : **Ans**, **x²**, **1/x**, **10ˣ**
- Mode **DEG/RAD** et panneau scientifique mémorisés au redémarrage
- Raccourcis clavier supplémentaires : `e`, `p` (π), `r` (√), `a` (Ans), `Delete`, `Ctrl+Z`
- Partage équitable : affiche le centime de reste

## Obtenir l'APK
1. Onglet **Actions** > **Build APK** > **Run workflow**.
2. Attends la fin (environ 5 min), puis télécharge l'artefact **Calculo-apk**.
3. Dézippe et installe `app-release.apk` sur ton téléphone.

## Développement
Le code source vit dans le ZIP : décompresse-le, ouvre le dossier `Calculo` avec Android Studio,
modifie `app/src/main/assets/index.html` (l'interface entière est une page HTML),
puis re-compresse le dossier et remplace `Calculo-android (1).zip`.

Les tests fonctionnels de la page (jsdom) couvrent l'aperçu en direct, l'annulation,
la répétition du `=`, `Ans`/`x²`/`1/x`/`10ˣ`, le clavier, l'historique et la persistance.
