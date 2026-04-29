# Analýza tiketu {{KEY}} — {{SUMMARY}}

> **Zdroj:** [{{KEY}} v Jira]({{URL}})
> **Typ:** {{ISSUE_TYPE}} | **Status:** {{STATUS}} | **Priorita:** {{PRIORITY|„nenastavena"}}
> **Reporter:** {{REPORTER}} | **Assignee:** {{ASSIGNEE}}
> **Vytvořeno:** {{CREATED}} | **Deadline:** {{DUEDATE|„nenastaven"}}
> **Datum analýzy:** {{TODAY}} | **Autor analýzy:** Analytik (skill `mtf-logistika-tiket-analyza` v0.4)
> **Celkový verdikt proveditelnosti:** 🟢 / 🟡 / 🔴 — {{VERDICT_NOTE}}
> **Interaktivní doplnění:** {{Ano — N položek doplněno / Ne — výstup bez doplnění}}

{{POKUD_MISMATCH_TYPU}}
> ⚠️ **Upozornění:** Tiket je veden jako *{{ISSUE_TYPE}}*, ale obsah odpovídá *Story* nebo *Epic*. Zvažte reklasifikaci typu pro správné zařazení do vývojového procesu.
{{/POKUD_MISMATCH_TYPU}}

---

## 1. Shrnutí tiketu

{{3–5 vět: o co tiket jde, jaký problém řeší, kdo je zadavatel a jaký je očekávaný přínos.}}

---

## 2. Podobné aktivní tikety

> Hledání proběhlo v projektu IT (Helpdesk IT) podle klíčových slov ze summary, jen statusy mimo „Done".
> **Použitá klíčová slova:** {{KW1, KW2, KW3}}

{{POKUD_NULA_PODOBNYCH}}
✅ **Žádný podobný aktivní tiket nenalezen.** Tiket {{KEY}} pravděpodobně neduplikuje aktuální zadání.
{{/POKUD_NULA_PODOBNYCH}}

{{POKUD_NALEZENY_PODOBNE}}
⚠️ **Nalezeno {{N}} podobných aktivních tiketů.** Zkontrolujte, zda nejde o duplicitu nebo úzce související práci, kterou by bylo vhodné spojit.

| Klíč | Summary | Status | Assignee | Vytvořeno |
|------|---------|--------|----------|:---------:|
| ... | ... | ... | ... | ... |

**Rozhodnutí uživatele:** {{Pokračovat v analýze / Zastavit a prozkoumat duplicity}}
{{/POKUD_NALEZENY_PODOBNE}}

---

## 3. Gap analýza — kontrola úplnosti zadání

Legenda: ✅ OK · 🟡 Částečně · ❌ Chybí · ➕ doplněno během analýzy

### A) Popis, business value, akceptační kritéria

| ID | Položka | Stav | Poznámka |
|----|---------|:----:|----------|
| A1 | Popis problému a kontext | | |
| A2 | Business value (přínos, ROI) | | |
| A3 | Akceptační kritéria | | |
| A4 | Definice hotovo (DoD) | | |

### B) Technický kontext a dotčené systémy

| ID | Položka | Stav | Poznámka |
|----|---------|:----:|----------|
| B1 | Pojmenované dotčené systémy | | |
| B2 | Kde řešení poběží | | |
| B3 | Autentizace / autorizace | | |
| B4 | Integrace | | |

### C) Vstupy, výstupy, datové struktury

| ID | Položka | Stav | Poznámka |
|----|---------|:----:|----------|
| C1 | Vstupy | | |
| C2 | Výstupy | | |
| C3 | Vzorky dat / mockupy / wireframy | | |
| C4 | Datové struktury | | |

### D) Priorita, deadline, závislosti, rizika

| ID | Položka | Stav | Poznámka |
|----|---------|:----:|----------|
| D1 | Priorita | | |
| D2 | Deadline / target verze | | |
| D3 | Závislosti | | |
| D4 | Rizika | | |

**Souhrn úplnosti:** {{X OK, Y částečně, Z chybí, W doplněno během analýzy}}

---

## 4. Analýza proveditelnosti a úzká místa

### 4.1 Technická úzká místa

| # | Popis | Dopad | Pravd. | Mitigace |
|---|-------|:-----:|:------:|----------|
| 1 | | | | |

### 4.2 Procesní úzká místa

| # | Popis | Dopad | Pravd. | Mitigace |
|---|-------|:-----:|:------:|----------|
| 1 | | | | |

### 4.3 Datová úzká místa

| # | Popis | Dopad | Pravd. | Mitigace |
|---|-------|:-----:|:------:|----------|
| 1 | | | | |

### 4.4 Bezpečnostní úzká místa

| # | Popis | Dopad | Pravd. | Mitigace |
|---|-------|:-----:|:------:|----------|
| 1 | | | | |

### 4.5 Verdikt proveditelnosti

- 🟢 **Zelená** — všechny vstupy jsou k dispozici, vývoj může začít.
- 🟡 **Žlutá** — proveditelné, ale je nutné doplnit body z části 6.
- 🔴 **Červená** — bez doplnění klíčových informací nelze začít.

**Vybráno:** {{VERDICT}} {{POKUD_DOPLNENO: „(po interaktivním doplnění informací)"}}

---

## 5. Standardizované zadání pro IT vývojáře

### 5.1 Popis úkolu

{{3–6 vět: co se má udělat, pro koho, v jakém kontextu.}}

### 5.2 Akceptační kritéria

> Jednoduchý checkbox seznam — žádný Gherkin.

- [ ] AC1 — …
- [ ] AC2 — …
- [ ] AC3 — …

### 5.3 Funkční požadavky

- …

### 5.4 Nefunkční požadavky

- **Výkon:** …
- **Bezpečnost / audit:** …
- **Dostupnost / SLA:** …
- **Lokalizace / přístupnost:** …

### 5.5 Technické poznámky a doporučení

- Dotčené systémy: …
- Navrhovaná architektura (high-level): …
- Předpoklady prostředí: …
- Doporučené technologie / knihovny: …

### 5.6 Definice hotovo (Definition of Done)

- [ ] Kód v code review schválen min. 1 reviewerem
- [ ] Pokryto unit testy a integračními testy
- [ ] Aktualizovaná dokumentace (README + provozní příručka)
- [ ] Otestováno v testovacím prostředí logistikem-zadavatelem
- [ ] Nasazeno do produkce s rollback plánem
- [ ] Zaznamenáno v auditním logu / monitoringu

### 5.7 Hrubý odhad pracnosti

> **Vyplní analytik / vývojář.** Skill odhady neprovádí.

| Aktivita | Odhad (md) |
|----------|:----------:|
| Analýza a design | |
| Vývoj backend | |
| Vývoj frontend | |
| Integrace | |
| Testování | |
| Nasazení | |
| **Celkem** | |

---

## 6. Dotazy zpět na zadavatele (ne­dořešené)

> Tyto otázky zůstaly otevřené i po interaktivní fázi (uživatel je přeskočil nebo se k nim chce vrátit později).

1. …
2. …
3. …

---

## 7. Doplněné informace z interaktivní fáze

> Co se podařilo dotáhnout přímo se zadavatelem během této analýzy. Datum: {{TODAY}}.

{{POKUD_BEZ_INTERAKTIVNIHO_DOPLNENI}}
*Interaktivní doplňování nebylo spuštěno.*
{{/POKUD_BEZ_INTERAKTIVNIHO_DOPLNENI}}

{{POKUD_DOPLNENO}}
| Gap | Stav | Doplněná odpověď | Zdroj |
|-----|:----:|------------------|-------|
| A3 | ✅ potvrzen návrh | … | návrh skillu |
| A4 | ✏️ upraveno | … | uživatel |
| B2 | ✅ potvrzen návrh | … | návrh skillu |
| C1 | ⏭️ přeskočeno | — | — |
| … | … | … | … |
{{/POKUD_DOPLNENO}}

---

## 8. Doporučené další kroky

1. {{Pokud verdikt je 🟢: zahájit vývoj. Pokud 🟡: doplnit zbývající dotazy ze sekce 6.}}
2. Při přiřazení vývojáře založit dev tikety pod tento epic / parent.
3. {{Pokud byl detekován mismatch typu — navrhnout reklasifikaci tiketu.}}
4. {{Pokud byly nalezeny podobné tikety — rozhodnout o případném sloučení / linkování.}}

---

## Metadata a poznámky

- **Klasifikace logistického tiketu:** {{Logistický (LOG-prefix) / Pravděpodobně logistický (klíčová slova) / Mimo logistiku}}
- **Mismatch typu:** {{Ano — Incident místo Story / Ne / Nehodnoceno}}
- **Verdikt proveditelnosti:** 🟢 / 🟡 / 🔴 {{POKUD_DOPLNENO: „(po doplnění)"}}
- **Počet otevřených dotazů na zadavatele:** {{N}}
- **Počet doplněných položek během analýzy:** {{M}}
- **Provedené opt-in akce:** {{Komentář do tiketu / Aktualizace description / Žádné}}

*Vygenerováno skillem `mtf-logistika-tiket-analyza` v0.4 (DRAFT).*
