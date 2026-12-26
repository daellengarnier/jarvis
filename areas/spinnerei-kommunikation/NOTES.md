# NOTES: spinnerei-kommunikation

Welt: Spinnerei  
Zuletzt aktualisiert: 2026-11-01

## Aktueller Stand

- Zugang (laut Ambar, 2026-11-13): Konzertraum im Untergeschoss, nur über Treppen erreichbar. Für Rollstühle bleibt nur Hinuntertragen.

### Stand laut Alain, zu prüfen

- Alain macht die Event-Kommunikation.
- Kulturspinnerei: Spinnereiweg 17, 3004 Bern.
- Kapazität ca. 300 Personen.
- Ehrenamtlich geführt.
- Teil der Wohngenossenschaft Via Felsenau / Via 1.

### Aus den Sitzungsprotokollen 2026

- Werbekanäle der Crew: Quartier-Chat, Engehalbinsel-Chat, Rocket-Chat, Plakate am Eingang. Telegram-Kanal, auch auf der Website und als QR-Code bei Eingang, WC und Bar.
- Saisonplakat gestaltet Judith (Programm bis Mitte Juni fixiert). Plakatdruck: Nina.
- Website und PETZI pflegt Dällen.

## Offene Punkte

- [ ] Anfrage Anna Benteli (anna.benteli@bluewin.ch, Kontaktformular 2026-10-19): Barrierefreiheit, Zugang mit Elektrorollstuhl. Antwort von Ambar gesendet aus info@ (2026-10-19): nicht barrierefrei, kein Lift, Unterstützung nach Absprache.  Quelle zum Lift weiterhin nur alter Webtext und Antwort an SAJV, Zugang vor Ort (Stufen, Eingang, WC) nie geprüft. 2026-10-22: Anna möchte vor Ort vorbeischauen. Antwort gesendet (Ambar, 2026-11-01): Mo 2.11. 16:00 oder Di 3.11. 14:00 bis 16:00. 2026-11-04: Anna kann nur Freitagvormittag, fragt ob Saal oben ist; Person im Handrollstuhl, gross und schwer. Antwort gesendet (Ambar, 2026-11-13): Konzertraum im UG, nur über Treppen, Hinuntertragen einzige Option, Besichtigung weiter möglich. Wartet auf Anna.
- [ ] Anfrage Vorspiel Kollektiv (vorspiel.kollektiv@gmail.com, Kontaktformular 2026-10-16): Queer Orgy / Workshop, Jan/Feb 2027, Sa oder So, 20+3 Personen, braucht volle Privatsphäre, Dusche, Pausenraum. Absage als Entwurf in info@ (2026-10-21): Privatsphäre nicht gewährleistet, weil Bewohnende durch den Veranstaltungsbereich zu Waschküchen und Kellern gehen, und keine Dusche im Haus oder in der Nähe. Senden nur nach Ja.
- [ ] Facebook-Events Herbst 2026: Texte vorbereitet in `facebook-events-herbst-2026.md` (2026-10-09). Anlegen macht Jarvis über Claude in Chrome in einer Session in der Claude-App am Computer (Entscheid 2026-10-09), Veröffentlichen nur nach Ja. Mothers Cake mit Sixteentimes Music als Co-Gastgeber (Kerstin zugesagt).

  Prompt zum Einfügen in der Claude-App: `facebook-events-prompt.md` (2026-10-12).
- [x] Website-Texte QUM und Soirée Tropicale korrigiert (2026-10-12): Einleitung über das neue Feld "Websitetext" der Orga-App, Soirée umbenannt. Reihenfolge der Soirée-DJs folgt den Set-Zeiten, die noch offen sind (jetzt alphabetisch, Mo zuerst).
- Facebook-Titelbilder gesammelt: Drive-Ordner "Facebook Titelbilder Herbst 2026" https://drive.google.com/drive/folders/1o8fsXO1HBjvxaN6SFtI74CC_ElNMN3sf (2026-10-12). Kinderdisco fehlt, QUM nur Print-PDF (Bilder evtl. im Flyer-ZIP), Kitchen-Foto und Fancy-Foto klein.
- [ ] Website: Entwürfe Herzkern (876), Nemoralis (874), Rauschen Dayrave (875), Super Jet Kinoko (873) seit 2026-12-26 in WordPress. Bilder und Texte fehlen teils, Veröffentlichen nur nach Ja. Am 2026-12-26 war kein kommender Anlass öffentlich.
- [ ] Kanäle (Social Media, Newsletter) und Zugänge sind im Repo noch nicht erfasst.
- Website kulturspinnerei.ch: WordPress mit The Events Calendar (belegt aus Code der Orga-App). Events kommen als Entwurf aus der Orga-App, Veröffentlichen von Hand. "Website-Event aktualisieren" in der Orga-App (oder `POST /api/anlaesse/<id>/publish`) überschreibt die Beschreibung und geht bei veröffentlichten Events direkt live. Beschreibung = Websitetext des Anlasses + Promotexte der Acts.

- [ ] Mail ans Haus "Spinnerei: Anlässe bis Ende Jahr und Schichten" als Entwurf in info@ (2026-10-21): Anlässe 24.10. bis 12.12., keine Silvesterparty, Aufruf Schichten mit Link spinnplan-23.netlify.app. Empfänger offen (Hausverteiler nicht im Repo), Senden nur nach Ja. Soirée Tropicale mit Ende 01:30 (Orga-App), Mo schreibt 02:00. Kalenderabo-Buttons ergänzt. Offen: Vermietung 30.10. (Kindernotschlafstelle Pluto, 17:30 bis 21:30, private Vermietung) und Freies Tanzen Lina 29.10. noch nicht drin. Nicht per Connector nachgetragen, weil Gmail den Entwurf mit umgeschriebenen Links zurückgibt: Zeile von Hand ergänzen.
- Kalenderabo Haus (alle Anlässe inkl. privater): https://spinnerei.al-daellen.ch/kalender/haus.ics, live seit 2026-10-21 (Commit 1c66bc3 in daellengarnier/spinnerei). Liest aus der Orga-App, Anlässe mit Zugang "privat" nur als "Private Veranstaltung". Hausmail-Buttons zeigen darauf. Privates immer mit Zugang "privat" erfassen.
- Google Kalender info@: alle Anlässe 24.10.2026 bis 20.03.2027 aus der Orga-App eingetragen (2026-10-21), mit PETZI-Link. Fehlt noch: Freies Tanzen Lina 29.10. (Zeit offen). Vermietung 30.10. (Pluto) eingetragen 2026-10-21. Neue Anlässe künftig auch dort eintragen.
- Kalenderabo Website: iCal-Feed der Website (The Events Calendar) funktioniert, nur öffentliche Anlässe: https://kulturspinnerei.ch/?post_type=tribe_events&ical=1&eventDisplay=list (webcal:// für Apple/Outlook, Google über calendar.google.com/calendar/render?cid=<URL-kodiert>). Getestet 2026-10-21.
- Promo-Video Programm Herbst 26 (9:16, s/w), Code in `tools/promo-video/`. Fassung 1: 6 Anlässe, eigener Beat. Fassung 2: ohne Kinderdisco, zu Alains Track "Sombras danzantes" (Suno), Songende. Fassung 3: wie 2, psychedelisch und vom Sound gesteuert. Fassung 4 (2026-10-22): wie 3, Ausschnitt vom Songanfang (Drop beim ersten Anlass). Drive-Ordner "Promo-Video Programm Herbst 2026" im Programm-Ordner angelegt: https://drive.google.com/drive/folders/1B9mw4wTY1QMEk0OsJTVKgOcAmMx8FH5s. Videos muss Alain selbst hochladen (Drive-Connector kann keine grossen Binärdateien). Noch nicht gepostet.

- Info-Video "Einbruch-Saison" für die Via 1 (9:16, 57 s, Track "Clockwork Creep" von Alain), eigener Nacht-Stil, Haus nach dem Architekturplan der Via-App, Code in `tools/promo-video/einbruch/` (2026-11-02). Anrede "Fischöiglers", Reto als Ansprechperson bei Verdacht (wer Reto ist, nicht im Repo). Kanal offen, noch nicht verschickt.

## Nächster Schritt

- Stand laut Alain mit ihm verifizieren und bestätigte Punkte aus "zu prüfen" lösen.
