---
name: ROKA-AnalyzaTiketu
description: Provede analytickou kontrolu a standardizaci logistického tiketu z Mountfield Jira Service Desk (https://mountfield.atlassian.net/) a vytvoří strukturovaný .md výstup pro vývojáře. Skill se spouští VÝHRADNĚ explicitně — když uživatel pošle URL ve tvaru https://mountfield.atlassian.net/browse/IT-XXXXXX nebo https://mountfield.atlassian.net/servicedesk/customer/portal/13/IT-XXXXXX, klíč tiketu (např. IT-272906), nebo požádá o frázi typu "připrav zadání pro vývojáře", "udělej analýzu tiketu", "gap analýza tiketu", "co chybí v tiketu", "feasibility tiketu", "standardizuj logistický tiket". Skill se NESPOUŠTÍ automaticky podle obsahu jiných tiketů. Pokud chybí klíč tiketu, zeptá se na něj.
---

# Skill: Analýza logistického tiketu pro vývoj

**Verze:** 0.4 (DRAFT)
**Spuštění:** výhradně explicitně uživatelem
**Režim:** read-only s opt-in interaktivním doplňováním a opt-in zápisem do Jiry
**UI:** všechny volby jako klikací tlačítka / checkboxy (žádné psaní písmen)

## Účel

Standardizovat tikety vznikající v logistice (Mountfield Jira Service Desk, projekt **Helpdesk IT (IT)**, typicky prefix **„LOG -"** v summary) do podoby, kterou IT vývoj může bez dalšího upřesňování zpracovat. Skill plní roli **byznys analytika**: projde tiket, zkontroluje **duplicity** mezi aktivními tikety, identifikuje **gapy**, **úzká místa** a **rizika proveditelnosti**, **interaktivně dotáhne chybějící informace** se zadavatelem (s návrhy odpovědí) a vytvoří jednotný .md výstup obsahující standardizované zadání pro vývojáře.

## Pravidla

1. **Explicitní spuštění** — skill se spouští **vždy jen na výslovnou žádost uživatele**.
2. **Zdroj dat = výhradně Mountfield Jira Service Desk** (`https://mountfield.atlassian.net/`).
3. **Přístup výhradně přes Atlassian MCP konektor** — `getJiraIssue`, `searchJiraIssuesUsingJql`, `addCommentToJiraIssue`, `editJiraIssue`.
4. **Cloud ID:** `mountfield.atlassian.net`.
5. **Read v defaultu, opt-in zápis** — analýza je read-only. Zápis do Jiry probíhá **až po výslovném potvrzení**.
6. **Pokud tiket není dostupný**, oznam to uživateli a zeptej se na ID.
7. **Výstup vždy v češtině**, formát Markdown (.md), `outputs/analyza-IT-XXXXXX.md`.
8. **VŠECHNY volby uživateli klást přes `AskUserQuestion`** — uživatel kliká myší (single-choice tlačítko nebo multi-select checkbox), nepíše písmena. Pokud je voleb 5+ a nevejdou se do 4 tlačítek, rozdělit do více po sobě jdoucích `AskUserQuestion`.

## UI konvence (NOVÉ ve v0.4)

Všude, kde skill čeká na rozhodnutí uživatele, použije nástroj `AskUserQuestion`:

- **Single-choice (jedna z N možností)** → `multiSelect: false`, **2–4 tlačítek**. Uživatel klikne myší.
- **Multi-select (více položek)** → `multiSelect: true`, **2–4 checkboxů**. Uživatel zaškrtne kolik chce.
- **Volný text potřebný (vlastní úprava odpovědi)** → uživateli stačí nevybrat žádnou volbu a napsat text do automaticky dostupného „Other" pole. Tlačítko „Upravit" tedy **explicitně neuvádět** — je nahrazeno tímto vstupem.
- Pokud má skill kandidátů více než 4, **rozdělit do více otázek po sobě**, ne narvat všechno do jedné.

## Workflow (10 kroků)

### Krok 1 — Načtení tiketu

```
mcp__...__getJiraIssue(
  cloudId="mountfield.atlassian.net",
  issueIdOrKey="IT-XXXXXX",
  responseContentFormat="markdown"
)
```

Z odpovědi si poznamenej `summary`, `description`, `issuetype.name`, `status.name`, `priority`, `assignee`, `reporter`, `created`, `duedate`, `labels`, `components`.

### Krok 2 — Kontrola duplicit

Cíl: zjistit, zda v projektu IT už neexistuje **aktivní** tiket s podobným zaměřením.

**Postup:**

1. Z `summary` analyzovaného tiketu vytáhni **3–5 klíčových slov** (ignoruj prefix „LOG -", spojky, předložky, generická slova jako „aplikace", „nástroj").

2. Spusť JQL hledání:

   ```
   mcp__...__searchJiraIssuesUsingJql(
     cloudId="mountfield.atlassian.net",
     jql='project = IT AND statusCategory != Done AND key != "IT-XXXXXX" AND (summary ~ "klicove1" OR summary ~ "klicove2" OR summary ~ "klicove3")',
     fields=["summary","status","assignee","created","priority"]
   )
   ```

3. Vyhodnoť:

   - **0 podobných** → pokračuj rovnou na Krok 3, do výstupu zaznamenej „Žádný podobný aktivní tiket nenalezen".
   - **1+ podobných** → zobraz seznam (klíč, summary, status, assignee) a polož otázku přes **`AskUserQuestion` (single-choice)**:

     ```
     question: "Našel jsem N podobných aktivních tiketů. Co chceš udělat?"
     header: "Duplicity"
     multiSelect: false
     options:
       - "Pokračovat v analýze IT-XXXXXX"  → pokračuj na Krok 3
       - "Zastavit a prozkoumat duplicity"  → ukonči workflow s odkazem na nalezené tikety
     ```

4. Bez ohledu na rozhodnutí ulož seznam podobných tiketů do výstupu (sekce „2. Podobné aktivní tikety").

### Krok 3 — Klasifikace tiketu (informativní)

Ověř, zda tiket vykazuje známky logistického zadání (prefix „LOG -", klíčová slova WMS / sklad / expedice / příjem zboží / inventura / logistika / dopravce, reporter z logistiky). Klasifikace je informativní — i když selže, skill pokračuje.

### Krok 4 — Detekce mismatche typu tiketu

Pokud `issuetype.name` je `Incident (TT)` / `Bug` / podobné, ale obsah popisuje **vývojový požadavek**, vlož do výstupu upozornění a navrhni reklasifikaci. Skill **sám tiket nepřeklasifikuje**.

### Krok 5 — Gap analýza (16 položek)

Pro každou položku ohodnoť stavem **✅ OK / 🟡 Částečně / ❌ Chybí** a doplň poznámku.

#### A) Popis, business value, akceptační kritéria
- A1. Popis problému a kontext
- A2. Business value (přínos, ROI)
- A3. Akceptační kritéria
- A4. Definice hotovo (DoD)

#### B) Technický kontext + dotčené systémy
- B1. Pojmenované dotčené systémy (WMS, ERP / Helios, e-shop, Snowflake)
- B2. Kde řešení poběží (cloud, on-prem, server, kontejner)
- B3. Autentizace / autorizace (Azure AD, role)
- B4. Integrace (API, MQ, sdílená DB, SFTP)

#### C) Vstupy, výstupy, datové struktury
- C1. Vstupy (formuláře, soubory, eventy)
- C2. Výstupy (UI, reporty, e-maily, API)
- C3. Vzorky dat / mockupy / wireframy
- C4. Datové struktury (entity, klíče, formáty)

#### D) Priorita, deadline, závislosti, rizika
- D1. Priorita
- D2. Deadline / target verze
- D3. Závislosti
- D4. Rizika (bezpečnost, výkon, fallback, GDPR)

### Krok 6 — Analýza proveditelnosti a úzkých míst

Pro každé identifikované úzké místo (technické / procesní / datové / bezpečnostní) navrhni **dopad** (vysoký/střední/nízký), **pravděpodobnost** a **mitigaci**. Vyhodnoť **celkovou proveditelnost**: 🟢 zelená / 🟡 žlutá / 🔴 červená.

### Krok 7 — Souhrn nedostatků + výběr oblastí k doplnění

Skill napíše do chatu krátký souhrn (text, ne otázka):

```
📋 Souhrn analýzy tiketu IT-XXXXXX:
✅ V pořádku: A1, A2, B3 (3)
🟡 Částečně: B1 (1)
❌ Chybí: A3, A4, B2, B4, C1, C2, C3, C4, D1, D2, D3, D4 (12)
Úzká místa: 4 technická, 2 bezpečnostní, 1 procesní
Verdikt proveditelnosti: 🟡 žlutá
```

Hned poté polož otázku přes **`AskUserQuestion` (multi-select / checkboxy)**:

```
question: "Které oblasti chceš teď interaktivně doplnit? (zaškrtni)"
header: "Doplnění"
multiSelect: true
options:
  - "A) Popis, business value, AC, DoD"  (pokud má alespoň 1 gap v této oblasti)
  - "B) Technický kontext a dotčené systémy"  (pokud má alespoň 1 gap)
  - "C) Vstupy, výstupy, datové struktury"  (pokud má alespoň 1 gap)
  - "D) Priorita, deadline, závislosti, rizika"  (pokud má alespoň 1 gap)
```

**Logika:**

- Uživatel zaškrtne 0 oblastí → přeskočit Krok 8, jít rovnou na Krok 9.
- Uživatel zaškrtne 1+ oblastí → v Kroku 8 procházej **jen gapy ze zaškrtnutých oblastí** (s ❌ Chybí nebo 🟡 Částečně).

### Krok 8 — Interaktivní doplňování (postupně, gap po gapu)

Pro každý vybraný gap (jeden po druhém):

1. Skill napíše do chatu krátkou hypotézu:

   ```
   ❓ A3 — Akceptační kritéria
   Návrh: „Aplikace umožní administrátorovi nastavit povolená časová okna
   pro restart; pokus o restart mimo okno vyvolá chybu; každý restart
   se zapíše do auditního logu včetně uživatele, času a výsledku."
   ```

2. Polož otázku přes **`AskUserQuestion` (single-choice)**:

   ```
   question: "Co s tímto návrhem pro A3?"
   header: "A3 — AC"
   multiSelect: false
   options:
     - "Použít návrh"   → ulož návrh skillu jako odpověď, pokračuj na další gap
     - "Přeskočit"      → ponech jako „Chybí", pokračuj na další gap
   ```

   > Pokud chce uživatel **napsat vlastní text**, jednoduše ignoruje obě tlačítka a napíše text do dialogového pole — to skill přijme jako custom odpověď a uloží.

3. **Skill nikdy nepřeskakuje sám** — pro každý vybraný gap čeká na uživatele.

**Po projití všech vybraných gapů** napiš krátký souhrn (text, ne otázka):

```
✅ Doplněno: A3 (návrh), A4 (vlastní), B2 (návrh) — celkem 3 položky
⏭️ Přeskočeno: C1, D2 — celkem 2 položky
```

Pak polož **`AskUserQuestion` (single-choice)**:

```
question: "Pokračovat na vygenerování výstupu, nebo se k některé položce vrátit?"
header: "Pokračovat?"
multiSelect: false
options:
  - "Vygenerovat výstup"  → Krok 9
  - "Vrátit se k některé"  → znovu nabídnout výběr (multi-select se seznamem doplněných/přeskočených)
```

### Krok 9 — Sestavení výstupního MD souboru

Použij šablonu `assets/sablona-vystupu.md` a vyplň všechny sekce. Soubor ulož jako `outputs/analyza-<KEY>.md`.

**Doplněné odpovědi z Kroku 8** zařaď do gap tabulky (nový stav „➕ doplněno") + do sekce 4 (Standardizované zadání) je rovnou použij. **Verdikt** přepočítej s ohledem na doplněné informace — pokud je doplněno většinou, žlutá se může posunout na zelenou.

**Formát zadání:** popis (3–6 vět), AC jako checkbox seznam (bez Gherkinu), funkční/nefunkční požadavky, technické poznámky, DoD jako checkbox seznam, prázdná tabulka odhadu.

### Krok 10 — Finální akce (UI volby přes checkboxy)

Skill napíše krátký souhrn:

```
✅ Analýza dokončena. Soubor: computer://.../analyza-IT-XXXXXX.md
Verdikt: 🟢 zelená (po doplnění)
Doplněno během analýzy: 3 položky | Přeskočeno: 2 položky
```

Pak polož **`AskUserQuestion` (multi-select / checkboxy)**:

```
question: "Co se má provést s tiketem IT-XXXXXX v Jiře? (.md soubor je již uložen)"
header: "Akce"
multiSelect: true
options:
  - "Přidat dotazy a doplněné odpovědi jako komentář"
  - "Aktualizovat description tiketu o doplněné informace (s timestamp)"
```

**Logika:**

- Uživatel nezaškrtne nic → konec, jen .md.
- Uživatel zaškrtne komentář → sestav text komentáře (template níže) + ukaž **náhled v chatu** + polož `AskUserQuestion` (single-choice): „Odeslat komentář? Ano / Ne / Upravit text". Při „Ano" volat `addCommentToJiraIssue`. Při textovém vstupu („Other") použít upravený text.
- Uživatel zaškrtne aktualizaci description → sestav nový description (původní + sekce „Doplněno analytickou kontrolou {{TODAY}}:") + ukaž **náhled / diff** + stejnou potvrzovací otázku. Při „Ano" volat `editJiraIssue`.
- Pokud zaškrtne obě → projdi je sekvenčně (komentář první, pak description), s vlastním náhledem a potvrzením pro každou.

**Template komentáře:**

```
**Analytická kontrola tiketu (mtf-logistika-tiket-analyza v0.4, {{TODAY}})**

Verdikt proveditelnosti: 🟢/🟡/🔴

**Doplněné informace během analýzy:**
- A3 (Akceptační kritéria): {{text}}
- A4 (DoD): {{text}}
- ...

**Otevřené dotazy zpět na zadavatele:**
1. ...
2. ...

Plná analýza: viz příloha analyza-{{KEY}}.md
```

**Template doplnění do description (přilepit na konec):**

```
---
**Doplněno analytickou kontrolou {{TODAY}}:**

### Akceptační kritéria
{{text}}

### Definice hotovo
{{text}}

### Technický kontext
- Dotčené systémy: ...
- Prostředí: ...
...
```

## Kontrolní vzor — co skill umí poznat (na příkladu IT-272906)

Tiket *„LOG - Nástroj pro řízený restart serverů (WMS)"* má:

- silný business popis a přínosy → **A1, A2 = OK**
- popsané role a SSO přes Azure AD → **B3 = OK**
- explicitně přiznané „Technické detaily necháváme na IT" → **B1, B2, B4 = Chybí**
- chybějící AC a DoD → **A3, A4 = Chybí**
- chybějící priorita / deadline / závislosti → **D1–D4 = Chybí**
- typ `Incident (TT)`, ale obsah je vývojový požadavek → **upozornění na reklasifikaci**

V Kroku 7 by skill nabídl checkboxy pro oblasti A, B, C, D (všechny mají gapy). V Kroku 8 by pro každý vybraný gap navrhl typickou hypotézu (např. pro **B2**: „Aplikace poběží jako webová na Azure App Service, restart serverů přes Azure VM API nebo PowerShell remoting").

Očekávaný verdikt po doplnění: **🟢 zelená**.

## Vstup od uživatele (vše přes klikací UI)

- klíč tiketu (povinné, lze zadat textem ve výchozí zprávě)
- v Kroku 2: tlačítko Pokračovat / Zastavit (jen pokud nalezeno 1+ podobných)
- v Kroku 7: checkbox výběr oblastí A/B/C/D (multi-select)
- v Kroku 8: pro každý gap tlačítko Použít návrh / Přeskočit (single-choice) + volné pole pro vlastní text
- v Kroku 8 závěr: tlačítko Vygenerovat výstup / Vrátit se k některé (single-choice)
- v Kroku 10: checkbox výběr akcí (Komentář / Description) (multi-select)
- v Kroku 10 potvrzení: tlačítko Ano / Ne / + volné pole pro úpravu textu

## Výstup skillu

Vždy jeden soubor `outputs/analyza-<KEY>.md` se sekcemi:

1. Shrnutí tiketu
2. Podobné aktivní tikety
3. Gap analýza (A/B/C/D) — s indikátorem „➕ doplněno"
4. Analýza proveditelnosti + úzká místa
5. Standardizované zadání pro vývojáře
6. Dotazy zpět na zadavatele (nedořešené)
7. Doplněné informace z interaktivní fáze
8. Metadata + případná upozornění

Šablona: `assets/sablona-vystupu.md`.

## Co skill **NEdělá** (explicitní hranice v0.4)

- Nepouští se automaticky.
- Sám nepřeklasifikuje typ tiketu (jen upozorní).
- Nepočítá odhad pracnosti.
- Bez výslovného „ano" v UI tlačítku nepíše komentáře a neupravuje tikety.
- Nepřeskakuje gapy bez kliknutí — vždy čeká na rozhodnutí.
- Nezapisuje do Jiry bez náhledu a potvrzovací otázky.
- **Nenutí uživatele psát písmena voleb** — všechny rozhodovací body jsou klikací (`AskUserQuestion`).
- Nepoužívá Gherkin / BRD formáty.
