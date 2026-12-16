# Ciclo — app Android

L'app Ciclo racchiusa in un'app Android (WebView). I dati restano solo sul telefono.

## Con Android Studio
1. Apri questa cartella con *File › Open*.
2. Aspetta la sincronizzazione di Gradle (installa da solo l'SDK che manca).
3. *Build › Build App Bundle(s) / APK(s) › Build APK(s)*.
4. L'APK è in `app/build/outputs/apk/debug/app-debug.apk`: mandalo sul telefono e aprilo
   (il telefono chiederà di consentire l'installazione da questa fonte).

## Con GitHub, senza installare niente
1. Crea un repository e carica il contenuto di questa cartella.
2. Vai su *Actions*: la build "Build APK" parte da sola.
3. A fine build scarica l'artifact **Ciclo-apk**, estrai `app-debug.apk` e installalo sul telefono.

Per aggiornare l'app, sostituisci `app/src/main/assets/index.html` con la nuova versione.
