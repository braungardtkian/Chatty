# Plausch

Ein privater Chat für dich und deine Freunde. Läuft auf GitHub Pages, die Nachrichten liegen in deiner eigenen Firebase-Datenbank.

Kann: mehrere Chats, Einladen per Code oder Link, Fotos, Antworten, Reaktionen, Löschen, heller und dunkler Modus.

## 1. Auf GitHub stellen

1. Auf github.com ein neues Repository anlegen, zum Beispiel `plausch`, Sichtbarkeit **Public**.
2. **Add file → Upload files**: `index.html`, `config.js`, `icon.png`, `firestore.rules` und `README.md` hochladen, dann **Commit changes**.
3. **Settings → Pages**: bei Branch `main` und `/ (root)` wählen, **Save**.
4. Nach ein paar Minuten läuft die App unter `https://DEIN-NAME.github.io/plausch/`.

Jetzt läuft sie im Probemodus. Zum Chatten mit Freunden fehlt noch Firebase.

## 2. Firebase verbinden

1. Auf console.firebase.google.com ein **neues Projekt** anlegen. Nimm kein Projekt, das schon eine andere App benutzt: Die Regeln aus Punkt 4 würden deren Regeln ersetzen.
2. **Authentication → Get started → Sign-in method → Anonymous** aktivieren.
3. **Firestore Database → Create database**: Standort in Europa, **Production mode**.
4. In Firestore auf **Rules**: alles löschen, den Inhalt von `firestore.rules` einfügen, **Publish**.
5. **Project settings → Your apps → Web (`</>`)**: App registrieren. Firebase zeigt dir `firebaseConfig`.
6. Auf GitHub `config.js` öffnen, auf den Stift tippen, die Werte eintragen und committen.

Die Werte in `config.js` dürfen öffentlich sein. Geschützt wird der Chat durch die Regeln aus Punkt 4.

## 3. Freunde einladen

**Neuer Chat** antippen und den Link oder Code verschicken.

## Gut zu wissen

- Es gibt keine Push-Nachrichten. Neues siehst du, wenn die App offen ist.
- Wer den Code hat, kann mitlesen, auch ältere Nachrichten. Man kann niemanden rauswerfen; leg dann einen neuen Chat an.
- Die Nachrichten sind nicht Ende-zu-Ende-verschlüsselt. Wer Zugriff auf dein Firebase-Projekt hat, kann sie lesen.
- Dein Konto hängt am Browser. Löschst du die Browserdaten oder wechselst das Gerät, trittst du mit dem Code neu bei und kannst deine alten Nachrichten nicht mehr löschen.
- Auf dem iPhone: zuerst zum Home-Bildschirm hinzufügen, dann dort anmelden. Safari und die Home-Bildschirm-App gelten als zwei Geräte.
- Firebase hat im kostenlosen Tarif Tageslimits. Für einen Freundeskreis reichen sie normalerweise.
