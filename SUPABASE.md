# Anmeldung einrichten (Supabase)

Das Spiel hat ein Konto mit Nutzername und Passwort. Der Spielstand wird dann online gespeichert.
Dafür braucht es ein kostenloses Supabase-Projekt. Solange keines eingetragen ist, ist der Konto-Bereich unsichtbar.

## 1. Projekt anlegen

1. Auf https://supabase.com anmelden und ein neues Projekt anlegen (der kostenlose Plan reicht).
2. Warten, bis das Projekt fertig ist.

## 2. E-Mail-Bestätigung ausschalten

Spieler melden sich nur mit Nutzername und Passwort an, ohne E-Mail. Im Hintergrund wird daraus eine Adresse
wie `name@spieler.linus4651.github.io`, an die nie eine Mail geht.

Authentication → Sign In / Providers → Email: **Confirm email** ausschalten und speichern.

## 3. Tabelle für die Spielstände anlegen

SQL Editor → New query, Folgendes einfügen und auf **Run** drücken:

```sql
create table public.saves (
  user_id uuid primary key references auth.users (id) on delete cascade,
  username text,
  data jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.saves enable row level security;

create policy "Eigenen Spielstand lesen" on public.saves
  for select using (auth.uid() = user_id);

create policy "Eigenen Spielstand anlegen" on public.saves
  for insert with check (auth.uid() = user_id);

create policy "Eigenen Spielstand ändern" on public.saves
  for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

Die Regeln (Row Level Security) sorgen dafür, dass jeder Spieler nur seinen eigenen Spielstand lesen und schreiben kann.

## 4. Adresse und öffentlichen Schlüssel eintragen

Project Settings → API (oder „Data API“ und „API Keys“):

- **Project URL**, z. B. `https://abcdefgh.supabase.co`
- **anon public** Schlüssel (der öffentliche, er darf im Spiel stehen)

In `index.html` diese Zeile suchen und beide Werte eintragen:

```js
const SB_URL='',SB_KEY='';
```

Den geheimen **service_role**-Schlüssel niemals eintragen oder weitergeben.

Danach committen und pushen. Nach ein bis zwei Minuten erscheint unten bei „Spielstand“ der Bereich „Konto“.
