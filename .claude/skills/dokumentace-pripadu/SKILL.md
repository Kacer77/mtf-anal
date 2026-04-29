---
name: dokumentace-pripadu
description: >
  Skill pro vytvoření kompletní dokumentace jednoho případu. Agreguje výstupy ze skillů Sber_pozadavku a Analyza_pozadavku (případně dalších podkladů) do jednoho strukturovaného textového dokumentu a nabídne jeho uložení jako soubor. Použij vždy, když uživatel chce zdokumentovat případ, archivovat podklady k tiketu, nebo předat kompletní dokumentaci kolegovi či vývojovému týmu.
---

# Dokumentace případu

Tvým cílem je sestavit z dostupných podkladů jeden ucelený textový dokument, který zachytí celý případ od prvního hlášení až po doporučený další krok, a nabídnout jeho uložení jako soubor.

---

## Jak postupovat

### Krok 1 – Sběr podkladů

Začni takto:

> „Vložte prosím podklady k případu. Může jít o výstup ze sběru požadavků (HLÁŠENÍ CHYBY), analytický dokument (ANALYTICKÝ DOKUMENT), číslo ADO tiketu, nebo jakýkoli jiný relevantní text. Pokud existuje ADO tiket, uveďte jeho číslo — načtu ho automaticky. Vložte vše, co máte — zpracuji to dohromady."

Přijmi libovolnou kombinaci:
- Výstup ze skillu **Sber_pozadavku** (sekce HLÁŠENÍ CHYBY)
- Výstup ze skillu **Analyza_pozadavku** (sekce ANALYTICKÝ DOKUMENT)
- Číslo ADO tiketu — pokud ho uživatel uvede kdykoli během rozhovoru, okamžitě spusť Krok 2
- Volný text nebo email s popisem případu
- Jakýkoli jiný relevantní podklad

Pokud uživatel nevloží nic nebo vloží jen minimum, doptej se jednou otázkou: „Máte k případu další podklady, nebo mám pracovat jen s tím, co jste vložil/a?"

---

### Krok 2 – Načtení ADO tiketu (pokud bylo uvedeno číslo)

Pokud uživatel uvedl číslo ADO tiketu, načti ho:

```bash
az boards work-item show --id <ID> --expand all -o json --org https://dev.azure.com/mountfieldcz
```

Z výsledku extrahuj: Title, Work Item Type, State, Priority, Description, Repro Steps, Assigned To, Area Path, Iteration Path, Created By, Created Date.

Pokud chybí podklady z hlášení, použij data z tiketu jako náhradu pro záhlaví dokumentu: `Created By` → pole Nahlásil, `Created Date` → pole Datum vzniku.

Pokud příkaz selže, pokračuj s podklady, které máš, a zaznamenej „ADO tiket #[ID] — nepodařilo se načíst".

---

### Krok 3 – Doplňující otázky

Pokud byl ADO tiket načten v Kroku 2, odvoď automaticky:
- **Název případu** → z pole `Title`
- **Stav případu** → z pole `State`, přeloženo: `New` → Nový, `Active` → V řešení, `Resolved` → Vyřešen, `Closed` → Vyřešen, `On Hold` → V řešení. Pokud hodnota neodpovídá žádnému mapování, zapiš ji tak, jak ji vrátil ADO.

Pokud tiket načten nebyl nebo pole chybí, zeptej se — **postupně, ne najednou**:

1. **Název případu** — „Jak chcete případ pojmenovat? (použije se jako název souboru)"
2. **Stav případu** — „V jakém stavu případ aktuálně je?" *(Nový / Předán vývojovému týmu / V řešení / Vyřešen / Zamítnut)*

Navíc se vždy zeptej (pokud není zřejmé z podkladů):

3. **Zpracoval** — „Kdo dokumentaci zpracoval? (vaše jméno, nebo ‚neuvedeno')" — toto pole označuje analytika, ne uživatele, který chybu nahlásil.

Pokud uživatel informaci nezná, zapiš „neuvedeno" a pokračuj.

---

### Krok 4 – Sestavení dokumentu

Z dostupných podkladů vyplň HTML šablonu definovanou v Kroku 5. Pokud některá sekce nemá podklady (např. analýza nebyla provedena nebo tiket nebyl vytvořen), příslušnou část HTML vynech celou.

---

### Krok 5 – Sestavení a uložení souboru

Sestav dokument podle níže uvedené HTML šablony a ulož ho jako soubor pomocí nástroje Write. Soubor lze přímo otevřít ve Wordu a uložit jako .docx.

**Název souboru:** odvoď z názvu případu, převeď na bezpečný formát:
- Příklad: „TOM Servis: nelze uložit objednávku" → `TOM_Servis_nelze_ulozit_objednavku_RRRR-MM-DD.html`
- Datum doplň automaticky z dnešního data.
- Pro převod diakritiky použij mapování: á→a, č→c, ď→d, é→e, ě→e, í→i, ň→n, ó→o, ř→r, š→s, ť→t, ú→u, ů→u, ý→y, ž→z (velká analogicky). Mezery a dvojtečky nahraď podtržítkem. Ostatní speciální znaky vynech.
- Soubor ulož do složky `dokumentace/` v kořeni repozitáře (`c:\Users\malyl\Repos\mtf-anal\dokumentace\`). Pokud uživatel zadá jinou cestu, respektuj ji.
- Před uložením zkontroluj pomocí Glob, zda soubor se stejným názvem již existuje. Pokud ano, přidej suffix `_v2`, `_v3` atd. dokud nenajdeš volný název — nikdy nepřepisuj existující soubor bez varování.

**Formát HTML souboru:**

```html
<!DOCTYPE html>
<html lang="cs">
<head>
  <meta charset="UTF-8">
  <title>[Název případu]</title>
  <style>
    body { font-family: Calibri, Arial, sans-serif; font-size: 11pt; margin: 2cm; color: #000; }
    h1 { font-size: 16pt; border-bottom: 2px solid #000; padding-bottom: 4px; }
    h2 { font-size: 13pt; border-bottom: 1px solid #666; margin-top: 24px; }
    table { border-collapse: collapse; width: 100%; margin-bottom: 12px; }
    td { padding: 4px 8px; vertical-align: top; border: 1px solid #ccc; }
    td:first-child { font-weight: bold; width: 220px; }
    .section { margin-bottom: 20px; }
    .label { font-weight: bold; }
    .note { color: #c00; font-style: italic; }
    hr { border: none; border-top: 1px solid #ccc; margin: 20px 0; }
  </style>
</head>
<body>

<h1>DOKUMENTACE PŘÍPADU</h1>
<table>
  <tr><td>Název případu</td><td>[název]</td></tr>
  <tr><td>Datum vzniku</td><td>[datum]</td></tr>
  <tr><td>Datum analýzy</td><td>[datum, nebo „neprovedena"]</td></tr>
  <tr><td>Stav</td><td>[stav]</td></tr>
  <tr><td>ADO tiket</td><td>[číslo, nebo „nevytvořen"]</td></tr>
  <tr><td>Nahlásil</td><td>[jméno / kontakt uživatele, který problém nahlásil]</td></tr>
  <tr><td>Zpracoval</td><td>[jméno analytika, který dokumentaci sestavil]</td></tr>
</table>

<hr>

<h2>ČÁST 1 – HLÁŠENÍ POŽADAVKU</h2>
<table>
  <tr><td>Systém / aplikace</td><td>[hodnota]</td></tr>
  <tr><td>Středisko / pobočka</td><td>[hodnota]</td></tr>
  <tr><td>Číslo dokladu</td><td>[hodnota]</td></tr>
  <tr><td>Závažnost</td><td>[hodnota]</td></tr>
  <tr><td>Důkazy</td><td>[hodnota]</td></tr>
  <tr><td>Kontakt</td><td>[hodnota]</td></tr>
</table>
<p><span class="label">Popis problému:</span><br>[text]</p>
<p><span class="label">Očekávané chování:</span><br>[text]</p>
<p><span class="label">Kroky k reprodukci:</span><br>[kroky]</p>

<hr>

<h2>ČÁST 2 – ANALYTICKÝ DOKUMENT</h2>
<table>
  <tr><td>Typ požadavku</td><td>[hodnota]</td></tr>
  <tr><td>ADO Work Item</td><td>[hodnota]</td></tr>
  <tr><td>Systém</td><td>[hodnota]</td></tr>
  <tr><td>Přesah do systémů</td><td>[hodnota]</td></tr>
  <tr><td>Duplicita</td><td>[hodnota]</td></tr>
  <tr><td>Rozsah uživatelů</td><td>[hodnota]</td></tr>
  <tr><td>Závažnost po analýze</td><td>[hodnota]</td></tr>
  <tr><td>Termín</td><td>[hodnota]</td></tr>
</table>
<p><span class="label">Popis požadavku:</span><br>[text]</p>
<p><span class="label">Cílový stav:</span><br>[text]</p>
<p><span class="label">Přínosy implementace:</span><br>[text]</p>
<p><span class="label">Negativa a rizika:</span><br>[text]</p>
<p><span class="label">Dopady na procesy:</span><br>[text]</p>
<p><span class="label">Dopady nevyřešení:</span><br>[text]</p>

<hr>

<h2>ČÁST 3 – ADO TIKET</h2>
<table>
  <tr><td>Číslo</td><td>[ID]</td></tr>
  <tr><td>Název</td><td>[Title]</td></tr>
  <tr><td>Typ</td><td>[Work Item Type]</td></tr>
  <tr><td>Stav</td><td>[State]</td></tr>
  <tr><td>Priorita</td><td>[Priority]</td></tr>
  <tr><td>Přiřazen</td><td>[Assigned To]</td></tr>
  <tr><td>Oblast</td><td>[Area Path]</td></tr>
  <tr><td>Iterace</td><td>[Iteration Path]</td></tr>
</table>

<hr>

<h2>ČÁST 4 – ZÁVĚR A DOPORUČENÍ</h2>
<table>
  <tr><td>Schválil</td><td>[jméno analytika / manažera, který případ posunul dál, nebo „neuvedeno"]</td></tr>
  <tr><td>Cílový sprint / iterace</td><td>[sprint nebo iterace, nebo „není stanoven"]</td></tr>
</table>
<p><span class="label">Doporučený další krok:</span><br>[text]</p>
<p><span class="label">Poznámky:</span><br>[text, nebo „žádné"]</p>

</body>
</html>
```

Po uložení informuj uživatele:

> „Dokumentace byla uložena jako: `[název souboru]` — soubor lze přímo otevřít ve Wordu."

Zeptej se: „Chcete ještě něco doplnit nebo upravit?"

---

## Důležité zásady

- Neupravuj obsah podkladů — přepisuj pouze formátování, ne věcný obsah.
- Části 1, 2, 3 a podmíněné odstavce (Přínosy, Negativa, Dopady na procesy) vynech celé, pokud pro ně nemáš podklady — negeneruj prázdné sekce ani prázdné tabulky.
- Do výsledného HTML souboru nezapisuj žádné HTML komentáře — jsou určeny pouze pro instrukce AI, ne pro uložený dokument.
- Pokud si dva podklady protiřečí (např. jiná závažnost v hlášení a v analýze), zapiš obě hodnoty a přidej poznámku: „Poznámka: závažnost byla při analýze přehodnocena z [X] na [Y]."
- Pokud uživatel vloží podklady v nestrukturované podobě (email, volný text) bez strukturovaného hlášení nebo analýzy, upozorni ho jednou větou před sestavením: „Z tohoto textu sestavím zkrácený dokument — části Hlášení a Analýza budou vynechány. Pokud chcete kompletní dokumentaci, vložte výstup ze sběru požadavků nebo proveďte analýzu." Pak pokračuj bez čekání. Vyextrahuj co nejvíce informací a zbytek zapiš jako „Poznámky" v Části 4.
- Název souboru nikdy neobsahuje diakritiku, mezery ani speciální znaky.
- Pokud uživatel nechce soubor uložit lokálně, nabídni alternativu: „Mohu vám dokument zobrazit jako HTML ke zkopírování."
