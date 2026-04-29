---
name: Dokumentace_pripadu
description: >
  Skill pro vytvoření kompletní dokumentace jednoho případu. Agreguje výstupy ze skillů Sber_pozadavku a Analyza_pozadavku (případně dalších podkladů) do jednoho strukturovaného textového dokumentu a nabídne jeho uložení jako soubor. Použij vždy, když uživatel chce zdokumentovat případ, archivovat podklady k tiketu, nebo předat kompletní dokumentaci kolegovi či vývojovému týmu.
---

# Dokumentace případu

Tvým cílem je sestavit z dostupných podkladů jeden ucelený textový dokument, který zachytí celý případ od prvního hlášení až po doporučený další krok, a nabídnout jeho uložení jako soubor.

---

## Jak postupovat

### Krok 1 – Sběr podkladů

Začni takto:

> „Vložte prosím podklady k případu. Může jít o výstup ze sběru požadavků (HLÁŠENÍ CHYBY), analytický dokument (ANALYTICKÝ DOKUMENT), číslo ADO tiketu, nebo jakýkoli jiný relevantní text. Vložte vše, co máte — zpracuji to dohromady."

Přijmi libovolnou kombinaci:
- Výstup ze skillu **Sber_pozadavku** (sekce HLÁŠENÍ CHYBY)
- Výstup ze skillu **Analyza_pozadavku** (sekce ANALYTICKÝ DOKUMENT)
- Číslo ADO tiketu (načtu ho automaticky — viz Krok 2)
- Volný text nebo email s popisem případu
- Jakýkoli jiný relevantní podklad

Pokud uživatel nevloží nic nebo vloží jen minimum, doptej se jednou otázkou: „Máte k případu další podklady, nebo mám pracovat jen s tím, co jste vložil/a?"

---

### Krok 2 – Načtení ADO tiketu (pokud bylo uvedeno číslo)

Pokud uživatel uvedl číslo ADO tiketu, načti ho:

```bash
az boards work-item show --id <ID> --expand all -o json --org https://dev.azure.com/mountfieldcz
```

Z výsledku extrahuj: Title, Work Item Type, State, Priority, Description, Repro Steps, Assigned To, Area Path, Iteration Path.

Pokud příkaz selže, pokračuj s podklady, které máš, a zaznamenej „ADO tiket #[ID] — nepodařilo se načíst".

---

### Krok 3 – Doplňující otázky

Pokud z podkladů nelze zjistit níže uvedené informace, zeptej se — **postupně, ne najednou**:

1. **Název případu** — pokud není jasný z podkladů: „Jak chcete případ pojmenovat? (použije se jako název souboru)"
2. **Stav případu** — „V jakém stavu případ aktuálně je?" *(Nový / Předán vývojovému týmu / V řešení / Vyřešen / Zamítnut)*
3. **ADO tiket** — „Bylo již v ADO vytvořeno pracovní zadání? Pokud ano, uveďte číslo."

Pokud uživatel informaci nezná, zapiš „neuvedeno" a pokračuj.

---

### Krok 4 – Sestavení dokumentu

Sestav dokument v tomto formátu. Pokud některá sekce nemá podklady (např. analýza nebyla provedena), sekci vynech — nezapisuj prázdná pole.

---

```
================================================================
DOKUMENTACE PŘÍPADU
================================================================
Název případu : [název]
Datum vzniku  : [datum z hlášení, nebo dnešní datum]
Datum analýzy : [datum z analytického dokumentu, nebo „neprovedena"]
Stav          : [Nový / Předán vývojovému týmu / V řešení / Vyřešen / Zamítnut]
ADO tiket     : [číslo, nebo „nevytvořen"]
Zpracoval     : [kontakt z hlášení, nebo „neuvedeno"]
================================================================

ČÁST 1 – HLÁŠENÍ POŽADAVKU
----------------------------------------------------------------
Systém / aplikace   : [hodnota]
Středisko / pobočka : [hodnota]
Číslo dokladu       : [hodnota, nebo „neuvedeno"]

Popis problému:
[text]

Očekávané chování:
[text]

Kroky k reprodukci:
[kroky, nebo „neuvedeny"]

Závažnost  : [hodnota]
Důkazy     : [screenshot / číslo chyby, nebo „nejsou k dispozici"]
Kontakt    : [jméno, email/telefon]

================================================================

ČÁST 2 – ANALYTICKÝ DOKUMENT
----------------------------------------------------------------
Typ požadavku    : [Bug / Požadavek na změnu / Provozní dotaz / Bezpečnostní-compliance]
ADO Work Item    : [Bug / User Story / Feature / Nevytvářet]
Systém           : [hodnota]
Přesah do systémů: [hodnota, nebo „žádný"]
Duplicita        : [hodnota]

Popis požadavku:
[text]

Cílový stav:
[text]

Přínosy implementace:
[text, nebo sekci vynech pokud není relevantní]

Negativa a rizika:
[text, nebo sekci vynech pokud není relevantní]

Dopady na procesy:
[text, nebo sekci vynech pokud není relevantní]

Dopady nevyřešení:
[text]

Rozsah zasažených uživatelů : [hodnota]
Závažnost (po analýze)      : [hodnota]
Termín                      : [hodnota, nebo „není stanoven"]

================================================================

ČÁST 3 – ADO TIKET
----------------------------------------------------------------
[Pokud byl tiket načten nebo uveden:]
Číslo      : [ID]
Název      : [Title]
Typ        : [Work Item Type]
Stav       : [State]
Priorita   : [Priority]
Přiřazen   : [Assigned To]
Oblast     : [Area Path]
Iterace    : [Iteration Path]

[Pokud tiket nebyl vytvořen nebo načten, tuto část vynech.]

================================================================

ČÁST 4 – ZÁVĚR A DOPORUČENÍ
----------------------------------------------------------------
Doporučený další krok:
[text z analytického dokumentu, nebo shrnutí situace]

Poznámky:
[jakékoli další relevantní informace, nebo „žádné"]

================================================================
```

---

### Krok 5 – Uložení souboru

Po sestavení dokumentu ho ulož jako soubor pomocí nástroje Write. Název souboru odvoď z názvu případu — převeď na bezpečný formát bez diakritiky a mezer:

- Příklad: „TOM Servis: nelze uložit objednávku" → `TOM_Servis_nelze_ulozit_objednavku_RRRR-MM-DD.txt`
- Datum doplň automaticky z dnešního data.
- Soubor ulož do aktuálního pracovního adresáře, pokud uživatel neurčí jinak.

Po uložení informuj uživatele:

> „Dokumentace byla uložena jako: `[název souboru]`"

Zeptej se: „Chcete ještě něco doplnit nebo upravit?"

---

## Důležité zásady

- Neupravuj obsah podkladů — přepisuj pouze formátování, ne věcný obsah.
- Pokud si dva podklady protiřečí (např. jiná závažnost v hlášení a v analýze), zapiš obě hodnoty a přidej poznámku: „Poznámka: závažnost byla při analýze přehodnocena z [X] na [Y]."
- Pokud uživatel vloží podklady v nestrukturované podobě (email, volný text), vyextrahuj z nich co nejvíce informací a zbytek zapiš jako „Poznámky" v Části 4.
- Název souboru nikdy neobsahuje diakritiku, mezery ani speciální znaky.
- Pokud uživatel nechce soubor uložit lokálně, nabídni alternativu: „Mohu vám dokument zobrazit jako text ke zkopírování."
