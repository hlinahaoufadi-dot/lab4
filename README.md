# Analyse d’app APK Android — Rapport de TP

---

## À quoi sert ce TP

Ce TP consiste à analyser une application Android distribuée sous forme de fichier **APK**. Même sans exécuter l’application, on peut déjà apprendre beaucoup en étudiant son contenu : structure interne, manifeste, ressources et code embarqué.

Le rapport décrit une démarche d’analyse **statique** (sans émulateur) comprenant notamment la préparation de l’environnement, l’extraction des éléments clés de l’APK et la décompilation du code.

---

## Outils utilisés

| Outil | Rôle |
|------|------|
| PowerShell | Inspection, extraction depuis ZIP, calculs (ex. hachage) |
| JADX (GUI) | Lecture de l’APK et reconstruction du manifeste + vue code/références |
| dex2jar | Conversion du DEX (Dalvik) vers un JAR exploitable par des décompilateurs Java |
| JD-GUI | Lecture du code Java à partir du JAR converti |

---

## Auteur / Réalisé par

**lina haoufadi**

---

## Étape 1 — Préparer l’environnement de travail

J’ai créé un dossier isolé (ex. `C:\APK-Analysis`) pour centraliser tous les artefacts du TP (APK d’origine, fichiers extraits, sorties de conversion). Travailler dans un répertoire dédié limite la pollution du système et simplifie la reproductibilité.

### Vérifier que le fichier est un ZIP/APK

Un APK est un ZIP renommé. La vérification la plus rapide consiste à contrôler l’en-tête : un fichier ZIP valide commence par la signature hexadécimale **`50 4B`** (i.e. `PK`).

---

## Étape 2 — Contrôler l’acquisition

Avant d’analyser plus en profondeur, j’ai vérifié que l’APK correspond au cas d’entraînement attendu (source de type OWASP MSTG / UnCrackable Level 1) et qu’il possède la taille annoncée. Ce contrôle évite d’analyser un fichier incorrect.

---

## Étape 3 — Analyser le `AndroidManifest.xml`

Le `AndroidManifest.xml` est la première source d’information à examiner : c’est le “passeport” de l’application. Il décrit notamment :

- le **package**,
- la cible **minSdk/targetSdk**,
- les **permissions**,
- les **composants** déclarés (activités, services, etc.),
- les indicateurs de sécurité.

### Identification du package

Le package analysé est de type : `owasp.mstg.uncrackable1`.

### Permissions

Aucune permission externe n’apparaît dans le manifeste. Dans un contexte de TP, cela est cohérent avec une app conçue pour être étudiée sans dépendre d’accès système.

### Composants et point d’entrée

Une activité unique est déclarée (activité principale). Elle est associée à un intent-filter de lancement, ce qui signifie qu’elle est accessible comme point d’entrée applicatif.

### Drapeaux de sécurité à surveiller

Le manifest met particulièrement en évidence l’option **`android:allowBackup="true"`**. Lorsque cette option est activée, l’extraction des données privées peut être facilitée dans certains scénarios (ex. via des outils de sauvegarde/ADB), ce qui constitue un risque.

---

## Étape 4 — Rechercher des informations sensibles (strings)

Pour repérer des secrets “codés en dur” (clés, endpoints, tokens, identifiants), j’ai utilisé les capacités de recherche de l’outil d’analyse (JADX). Les chaînes trouvées étaient liées à l’espace de noms XML Android (ex. `http://schemas.android.com/apk/res/android`).

Conclusion : aucune fuite directe de clé/token/endpoint n’a été identifiée à partir de cette recherche.

---

## Étape 5 — Extraire et convertir le bytecode DEX

Le code d’une application Android est compilé en format **DEX**. Pour le visualiser comme du Java, il faut convertir le DEX en JAR.

### Extraire `classes*.dex`

L’extraction se fait depuis l’APK (ZIP) en ne récupérant que les fichiers DEX.

### Conversion via dex2jar

Ensuite, l’outil **dex2jar** est utilisé pour produire un `app.jar` à partir de `classes.dex`.

---

## Étape 6 — Choisir l’outil de décompilation

- **JADX** est souvent le meilleur point de départ car il lit directement l’APK et reconstruit le contexte (manifest, ressources, structure).
- **JD-GUI** est utile après conversion (DEX → JAR), mais fournit généralement un rendu “moins contextuel” : il montre des classes et du code, sans la même richesse de reconstruction Android.

Stratégie recommandée : commencer avec JADX, puis basculer vers dex2jar → JD-GUI si nécessaire.

---

## Étape 7 — Synthèse d’évaluation de sécurité

### Profil (résumé)

- **Package** : `owasp.mstg.uncrackable1`
- **Version** : 1.0
- **SDK** : 19 – 28
- **Permissions** : aucune
- **Trafic réseau** : non observé dans le cadre de cette analyse statique

### Vulnérabilités / observations

1. **Backup activé** : `android:allowBackup="true"`
   - Implication : possibilité d’extraction des données via certains mécanismes de sauvegarde/ADB.
   - Sévérité indicative : **Medium**.

2. **Contrôles anti-debug** (si observés dans le code)
   - Implication : réduit la facilité d’analyse en runtime.
   - Sévérité : observation **Info**.

3. **Surface d’entrée (activité de lancement)**
   - Implication : comportement standard lié à l’activité principale.
   - Sévérité indicative : **Low** si aucune donnée non contrôlée n’est traitée.

### Recommandations

- Désactiver le backup si ce n’est pas indispensable (`android:allowBackup="false"`).
- Vérifier le traitement des entrées (intent extras, paramètres) pour limiter l’injection logique.
- Conserver un périmètre sain (pas de debuggable, pas de cleartext traffic si non nécessaire).

---

## Étape 8 — Nettoyage

Après l’analyse, les fichiers temporaires (ex. sorties dex) peuvent être supprimés afin de conserver un dossier propre et reproductible.

---

## Fin du TP

Toutes les étapes d’analyse statique sont documentées et les constats principaux sont consignés. / **lina haoufadi**

