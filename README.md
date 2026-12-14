# Warsztat Rezerwo

## Przygotowanie

Zainstaluj Docker Compose, GitHub CLI, Claude Code i .NET 10 SDK.

1. Utwórz fork [jploskonka/work-ab](https://github.com/jploskonka/work-ab/fork).
2. Włącz GitHub Actions na swoim forku.
3. Sklonuj swój fork. W katalogu głównym klonu wykonaj:

   ```bash
   gh auth login
   docker compose up -d --build --wait
   cd repos/rezerwo-app
   claude
   ```

## Oddawanie zadań

Po pierwszym ćwiczeniu wpisz `/PR` w Claude Code. Sprawdź, czy PR prowadzi do `jploskonka/work-ab:main`. Wysyłaj kolejne zmiany na tę samą gałąź swojego forka.
