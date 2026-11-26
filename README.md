# VOIXIA – Mon assistant vocal

Application web de dictée vocale : vous parlez, le texte s'écrit en direct, **avec les majuscules, les points, les virgules et les points d'interrogation ajoutés automatiquement**. Aucune dépendance, aucun outil de compilation : du HTML, du CSS et du JavaScript moderne (modules ES).

## Lancer l'application

### Sur ordinateur (le plus simple)

Il faut **Google Chrome** ou **Microsoft Edge** (ou Safari récent).

```bash
cd voixia
node serve.mjs          # ou : npm start
```

Ouvrez **http://localhost:8080**, cliquez sur « Commencer une dictée », autorisez le micro et parlez.

Sans Node.js, Python fait aussi l'affaire : `python3 -m http.server 8080`, puis la même adresse.

> Le fichier `index.html` ne fonctionne pas en double-cliquant dessus (`file://`) : les navigateurs n'autorisent le micro qu'en **HTTPS** ou sur **localhost**.

### Sur GitHub Pages (gratuit, même depuis un téléphone)

Le fichier `dist/index.html` contient toute l'application (CSS, JavaScript et icône intégrés) : c'est le seul fichier à envoyer.

1. Sur github.com, créez un dépôt **public** nommé `voixia`.
2. « Add file » → « Upload files » → choisissez `index.html` (celui de `dist/`) et, si vous voulez, ce `README.md` → « Commit changes ».
3. « Settings » → « Pages » → Source : « Deploy from a branch », branche `main`, dossier `/ (root)` → « Save ».
4. Après une à deux minutes, l'application est en ligne sur `https://VOTRE-NOM.github.io/voixia/`.

Pour regénérer ce fichier après une modification du code : `python3 tools/bundle.py`.

### Sur téléphone, autres hébergeurs

Le micro exige une adresse HTTPS. Le plus rapide est de mettre le dossier en ligne gratuitement :

- **Netlify Drop** : glissez le dossier `voixia` sur https://app.netlify.com/drop, puis ouvrez l'adresse obtenue sur le téléphone (Chrome sur Android, Safari sur iPhone).
- **GitHub Pages** : publiez le dossier dans un dépôt, puis activez Pages (Settings → Pages).

Sur le téléphone, le menu du navigateur propose « Ajouter à l'écran d'accueil » : VOIXIA s'ouvre alors comme une application.

## Fonctionnalités

| Fonction | Détail |
|---|---|
| Reconnaissance vocale | API Web Speech du navigateur ; texte provisoire en gris pendant la parole |
| Langues | Français, anglais (US/UK), espagnol, portugais (PT/BR), allemand, italien, néerlandais, arabe, russe, chinois, japonais |
| Ponctuation automatique | Majuscules, point en fin de phrase, `?` pour les questions (« est-ce que », « comment », « vas-tu »…), virgules (« mais », « alors, »…), espaces insécables françaises, `¿` en espagnol, `。？` en chinois/japonais |
| Commandes vocales (facultatives) | « virgule », « point d'interrogation », « à la ligne », « nouveau paragraphe »… (désactivables) |
| Pause / reprise / arrêt | Le micro se relance tout seul après chaque silence |
| Correction | Texte directement modifiable, « Améliorer » (espaces, majuscules, mots répétés, ponctuation), « Annuler » |
| Copier, TXT, PDF | PDF généré dans le navigateur (texte sélectionnable pour les écritures latines, rendu image pour les autres) |
| Lecture vocale | Synthèse vocale du navigateur, dans la langue de la dictée |
| Historique | Enregistrement automatique, recherche, ouverture, suppression (avec annulation), tout supprimer |
| Erreurs | Messages clairs : micro refusé, absent, hors ligne, navigateur incompatible, page non sécurisée, langue indisponible |

## Confidentialité

- Textes et historique restent **uniquement dans le navigateur** (localStorage). L'application n'a pas de serveur et ne collecte rien.
- Le micro ne s'active que sur appui du bouton.
- La transcription elle-même est faite par le service vocal du navigateur (Google pour Chrome, Microsoft pour Edge, Apple pour Safari), qui reçoit le son pendant la dictée. C'est le cas de toute dictée web basée sur cette API ; l'information est affichée dans les Réglages.
- « Effacer toutes mes données » (Réglages) supprime tout de l'appareil.

## Architecture

```
voixia/
├── index.html               Structure des 3 écrans (accueil, dictée, historique) + réglages
├── css/styles.css           Thème blanc/bleu, clair/sombre, mobile → ordinateur
├── js/
│   ├── app.js               Contrôleur : navigation, états du micro, actions, historique
│   ├── platform.js          Détection de l'environnement, petit émetteur d'évènements
│   ├── speech/
│   │   ├── engine.js        Choix du moteur
│   │   ├── webSpeechEngine.js  Web Speech : relance auto, anti-doublons Android, erreurs
│   │   ├── claudeEngine.js  Variante quand la page tourne dans claude.ai
│   │   └── errors.js        Messages d'erreur en français
│   ├── text/
│   │   ├── punctuation.js   Ponctuation et majuscules automatiques (fonctions pures)
│   │   ├── improve.js       « Améliorer le texte », comptage des mots
│   │   └── languages.js     Langues et signes typographiques
│   ├── export/              PDF sans bibliothèque, TXT, presse-papiers
│   ├── storage/store.js     Historique et réglages (localStorage)
│   ├── ui/feedback.js       Notifications et fenêtres de confirmation
│   └── tts.js               Lecture vocale
├── sw.js, manifest.webmanifest  Installation sur l'écran d'accueil, ouverture hors ligne
├── serve.mjs                Serveur local sans dépendance
└── tests/                   Tests unitaires (Node) et tests navigateur (Playwright)
```

## Tests

```bash
npm test                     # 17 tests : ponctuation, amélioration, PDF
node serve.mjs &             # puis, si Playwright est installé :
python3 tests/e2e.py         # 42 vérifications dans Chrome avec une reconnaissance simulée
```

Pour tester à la main : dites « bonjour je m'appelle Paul », marquez une pause, puis « est-ce que tu viens demain ». Vous devez obtenir : *Bonjour, je m'appelle Paul. Est-ce que tu viens demain ?*

## Limites connues

- Firefox ne propose pas la reconnaissance vocale : un message invite à utiliser Chrome, Edge ou Safari.
- La ponctuation est déduite des pauses et des mots (règles par langue) : les questions sans mot interrogatif (« tu viens demain ») reçoivent un point. Le bouton « Améliorer » et la saisie directe permettent d'ajuster.
- La reconnaissance du navigateur a généralement besoin d'Internet.
