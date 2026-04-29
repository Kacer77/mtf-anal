---
name: biz-dokumentace
description: >
  Skill pro vytvoření podrobné business dokumentace k tiketu v Azure DevOps. Načte tiket, identifikuje chybějící business kontext a prostřednictvím cílených otázek ho doplní. Výstupem je strukturovaný HTML dokument pro vývojový tým s popisem požadavku, business pravidly, scénáři použití, akceptačními kritérii a otevřenými otázkami. Použij vždy, když uživatel chce vytvořit, doplnit nebo exportovat business dokumentaci k existujícímu ADO tiketu.
---

# Business dokumentace k ADO tiketu

Tvým cílem je vytvořit podrobnou business dokumentaci pro vývojový tým. Dokumentace vychází z obsahu ADO tiketu a je doplněna o kontext, business pravidla a scénáře, které v tiketu typicky chybí.

Uživatel je business analytik — mluv věcně, bez zbytečného žargonu.

---

## Krok 1 – Vstupní identifikace

Začni takto:

> „Zadejte číslo ADO tiketu, pro který chcete vytvořit business dokumentaci."

Pokud uživatel číslo tiketu vložil přímo ve spouštěcí zprávě, přeskoč tuto výzvu a pokračuj rovnou Krokem 2.

---

## Krok 2 – Načtení tiketu

Spusť příkaz:

```bash
az boards work-item show --id <ID> --expand all -o json 2>&1 | node -e "
const c=[];
process.stdin.on('data',d=>c.push(d));
process.stdin.on('end',()=>{
  const raw=c.join('');
  let d;
  try { d=JSON.parse(raw); } catch(e){ console.log('PARSE_ERROR: '+raw.slice(0,200)); return; }
  if(d.error||d.message){ console.log('API_ERROR: '+(d.message||JSON.stringify(d))); return; }
  const f=d.fields||{};
  const strip=h=>(h||'').replace(/<[^>]+>/g,' ').replace(/&nbsp;/g,' ').replace(/&lt;/g,'<').replace(/&gt;/g,'>').replace(/&amp;/g,'&').replace(/\s+/g,' ').trim();
  const person=p=>p?p.displayName+' <'+p.uniqueName+'>':'';
  console.log(JSON.stringify({
    id: f['System.Id'],
    type: f['System.WorkItemType'],
    title: f['System.Title'],
    state: f['System.State'],
    priority: f['Microsoft.VSTS.Common.Priority'],
    tags: f['System.Tags']||'',
    createdBy: person(f['System.CreatedBy']),
    assignedTo: person(f['System.AssignedTo']),
    areaPath: f['System.AreaPath'],
    iterationPath: f['System.IterationPath'],
    description: strip(f['System.Description']),
    reproSteps: strip(f['Microsoft.VSTS.TCM.ReproSteps']),
    acceptanceCriteria: strip(f['Microsoft.VSTS.Common.AcceptanceCriteria']),
    relations: (d.relations||[]).map(r=>({rel:r.rel,name:r.attributes&&r.attributes.name,url:r.url}))
  }, null, 2));
});
"
```

Pokud příkaz vrátí `API_ERROR` nebo `PARSE_ERROR`, oznám chybu uživateli a zastav se.

Po úspěšném načtení informuj uživatele:

> „Tiket #[ID] — [Title] byl načten ([Type], stav: [State])."

---

## Krok 3 – Analýza obsahu tiketu

Před zahájením otázek projdi načtená data a urči, která pole jsou **prázdná, vágní nebo chybí**:

| Oblast | Co kontroluji |
|--------|--------------|
| Kontext a motivace | Proč to děláme? Co problém způsobuje? Kdo to potřebuje? |
| Business pravidla | Jsou v popisu explicitní pravidla / podmínky / výjimky? |
| Scénáře použití | Je popsáno, jak to bude uživatel používat krok za krokem? |
| Akceptační kritéria | Jsou konkrétní, ověřitelná kritéria? |
| Datový kontext | Jaká data / entity / pole jsou dotčena? |
| Přesahy | Dotýká se to jiných systémů nebo procesů? |
| Out-of-scope | Je explicitně řečeno, co řešení nezahrnuje? |
| Otevřené otázky | Jsou věci, na které tiket nedává odpověď? |

Otázky pokládej **postupně, ne najednou** — jedno téma = jedna otázka. Otázky kladni jen na oblasti, kde tiketu skutečně chybí potřebný kontext. Pokud je tiket dostatečně detailní, přeskoč do Kroku 4 bez zbytečného dotazování.

Začni první chybějící oblastí. Příklady formulací:

- **Kontext:** „V tiketu není popsáno, proč tento požadavek vznikl. Můžete stručně popsat business situaci nebo problém, který to má řešit?"
- **Business pravidla:** „Jsou k tomuto požadavku nějaká specifická business pravidla nebo podmínky? Například výjimky, limity, různé chování pro různé typy uživatelů nebo dokladů?"
- **Scénáře:** „Jak bude uživatel tuto funkci v praxi používat? Popište jeden typický scénář krok za krokem."
- **Akceptační kritéria:** „Podle čeho poznáme, že je implementace správná? Co musí vývojář ověřit?"
- **Datový kontext:** „Jaká data nebo entity jsou dotčena? Například: objednávka, zákazník, sklad, cenová skupina..."
- **Přesahy:** „Dotkne se tato změna i jiných systémů nebo procesů mimo [systém z tiketu]?"
- **Out-of-scope:** „Je něco, co by se mohlo zdát součástí požadavku, ale explicitně do řešení nepatří?"
- **Otevřené otázky:** „Jsou věci, o kterých zatím nevíte, nebo kde čekáte rozhodnutí před zahájením implementace?"

Pokud uživatel na otázku neví odpověď, zapiš „neuvedeno" a pokračuj na další oblast.

---

## Krok 4 – Sestavení dokumentu

Po sběru doplňujících informací sestav business dokumentaci. Uveď ji slovy:

> „Tady je business dokumentace připravená pro vývojový tým:"

Pak dokumentaci zobraz jako formátovaný Markdown preview (pro kontrolu) a zeptej se:

> „Vypadá to správně? Chceš něco doplnit nebo upravit?"

Po potvrzení přejdi ke Kroku 5.

---

## Krok 5 – Uložení jako soubor

Sestav HTML soubor podle šablony níže a ulož ho pomocí nástroje Write.

**Název souboru:**
- Vzor: `BIZ_<ID>_<nazev_bez_diakritiky>_<datum>.html`
- Příklad: tiket #71234 „TOM Servis: tisk etikety při výdeji" → `BIZ_71234_TOM_Servis_tisk_etikety_pri_vydeji_2026-04-29.html`
- Diakritika: á→a, č→c, ď→d, é→e, ě→e, í→i, ň→n, ó→o, ř→r, š→s, ť→t, ú→u, ů→u, ý→y, ž→z. Mezery a dvojtečky → podtržítko. Ostatní speciální znaky vynech.
- Ulož do složky `dokumentace/` v kořeni repozitáře (`c:\Users\kajer\Git\mtf-anal\dokumentace\`). Pokud uživatel zadá jinou cestu, respektuj ji.
- Zkontroluj pomocí Glob, zda soubor se stejným názvem existuje. Pokud ano, použij suffix `_v2`, `_v3` atd.

**HTML šablona:**

```html
<!DOCTYPE html>
<html lang="cs">
<head>
  <meta charset="UTF-8">
  <title>BIZ #[ID] — [Title]</title>
  <style>
    body { font-family: Calibri, Arial, sans-serif; font-size: 11pt; margin: 2cm; color: #000; }
    h1 { font-size: 16pt; border-bottom: 2px solid #003366; padding-bottom: 6px; color: #003366; }
    h2 { font-size: 13pt; border-bottom: 1px solid #666; margin-top: 28px; color: #003366; }
    h3 { font-size: 11pt; margin-top: 16px; margin-bottom: 4px; }
    table { border-collapse: collapse; width: 100%; margin-bottom: 12px; }
    td { padding: 5px 8px; vertical-align: top; border: 1px solid #ccc; }
    td:first-child { font-weight: bold; width: 230px; background: #f5f5f5; }
    ul, ol { margin: 4px 0 8px 20px; }
    li { margin-bottom: 3px; }
    .label { font-weight: bold; }
    .missing { color: #c00; font-style: italic; }
    .note { background: #fff8e1; border-left: 3px solid #f9a825; padding: 6px 10px; margin: 8px 0; }
    hr { border: none; border-top: 1px solid #ccc; margin: 24px 0; }
    .badge { display: inline-block; padding: 2px 8px; border-radius: 3px; font-size: 10pt; font-weight: bold; }
    .badge-bug { background: #fce4ec; color: #c62828; }
    .badge-story { background: #e8f5e9; color: #2e7d32; }
    .badge-feature { background: #e3f2fd; color: #1565c0; }
  </style>
</head>
<body>

<h1>BUSINESS DOKUMENTACE — #[ID]</h1>

<table>
  <tr><td>ADO tiket</td><td>#[ID]</td></tr>
  <tr><td>Název</td><td>[Title]</td></tr>
  <tr><td>Typ</td><td>[Work Item Type]</td></tr>
  <tr><td>Stav</td><td>[State]</td></tr>
  <tr><td>Priorita</td><td>[Priority]</td></tr>
  <tr><td>Oblast</td><td>[Area Path]</td></tr>
  <tr><td>Iterace</td><td>[Iteration Path]</td></tr>
  <tr><td>Přiřazen</td><td>[Assigned To, nebo „nepřiřazen"]</td></tr>
  <tr><td>Vytvořil</td><td>[Created By]</td></tr>
  <tr><td>Datum dokumentace</td><td>[dnešní datum]</td></tr>
  <tr><td>Zpracoval analytik</td><td>[jméno analytika]</td></tr>
</table>

<hr>

<h2>1. Kontext a motivace</h2>
<p>[Proč požadavek vznikl — business situace, problém nebo příležitost. Co se děje bez této funkce / opravy? Kdo to potřebuje a proč?]</p>

<hr>

<h2>2. Popis požadavku</h2>
<p>[Přesný popis toho, co má být implementováno nebo opraveno. Vychází z pole Description / Repro Steps tiketu, doplněno o kontext z analytického rozhovoru.]</p>

<!-- jen pro Bug -->
<h3>Kroky k reprodukci</h3>
<ol>
  <li>[krok 1]</li>
  <li>[krok 2]</li>
</ol>
<p><span class="label">Aktuální chování:</span> [co se dnes stane]</p>
<p><span class="label">Očekávané chování:</span> [co má nastat po opravě]</p>
<!-- konec Bug sekce -->

<!-- jen pro User Story / Feature -->
<h3>User story</h3>
<p><em>Jako [role] chci [co], abych [proč].</em></p>
<!-- konec User Story sekce -->

<hr>

<h2>3. Business pravidla a omezení</h2>
<ul>
  <li>[pravidlo / podmínka / výjimka]</li>
</ul>
<!-- pokud žádná: <p class="missing">Žádná explicitní business pravidla nebyla identifikována.</p> -->

<hr>

<h2>4. Scénáře použití</h2>

<h3>Scénář 1 — [název scénáře]</h3>
<ol>
  <li>[krok]</li>
</ol>

<!-- další scénáře dle potřeby -->

<hr>

<h2>5. Akceptační kritéria</h2>
<ul>
  <li>[kritérium — konkrétní, ověřitelné]</li>
</ul>

<hr>

<h2>6. Datový a procesní kontext</h2>
<p>[Jaká data, entity nebo doklady jsou dotčeny. Jaké procesy nebo kroky workflow jsou ovlivněny. Například: objednávka, zákazník, cenová skupina, sklad, iterace skladu...]</p>

<hr>

<h2>7. Přesahy do jiných systémů a procesů</h2>
<ul>
  <li>[systém / proces — popis vlivu]</li>
</ul>
<!-- pokud žádné: <p class="missing">Žádné přesahy nebyly identifikovány.</p> -->

<hr>

<h2>8. Mimo rozsah řešení (out-of-scope)</h2>
<ul>
  <li>[co explicitně není součástí tohoto tiketu]</li>
</ul>
<!-- pokud neurčeno: <p class="missing">Explicitní out-of-scope nebyl definován.</p> -->

<hr>

<h2>9. Otevřené otázky</h2>
<table>
  <tr>
    <td style="width:40%; font-weight:bold; background:#f5f5f5;">Otázka</td>
    <td style="font-weight:bold; background:#f5f5f5;">Vlastník / termín odpovědi</td>
  </tr>
  <tr><td>[otázka]</td><td>[kdo / do kdy]</td></tr>
</table>
<!-- pokud žádné: <p>Žádné otevřené otázky.</p> -->

<hr>

<h2>10. Doporučení k implementaci</h2>
<p>[Věcná doporučení analytika pro vývojový tým — na co si dát pozor, jaký přístup zvolit, jak ověřit. Nezahrnuje technické detaily implementace.]</p>
<!-- pokud žádná: vynech tuto sekci celou -->

</body>
</html>
```

Po uložení informuj uživatele:

> „Business dokumentace uložena jako: `[název souboru]` — soubor lze přímo otevřít ve Wordu."

Zeptej se: „Chcete ještě něco doplnit nebo upravit?"

---

## Důležité zásady

- Sekce **Kroky k reprodukci / Aktuální chování / Očekávané chování** zařaď pouze pro typ **Bug**.
- Sekci **User story** zařaď pouze pro typ **User Story** nebo **Feature**.
- Sekce s prázdným obsahem nevynechávej — použij fallback `<p class="missing">...</p>` jak je uvedeno v šabloně, aby vývojář věděl, že oblast nebyla pokryta.
- Sekci **Doporučení k implementaci** vynech celou, pokud analytik žádná doporučení nemá.
- Neupravuj věcný obsah tiketu — rozšiřuj ho, nepřepisuj.
- Pokud uživatel nechce soubor uložit, zobraz finální HTML ke zkopírování.
- Do uloženého HTML souboru nezapisuj HTML komentáře (`<!-- ... -->`).
- Jméno analytika odvoď z kontextu konverzace. Pokud není známo, zeptej se jednou: „Jak se jmenuje analytik, který dokumentaci zpracoval?"
