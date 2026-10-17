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
