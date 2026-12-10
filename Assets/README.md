# Audio-Assets

Lege deine Audiodateien in diesem Ordner ab, zum Beispiel `alarm.mp3`, `gong.wav` oder `durchsage-ende.mp3`.

Bearbeite anschließend `playlist.json`:

```json
{
  "tracks": [
    { "title": "Alarmton", "src": "Assets/alarm.mp3" },
    { "title": "Gong", "src": "Assets/gong.wav" }
  ]
}
```

Die Reihenfolge in `tracks` ist die Abspielreihenfolge. Nach Ende der Textansage spielt VoiceStudio diese Titel automatisch nacheinander ab. MP3 und WAV sind am kompatibelsten. Dateinamen und Pfade müssen exakt stimmen (Groß-/Kleinschreibung beachten).
