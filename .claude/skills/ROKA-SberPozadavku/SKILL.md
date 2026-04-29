---
name: ROKA-SberPozadavku
description: Interaktivní sběr požadavků od pracovníků logistiky (Mountfield). Skill provede uživatele typem požadavku (úprava systému / kontrola TOM / nefunkční systém / konzultace), zkontroluje duplicity v Azure DevOps a Jiře, vytvoří tiket nebo .md soubor a odešle notifikační e-mail analytikovi.
triggers:
  - nový požadavek
  - zadat požadavek
  - mám požadavek
  - mám problém se systémem
  - potřebuji změnu v systému
  - chci konzultaci
  - /ROKA-SberPozadavku
  - /novy-pozadavek
---

# Skill: Intake — sběr požadavků logistiky

**Verze:** 0.5
**Spuštění:** explicitně uživatelem
**Jazyk:** čeština
**UI:** veškerá rozhodnutí přes `AskUserQuestion` — uživatel kliká, nepíše písmena

## Účel

Strukturovaný příjem požadavků od pracovníků logistiky (sklad, expedice, příjem, doprava) a jejich přetavení do podkladů připravených k řešení. Skill funguje jako **první kontaktní bod** — vede uživatele krok po kroku, ověřuje duplicity v ADO i Jiře, a buď zakládá tiket v **Azure DevOps** nebo generuje **.md soubor** a odešle e-mail analytikovi.

## Pravidla

1. **Explicitní spuštění** — skill se spouští vždy jen na výslovnou žádost.
2. **Veškeré volby přes `AskUserQuestion`** — uživatel kliká nebo píše do pole Other.
3. **Kontrola duplicit vždy** — po sběru dat, před vytvořením výstupu.
4. **E-mail vždy** — bez ohledu na výstupní formát (ADO nebo MD).
5. **Žádný zápis bez potvrzení** — tiket se zakládá a e-mail se odesílá až po explicitním „Ano".
6. **Maximálně 6 options v jedné `AskUserQuestion`** — při více volbách rozdělit do více otázek.

## UI konvence

- **Single-choice** → `multiSelect: false`, 2–4 tlačítka. Uživatel klikne.
- **Multi-select** → `multiSelect: true`, checkboxy. Uživatel zaškrtne.
- **Volný text** → skill napíše otázku jako prostý text do chatu a čeká na odpověď uživatele. NEPOUŽÍVAT `AskUserQuestion` pro čistě volný text — nástroj vyžaduje minimálně 2 volby.

---

## Workflow

### Krok 1 — Identifikace žadatele

Skill napíše do chatu:

```
👋 Dobrý den! Pomůžu vám zadat požadavek nebo nahlásit problém. Začneme pár základními informacemi.
```

Poté polož dvě otázky postupně:

**1a — Jméno:**

Skill napíše: *„Jak se jmenujete?"*  
Počkej na odpověď uživatele. Ulož jako `requester_name`.

**1b — Oddělení:**

```
AskUserQuestion(
  question: "Z jakého oddělení nebo provozu jste?",
  header: "Oddělení / provoz",
  multiSelect: false,
  options: ["Sklad", "Doprava", "Administrativa", "OPI", "Vedení", "Ostatní"]
)
```

Ulož: `requester_name`, `requester_department`.

---

### Krok 2 — Typ požadavku

```
AskUserQuestion(
  question: "Jaký typ požadavku chcete zadat?",
  header: "Typ požadavku",
  multiSelect: false,
  options: [
    "🔧 Úprava systému — chci změnu nebo novou funkci",
    "🔍 Kontrola v TOM — potřebuji zkontrolovat doklad nebo rezervaci",
    "🚨 Nefunkční systém — něco nefunguje, hlásím poruchu",
    "💬 Konzultace — chci se poradit s analytikem"
  ]
)
```

Podle volby přejdi na Krok 3A / 3B / 3C / 3D.

---

### Krok 3A — Větev: Úprava systému

**A1 — Systém:**

```
AskUserQuestion(
  question: "Kterého systému nebo modulu se změna týká?",
  header: "Systém",
  multiSelect: false,
  options: ["TOM (Trade Order Management)", "WMS (sklad)", "D365 / ERP", "E-shop"]
)
```

**A2 — Současný stav** (free text):

Skill napíše: *„Popište, jak to funguje TEĎKA — co je špatně nebo co chybí?"*  
Počkej na odpověď uživatele. Ulož jako `current_state`.

**A3 — Požadovaný stav** (free text):

Skill napíše: *„Popište, jak by to mělo fungovat — co chcete změnit nebo přidat?"*  
Počkej na odpověď uživatele. Ulož jako `desired_state`.

**A4 — Kontext a dopad** (free text):

Skill napíše: *„Proč je tato změna potřeba a co hrozí, pokud ji neuděláme?"*  
Počkej na odpověď uživatele. Ulož jako `business_context` (obsahuje obchodní důvod i dopad při neřešení).

**A5 — Priorita:**

```
AskUserQuestion(
  question: "Jaká je priorita tohoto požadavku?",
  header: "Priorita",
  multiSelect: false,
  options: [
    "🔴 Kritická — blokuje provoz",
    "🟠 Vysoká — výrazně komplikuje práci",
    "🟡 Střední — vadí, ale dá se obejít",
    "🟢 Nízká — bylo by fajn mít"
  ]
)
```

**A6 — Termín:**

```
AskUserQuestion(
  question: "Do kdy je změna potřeba?",
  header: "Termín",
  multiSelect: false,
  options: ["Tento týden", "Tento měsíc", "Bez pevného termínu"]
)
```

---

### Krok 3B — Větev: Kontrola v TOM

Nejprve zjisti, jestli uživatel chce okamžitou odpověď z databáze, nebo podat tiket pro analytika.

**B0 — Způsob řešení:**

```
AskUserQuestion(
  question: "Jak chcete tuto kontrolu řešit?",
  header: "Způsob",
  multiSelect: false,
  options: [
    "🔎 Zobrazit data rovnou — přímý dotaz do TOM",
    "📋 Zadat tiket pro analytika — pro složitější zásah"
  ]
)
```

Podle volby přejdi na **Větev B1** (přímý dotaz) nebo **Větev B2** (tiket).

---

#### Větev B1 — Přímý dotaz do TOM

**B1-1 — Typ dokladu:**

```
AskUserQuestion(
  question: "Jaký typ záznamu chcete zobrazit?",
  header: "Typ záznamu",
  multiSelect: false,
  options: ["Košík", "Objednávka", "Rezervace", "Stav zásoby", "Instrukce"]
)
```

**B1-2 — Identifikátor záznamu** (prostý text v chatu, DYNAMICKÝ podle B1-1):

- Košík / Objednávka → skill napíše: *„Zadejte číslo dokladu (např. OPE-1776627682, OBJ-1234...)."*
- Rezervace / Stav zásoby / Instrukce → skill napíše: *„Zadejte číslo položky / SKU (např. 2NAB2020)."*

Počkej na odpověď uživatele. Ulož jako `doc_id`.

**B1-3 — Co zobrazit** (multi-select, DYNAMICKÝ podle B1-1):

*Košík:*
```
AskUserQuestion(
  question: "Co chcete u košíku zobrazit?",
  header: "Co zobrazit",
  multiSelect: true,
  options: [
    "Hlavičku a stav košíku",
    "Položky a jejich stav rezervace",
    "Dostupnost zásoby pro položky"
  ]
)
```

*Objednávka:*
```
AskUserQuestion(
  question: "Co chcete u objednávky zobrazit?",
  header: "Co zobrazit",
  multiSelect: true,
  options: [
    "Hlavičku a aktuální stav",
    "Stav rezervací všech položek",
    "Konkrétní položku"
  ]
)
```

*Rezervace:*
```
AskUserQuestion(
  question: "Co chcete u rezervace zobrazit?",
  header: "Co zobrazit",
  multiSelect: true,
  options: [
    "Kde je produkt rezervován (pro jaký košík / objednávku)",
    "Dostupné množství k rezervaci (vstupní fronta)",
    "Aktivní rezervace a jejich stav (issue tracker)"
  ]
)
```

*Stav zásoby:*
```
AskUserQuestion(
  question: "Co chcete u zásoby zobrazit?",
  header: "Co zobrazit",
  multiSelect: true,
  options: [
    "Dostupné množství na skladě",
    "Umístění ve skladu",
    "Pohyby zásoby (příjmy / výdeje)"
  ]
)
```

*Instrukce:*
```
AskUserQuestion(
  question: "Co chcete u instrukce zobrazit?",
  header: "Co zobrazit",
  multiSelect: true,
  options: [
    "Stav a přiřazení instrukce",
    "Položky instrukce",
    "Termín a plnění"
  ]
)
```

**B1-4 — Číslo položky** (conditional — zobraz pouze pokud B1-1 = Košík nebo Objednávka A B1-3 obsahuje „Konkrétní položku"):

Skill napíše: *„Zadejte číslo položky / SKU (např. 2NAB2020)."*
Počkej na odpověď uživatele.

> Pro Rezervace / Stav zásoby / Instrukce bylo SKU zadáno již v B1-2 — tento krok přeskočit.

**B1-5 — Spuštění dotazu:**

Skill sestaví SQL dotaz dle šablony (viz **SQL šablony — TOM** níže), připojí se na TOM readonly repliku a zobrazí výsledek formátovaný jako tabulka nebo strukturovaný text.

Po zobrazení výsledku polož:

```
AskUserQuestion(
  question: "Zobrazil jsem data z TOM. Co chcete udělat dál?",
  header: "Další akce",
  multiSelect: false,
  options: [
    "To stačí, díky",
    "Zadat tiket pro analytika — je potřeba zásah",
    "Zobrazit další data"
  ]
)
```

Pokud „Zadat tiket" → přejdi na **Větev B2** s již vyplněnými daty.
Pokud „To stačí" → přejdi na **Krok 8** (závěr bez tvorby tiketu).
Pokud „Zobrazit další data" → vrať se na B1-1.

---

#### Větev B2 — Tiket pro analytika

Určeno pro případy, kde přímý dotaz nestačí a je potřeba ruční zásah analytika (oprava dat, reklasifikace, eskalace).

**B2-1 — Typ dokladu:**

```
AskUserQuestion(
  question: "Jaký typ záznamu se týká problému?",
  header: "Typ záznamu",
  multiSelect: false,
  options: ["Košík", "Objednávka", "Rezervace", "Stav zásoby", "Instrukce"]
)
```

**B2-2 — Identifikátor záznamu** (prostý text v chatu — číslo dokladu pro Košík/Objednávku; SKU pro Rezervace/Stav zásoby/Instrukce)

**B2-3 — Co konkrétně zkontrolovat nebo opravit** (multi-select dle typu, stejné jako B1-3)

**B2-4 — Číslo položky** (conditional, stejné jako B1-4)

**B2-5 — Popis problému / co je špatně** (free text):

Skill napíše: *„Popište co je špatně nebo co potřebujete opravit."*
Počkej na odpověď uživatele.

**B2-6 — Dopad:**

```
AskUserQuestion(
  question: "Jak tato situace ovlivňuje vaši práci?",
  header: "Dopad",
  multiSelect: false,
  options: [
    "Blokuje vyskladnění",
    "Zpomaluje příjem zboží",
    "Jiný dopad"
  ]
)
```

Po B2-6 přejdi na **Krok 4** (kontrola duplicit) → **Krok 5** (výběr výstupu ADO / MD).

---

#### SQL šablony — TOM

Připojení:
```
Server:      public-prod-sql.ce6b82d008b1.database.windows.net
Link server: [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod]
Auth:        Azure AD (ActiveDirectoryDefault)
```

Příkaz pro sqlcmd:
```bash
sqlcmd -S public-prod-sql.ce6b82d008b1.database.windows.net \
  --authentication-method=ActiveDirectoryDefault \
  -Q "<dotaz>" 2>&1
```

**Šablony dotazů** — ověřené schéma TOM (verze 2026-04-29):

Zkratky linkovaného serveru: `[LS]` = `[TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo]`

---

**[B1-3: Hlavičku a stav košíku]** — Košík, hlavička:
```sql
SELECT TOP 1
  bh.BaskHeadIDn, bh.Cmpny, bh.SalTyp,
  bh.Cust, bh.CustName, bh.DateCreated, bh.ExtRefID,
  bh.TotalAmount, bh.SalHead,
  bh.HasOpenLine, bh.HasDeliveredLine,
  bh.Deleted, bh.ProcessingPhase
FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[BaskHead] bh
WHERE bh.BaskHeadIDn = '<cislo-kosiku>'
```

**[B1-3: Položky a jejich stav rezervace]** — BaskItm + RsrvOutQu:
```sql
SELECT
  bi.BaskItmIDt, bi.Item, bi.Qty, bi.QtyDlvOpn,
  bi.DateRsrv, bi.DateWish, bi.DlvMthd, bi.DlvStor,
  ro.RsrvOutQuIDt,
  ro.Qty        AS RsrvQty,
  ro.Warehouse, ro.DlvStor  AS RsrvDlvStor,
  ro.DateRsrv   AS RsrvDateRsrv,
  ro.DateWish   AS RsrvDateWish,
  ro.DatePlan   AS RsrvDatePlan,
  ro.Deleted    AS RsrvDeleted
FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[BaskItm] bi
LEFT JOIN [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[RsrvOutQu] ro
  ON ro.BaskItm = bi.BaskItmIDt
 AND ro.Deleted = 0
WHERE bi.BaskHead = '<cislo-kosiku>'
ORDER BY bi.BaskItmIDt
```

**[B1-3: Dostupnost zásoby pro položky]** — BaskItm + RsrvInpQu:
```sql
SELECT
  bi.Item,
  ri.RsrvInpQuIDt, ri.Warehouse, ri.WhsZone,
  ri.Qty         AS QtyTotal,
  ri.QtyRsrvAllc AS QtyAllocated,
  ri.QtyOpn      AS QtyAvailable,
  ri.DateRsrv
FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[BaskItm] bi
JOIN [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[RsrvInpQu] ri
  ON ri.Item = bi.Item
WHERE bi.BaskHead = '<cislo-kosiku>'
  AND ri.QtyOpn > 0
ORDER BY bi.Item, ri.Warehouse
```

**[B1-3: Vazbu na doklad — issue tracker košíku]** — RsrvIssTrck:
```sql
SELECT
  rt.RsrvIssTrckIDt, rt.Item, rt.Qty,
  rt.DlvStor, rt.DlvWhsZone,
  rt.RsrvPrty, rt.RsrvIssTrckStts, rt.Active
FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[RsrvIssTrck] rt
WHERE rt.BaskHead = '<cislo-kosiku>'
  AND rt.Active = 1
ORDER BY rt.Item
```

**[B1-3: Hlavičku a aktuální stav — Objednávka/Zakázka]** — SalHead:
```sql
SELECT TOP 1
  sh.SalHeadIDm, sh.Cmpny, sh.SalTyp,
  sh.Cust, sh.CustName,
  sh.SalDate, sh.BaskDate, sh.ClsDate, sh.ExtRefID
FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[SalHead] sh
WHERE sh.SalHeadIDm = '<cislo-objednavky>'
   OR sh.ExtRefID   = '<cislo-objednavky>'
```

**[B1-3: Stav rezervací / Vázané doklady — Objednávka]** — SalItm + RsrvOutQu:
```sql
SELECT
  si.SalItmIDt, si.Item,
  si.Qty, si.QtyDlv, si.QtyDlvOpn,
  si.DateRsrv, si.DateWish, si.DatePlan,
  ro.RsrvOutQuIDt,
  ro.Qty         AS RsrvQty,
  ro.Warehouse, ro.DlvStor, ro.DlvMthd,
  ro.DatePlan    AS RsrvDatePlan,
  ro.Deleted     AS RsrvDeleted
FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[SalItm] si
LEFT JOIN [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[RsrvOutQu] ro
  ON ro.SalItm = si.SalItmIDt
 AND ro.Deleted = 0
WHERE si.SalHead = '<cislo-objednavky>'
ORDER BY si.SalItmIDt
```

**[B1-3: Kde je produkt rezervován — výstupní fronta]** — RsrvOutQu podle SKU:
```sql
SELECT
  ro.RsrvOutQuIDt, ro.Item,
  ro.BaskHead, ro.SalHead,
  ro.Qty, ro.Warehouse, ro.DlvStor, ro.DlvMthd,
  ro.DateRsrv, ro.DateWish, ro.DatePlan,
  ro.Deleted
FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[RsrvOutQu] ro
WHERE ro.Item = '<sku>'
  AND ro.Deleted = 0
ORDER BY ro.DateRsrv
```

**[B1-3: Aktivní rezervace a jejich stav — issue tracker]** — RsrvIssTrck podle SKU:
```sql
SELECT
  rt.RsrvIssTrckIDt, rt.Item, rt.Qty,
  rt.BaskHead, rt.SalHead,
  rt.DlvStor, rt.DlvWhsZone,
  rt.RsrvPrty, rt.RsrvIssTrckStts, rt.Active
FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[RsrvIssTrck] rt
WHERE rt.Item = '<sku>'
  AND rt.Active = 1
ORDER BY rt.RsrvPrty
```

**[B1-3: Dostupné množství — Stav zásoby / Dostupnost vstupní fronty]** — RsrvInpQu podle SKU:
```sql
SELECT
  ri.RsrvInpQuIDt, ri.Item,
  ri.Warehouse, ri.WhsZone,
  ri.Qty         AS QtyTotal,
  ri.QtyRsrvAllc AS QtyAllocated,
  ri.QtyOpn      AS QtyAvailable,
  ri.DateRsrv
FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[RsrvInpQu] ri
WHERE ri.Item = '<sku>'
ORDER BY ri.Warehouse, ri.WhsZone
```

> **Instrukce:** tabulka instrukčních položek nebyla v době psaní ověřena. Použij explorační dotaz:
> ```sql
> SELECT TOP 20 * FROM [TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod].[dbo].[InvInstrItm] WHERE ...
> ```

---

### Krok 3C — Větev: Nefunkční systém

**C1 — Systém:**

```
AskUserQuestion(
  question: "Který systém nebo zařízení nefunguje?",
  header: "Systém",
  multiSelect: false,
  options: ["TOM", "WMS / terminály", "Tiskárny / etikety", "D365 / ERP"]
)
```

**C2 — Symptom** (free text):

Skill napíše: *„Co přesně se děje? Popište symptom nebo zkopírujte chybovou hlášku."*  
Počkej na odpověď uživatele. Ulož jako `symptom`.

**C3 — Začátek problému:**

```
AskUserQuestion(
  question: "Kdy problém začal?",
  header: "Začátek problému",
  multiSelect: false,
  options: ["Před méně než hodinou", "Dnes ráno", "Od včera", "Déle než 2 dny"]
)
```

**C4 — Rozsah dopadu:**

```
AskUserQuestion(
  question: "Koho nebo co problém zasahuje?",
  header: "Rozsah dopadu",
  multiSelect: false,
  options: ["Jen mě", "Část mého týmu", "Celý provoz / směna", "Více provozů / celá firma"]
)
```

**C5 — Závažnost a workaround:**

```
AskUserQuestion(
  question: "Jak závažný je dopad na provoz?",
  header: "Závažnost",
  multiSelect: false,
  options: [
    "🔴 Stojíme — práce stojí, žádný workaround",
    "🟠 Výrazné zpomalení — pracujeme omezeně",
    "🟡 Omezení — vadí, ale dá se obejít"
  ]
)
```

Pokud „🟠" nebo „🟡" → skill napíše: *„Jak konkrétně obcházíte problém?"*  
Počkej na odpověď uživatele. Ulož jako `workaround_description`.

**C6 — Kontakt** (free text):

Skill napíše: *„Telefon nebo e-mail pro zpětnou vazbu (podpora vás může kontaktovat)."*  
Počkej na odpověď uživatele. Ulož jako `contact`.

---

### Krok 3D — Větev: Konzultace

**D1 — Téma** (free text):

Skill napíše: *„O čem chcete konzultovat? Stručně popište téma."*  
Počkej na odpověď uživatele. Ulož jako `consultation_topic`.

**D2 — Navrhovaný termín** (free text):

Skill napíše: *„Kdy vám to vyhovuje? Navrhněte termín nebo rozsah (např. 'příští týden dopoledne')."*  
Počkej na odpověď uživatele. Ulož jako `preferred_time`.

**D3 — Délka:**

```
AskUserQuestion(
  question: "Jak dlouhou konzultaci předpokládáte?",
  header: "Délka konzultace",
  multiSelect: false,
  options: ["15 minut", "30 minut", "60 minut"]
)
```

**D4 — Formát:**

```
AskUserQuestion(
  question: "Jaký formát konzultace preferujete?",
  header: "Formát",
  multiSelect: false,
  options: ["Online (Teams)", "Osobně", "Je mi to jedno"]
)
```

**D5 — Naléhavost:**

```
AskUserQuestion(
  question: "Jak naléhavé je setkání?",
  header: "Naléhavost",
  multiSelect: false,
  options: ["Co nejdříve", "Tento týden", "Příští týden a později"]
)
```

---

### Krok 4 — Kontrola duplicit

Skill napíše:

```
🔎 Kontroluji, zda podobný požadavek již neexistuje v ADO nebo Jiře...
```

#### 4a — Azure DevOps

Vytáhni 3–5 klíčových slov z požadavku (ignoruj obecná slova jako „systém", „problém", „TOM", spojky). Spusť:

```bash
PYTHONIOENCODING=utf-8 az boards query \
  --org "https://dev.azure.com/MTF-Logisitika" \
  --project "PROJEKTY" \
  --wiql "SELECT [System.Id],[System.Title],[System.State],[System.WorkItemType] FROM WorkItems WHERE [System.TeamProject] = 'PROJEKTY' AND [System.State] NOT IN ('Closed','Done','Resolved','Cancelled') AND ([System.Title] CONTAINS 'klicove1' OR [System.Title] CONTAINS 'klicove2' OR [System.Title] CONTAINS 'klicove3') ORDER BY [System.ChangedDate] DESC" \
  -o json 2>&1
```

> Prefix `PYTHONIOENCODING=utf-8` opravuje garbled češtinu ve výstupu az CLI na Windows.

#### 4b — Jira

```
mcp__claude_ai_Atlassian__searchJiraIssuesUsingJql(
  cloudId="mountfield.atlassian.net",
  jql='project = IT AND statusCategory != Done AND (summary ~ "klicove1" OR summary ~ "klicove2")',
  fields=["summary","status","assignee","created"]
)
```

#### Vyhodnocení

- **0 podobných v obou systémech** → pokračuj na Krok 5. Do výstupu zaznamenej „Žádné duplicity nenalezeny".
- **1+ podobných** → zobraz seznam (ID/klíč, titulek, stav, systém) a polož:

```
AskUserQuestion(
  question: "Nalezl jsem N podobných aktivních položek. Co chcete udělat?",
  header: "Možné duplicity",
  multiSelect: false,
  options: [
    "Pokračovat — můj požadavek je jiný",
    "Přerušit a prozkoumat nalezené položky"
  ]
)
```

Při „Přerušit" ukonči workflow s výpisem odkazů na nalezené položky.

---

### Krok 4.5 — Vývojové zadání (pouze Větev A — Úprava systému)

> Spustí se automaticky po Kroku 4, jen pro Větev A. Nevyžaduje žádný vstup od uživatele.

Z dostupných odpovědí (`system`, `current_state`, `desired_state`, `business_context`) Claude automaticky vygeneruje vývojové zadání a uloží ho do proměnné `devspec`. Struktura:

**Akceptační kritéria** — 3–6 konkrétních, testovatelných podmínek odvozených z `desired_state`. Každé kritérium začíná slovesem v třetí osobě (Zobrazí se / Systém vyhodnotí / Picker vidí / apod.) a popisuje ověřitelný stav.

**Přínosy** — 2–4 přínosy pro provoz nebo zákazníka odvozené z `business_context` a `desired_state`.

**Rizika implementace** — 2–4 potenciální rizika z povahy změny (technická, procesní, datová). Ke každému riziku uveď dopad: Nízký / Střední / Vysoký.

Výsledný `devspec` je součástí:
- shrnutí v Kroku 5 (zobrazí se v náhledu)
- popisu tiketu v ADO (Krok 6A)
- MD souboru (Krok 6B)

---

### Krok 5 — Shrnutí a volba výstupu

> **Přeskočit pro Větev B1** — přímý dotaz do TOM výstup nevytváří, pokračuje přímo na Krok 8.
> Tento krok platí pro Větve A, B2, C, D.

Skill vypíše přehled všech zadaných odpovědí v čistém formátu (ne tabulka, jen strukturovaný text). Poté polož:

```
AskUserQuestion(
  question: "Zkontrolujte prosím shrnutí požadavku. Co chcete udělat dál?",
  header: "Shrnutí",
  multiSelect: false,
  options: [
    "✅ Vše OK — vytvořit tiket v Azure DevOps",
    "📄 Vše OK — vytvořit .md soubor (dostanete e-mail s přílohou)",
    "👁 Zobrazit náhled výstupu před rozhodnutím",
    "✏️ Potřebuji opravit odpovědi"
  ]
)
```

Pokud „Zobrazit náhled" → vygeneruj výstup ve formátu MD a zobraz ho v chatu (bez uložení souboru). Poté polož znovu stejnou AskUserQuestion, tentokrát bez volby „Zobrazit náhled" (nahraď ji „Uložit jako .md soubor").

Pokud „Opravit" → polož multi-select se seznamem kroků (A1–A6 / B1–B6 / C1–C6 / D1–D5) a vrať se k vybranému kroku.

---

### Krok 6A — Vytvoření ADO tiketu

> Tento krok vytvoří **nový** pracovní prvek (work item) v Azure DevOps projektu PROJEKTY. Existující tikety nejsou dotčeny.

1. Sestav titulek a description ze sesbíraných odpovědí.

   Typ tiketu podle větve:
   - Větev A → `User Story`
   - Větev B → `Task` (s prefixem „[Kontrola TOM]" v titulku)
   - Větev C → `Bug`
   - Větev D → `Task` (s prefixem „[Konzultace]" v titulku)

   Tag vždy: `Logistika`

   Pro Větev A:
   - `description` = popis situace (současný stav, požadovaný stav, business kontext, přínosy, rizika) ve formátu HTML
   - Akceptační kritéria patří do **samostatného pole** `Microsoft.VSTS.Common.AcceptanceCriteria` (HTML `<ul><li>...</li></ul>`), nikoli do description

2. Zobraz náhled tiketu v chatu (titulek + description + AC pole). Polož:

```
AskUserQuestion(
  question: "Odeslat tiket do Azure DevOps?",
  header: "Potvrzení — ADO tiket",
  multiSelect: false,
  options: ["Ano, odeslat", "Ne, upravit"]
)
```

3. Při „Ano" použij PowerShell REST API (az CLI neumí předat HTML s `<` přes příkazovou řádku na Windows):

```powershell
$tokenJson = az account get-access-token --resource "499b84ac-1321-427f-aa17-267ca6975798" | ConvertFrom-Json
$token = $tokenJson.accessToken

$patchDoc = @(
    [ordered]@{op="add"; path="/fields/System.Title";                              value="<titulek>"},
    [ordered]@{op="add"; path="/fields/System.Description";                        value="<description_html>"},
    [ordered]@{op="add"; path="/fields/Microsoft.VSTS.Common.AcceptanceCriteria";  value="<ac_html>"},
    [ordered]@{op="add"; path="/fields/System.Tags";                               value="Logistika"},
    [ordered]@{op="add"; path="/fields/System.AssignedTo";                         value="<email-zadatele>"}
)

$bodyBytes = [System.Text.Encoding]::UTF8.GetBytes(($patchDoc | ConvertTo-Json -Depth 5))
$headers = @{
    "Authorization" = "Bearer $token"
    "Content-Type"  = "application/json-patch+json; charset=utf-8"
}
$url = "https://dev.azure.com/MTF-Logisitika/PROJEKTY/_apis/wit/workitems/%24<typ>?api-version=7.0"
$result = Invoke-RestMethod -Uri $url -Method POST -Headers $headers -Body $bodyBytes
"ID: $($result.id)"
"URL: $($result._links.html.href)"
```

   Kde `<typ>` = `User%20Story` / `Bug` / `Task` (URL-encoded).

4. Z výstupu vytáhni `id` a `url`. Zobraz uživateli:

```
✅ Tiket #<ID> byl vytvořen.
Odkaz: <url>
```

5. Přejdi na Krok 7 — odeslání e-mailu (případ A).

---

### Krok 6B — Vytvoření MD souboru

1. Vygeneruj soubor `outputs/pozadavek-<YYYYMMDD-HHMMSS>.md` podle šablony v sekci **Šablona MD výstupu** níže.
2. Zobraz uživateli cestu k souboru.
3. Přejdi na Krok 7 — odeslání e-mailu (případ B).

---

### Krok 7 — Odeslání e-mailu

E-mail se odesílá **vždy**, bez ohledu na výstupní formát. Zobraz nejprve náhled e-mailu a polož:

```
AskUserQuestion(
  question: "Odeslat notifikační e-mail na roman.kajer@mountfield.cz?",
  header: "E-mail",
  multiSelect: false,
  options: ["Ano, odeslat", "Ne"]
)
```

#### Případ A — byl vytvořen ADO tiket

```
Komu:    roman.kajer@mountfield.cz
Předmět: [Nový požadavek] <titulek tiketu> (<requester_name>)

Byl založen nový požadavek v Azure DevOps.

Typ:       <User Story / Bug / Task>
Větev:     <Úprava systému / Kontrola TOM / Nefunkční systém / Konzultace>
Žadatel:   <requester_name>, <requester_department>
Priorita:  <hodnota — pro Konzultaci: naléhavost; pro Kontrolu TOM: dopad>
Titulek:   <titulek>

Odkaz na tiket: <url>

---
<1–3 věty shrnutí z hlavní odpovědi (A4 / B3 / C2 / D1)>

Odesláno automaticky skrze skill ROKA-SberPozadavku v0.5.
```

#### Případ B — byl vytvořen MD soubor

```
Komu:     roman.kajer@mountfield.cz
Předmět:  [Požadavek k vyřízení] <název požadavku> (<requester_name>)
Příloha:  outputs/pozadavek-<YYYYMMDD-HHMMSS>.md

Nový požadavek od pracovníka logistiky čeká na zpracování.

Žadatel:  <requester_name>, <requester_department>
Typ:      <Úprava systému / Kontrola TOM / Nefunkční systém / Konzultace>
Priorita: <hodnota — pro Konzultaci: naléhavost; pro Kontrolu TOM: dopad>

Popis:
<1–3 věty shrnutí z hlavní odpovědi>

Podrobný podklad je přiložen jako soubor .md.

---
Odesláno automaticky skrze skill ROKA-SberPozadavku v0.5.
```

#### Mechanismus odeslání — Outlook COM objekt (PowerShell)

```powershell
$outlook = New-Object -ComObject Outlook.Application
$mail    = $outlook.CreateItem(0)
$mail.To      = "roman.kajer@mountfield.cz"
$mail.Subject = $subject
$mail.Body    = $body
# Příloha (pouze případ B — MD soubor):
# $mail.Attachments.Add("<absolutní_cesta_k_souboru>")
$mail.Display()   # Otevře draft v Outlooku — uživatel klikne Odeslat ručně
[System.Runtime.InteropServices.Marshal]::ReleaseComObject($outlook) | Out-Null
```

> **Proč Display() a ne Send():** `Send()` spouští Outlook security dialog, který automatické odeslání blokuje. `Display()` pouze otevře předvyplněný draft — uživatel zkontroluje obsah a klikne Odeslat sám. Outlook musí být spuštěný a přihlášený k účtu `roman.kajer@mountfield.cz`.

Po zavolání `Display()` skill zobrazí uživateli:
```
📧 Draft e-mailu byl otevřen v Outlooku. Zkontrolujte obsah a klikněte Odeslat.
```

---

### Krok 8 — Závěr

Skill zobrazí závěrečný souhrn:

**Větve A, B2, C, D** (byl vytvořen výstup):
```
✅ Požadavek byl úspěšně zaregistrován.

Typ:       <větev>
Žadatel:   <jméno>, <oddělení>
Výstup:    <ADO tiket #ID s odkazem  /  MD soubor outputs/pozadavek-...md>
Duplicity: <Žádné nalezeny  /  Nalezeno N, uživatel pokračoval>
E-mail:    <Draft otevřen v Outlooku  /  Přeskočeno>
```

**Větev B1** (přímý dotaz, bez tvorby tiketu):
```
✅ Data z TOM byla zobrazena.

Žadatel:   <jméno>, <oddělení>
Dotaz:     <typ záznamu> — <číslo dokladu>
Výstup:    Data zobrazena v chatu, tiket nebyl vytvořen.
```

---

## Šablona MD výstupu

```markdown
# Požadavek — <název / krátký popis>

**Datum:** <YYYY-MM-DD HH:MM>
**Žadatel:** <requester_name>, <requester_department>
**Typ požadavku:** <Úprava systému / Kontrola TOM / Nefunkční systém / Konzultace>
**Stav:** Nový — čeká na zpracování

---

## Obsah požadavku

<vyplněné odpovědi dle větve — strukturovaně, s popisky polí>

---

<!-- Sekce Vývojové zadání se generuje POUZE pro Větev A (Úprava systému) -->
## Vývojové zadání

### Akceptační kritéria

- [ ] <kritérium 1>
- [ ] <kritérium 2>
- [ ] <kritérium 3>
...

### Přínosy

- <přínos 1>
- <přínos 2>
...

### Rizika implementace

| # | Riziko | Dopad |
|---|--------|-------|
| 1 | <riziko> | Nízký / Střední / Vysoký |
| 2 | <riziko> | Nízký / Střední / Vysoký |

---

## Kontrola duplicit

<výsledek z ADO a Jiry — nenalezeno / nalezeno N (s přehledem)>

---

## Metadata

Vygenerováno: ROKA-SberPozadavku v0.5 | <datum a čas>
```

---

## Datové konstanty

| Klíč | Hodnota |
|---|---|
| ADO org | `https://dev.azure.com/MTF-Logisitika` |
| ADO projekt | `PROJEKTY` |
| Jira cloudId | `mountfield.atlassian.net` |
| Jira projekt | `IT` |
| E-mail analytika | `roman.kajer@mountfield.cz` |
| Output složka | `outputs/` (relativně ke kořeni repozitáře) |
| TOM DB server | `public-prod-sql.ce6b82d008b1.database.windows.net` |
| TOM link server | `[TOM_PROD_READONLYREPLICA_MSOLEDB].[tom-prod]` |
| TOM DB auth | Azure AD — ActiveDirectoryDefault |

---

## Co skill NEdělá

- V Větvi B1 přistupuje do TOM **výhradně přes readonly repliku** — žádný zápis ani úprava dat.
- Neschvaluje ani nezamítá požadavky — pouze je registruje nebo zobrazuje data.
- Nevytváří tiket bez zobrazení náhledu a potvrzení.
- Neodesílá e-mail bez potvrzení uživatele.
- Neřeší priority mezi požadavky — prioritu určuje žadatel.
- V Větvi B1 nezobrazuje citlivá data (hesla, platební údaje) — pouze provozní záznamy.
