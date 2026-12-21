Website [Lücken_Produktion]
===========================

Inhalt
- index.html        Startseite
- kontakt.html      Kontaktseite mit eingebettetem Tally-Formular
- impressum.html    Impressum
- datenschutz.html  Datenschutzerklärung
- assets/           Stylesheet und Schriftdateien (Inter, lokal eingebunden)

Bei Cloudflare Pages hochladen
1. Cloudflare-Dashboard: Workers & Pages > Create > Pages > Upload assets.
2. Projektnamen vergeben, diesen Ordner (oder die ZIP-Datei) hochladen, Deploy starten.
3. Im Projekt unter Custom domains die eigene Domain hinzufügen.
Spätere Änderungen: Dateien anpassen und im Projekt ein neues Deployment hochladen.

Vor dem Livegang prüfen
- Tally: Benachrichtigung an info@lueckenproduktion.de einrichten, Formular einmal testen.
- Cookiebot: Domain im Cookiebot-Konto eintragen und testen, ob der Banner erscheint
  und das Tally-Formular (reCAPTCHA) erst nach Zustimmung geladen wird.
- Cookie-Erklärung: Das Skript am Ende von Punkt 6 in datenschutz.html (CookieDeclaration)
  mit dem Code im Cookiebot-Konto abgleichen.
- Impressum und Datenschutzerklärung rechtlich prüfen lassen.

Hinweise
- Die Menüpunkte Film, Podcast, Musik und Arbeiten sind bewusst noch keine Links.
- Die Schrift Inter steht unter der SIL Open Font License (assets/fonts/LICENSE-Inter.txt).
