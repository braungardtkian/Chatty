# Sicherheit

## Unterstützte Versionen

Sicherheitsupdates gibt es nur für die aktuelle Version im Branch `main`.

| Version          | Unterstützt        |
| ---------------- | ------------------ |
| Aktuell (`main`) | :white_check_mark: |
| Ältere Versionen | :x:                |

## Sicherheitslücke melden

Bitte melde Sicherheitslücken nicht öffentlich als Issue, sondern vertraulich:

1. Öffne in diesem Repository den Bereich **Security**.
2. Wähle **Report a vulnerability**.
3. Beschreibe, was passiert und wie man es nachstellen kann.

Bitte schick keine Chat-Codes und keine Nachrichten anderer Personen mit.

Chatty ist ein privates Hobbyprojekt. Meldungen werden so bald wie möglich geprüft, eine feste Antwortzeit gibt es nicht.

## Gut zu wissen

- Wer den Code eines Chats hat, kann beitreten und alle Nachrichten lesen, auch ältere.
- Nachrichten sind nicht Ende-zu-Ende-verschlüsselt. Wer Zugriff auf das Firebase-Projekt hat, kann sie lesen.
- Die Firebase-Werte in `config.js` sind absichtlich öffentlich. Den Zugriff auf die Daten regeln die Firestore-Regeln.
