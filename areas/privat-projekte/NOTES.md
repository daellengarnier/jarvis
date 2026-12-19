# NOTES: privat-projekte

Welt: Privat  
Zuletzt aktualisiert: 2026-12-19

## Aktueller Stand

### Stand laut Alain, zu prüfen

- Eigener VPS unter app.felsenau.org, SSH-Alias viapp, Apps je in /opt/<app>/ mit docker-compose.
- Apps u.a.: Spinnplan, Life-Org-App, Spinnerei-Budget-Tracker.
- Spinnerei Orga-App: spinnerei.al-daellen.ch, Repo daellengarnier/spinnerei (Next.js, Deploy per Push auf main über GitHub Actions).
- 3D/Photogrammetrie-Karte des Spinnerei-Areals.
- Motorrad.

### Belegt vom VPS (2026-10-18)

- `viapp` (app.felsenau.org) betreibt nur die via1-app (Organisations-App der WG Via 1, Repo `daellengarnier/via1-app`): Container app, db, nginx, certbot. Unter /opt nur `via1-app`, `backups`, `containerd`.
- viapp hat die IP 185.143.100.53. Nicht auf viapp: ambardaellen-app, Spinnerei-Orga-App, Caddy.
- Zweiter Server 179.237.68.22: Dorthin zeigen app.al-daellen.ch (ambardaellen-app) und spinnerei.al-daellen.ch (Orga-App). Dort läuft vermutlich auch der Caddy aus dem Stack `ambardaellen-app`, der beide Domains ausliefert. Zugang (SSH-Alias, Login) noch unbekannt, Deploy läuft über GitHub-Secrets.

### Belegt aus GitHub (2026-10-06)

- Spinnerei Orga-App: Repo `daellengarnier/spinnerei`, live auf https://spinnerei.al-daellen.ch. Next.js 16, Postgres, Drizzle, Docker. Auto-Deploy per GitHub Actions bei Push. Caddy im Stack `ambardaellen-app` auf demselben VPS.
  - Anlässe mit Zeiten, Preisen, Drive-Link, PETZI-Link, Acts, Ressorts, Todos, Sitzungen, Abrechnung.
  - Knopf "Publizieren": legt den Anlass als Entwurf auf kulturspinnerei.ch an (WordPress, The Events Calendar, REST mit Anwendungspasswort). Veröffentlicht wird von Hand in WordPress.
  - Feld "Websitetext" pro Anlass (Commit 3e767e6, 2026-10-12): Einleitung vor den Promotexten der Acts beim Publizieren. Migration 0028.
  - PETZI-Webhook (`/api/petzi/webhook`) zählt Tickets.
  - Seed-Migration enthält die Anlässe Herbst 2026 ohne Soirée Tropicale 28.11. Diese ist inzwischen in der App (laut Notiz spinnerei-booking, 2026-10-06).
- Spinnplan v2 (`daellengarnier/spinnplan-v2`): Schichtplan, Rewrite weg von Supabase/Netlify, Phase 1 von 3 (Stand README).
- Spinnplan alt (`daellengarnier/spinnplan`): Supabase, noch aktiv bis Cutover. PWA, Supabase-Projekt `biyeggzutwajuueexcxl.supabase.co`. Tabelle `events` (Name, Datum, Zeiten, Rollen und Anzahl pro Rolle, `fixed_roles` für AV, BV, Licht, Ton, Kochen, Filmen), Tabelle `slots` für die Schichten. Anlässe anlegen und ändern dürfen per RLS nur Admins.

## Offene Punkte

- [x] Via-1-App: app.felsenau.org in der Cloud-Umgebung freigegeben (2026-12-17, erreichbar). Repo `daellengarnier/via1-app` mit Push-Recht. Push auf main baut per GitHub Actions ein Image und deployt per SSH live auf viapp, darum vorher ⚠️ und Ja. Geteilt mit Yves (yvesgarnier, Infrastruktur). Kein Jarvis-Login in der App (NextAuth Credentials), Daten in der App also noch nicht lesbar.
- [x] Via-1-App Protokoll-Modus (für die Haussitzung Mo 2026-12-21): live seit 2026-12-19 (Ja von Alain, Commit f71f235 auf main, Deploy ok). Branch `protokoll` in `daellengarnier/via1-app`, gepusht 2026-12-19, lokal getestet und Produktions-Build ok. Neue Seite /termine/[id]/protokoll (Laptop, Vollbild): Traktanden links, Notizen mit Autosave und lokaler Sicherung, Todos mit Personensuche, Pendenzen-Rückblick, Anwesenheit, Abschluss-Checkliste, PDF ins Hausbuch. Dazu behoben: erneutes Ablegen verschickt nachträgliche Todos und behält bisherige im PDF. Link "Protokoll-Modus öffnen" auf der Sitzungsseite. Nach der Sitzung Feedback von Alain abholen.
- [ ] Via-1-App Redesign "Knete" (Start 2026-12-17): live als Beta seit 2026-12-20 (Ja von Alain, Commit 03faf3a auf main, Deploy ok, Schalter live geprüft). Branch `redesign`, enthält auch `protokoll`. Opt-in per Schalter (Cookie `via1-design`, pro Gerät): Menü "Neues Design testen", zurück über "Alles". Klassisch bleibt unverändert (geprüft). Im Knete-Modus: neuer Start mit Waschküche (Plastilin-Maschinen, Loops), Spinnerei-Logo als Knete, ganze App über umschaltbare Grundfarben hell, Knetfiguren statt Neon-Icons auf den Unterseiten. 2026-12-20: Feinschliff aller Unterseiten (Knete-Karten, Nunito statt Monospace, Knetfiguren auch in den WG-Köpfen), Build ok. 2026-12-19 live (Ja von Alain, dfc60d8 auf main, Deploy ok; Nachtrag f8feaca live 2026-12-20: Begrüssung auf eigener Zeile, Figuren wippen, Dampf auch bei Topf und warmer Sauna, Maschinen rütteln ohne Video im iOS-Stromsparmodus, Alles-Kacheln im Ton der Knete-Hintergründe; 52b70ba live 2026-12-20: echte Seedance-Loops als animiertes WebP für Waschmaschinen, Sauna (ab 40° oder heizt), Topf, Putzkessel, Kalender, Kaffeemühle, statt CSS-Dampf und Video; Spinnerei-Kugel bleibt still, Loop verformte sie; f7ddbce live 2026-12-20: Bewohnende-Haus bei Nacht mit Licht der gewählten WG (Nord links, Ost rechts), Ostflügel-Fenster nach Alains Angaben nachgemalt, Scroll-Sperre der Blätter mit Zähler (Verdacht: hängende Sperre liess die Menüleiste auf iOS mitscrollen, auf dem iPhone noch nicht bestätigt), Kaffee-Duftnoten als Text): Start rund 20 % kompakter, Dampfwölkchen bei Sauna (nur wenn sie heizt), Kochplan (wenn jemand kocht) und Kaffee, Duftnoten als Chips, Glocke mit Blatt "Neuigkeiten" (Heute/Früher, Alle gelesen; Benachrichtigungen raus aus "Alles"), Spinnerei-Anlässe als Tabelle `spinnerei_events` (Migration 0111, Nemoralis und Rauschen Dayrave gesät, Admins tragen im Spinnerei-Blatt ein; kulturspinnerei.ch liefert kein JSON-LD mehr), "Alles" mit Knete-Kacheln, Anpinnen (pro Gerät) und "Als Widget auf Start" per langem Druck, Bewohnende-Figur neu als Via 1 in Knete (Holzhaus mit Glaspyramide, aus Alains Drohnenfoto). Lokal getestet, Build ok. Offen: echte Tumbler-Programme, einzelne Seiten mit eigenem Layout (z.B. Aufgaben-Karten, Termine-Liste), Yves informieren. Weitere Pushes auf main weiterhin nur nach ⚠️ und Ja. Mockup: https://claude.ai/artifact/RAD983E1NfzYw3UXDGX9qw. Test lokal: Postgres im Container, Login alain@via1.ch mit lokalem Testpasswort (nur Testdaten).
- [ ] Wichteln-App (Start 2026-12-19): Familien-Wichteln mit Wunschlisten, live auf https://wichteln.al-daellen.ch, Repo `daellengarnier/wichteln` (Next.js 16, Postgres, Drizzle). Push auf main deployt live per GitHub Actions, darum vorher ⚠️ und Ja. Alain baut die Funktionen, Jarvis das Design. Design "Scherenschnitt bei Kerzenlicht" (Nachtblau, Papiercreme, Kerzengold, Wichtelrot; Fraunces + Figtree; Scherenschnitte von Atlas als CSS-Masken in `public/illustrations/`; Wünsche als Geschenkanhänger; Auspack-Animation bei "Mein Wichtel") am 2026-12-19 lokal fertig und mit Alains Commit 2932a54 (Teilnehmer-Verwaltung, Profil) zusammengeführt. Zweiter Vorschlag "Gehäkelt" (heller Strickgrund, Terrakotta, Salbei, Senf; Fredoka + Nunito; gehäkelte Aliens mit UFO und Planet von Atlas als freigestellte Bilder, auf Alains Wunsch statt Wichtelmännern; Steppnaht-Ränder) auf lokalem Branch `design-gehaekelt`. Entscheid Alain 2026-12-19: Gehäkelt mit Aliens geht live, am 2026-12-19 auf main gepusht (cbedcc4, Deploy erfolgreich), zusammen mit Alains Mail-Integration (Resend), deren Admin-Sektion ans Design angepasst ist. Scherenschnitt bleibt in der Git-Historie (Commit faa9337), falls er später wieder gebraucht wird. Die Live-Seite ist im Netz der Cloud-Umgebung nicht freigegeben. Atlas-Bilder: Generieren über `api.atlascloud.ai/api/v1/model/generateImage`, Download vom Host `atlas-media.oss-us-west-1.aliyuncs.com` (in der Umgebung "Default" freigegeben am 2026-12-19).
- [x] Netzzugang zu spinnerei.al-daellen.ch und kulturspinnerei.ch in der Cloud-Umgebung freigegeben (2026-10-06, getestet).
- [x] Jarvis-Account in der Orga-App: Zugangsdaten als Umgebungsvariablen `SPINNEREI_APP_EMAIL` und `SPINNEREI_APP_PASSWORD`, Login über die API (siehe CLAUDE.md). Normaler Benutzer, kein Admin. Von einer Session am 2026-10-06 bereits genutzt.
- [x] Push-Zugriff: Jarvis kann auf `daellengarnier/spinnerei`, `spinnplan` und `spinnplan-v2` pushen (geprüft 2026-10-08).
- [x] Spinnplan: Jarvis hat vollen Zugriff, legt Anlässe selbst an und passt die App nach Bedarf an (Entscheid Alain, 2026-10-06, bestätigt 2026-10-08). Daten über den Supabase-Connector (Projekt "Spinnplan", `biyeggzutwajuueexcxl`), kein eigener App-Account nötig. Hinweis: Statements mit `drop` hängen im Connector (Timeout), `apply_migration` ebenso. DDL ohne `drop` per `execute_sql` geht.
- [x] Spinnplan v1 live auf Netlify (spinnplan-23.netlify.app, Projekt-ID `c65cffe8-03a9-4396-8f47-9629456d4f00`). Seit 2026-10-08 mit `daellengarnier/spinnplan` verknüpft: Push auf main deployt automatisch (Ordner `spinnplan-pwa_18`, kein Build). v2 wird später migriert.
- 2026-10-08 Supabase: Sicherheitslücke geschlossen. Vorher konnte sich jeder eingeloggte Benutzer per API selbst zum Admin machen. Jetzt: Trigger `guard_is_admin` (nur Admins ändern `is_admin`, Selbst-Insert immer false), Policy "Admins can update any profile", Funktion `is_admin_user()`, `handle_new_user` nicht mehr per API aufrufbar. Getestet (Rollback): Selbst-Admin blockiert, Namensänderung geht, Admin kann andere befördern. Offen aus den Supabase-Warnungen: `pg_net` im Schema public, Schutz gegen geleakte Passwörter aus, `notifications` und `push_subscriptions` sehr offen.
- 2026-10-08 Kinderdisco 24.10.: Einlass auf 14:00 bis 16:00 (`role_dur_hours` Einlass 2), Rest unverändert.
- 2026-10-08 Spinnplan: Anlässe 31.10. bis 12.12. (QUM, Jugendsession, Kitchen, Artlu, Soirée, Mothers Cake) per SQL angelegt, Slots wie `buildSlots` (`<Rolle>_<Block>`, `slot_index` 0..Anzahl-1). Direktes Insert löst keine Push-Notification "neuer Anlass" aus.
- [x] Spinnplan v1: Dauer pro Schichtart auch im Formular für normale Anlässe. Commit ef2dec8 live seit 2026-10-08 20:08 UTC (Netlify-Deploy `6ac7f82f05fa07000827006c`, ready).
- [ ] Life-App: Umbau der ambardaellen-app (app.al-daellen.ch, Repo `daellengarnier/ambardaellen-app`) zu Alains persönlicher Organisations-App mit Jarvis-Anbindung. Konzept: `life-app-konzept.md`.
  - 2026-10-18 Phase 1 fertig auf Branch `claude/shared-org-app-umbau` (noch nicht live): Tabellen für Todos, Inbox, Tagesplan, Bereiche, API-Tokens; API v1 (`docs/API.md` im App-Repo); Screens Heute, Inbox, Todo, Mehr; Zyklus und Partner-Funktionen raus, Login nur Alain. Lokal getestet (Migration, API, Browser).
  - Hinweis: Default-Branch des App-Repos ist `claude/shared-org-app-IYZYF`, nicht `main`. Push dorthin deployt live. Seit 2026-10-27 Dauerfreigabe von Alain: Jarvis deployt die Life-App ohne Nachfrage, sobald der CI-Build grün ist (siehe decisions.md). Der Branch `claude/shared-org-app-umbau` baut nur ein Image.
  - 2026-10-22 live gemergt (Ja Alain): `claude/shared-org-app-IYZYF` auf 222ca7e (Phase 1 + Design C). Hinweis: Die Auto-Freigabe der Umgebung blockt Pushes auf diesen Branch als Produktions-Deploy, erst nach ausdrücklicher Erlaubnis von Alain ging es. Danach Token in der App erzeugen (Profil, Jarvis-Zugang) und als `LIFE_APP_TOKEN` in der Jarvis-Umgebung hinterlegen.
  - Nach Livegang offen: `legacy_workspace_state` (Kopie der alten Daten inkl. Ambar und Zyklus) und Ambars Account löschen, nur nach ⚠️ und Ja.
  - 2026-10-21 Neues Design: drei Richtungen für den Heute-Screen als Entwurf (A Klar, B Nacht, C Zwei Welten), https://claude.ai/artifact/643oM9Ub2WrEQJQKs8c6wR. Alain hat C gewählt (2026-10-21), umgesetzt auf dem Branch `claude/shared-org-app-umbau` (Commit 222ca7e), live seit 2026-10-22.
  - 2026-10-27 Phase 4 Lernkarten gebaut, Branch `claude/shared-org-app-lernen` (Commit 9c31a2b), live seit 2026-10-27 nach ausdrücklicher Erlaubnis von Alain. Details bei privat-lernen.
  - 2026-10-27 Lernen ausgebaut (Lektionen 2 bis 12, Sätze mit Tipps, Richtung wählbar, Einstellungen, Push-Erinnerungen) und App-Icon "AL", Commit d24dd0d, live seit 2026-10-27 (Erlaubnis Alain). Schriften jetzt per Fontsource im Paket, weil next/font/google den Docker-Build brach.
  - 2026-10-27 Kapitel des Tages und Spinnerei-Einkaufsliste entfernt (Einträge laufen in der normalen Liste), live seit 2026-10-27 (Commit e722297, Erlaubnis Alain).
  - 2026-10-27 Heute: Welt-Kacheln zeigen alle offenen Todos chronologisch (scrollbar), ohne Bereich zählt als Privat. Branch `claude/shared-org-app-welten` (Commit d897f3d), live seit 2026-10-27.
  - 2026-10-27 Lernen-Zählung bereinigt: heute geübte Karten nicht mehr fällig, Auffrischen nur freiwillig und ohne neue Karten, Lektionen zeigen "N× durchgearbeitet" statt % pro Richtung, Einstellungen nur noch Erinnerung. Gleicher Branch (Commit a402356), live seit 2026-10-27.
  - Nicht in Phase 1: Einkauf, Aktivitäten, Ziele hängen noch am alten JSON-Block (scope-Felder intern noch vorhanden, in der Oberfläche ausgeblendet). Kommt in Phase 3.
- [ ] Jarvis-Repo: Default-Branch auf GitHub ist claude/epic-allen-baormi statt main. Neue Sessions starten deshalb auf dem Stand von Mitte Oktober, ohne Erlaubnis für add_repo. Umstellen unter Settings, General, Default branch (Admin nötig).
- [ ] Orga-App: Abschnitt pro Anlass für die Putz-/Vorbereitungs-To-do-Liste von Ambar (Protokoll 28.09.).

- [x] Telegram-Morgenbriefing: Bot @daellen_bot ("Jarvis"), Chat-ID Alain 732755112, Test ok (2026-10-08). Routine "Morgenroutine Alain" (`trig_01GD4CBsQy5mNftMr8VNbiE1`) von Alain im UI angelegt, Connectors dabei. Alte Tool-Routine gelöscht. Cron `30 6 * * *` ohne Zeitzone, also 06:30 UTC (08:30 Zürich im Sommer, 07:30 im Winter). So gewollt (Alain, 2026-10-08).

## Nächster Schritt

- Life-App: Alain prüft Phase 1 und gibt den Livegang frei. Danach Phase 2 (Telegram-Eingang, Morgenroutine füllt "Heute").

- 2026-10-21 Orga-App: öffentlicher iCal-Feed `/kalender/haus.ics` (src/app/kalender/haus.ics/route.ts), ab 60 Tagen zurück, privat anonymisiert. Live getestet.
- Spinnplan: nächste Änderung per Push auf main, Deploy über Netlify-Connector kontrollieren.
- Stand laut Alain mit ihm verifizieren und bestätigte Punkte aus "zu prüfen" lösen.
- [x] 2026-10-21 Orga-App: Neue Anlässe bekommen die Standard-Ressorts (Acts, Bar, Essen, Licht, Ton, Promo, Sicherheit, Finanzen), Migration 0029 ergänzt sie bei Anlässen ohne Ressorts. Anlassliste mit Jahres-Trenner. Commits 834b6c1 und 7e7e578, live seit 2026-10-21.
- [x] Orga-App, Sitzungen 26.10. und 27.11.2026: 26.10. war leer, weil 0033 Sitzungen am selben Datum überspringt. Migration 0041 füllt beide auf (ohne Erfasstes zu überschreiben), Pendenzen mit Stand 27.11., nächste Sitzung 18.01.2027, Booking-Anfragen Tortoise, the sentis, Sturzflug. Nach Ja von Ambar am 2026-11-28 auf main gemergt (deb5de7, Deploy-Run 85).
- Zugang: Jarvis darf das Repo `daellengarnier/spinnerei` selbst mit `add_repo` anhängen und pushen (Erlaubnis in `.claude/settings.json`, von Alain eingetragen 2026-10-21). Push auf main deployt live: vorher ⚠️ und Ja.
