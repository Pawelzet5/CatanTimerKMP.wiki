# Commit Guidelines

Ten dokument opisuje zasady pisania czytelnych i spójnych wiadomości commitów.  
Celem jest ułatwienie przeglądu zmian, generowania changelogów oraz śledzenia historii projektu.

---

## 1. Struktura commit message

Każdy commit powinien mieć formę zgodną ze standardem **Conventional Commits**:

<type>(<scope>): <short description>

[optional body]

[optional footer(s)]

text

### Przykład

feat(auth): add email login flow

Implemented new login flow with support for email and password.
Includes form validation and basic error handling.

BREAKING CHANGE: login API endpoint changed from /user/login to /auth/login

text

---

## 2. Typy commitów

Używaj jednego z poniższych typów:

- **feat** – nowa funkcja lub nowa część logiki aplikacji  
- **fix** – poprawka błędu lub regressu  
- **refactor** – zmiana struktury kodu bez zmiany zachowania  
- **perf** – poprawa wydajności  
- **test** – dodanie, poprawa lub reorganizacja testów  
- **chore** – zadania techniczne, konfiguracja, CI/CD, build, zależności  
- **docs** – zmiany w dokumentacji  
- **style** – zmiany nie wpływające na logikę (formatowanie, importy)  

---

## 3. Scope (zakres)

`<scope>` jest **opcjonalny**, ale zalecany.  
Powinien określać część systemu, której dotyczy zmiana (np. `auth`, `ui`, `network`, `database`, `compose`).

Przykłady:

- `fix(ui): align buttons on login screen`
- `feat(database): migrate user table`
- `refactor(compose): simplify HomeScreen layout`

---

## 4. Treść krótkiego opisu

- Maksymalnie **70 znaków**  
- Używaj **trybu rozkazującego**: „add”, „update”, „remove” zamiast „added”, „updated”, „removed”  
- Nie zaczynaj wielką literą i nie kończ kropką  
- Nie powtarzaj słowa typu w opisie, np. `feat: add new feature` → źle  

---

## 5. Dalsza część wiadomości (body)

- Używaj, gdy commit wymaga wyjaśnienia przyczyny lub kontekstu zmiany  
- Możesz podać **uzasadnienie**, kontekst techniczny lub link do zgłoszenia (np. Jira, GitHub issue)  
- Oddzielaj akapity pustą linią  

---

## 6. Footery

Footer używany jest do:

- **BREAKING CHANGE:** opisujących niekompatybilne zmiany  
- **Refs / Closes / Fixes:** odwołań do issue trackerów  

Przykłady:

BREAKING CHANGE: removed deprecated ViewModel API
Closes #125

text

---

## 7. Dodatkowe dobre praktyki

- Każdy commit powinien być **atomowy** – wprowadzać jedną logiczną zmianę  
- Nie commituj plików builda, logów ani zależności generowanych automatycznie  
- Upewnij się, że projekt **buduje się** i przechodzi testy przed commitowaniem  
- Używaj `git rebase -i` do porządkowania historii przed PR  
- W dużych zmianach preferuj serię mniejszych commitów zamiast jednego dużego  

---

## 8. Szybkie przykłady

feat(ui): implement profile screen header
fix(network): handle timeout gracefully
refactor(auth): reuse login validation logic
chore(deps): update ktor-client to 3.0.0
docs(readme): add setup instructions