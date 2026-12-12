# BiurkoNaDziś: ćwiczenie z agentem AI w analizie wymagań

Repozytorium do pokazu na zajęciach. Agent AI (OpenCode albo Claude Code) z własnym skillem analizuje transkrypcje spotkań z klientem i dokumentację API, a potem przez serwer MCP GitHuba zakłada Issues z historyjkami.

Wszystkie firmy, osoby i dane są fikcyjne.

## Co jest w środku

```
.
├── AGENTS.md                 instrukcje projektu dla agenta (OpenCode)
├── CLAUDE.md                 to samo dla Claude Code
├── opencode.json             serwer MCP GitHuba dla OpenCode
├── .mcp.json                 serwer MCP GitHuba dla Claude Code
├── .env.example              wzór pliku z tokenem
├── .claude/skills/analityk-wymagan/SKILL.md   skill (piszemy go razem)
├── materialy/                transkrypcje i dokumentacja API
└── wyniki/                   tu agent zapisuje wyniki
```

Skill leży w `.claude/skills/`, bo ten folder czytają oba narzędzia.

## Przygotowanie

1. Zrób własną kopię repozytorium na GitHubie (fork albo „Use this template”).
2. Utwórz token: GitHub, Settings, Developer settings, Personal access tokens, **Fine-grained tokens**. Dostęp tylko do tego repozytorium, uprawnienie **Issues: Read and write**.
3. Ustaw token w terminalu:

   ```bash
   export GITHUB_PAT=github_pat_twoj_token
   ```

4. Uruchom agenta w folderze repozytorium:

   ```bash
   opencode
   # albo
   claude
   ```

5. Sprawdź połączenie: *„Sprawdź, czy masz dostęp do mojego repozytorium na GitHubie i wypisz jego nazwę.”*

Tokenu nie wpisuj do plików i nie wysyłaj do repozytorium. Plik `.env` jest w `.gitignore`.

## Uwagi techniczne

* OpenCode w wersji 2 trzyma serwery MCP pod kluczem `mcp.servers`. Jeśli konfiguracja z `opencode.json` nie działa, przenieś wpis `github` do `mcp.servers`.
* Claude Code wymaga płatnego planu Claude. Na darmowym koncie użyj OpenCode z darmowym modelem.
