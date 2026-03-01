<html><head></head><body><h1>📋 Commit Guidelines</h1>
<h2>🧱 Format wiadomości commita</h2>
<p>Każda wiadomość commita powinna mieć następującą strukturę:</p>
<pre><code>&lt;type&gt;(&lt;scope&gt;): &lt;short summary&gt;

[opcjonalne ciało wiadomości]

[opcjonalne stopki]
</code></pre>
<h3>Przykład</h3>
<pre><code>feat(auth): add JWT token refresh mechanism

Implemented automatic token refresh to improve UX.
Tokens are now refreshed 5 minutes before expiration.

Closes #142
</code></pre>
<hr>
<h2>🏷️ Typy commitów (Conventional Commits)</h2>

Typ | Opis
-- | --
feat | Nowa funkcjonalność
fix | Naprawa błędu
docs | Zmiany w dokumentacji
style | Formatowanie kodu (bez zmian logiki)
refactor | Refaktoryzacja kodu (bez nowych funkcji ani bugfixów)
perf | Zmiany poprawiające wydajność
test | Dodanie lub poprawienie testów
build | Zmiany w systemie budowania lub zależnościach
ci | Zmiany w plikach CI/CD
chore | Inne zmiany, które nie modyfikują kodu produkcyjnego
revert | Cofnięcie poprzedniego commita


<hr>
<h2>✅ Checklist przed commitem</h2>
<ul>
<li>[ ] Commit zawiera <strong>jedną logiczną zmianę</strong></li>
<li>[ ] Nagłówek jest krótki i zrozumiały</li>
<li>[ ] Typ commita jest odpowiednio dobrany</li>
<li>[ ] Testy przechodzą (<code>npm test</code> / <code>pytest</code> / etc.)</li>
<li>[ ] Brak zbędnych plików (logi, <code>.env</code>, pliki tymczasowe)</li>
<li>[ ] Issue/ticket jest powiązany w stopce (jeśli dotyczy)</li>
</ul></body></html>