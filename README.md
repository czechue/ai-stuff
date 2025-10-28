## AI STUFF

### Claude Plugins

 0. PRE-SETUP (Jednorazowo)

- Przejdź do projektu z dashboardem
- Jeśli nie masz thoughts/ struktury, stwórz:
mkdir -p thoughts/shared/{plans,research,prs}

1. FAZA RESEARCH (Głęboka analiza codebase)

- Uruchom: /research_codebase
- Pytanie: "How is the dashboard structured? What UI patterns exist for navigation and search? What data sources could omnisearch query?"
- Claude spawni równolegle 6 agentów do analizy
- Dostaniesz szczegółowy raport w thoughts/shared/research/
- 📍 Przeczytaj raport - zrozum architekturę przed planowaniem!

2. FAZA PLANNING (Szczegółowy plan implementacji)

- Uruchom: /create_plan
- Claude zada Ci pytania clarifying:
  - Co ma wyszukiwać omnisearch? (strony, settings, data?)
  - Jakie keyboard shortcuts? (⌘K, Ctrl+K?)
  - Jak ma wyglądać UI? (modal, dropdown, sidebar?)
  - Fuzzy search czy exact match?
- Claude generuje plan w thoughts/shared/plans/YYYY-MM-DD-omnisearch.md
- 🔥 KRYTYCZNE: Przeczytaj i zreviewuj plan! "Zła linia planu = setki złych linii kodu"
- Popraw/doprecyzuj plan jeśli coś jest niejasne

3. FAZA IMPLEMENTATION (Wykonanie fazami)

- Uruchom: /implement_plan thoughts/shared/plans/2025-10-27-omnisearch.md
- Claude wykonuje fazę po fazie (np. Phase 1: UI component, Phase 2: Search logic, etc.)
- Po każdej fazie: checkpoint - weryfikujesz czy działa
- Plan jest aktualizowany na bieżąco (✅ completed phases)

4. FAZA VERIFICATION (Walidacja)

- Uruchom: /validate_plan thoughts/shared/plans/2025-10-27-omnisearch.md
- Claude sprawdza automated verification (testy, linting, build)
- Ty robisz manual verification (testuj UI, edge cases)

5. FINALIZATION (Commity + PR)

- Uruchom: /commit - inteligentne, atomowe commity
- Uruchom: /describe_pr - generuje profesjonalny opis PR

---
⚡ Kluczowe zasady ACE-FCA

1. Context window: 40-60% - nie za dużo kontekstu, nie za mało
2. Human review planu to NAJWAŻNIEJSZY moment - tam zapobiegasz błędom
3. To Human-AI collaboration - nie bądź pasywny, szczególnie przy planowaniu
4. Fazowanie + checkpointy - małe kroki, częsta weryfikacja
5. Research > Planning > Implementation - nigdy nie pomijaj pierwszych dwóch faz

Zacznij od: Przejdź do projektu i uruchom /research_codebase 🚀

