<div align="center">

**Deutsch**　/　[English](docs/README.en.md)

<img src="./assets/tresor-beta-hero.de.svg" alt="Tresor – experimentelle Beta. Nur zum Testen, nicht zur Aufbewahrung echter Daten. Eigene Konzeptgrafik, kein Screenshot." width="100%" />

# Tresor · Beta Lab

**Experimentelles Windows-Projekt für lokale Dateiabläufe · Nur künstliche Testdaten**

</div>

> [!CAUTION]
> ### AUSSCHLIESSLICH TESTVERSION – KEINE ECHTEN DATEN SPEICHERN
>
> **Tresor ist eine unfertige, experimentelle Beta-Version. Es handelt sich weder um eine produktionsreife Anwendung noch um eine zuverlässige Datensicherung oder eine unabhängig geprüfte Sicherheitslösung.**
>
> **Tresor darf nicht zur tatsächlichen Aufbewahrung, Absicherung, Verschlüsselung wichtiger Daten, Datensicherung oder Übertragung vertraulicher Dateien verwendet werden.** Keine echten Dokumente, privaten Fotos, Passwörter, Zugangsdaten, Geschäftsunterlagen, Finanzdaten oder sonstigen schützenswerten Inhalte importieren.
>
> Ausschließlich **künstlich erzeugte, jederzeit ersetzbare Testdateien in einer isolierten Testumgebung** verwenden. Fehler, Sicherheitslücken, beschädigte Testdateien, vollständiger Datenverlust und inkompatible Updates sind möglich. **Es gibt keine Garantie für Vertraulichkeit, Datenintegrität, Wiederherstellbarkeit, Verfügbarkeit oder Support.**
>
> **Verschlüsselungsfunktionen, Installationsdateien, Prüfsummen oder Update-Funktionen ändern nichts an dieser Einschränkung.**

## Was wird hier untersucht?

Lässt sich eine Datei nach dem Import wieder mit genau demselben Inhalt exportieren? Was passiert, wenn der Vorgang abbricht? Tresor ist mein Testprojekt für solche Fragen. Die Oberfläche entsteht mit React und TypeScript, die Desktop-Anwendung mit Tauri und Rust.

[Öffentliche Testpakete](https://github.com/rootkid-code/tresor-releases/releases)　·　[Projektleitfaden](docs/PROJECT_OVERVIEW.md)　·　[Dokumentierter Stand vom 23.12.2026](https://github.com/rootkid-code/tresor-releases/releases/tag/v0.1.1-beta.14)

## Ein Test mit einer Wegwerfdatei

![Testexport von demo.txt. Bei gleichem Inhalt das Ergebnis protokollieren, bei einer Abweichung den Test abbrechen.](assets/file-check.de.svg)

1. Erzeuge in einer **isolierten Testumgebung** eine Datei namens `demo.txt` mit dem Text `TEST-042`. Bewahre das künstliche Original für den Vergleich auf.
2. Importiere die Datei in einen leeren Testtresor. Sperre ihn, öffne ihn erneut und exportiere die Datei in einen anderen leeren Ordner.
3. Vergleiche beide Dateien Byte für Byte. Bei einer Abweichung oder einem Fehler brich ab. Notiere Version, Testschritt und Beobachtung ohne private Pfade oder Protokolle.
4. Entferne den Testtresor und alle Testdateien.

**Was ein Treffer aussagt** — Bei diesem Versuch kam derselbe Dateiinhalt zurück. Über Vertraulichkeit, Ausfallsicherheit oder spätere Wiederherstellbarkeit sagt das Ergebnis nichts aus.

<img src="./assets/tresor-test-workflow.de.svg" alt="Testablauf: Erst künstliche Testdaten vorbereiten, dann isoliert testen und anschließend Testdaten entfernen. Eigene schematische Illustration." width="100%" />

## Stand und Grenzen

| Bereich | Was beim Testen zählt |
| --- | --- |
| **Windows x64** | Für [Beta 14](https://github.com/rootkid-code/tresor-releases/releases/tag/v0.1.1-beta.14) sind die Prüfung der Updater-Signatur und von SHA-256 dokumentiert. Für diese Version fehlen Authenticode-Zertifikat und GitHub-Build-Attestierung. |
| **Wiederherstellung** | Schreibabbrüche, beschädigte Dateien, Backups und Versionswechsel müssen weiter geprüft werden. Ein vollständig zurückgesetzter Tresor kann unbemerkt auf einem älteren Stand sein. |
| **Systemumgebung** | Kein zugesicherter Schutz bei kompromittiertem Betriebssystem, Schadsoftware, Tastaturmitschnitten oder Bildschirmaufnahmen. |
| **Freigabe** | Keine unabhängige Sicherheitsfreigabe, keine stabile Version und kein zugesagter Veröffentlichungstermin. |

<details>
<summary><strong>Welche Prüfungen stehen noch aus?</strong></summary>

- Unabhängige Prüfung der Sicherheitsmechanismen, Systemgrenzen und Abhängigkeiten mit anschließender Fehlerbehebung und Nachprüfung.
- Installation, Updates, Rückkehr zur vorherigen Version und Deinstallation auf unterschiedlichen Windows-Systemen.
- Bedienbarkeit, Barrierefreiheit, Ressourcenverbrauch und verständliche Fehlermeldungen.
- Dokumentierte Supportgrenzen, Meldewege und Kriterien für eine mögliche Freigabe.

</details>

Hier stehen Dokumentation und Testpakete bereit. Der Anwendungscode bleibt privat. Beide Grafiken illustrieren Testabläufe und zeigen keine ausgeführten Tests.

[Alle Beta-Pakete](https://github.com/rootkid-code/tresor-releases/releases) · [Hinweise zur Darstellung](docs/GITHUB_PRESENTATION.md) · **Keine Echtdaten verwenden.**

---

<div align="center">

**Deutsch**　/　[English](docs/README.en.md)

</div>
