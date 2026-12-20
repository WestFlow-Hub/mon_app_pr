PR.Social Assistant — Application Android Native (v5.6.1)
================================================================

Cette application combine PR.Social + Instagram + le moteur du bot v5.6.1
dans une seule application Android avec service arrière-plan (Foreground Service + WakeLock).

FONCTIONNALITÉS :
- Connexion PR.Social et Instagram persistante (cookies sauvegardés dans l'app).
- Deux WebViews persistantes intégrées : PR.Social & Instagram (aucune ouverture d'app externe).
- Service avant-plan Android 14+ (dataSync) + PARTIAL_WAKE_LOCK + notification interactive.
- Anti-veille Chromium (onWindowVisibilityChanged -> VISIBLE) : continue de tourner quand vous
  utilisez WhatsApp, YouTube ou verrouillez l'écran.
- Bouton intégré pour désactiver l'optimisation batterie (Xiaomi, Samsung, Tecno, etc.).
- Moteur unifié v5.6.1 : suivi En vérification -> Payée, verrou zéro abandon
  et récupération auto « Continuer ».

OPTION A — GÉNÉRER L'APK EN LIGNE (SANS INSTALLER ANDROID STUDIO) :
1. Créez un dépôt privé gratuit sur GitHub.
2. Décompressez ce ZIP et uploadez tous les fichiers dans le dépôt
   (en conservant le dossier .github/workflows/build-apk.yml).
3. Allez dans l'onglet « Actions » sur GitHub, lancez « Compiler APK Android ».
4. Après ~3 minutes, téléchargez « PR-Social-Assistant-v5.6.1-APK »
   et installez app-debug.apk sur votre téléphone Android.

OPTION B — COMPILER AVEC ANDROID STUDIO :
1. Décompressez ce ZIP dans un dossier (ex. Documents/PRSocialAssistantAndroid).
2. Ouvrez Android Studio -> Open -> sélectionnez ce dossier.
3. Laissez Gradle synchroniser, puis Build -> Build Bundle(s) / APK(s) -> Build APK(s).
4. Récupérez l'APK dans app/build/outputs/apk/debug/app-debug.apk.

PREMIER LANCEMENT SUR TÉLÉPHONE :
1. Ouvrez l'onglet « PR.Social » et connectez-vous à votre compte PR.Social.
2. Ouvrez l'onglet « Instagram » et connectez-vous à votre compte Instagram lié.
3. Ouvrez l'onglet « Contrôle » -> appuyez sur « Désactiver l'optimisation batterie ».
4. Revenez sur PR.Social et appuyez sur « Start » : vous pouvez maintenant quitter l'app !
