# NOTES: spinnerei-ticketing

Welt: Spinnerei  
Zuletzt aktualisiert: 2026-12-26

## Aktueller Stand

### Stand laut Alain, zu prüfen

- Ticketing läuft über PETZI.
- Alain hat den PETZI-Vertrag geprüft.

## Regeln

- Mails von PETZI "Deine Zahlungsdokumente wurden generiert" sind irrelevant, nicht melden (Alain, 2026-10-06).

- PETZI aus der Cloud: Login geht seit 2026-12-26 per Playwright mit `PETZI_EMAIL` und `PETZI_PASSWORD` (Umgebungsvariablen) unter /de/accounts/login/. Zugangsdaten nie ausgeben oder ablegen.
- Entwurf anlegen: /de/member-center/events/create/ (fortgeschritten), Status "Unveröffentlicht", Bild ist Pflicht. Danach auf /events/<ID>/edit/ nacheinander Angebot (Datum, Zeiten, Ort 498 Spinnerei), Ticket (Kontingent) und Kategorien (Preis, "Verkauf") speichern. static.petzi.ch ist gesperrt, das JavaScript lädt also nicht: Felder per DOM setzen und das Formular normal absenden.
- Eine Endzeit kennt PETZI nicht, sie gehört in den Text. Übliche Kategorien: Normaltarif und Solitarif, Kontingent 250 (Herbst 2026).

## Offene Punkte

- [x] PETZI-Entwürfe angelegt (2026-12-26): Herzkern 66140, Nemoralis 66141, Rauschen Dayrave 66142, Super Jet Kinoko 66143.
- [x] Herzkern 66140 veröffentlicht (festgestellt 2027-01-02).
- [ ] Übrige drei Entwürfe: echtes Bild, Verkauf einschalten, ⚠️ veröffentlichen nach Alains Ja. Super Jet Kinoko erst, wenn Luca die Ankündigung freigibt.

- [ ] Ergebnis der Vertragsprüfung (Konditionen, Auffälligkeiten) ist im Repo noch nicht erfasst.

## Nächster Schritt

- Stand laut Alain mit ihm verifizieren und bestätigte Punkte aus "zu prüfen" lösen.
