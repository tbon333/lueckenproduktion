Website [Lücken_Produktion]
===========================

Aufbau
- wrangler.toml     Konfiguration für Cloudflare Workers (Name, Datum, Ordner mit den Seiten)
- public/           Die Website selbst (wird veröffentlicht)
    index.html, kontakt.html, impressum.html, datenschutz.html
    assets/         styles.css und Schriftdateien (Inter, lokal)

Bei Cloudflare veröffentlichen
- Per Git: Repository mit diesem Inhalt verbinden (Workers & Pages > Create > Import a repository).
  Build command: leer lassen. Deploy command: npx wrangler deploy
- Per Kommandozeile: im Ordner dieser Datei "npx wrangler deploy" ausführen.
- Der Worker heißt "lueckenproduktion" und ist danach unter
  lueckenproduktion.<dein-konto>.workers.dev erreichbar.
- Eigene Domain: im Worker unter Settings > Domains & Routes eine Custom Domain hinzufügen
  oder die auskommentierten "routes" in wrangler.toml aktivieren.

Bei einem Plesk-Server
- wrangler.toml wird dort nicht gebraucht.
- Den Inhalt des Ordners public/ (nicht den Ordner selbst) nach httpdocs hochladen,
  sodass index.html und der Ordner assets direkt in httpdocs liegen.

Vor dem Livegang prüfen
- Tally: Benachrichtigung an info@lueckenproduktion.de einrichten, Formular testen.
- Cookiebot: Domain im Konto eintragen, Banner und das Laden des Tally-Formulars testen.
- Cookie-Erklärung: Skript am Ende von Punkt 6 in datenschutz.html mit dem Cookiebot-Konto abgleichen.
- Impressum und Datenschutzerklärung rechtlich prüfen lassen.

Hinweis
- Die Menüpunkte Film, Podcast, Musik und Arbeiten sind bewusst noch keine Links.
- Die Schrift Inter steht unter der SIL Open Font License (public/assets/fonts/LICENSE-Inter.txt).
