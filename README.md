# Engine mit H.264 und AAC

Baut CEF (CEF 158.0.7, Chromium 158.0.8127.108) aus dem Quelltext. Einziger
Unterschied zum offiziellen Bau: `proprietary_codecs=true ffmpeg_branding=Chrome`. Ohne das
spielen Twitch-Livestreams und viele MP4-Videos nicht ab.

- Der Bau läuft auf GitHub-Rechnern, weil er rund 150 GB Platz und 20 Stunden braucht.
- Quelltext kommt nur von `chromiumembedded/cef` und Chromium. Eigene Änderungen gibt es keine.
- Fremde Bausteine des Ablaufs sind auf feste Commits gesetzt.
- Jedes Ergebnis hat eine SHA-256 und einen Herkunftsnachweis:
  `gh attestation verify <archiv> --repo <konto>/<repository>`

Start: Actions, „Engine bauen“, Run workflow. Ergebnis: Artefakt `cef-distrib-windows64`.

H.264 und AAC sind in vielen Ländern patentgeschützt. Für die Weitergabe an andere
kann eine Lizenz nötig sein.

Das Rezept stammt aus `GabrielSantos23/perseus-cef` (MIT, siehe LICENSE), geprüft und gekürzt.
