# Case-Rallye

Browser-Fahrspiel fürs Team: Flightcases ausweichen, Checkpoints erreichen, Ladung sichern.
Eine einzige statische Datei (`index.html`), gehostet über GitHub Pages.

## Bestenliste (Supabase, optional)

Ohne Konfiguration speichert das Spiel Highscores nur lokal im Browser.
Für eine gemeinsame Team-Bestenliste:

1. Kostenloses Projekt auf supabase.com anlegen (eigenes Projekt, nicht Polaris).
2. Im SQL-Editor ausführen:

```sql
create table public.game_highscores (
  id bigint generated always as identity primary key,
  name text not null check (char_length(name) between 1 and 20),
  date date not null,
  points integer not null check (points between 0 and 10000000),
  checkpoints integer not null default 0 check (checkpoints between 0 and 1000),
  distance_m integer not null default 0 check (distance_m >= 0),
  duration_s integer not null default 0 check (duration_s >= 0),
  vehicle text not null check (vehicle in ('porsche', 'scania', 'monster')),
  parks integer not null default 0,
  repairs integer not null default 0,
  created_at timestamptz not null default now()
);

alter table public.game_highscores enable row level security;

create policy "Bestenliste lesen" on public.game_highscores
  for select to anon using (true);

create policy "Eintrag hinzufügen" on public.game_highscores
  for insert to anon with check (true);
```

3. In `index.html` `SUPABASE_URL` und `SUPABASE_KEY` (der öffentliche „anon“/„publishable“ Key) eintragen, committen, pushen.

Einträge kann nur man selbst im Supabase-Dashboard bearbeiten oder löschen.

## Steuerung

`←` `→` lenken · `↓` / Leertaste bremsen · `P` Pause · auf dem Handy Knöpfe am Bildschirm.

---

# Ampel-Helden (`ampel/`)

Ein Ampelspiel für Kinder, Stadt von oben gesehen. Man tippt auf eine Kreuzung, damit die Ampel umschaltet.
Ziel jeder Aufgabe: eine bestimmte Zahl an Fahrzeugen sicher durchlassen, ohne drei Unfälle und ohne dass das Stau-Meter voll wird.

- Eine einzige Datei: `ampel/index.html`, über GitHub Pages erreichbar unter `…/case-rallye/ampel/`.
- 8 Aufgaben mit wachsender Stadt (1 bis 9 Kreuzungen) plus Endlos-Modus (frei ab Aufgabe 4).
- Verkehr: Autos, Fahrräder, Schulbus, Traktor, Eiswagen, Feuerwehr (Sirene) und Entenfamilien.
- Ampelschaltung: Grün → Gelb → kurz alle Rot → Grün für die andere Richtung. Ein ⚠️ an der Kreuzung bedeutet,
  dass gerade etwas Langsames darin ist. Wer dann umschaltet, riskiert einen Zusammenstoß.
- Zwei Spielarten: **Selbst schalten** (Tippen auf eine rote Ampel macht sie grün) und **Ampel-Takt** (Ampeln schalten von allein
  im festen Takt; Tippen auf eine Ampel (oder Straße) gibt ihr 2 s mehr Grün, die Zahl neben der Ampel zeigt die Grünzeit,
  🌊-Knöpfe am Straßenrand schalten eine grüne Welle). 6 Takt-Aufgaben, ⏩ spielt bis zu 3× so schnell.
- Stadt: Haupt- (2 Spuren je Richtung) und Nebenstraßen mit Namen; Stadion, Fabrik und Festplatz kündigen 12 s vorher an,
  wann viele Autos kommen (Countdown oben und am Ort, Pfeile in Fahrtrichtung). Autos zeigen ihr Ziel mit Fähnchen (⚽ 💼 🏠 ⭐).
- Steuerung: Tippen/Klicken auf eine Kreuzung, am Computer auch Tasten 1 bis 9, Leertaste (eine Kreuzung), P/Esc für Pause.
- Sterne und Rekord werden nur lokal im Browser gespeichert. Töne werden im Browser erzeugt, es gibt keine Downloads.
