# PHP A1 — PHP basics coursework (Domein A Level 1)

First PHP exercises as standalone pages: hello-world/variables,
arrays, a dice game (`Dice\`), pyramid/temperature/speeding calculators
with paired HTML forms, tables, and the PSD design exercises.

## What the assignment was

Domein A Level 1 PHP basics (no module PDF in this folder): first
scripts and page output (`halloWereld`, variables), arrays, small
form-driven calculations (pyramid, temperature, speeding/travel-time,
capital calculation), a dice game with image faces (`Dice\`), tables
and horizontal-line printing, plus PSD-to-web design exercises
(`PSD_1`, `PSD.png/.xlsx`).

## Stack after modernization

- PHP 8.2 (installed at `D:\PHP\8.2.11`) — verified with `php -l`
  (0 failures) and live page checks; no database involved
- HTML companions modernized in place: responsive viewport metas and
  real `<title>`s added where missing (8 files)

## Run

```powershell
php -S 127.0.0.1:8010 -t .
```

Then open e.g. <http://127.0.0.1:8010/halloWereld.php>,
<http://127.0.0.1:8010/dice.html> or
<http://127.0.0.1:8010/table.php>.

## Verify

Sampled pages return HTTP 200 under PHP 8.2.
