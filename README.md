# Weihnachtsgrüße (NFC-Grußkarten)

Persönliche, digitale Weihnachtsgrüße für NFC-Karten oder Direktlinks – basierend auf dem gleichen `?tenant=`-Prinzip wie das `geburtstag`-Repository.

## So funktionieren die Links

Jede Person bekommt einen eigenen Ordner unter `branding/<name>/config.json` und ist über den Parameter `?tenant=<name>` erreichbar:

- Standard-Gruß (Fallback): `https://gunterstruck.github.io/weihnachtsgruesse/`
- Madlen: `https://gunterstruck.github.io/weihnachtsgruesse/?tenant=madlen`

Diesen Link einfach auf der NFC-Karte hinterlegen.

## Neuen Weihnachtsgruß anlegen

1. Neuen Ordner anlegen, z. B. `branding/vorname/` (Kleinschreibung, ohne Leerzeichen/Umlaute).
2. Darin eine `config.json` erstellen:

```json
{
  "name": "Weihnachtsgruß für Vorname",
  "icon": "🎄",
  "title": "Frohe Weihnachten, liebe(r) Vorname!",
  "message": "Dein persönlicher Grußtext.<br><br>Mit <b>Fettdruck</b>, <i>Kursivschrift</i> und Zeilenumbrüchen."
}
```

3. Änderungen committen und auf GitHub pushen – fertig!
