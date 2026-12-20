<div align="center">

# AppDataLens

**Welche Anwendungen belegen Platz in AppData und ProgramData?**

AppDataLens zeigt dir die größten Ordner, ordnet sie Anwendungen zu und erklärt, wie sicher die Zuordnung ist.

### [↓ AppDataLens für Windows herunterladen · 70,46 MB](https://github.com/schlechtelaune098/AppDataLens-Beta/releases/download/v1.0.0-beta.3/AppDataLens-1.0.0-beta.3-win-x64.zip)

**1.0.0-beta.3** &nbsp;·&nbsp; Windows 11 x64 &nbsp;·&nbsp; Deutsch / English &nbsp;·&nbsp; Geschlossener Test

[Versionshinweise](https://github.com/schlechtelaune098/AppDataLens-Beta/releases/tag/v1.0.0-beta.3) &nbsp;·&nbsp; [SHA-256-Datei](https://github.com/schlechtelaune098/AppDataLens-Beta/releases/download/v1.0.0-beta.3/AppDataLens-1.0.0-beta.3-win-x64.zip.sha256) &nbsp;·&nbsp; [English quick start](#english-quick-start)

</div>

> [!IMPORTANT]
> Verwende den **Download oben**. In der Dateiliste liegt nur diese Anleitung.
> **Code → Download ZIP** enthält deshalb keine Anwendung.
> Falls der Link einen Fehler 404 zeigt, prüfe, ob du mit dem eingeladenen GitHub-Konto angemeldet bist und die Einladung angenommen hast.

## Vom Download zum ersten Scan

1. **ZIP vollständig entpacken.** Prüfe zuerst die [Prüfsumme](#download-prüfen). Entpacke dann alle Dateien in einen neuen lokalen Ordner. Die .NET-Laufzeit ist enthalten.
2. **App starten.** Lies `START-HIER.txt` und öffne `App\AppDataLens.Desktop.exe`. Du brauchst weder eine Installation noch Administratorrechte.
3. **Bereiche auswählen.** Lies die Nutzungsbedingungen und den Datenschutz. Wenn du zustimmst, öffne **Neuer Scan**. Wähle die gewünschten AppData-Bereiche und ProgramData aus. Das lokale Softwareinventar ist optional.
4. **Scan starten.** Erst dein Klick auf **Scan starten** beginnt die Analyse. AppDataLens verändert keine untersuchten Dateien und führt keine Bereinigung durch.

> [!NOTE]
> Die Beta ist unsigniert. Falls Windows den Start blockiert, lass die Schutzfunktionen eingeschaltet und melde die Sperre über den Kontakt aus deiner Einladung.

## Was du ausprobieren kannst

| Deine Frage | Wo du die Antwort findest |
| --- | --- |
| Welche App belegt am meisten Platz? | Öffne **Anwendungen** und sortiere nach logischer Größe. |
| Wie kommt die Zuordnung zustande? | Wähle unter **Verzeichnisse** einen Ordner aus und prüfe die Nachweise. |
| Was wurde übersehen? | Filtere **Unbekannte Daten** nach Scanbereich und Größe. Über das Kontextmenü kannst du einen Ordner selbst zuordnen. |
| Bleibt meine Analyse erhalten? | Speichere mit **Strg+S**. Starte die App erneut und öffne die Analyse unter **Snapshots**. |

**Unbekannt** bedeutet, dass Belege fehlen oder sich widersprechen. **Gemeinsam genutzt** bedeutet, dass die Daten mehreren Anwendungen dienen können. Aus der angezeigten Größe lässt sich nicht ableiten, was du gefahrlos löschen kannst.

## Feedback aus deinem Test

Wo hat dich eine Zuordnung überrascht? Welcher Schritt war unklar? Was war langsam?
Nutze `Feedback.txt` aus dem Paket und antworte über den privaten Kontakt aus deiner Einladung.
Bei einer falschen Erkennung hilft ein erfundener Beispielpfad.

**Behalte deine Daten bei dir.** Analysen und Exporte können persönliche Angaben enthalten. Die App verschlüsselt sie nicht selbst. Verwende einen geschützten Speicherort und sende keine echten Pfade, Inventare, Screenshots, Datenbanken oder Snapshots. Bitte gib das Paket und den Zugangslink nicht weiter.

## Download prüfen

<details>
<summary>SHA-256 in PowerShell vergleichen</summary>

Öffne PowerShell im Ordner mit der heruntergeladenen ZIP-Datei und führe diesen Befehl aus.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\AppDataLens-1.0.0-beta.3-win-x64.zip').Hash
```

Der erwartete Wert für Beta 3 lautet

```text
D5BDE52FCBDC899D656BA307EBF6EB135D26F86C3E70960FBF72CC72AF39AD82
```

Vergleiche ihn auch mit dem separat bestätigten Wert aus deiner Einladung. Bei einer Abweichung öffne das Paket nicht und frage beim Einladenden nach.

</details>

## English quick start

<details>
<summary>Download, first scan and private feedback</summary>

1. [Download the Windows 11 x64 ZIP](https://github.com/schlechtelaune098/AppDataLens-Beta/releases/download/v1.0.0-beta.3/AppDataLens-1.0.0-beta.3-win-x64.zip). **Code → Download ZIP** only contains this guide. Sign in with the GitHub account that accepted the invitation.
2. Verify the SHA-256 hash above against the one supplied separately. Extract the entire archive to a new local folder. Read `START-HERE.txt` and open `App\AppDataLens.Desktop.exe`. The runtime is included. If Windows blocks this unsigned beta, keep protection enabled and report the issue.
3. Choose **English**, read the terms and privacy notice, and continue if you agree. Select **New scan**, choose the folders and optional software inventory, then select **Start scan**. Scanning is manual. AppDataLens does not clean up files.
4. Review the results, save with **Ctrl+S** and reopen the analysis under **Snapshots**. Keep analyses and exports in a protected location. The app does not encrypt these files.
5. Use `Feedback.txt` and the private contact from your invitation. Share only anonymized descriptions. Keep the download link, package, personal paths and scan results private.

</details>

---

<sub>AppDataLens · © 2026 Daniel Krabb · Nur für persönlich eingeladene Tester</sub>
