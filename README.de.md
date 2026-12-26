# Tobla - Divine Path VR

Kostenlose, inoffizielle OpenXR-Mod für [Tobla - Divine Path auf Steam](https://store.steampowered.com/app/2717750/Tobla_Divine_Path/) · Öffentliche Beta **0.1.3** · [English](README.md)

**[ZIP für Windows x64 herunterladen](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/download/v0.1.3/ToblaVR-0.1.3.zip)** · [Zur Veröffentlichung](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/tag/v0.1.3) · [Installation](#installation) · [Steuerung](#steuerung) · [VR-Einstellungen](#vr-einstellungen) · [Fehler melden](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/issues)

Tobla ist ein ruhiges, liebevoll gestaltetes Rätselspiel aus der Ich-Perspektive. In VR kannst du mit der rechten Hand einen Würfel über einen Schalter halten und dich gleichzeitig umsehen, um herauszufinden, was er auslöst. Solange du die Hand ruhig hältst, bleibt der Würfel an seinem Platz.

| Beide Hände im Blick | Einen Würfel tragen | Zwei Blöcke tauschen |
|:---:|:---:|:---:|
| [![Beide Hände und Unterarme im Innenhof](hands.png)](hands.png) | [![Ein Würfel schwebt vor der rechten Hand](carry.png)](carry.png) | [![Die rechte Hand zielt auf den zweiten Block](swap.png)](swap.png) |

*Aufnahmen aus den Entwicklungsversionen 0.1.1 und 0.1.2 mit simuliertem Tracking. Zum Vergrößern auf ein Bild klicken.*

## Was du in VR machen kannst

- **Dich frei umsehen und vorbeugen.** Dank 6DoF-Tracking folgt die Ansicht jeder Kopfbewegung. Lehne dich zur Seite, um hinter einen Block zu schauen, oder blicke über den Rand einer Plattform. Für Stereo-3D berechnet das Spiel für jedes Auge ein eigenes Bild.
- **Beide Hände und Unterarme sehen.** Jede Hand folgt ihrem eigenen Motion-Controller. Die rechte Hand behält die Animationen aus Tobla. Links siehst du eine gespiegelte Version des Handmodells mit locker geöffneten Fingern. Du kannst sie ausblenden und alle Tasten des linken Controllers weiterverwenden.
- **Würfel mit der rechten Hand tragen.** Zeige auf einen Würfel und drücke einmal die rechte Grifftaste. Hebe oder senke die Hand oder bewege sie zur Seite. Zum Ablegen drückst du die Grifftaste erneut. Tobla berechnet weiterhin die Kollisionen, sodass etwa eine Wand den Würfel aufhalten kann.
- **Zwei Blöcke aus der Entfernung tauschen.** Sobald das Spiel den Tausch freischaltet, zielst du auf den ersten Block, drückst den rechten Trigger und lässt ihn los. Zeige auf den zweiten Block und drücke erneut. Der Strahl kommt aus der rechten Hand. Dabei kannst du verfolgen, wo der Block landet.
- **Das Tempo selbst bestimmen.** Wähle zwischen stufenweisem und fließendem Drehen, reduziere das Gehtempo oder passe die Größe der Spielwelt an. Haupt- und Pausenmenü erscheinen auf einer virtuellen Leinwand. Spielanzeigen und Untertitel sind auch in VR sichtbar.

## Installation

Du brauchst deine eigene Steam-Version von Tobla, Windows x64, Direct3D 11, eine aktive OpenXR-Laufzeit und zwei Motion-Controller. Die Mod ist für Steam-Build `15418311` ausgelegt. Mit einer Quest kannst du beispielsweise Virtual Desktop mit VDXR verwenden.

1. Beende Tobla. Klicke in deiner Steam-Bibliothek mit der rechten Maustaste auf **Tobla - Divine Path** und wähle **Verwalten → Lokale Dateien durchsuchen**. Der Ordner kann noch `A Divine Guide To Puzzle Solving` heißen.
2. Lade **[ToblaVR-0.1.3.zip](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/download/v0.1.3/ToblaVR-0.1.3.zip)** herunter. Die von GitHub automatisch erzeugten *Source code*-Archive enthalten nur die Anleitungen und Bilder.
3. Entpacke den gesamten Inhalt der ZIP direkt in den Spielordner. Neben `Tobla - Divine Path.exe` sollten jetzt `winhttp.dll` und der Ordner `BepInEx` liegen. Der Mod-Loader ist enthalten. Falls du schon einen anderen Loader verwendest, überschreibe dessen Dateien nicht.
4. Verbinde die VR-Brille und beide Controller und klicke in Steam auf **Spielen**. Zusätzliche Startoptionen sind nicht erforderlich. Der erste Start kann etwas länger dauern, weil BepInEx die Schnittstellen für das Spiel vorbereitet. Lass das Spielfenster im Vordergrund.

Du kannst deinen gewohnten Spielstand fortsetzen. Aus der Windows-Eingabeaufforderung startest du das Spiel über Steam mit `start "" "steam://rungameid/2717750"`.

## Steuerung

Die Tabelle zeigt die Quest-Steuerung mit Toblas Standardbelegung für Gamepads. Wähle im Hauptmenü mit dem **linken Stick** und bestätige mit **A**. Lass beim Wechsel ins Spiel die Tasten und Sticks kurz los. Schau dann geradeaus und **drücke beide Sticks gleichzeitig**, um die Sicht und die Hände zu zentrieren.

| Eingabe | Aktion |
| --- | --- |
| Linker Stick | Relativ zur Blickrichtung gehen oder im Menü auswählen |
| Rechter Stick nach links oder rechts | Standardmäßig in 30°-Schritten oder wahlweise fließend drehen |
| A / B | Springen oder bestätigen / zurück |
| Rechter Controller | Zielen und den getragenen Würfel bewegen |
| Rechte Grifftaste oder X | Aufheben, ablegen oder einen Schalter betätigen |
| Rechter Trigger | Zwei Blöcke nacheinander auswählen oder eine VR-Einstellung ändern |
| Linke Grifftaste | Pausieren oder weiterspielen |
| Y in der Pause | VR-Einstellungen öffnen |
| Beide Sticks gleichzeitig drücken | Neu zentrieren |

Mit der **rechten Hand** greifst und tauschst du die Würfel. Die linke Hand hat keine eigene Greif- oder Tauschfunktion. Zeigt das Tutorial das Xbox-Symbol **X**, kannst du dafür auch die **rechte Grifftaste** drücken.

## VR-Einstellungen

Drücke in einem Level die **linke Grifftaste** und dann **Y**. Du kannst in der Pause auch auf **VR-Einstellungen** rechts unten zeigen und den rechten Trigger drücken. Wähle mit dem Trigger einen Reiter und anschließend **−** oder **+**. Bei deutscher Spielsprache erscheint das Menü auf Deutsch, sonst auf Englisch.

**Halte X gedrückt**, um deine Änderungen in der Spielwelt zu sehen. **Halte Y gedrückt**, um die Menüleinwand zu prüfen. Beim Loslassen kommst du zum selben Reiter zurück. Mit **B** kehrst du zur Pause zurück, mit der **linken Grifftaste** spielst du weiter. Änderungen werden automatisch gespeichert. **Standard** setzt nach Bestätigung nur die VR-Einstellungen zurück.

| Reiter | Einstellungen und Wertebereiche |
| --- | --- |
| **Bild** | **Renderauflösung** von 40 bis 110 % in Schritten von 5 Prozentpunkten. **Bildeffekte** sind anfangs an, **Schatten** aus. Passe die **Augenhöhe** von −60 bis +60 cm und die **Weltgröße** von 60 bis 160 % an. |
| **Bewegung** | Wähle unter **Drehung** zwischen Stufen und Fließend. Der **Schrittwinkel** reicht von 10° bis 90° (Standard 30°), die **Drehgeschwindigkeit** von 30 bis 240°/s (Standard 90°/s) und das **Gehtempo** von 40 bis 100 %. |
| **Ansicht** | Stelle die **Menügröße** (65–130 %) und den **Menüabstand** (130–260 cm, Standard 190 cm) ein. **Kamera zurück** verschiebt den Blickpunkt um 0–60 cm nach hinten. Die **Anzeigegröße** skaliert die Spielanzeigen von 60 bis 125 %. |
| **Zeiger** | Wähle die **Strahlfarbe** (Gold, Weiß, Türkis, Pink oder Grün), die **Strahldicke** (1–9 mm) und die **Strahlneigung** (−45° bis +75°). Schaltest du die **Zielhilfe im Spiel** aus, bleibt der Menüzeiger verfügbar. |
| **Hände** | Passe **Handgröße** (55–110 %), **Unterarmstärke** (80–190 %), **Handneigung** (−50° bis +50°) und **Handdrehung** (−120° bis +120°) an. Mit **Linke Hand** blendest du das linke Handmodell ein oder aus. |

**Bildschärfe und Leistung.** Die Renderauflösung startet bei **100 %** der von OpenXR empfohlenen Auflösung pro Auge. Falls das Bild ruckelt, probiere zunächst 95 %, dann 90 %. Wirken die Gegenstände zu groß oder zu klein, kannst du die **Weltgröße** unabhängig davon einstellen.

### Hände an die eigene Haltung anpassen

Halte beide Controller so, wie es für dich bequem ist. Die Daumen zeigen nach oben, die Handflächen zueinander. Öffne **Hände** und halte **X** gedrückt, um die Haltung in der Spielwelt zu prüfen.

1. Wirken die Handflächen zu flach, ändere die **Handdrehung**. Die beiden Hände drehen sich spiegelbildlich. Mit **Handneigung** hebst oder senkst du die Fingerspitzen. Jeder Tastendruck ändert den Winkel um 5°.
2. Passt die Handhaltung, aber der Strahl zeigt zu hoch oder zu tief, ändere **Zeiger → Strahlneigung**. Die Haltung der Hände bleibt dabei erhalten.
3. Wirken die Arme zu dünn, erhöhe die **Unterarmstärke**. Die **Handgröße** bleibt gleich. Die Standardwerte liegen bei **135 %** für die Unterarme und **80 %** für die Hände.

[<img src="hand-settings.png" alt="Der Reiter Hände mit Handgröße, Unterarmstärke, Handneigung, Handdrehung und dem Schalter für die linke Hand" width="520">](hand-settings.png)

*Der Reiter Hände in Version 0.1.1. Für dieses Beispiel wurde die Handgröße auf 90 % gestellt.*

## Fehlersuche und Spielen am Monitor

| Beobachtung | Was du ausprobieren kannst |
| --- | --- |
| Das Menü wirkt flach | Die Menüs liegen auf einer virtuellen Leinwand. Im Level siehst du die Welt in Stereo-3D. **F4** schaltet die flache Vorschau um. |
| Sicht oder Hände sind verschoben | Schau geradeaus und drücke beide Sticks, nutze **F8** oder wähle **Sicht zentrieren** in den VR-Einstellungen. |
| Nach einem Fensterwechsel reagiert die Steuerung nicht | Hol Tobla in den Vordergrund und lass die Bedienelemente kurz los. Verschwindet eine Hand, prüfe das Tracking des Controllers. |
| Das Bild steht auf dem Kopf | **F2** spiegelt die Menüleinwand vertikal, **F3** die gesamte Ausgabe. Drücke die Taste einmal und prüfe das Ergebnis. |
| Die Brille bleibt dunkel | Prüfe die aktive OpenXR-Laufzeit und die Verbindung zur Brille. **F9** wechselt zum Monitor oder versucht den VR-Start erneut. Bei Startproblemen findest du das Protokoll unter `BepInEx\LogOutput.log`. |

Für den dauerhaften Start am Monitor beende Tobla und setze in `BepInEx\config\at.wyldbitlabs.toblavr.cfg` unter `[Start]` den Wert `Enabled = false`. Zum Entfernen der VR-Mod verschiebe bei geschlossenem Spiel den Ordner `BepInEx\plugins\ToblaVR` aus dem Spielverzeichnis. BepInEx und andere Plugins bleiben dabei erhalten.

## Betastand und Rückmeldungen

Während der Entwicklung wurde die Mod auf einer Quest erprobt. Tests im Spiel mit simuliertem Tracking umfassten Bewegung, Tragen, Blocktausch, Untertitel, Pause und VR-Einstellungen. Bei einer frischen Installation von 0.1.3 lag die Renderauflösung beim Start und nach dem Zurücksetzen bei 100 %. Ein vollständiger Spieldurchlauf und Tests mit weiteren Headsets stehen noch aus.

Die Mod schätzt die Ellbogenpositionen anhand von Kopf und Controllern. Bei gekreuzten Armen oder stark abgewinkelten Händen können sich die Unterarme überschneiden. Beim automatisierten Beenden während des Tutorials meldete das Spiel außerdem einen Fehler in der Tutorialverwaltung.

[Fehler melden](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/issues) · Bitte nenne dein Headset, die OpenXR-Laufzeit, die Spielversion, das Level und die Schritte bis zum Fehler. Entferne persönliche Daten aus Protokollauszügen.

## Mitwirkende

Tobla - Divine Path stammt von Nementic Games. Danke an King-EJ für das [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) und an Astien für die OpenXR-Brücke. Das Paket enthält [BepInEx](https://github.com/BepInEx/BepInEx) 6, HarmonyX, Il2CppInterop und Unity Doorstop. Bitte gib die mitgelieferten Lizenztexte mit der Mod weiter. Die OpenXR-Brücke darf ausschließlich kostenlos und für nicht kommerzielle Zwecke weitergegeben werden.
