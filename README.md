# نعيم الذاكرين — Projet Android Studio

## Comment générer l'APK

### Étape 1 — Ouvrir le projet
1. Ouvre **Android Studio**
2. Clique **"Open"**
3. Sélectionne ce dossier **NaeemAzkar**
4. Clique **OK**
5. Attends que Gradle sync se termine (~2 min)

### Étape 2 — Générer l'APK Debug (pour tester)
```
Menu : Build → Build Bundle(s) / APK(s) → Build APK(s)
```
L'APK sera ici :
```
NaeemAzkar\app\build\outputs\apk\debug\app-debug.apk
```

### Étape 3 — Installer sur téléphone
1. Copie `app-debug.apk` sur ton téléphone
2. Paramètres → Sécurité → Sources inconnues → Activer
3. Ouvre l'APK et installe

---

## APK Release (signé, pour Play Store)
```
Build → Generate Signed Bundle/APK → APK → Create new keystore
```

---

## Structure du projet
```
NaeemAzkar/
├── app/
│   ├── src/main/
│   │   ├── assets/index.html     ← Toute l'app (Azkar, Misbaha, Qibla, Mawaqit)
│   │   ├── java/.../MainActivity.java  ← WebView wrapper
│   │   ├── res/                  ← Icônes et styles
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
└── settings.gradle
```

## ⚠️ Si Android Studio demande de mettre à jour Gradle
Clique **"Update"** — c'est normal.
