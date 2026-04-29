# mtf-anal

Pracovní prostor **TOM byznys analytiků**. Není to kódový projekt — neobsahuje aplikaci, nic se zde nebuildí ani netestuje. Repo drží **analytické nástroje** (Claude skills, šablony, prompty) používané při triage a dolaďování ticketů v Azure DevOps (Bug, User Story, Feature) předtím, než je převezme dev tým TOMu.

## Co tu najdeš

```
.claude/skills/
  ticket-validator/SKILL.md   ← validace Bug / User Story podle HD šablony
CLAUDE.md                     ← instrukce pro Claude Code (jak s repem pracovat)
```

## K čemu to je

Cílový uživatel je analytik, který v Claude Code potřebuje:

- **zvalidovat ticket** od HD před tím, než půjde dál do vývoje,
- **napsat nový User Story / Bug**, který projde validací napoprvé,
- **přepracovat odmítnutý ticket** podle konkrétního seznamu chybějících bodů,
- **ověřit duplicitu nebo doménový kontext** v TOM Knowledge Base.

## Jak to použít

Otevři repo v Claude Code (`claude` v této složce) a řekni např.:

- *"Zvaliduj ticket 68467"* — spustí `ticket-validator` a vrátí PASS/REJECT s rozpadem na jednotlivé kontroly.
- *"Naformuluj User Story pro …"* — Claude použije checklist jako kostru, abys nemusel/a hádat, co tam má být.
- *"Je tohle duplicita?"* — Claude prohledá TOM KB a ADO a nahlásí podobné tickety.

Detaily validačních pravidel (11 kontrol pro Bug, 13 pro User Story, eskalace na Jakuba Mráčka u Priority 1–2) jsou v `.claude/skills/ticket-validator/SKILL.md`.

## Předpoklady

- **Claude Code** nainstalovaný a přihlášený.
- **`az` CLI** s nastavenou ADO organizací `mountfieldcz` (Claude Code volá `az boards work-item show`).
- Přístup k projektu **MTF_IT_Produkty** v Azure DevOps (tam žijí pracovní položky).
- Volitelně: lokální **TOM Knowledge Base** v `/home/jakub/nogit/tom-kb` pro doménové dotazy (viz `CLAUDE.md`).

## Příspěvky

Nové analytické skilly přidávej jako `.claude/skills/<jméno>/SKILL.md` — Claude Code je tak najde automaticky. Drž se stejné struktury jako `ticket-validator` (frontmatter s `name`/`description`/`triggers`, kroky `Step 1…N`, výstupní formát).
