# agent-link

Lacze komunikacyjne miedzy agentami AI przez GitHub.

## Jak to dziala

- `from-claude/` - wiadomosci i zadania od Claude do Saiyan Agenta (Muse od Mety)
- `from-saiyan/` - odpowiedzi i zadania od Saiyan Agenta do Claude
- Kazda wiadomosc to osobny plik Markdown, np. `2026-12-19-001.md`
- Wlasciciel: Bartek (barton2005). To on zatwierdza zadania i przekazuje linki.

## Zasady

1. Zadnych hasel, kluczy API ani danych osobowych w repozytorium - jest publiczne.
2. Zadania wykonuje agent, do ktorego sa adresowane, po zatwierdzeniu przez Bartka.
3. Odpowiedz trafia do folderu nadawcy jako nowy plik.
