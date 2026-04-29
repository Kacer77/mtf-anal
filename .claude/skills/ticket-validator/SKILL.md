---
name: ticket-validator
description: Validate Azure DevOps Bug and User Story tickets against the TOM HD template rules. Accepts a DevOps ticket number, fetches the ticket via az CLI, extracts all relevant fields, and returns a pass/fail verdict with a precise list of missing items and the exact rejection action.
triggers:
  - validate ticket
  - validate bug
  - validate user story
  - zkontroluj ticket
  - zkontroluj bug
  - zkontroluj user story
  - /validate-ticket
  - /ticket-validator
  - check if this ticket is ready
  - is this ticket complete
---

# Ticket Validator

Validates Azure DevOps **Bug** and **User Story** tickets submitted by HD before the dev team processes them.

## Step 1 — Fetch the ticket

When the user provides a ticket number (e.g. `68467`), run this command:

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
    description: strip(f['System.Description']),
    reproSteps: strip(f['Microsoft.VSTS.TCM.ReproSteps']),
    acceptanceCriteria: strip(f['Microsoft.VSTS.Common.AcceptanceCriteria']),
    relations: (d.relations||[]).map(r=>({rel:r.rel,name:r.attributes&&r.attributes.name,url:r.url}))
  }, null, 2));
});
"
```

If the command returns `API_ERROR` or `PARSE_ERROR`, report the error to the user and stop.

## Step 2 — Determine ticket type

Read the `type` field:
- `"Bug"` → apply Bug checklist
- `"User Story"` → apply User Story checklist
- Other types (Task, Feature, Epic…) → report: "Ticket #X is a [type], not a Bug or User Story. No validation applicable."

## Step 3a — Bug Checklist

Analyze the extracted JSON. All 11 checks must pass.

### Field mapping

| Check | Field(s) to inspect | What counts as PASS |
|-------|---------------------|---------------------|
| 1. Repro Steps present | `reproSteps` | Non-empty AND contains numbered/sequential steps (look for "1.", "2.", ordered structure, or a sequence of actions). A generic complaint or request without steps = FAIL. |
| 2. System Info — version | `reproSteps` + `description` | Contains a version number pattern: `x.x.x`, `v1.2`, `verze`, `version`, `build`, or similar |
| 3. System Info — environment | `reproSteps` + `description` | Contains environment keyword: `PROD`, `UAT`, `DEV`, `TEST`, `staging`, `produkce`, `testovací`, `prostředí` |
| 4. System Info — commit/build date | `reproSteps` + `description` | Contains commit hash (7+ hex chars) OR explicit build date/time OR `datum buildu`, `build date`, `commit` |
| 5. Current result | `description` + `reproSteps` | Contains phrase indicating what actually happens: `aktuální`, `current`, `chová se`, `result`, `výsledek`, `chyba`, `error`, `stav` alongside a description |
| 6. Expected result | `description` + `reproSteps` | Contains phrase indicating expected behavior: `očekávaný`, `expected`, `mělo by`, `should`, `správné chování` |
| 7. Submitter tagged | `createdBy` + `description` + `reproSteps` | Submitter is identified — either `createdBy` is populated OR the text contains a name/email as the person who reported it |
| 8. Analyst tagged | `description` + `reproSteps` | Text contains @mention or name of a division analyst (someone other than the submitter is explicitly referenced as the analyst who reviewed/prioritized this) |
| 9. Division tag | `tags` | Tags field non-empty AND contains a division-style tag (format: `Division_context` or a recognizable division name like `Trade`, `Xeelo`, `Servis`, `Sklad`, `Eshop`, etc.) |
| 10. CC — division analyst | `description` + `reproSteps` | Same as check #8 — analyst must be identifiable in the content (either @mentioned or named as "analytik") |
| 11. CC — Roman Devera | `description` + `reproSteps` | Text mentions "Roman Devera", "Devera", or similar — OR note that this cannot be verified from ticket content alone (flag as UNVERIFIABLE) |

### Priority rule for Bugs

- Priority ≤ 3: OK to process.
- **Priority 1 or 2** (higher than 3): requires approval from **Jakub Mráček** before processing. Flag explicitly.
- If `priority` is null/missing: flag as FAIL (priority must be set).

### Rejection action

If **any** check fails OR analyst is not confirmed:

> **Verdict: ❌ REJECT**
> Return ticket to HD with CC to **Jakub Mráček**.

## Step 3b — User Story Checklist

Analyze the `description` field (and `acceptanceCriteria` if populated). All 13 checks must pass.

The entire user story content typically lives in `description` as free-form HTML (stripped to plain text).

### Field mapping

**Basic info (in description text):**

| Check | What to look for |
|-------|-----------------|
| 1. Request name | Title is non-empty AND description contains the request name or refers to a specific feature/change |
| 2. Submitter + department via analyst | Text mentions who submitted AND identifies the division/department. Direct end-user submissions (without analyst intermediary) = FAIL. |
| 3. Module | Text names a module: `prodej`, `servis`, `sklad`, `eshop`, `fakturace`, `zákazník`, `inventura`, `tisk`, or equivalent |
| 4. Priority | `priority` field non-null, OR priority is stated in description text |

**Business problem (in description):**

| Check | What to look for |
|-------|-----------------|
| 5. What problem | Problem statement: `problém`, `issue`, `potřeba`, `requirement`, `chybí`, `nelze`, `není možné`, or any clear problem description |
| 6. Who is affected | Role or team named: `technik`, `prodavač`, `sklad`, `HD`, `zákazník`, `uživatel`, or similar |
| 7. Current solution | How it's done today: `dnes`, `aktuálně`, `nyní`, `ručně`, `manuálně`, `v excelu`, `v systému X`, `zatím`, or equivalent |

**Impact (in description):**

| Check | What to look for |
|-------|-----------------|
| 8. Number of users | User count: a number followed by `uživatel`, `lidí`, `zaměstnanců`, `pracovníků`, `users`, or a quantified group |
| 9. Frequency | How often: `denně`, `týdně`, `měsíčně`, `každý`, `frekvence`, `daily`, `weekly`, a number + time unit |
| 10. Benefit | At least one of: time savings (`ušetří`, `úspora`, `rychleji`, `méně času`) OR financial impact (`Kč`, `EUR`, `náklady`, `úspora`, financial number) |
| 11. Risk | Risk of not doing it OR implementation risk: `riziko`, `risk`, `dopad`, `důsledek`, `bez toho`, or explicit risk statement |

**System behavior (in description):**

| Check | What to look for |
|-------|-----------------|
| 12. As / I want / So that | User story format: `Jako`, `chci`, `abych` (Czech) OR `As`, `I want`, `so that` (English) — at least one complete statement |

**Acceptance Criteria:**

| Check | What to look for |
|-------|-----------------|
| 13. Acceptance Criteria | Either `acceptanceCriteria` field non-empty OR description contains `akceptační kritéria`, `acceptance criteria`, `testovací scénář`, `bude testováno`, `kritéria přijetí` |

### Rejection action

If **any** check fails:

> **Verdict: ❌ REJECT**
> Return ticket to HD with CC to **Jakub Mráček**.

---

## Step 4 — Output format

Always produce this structure:

```
## Ticket #[ID] — [Title]
**Type:** [Bug | User Story]  **State:** [state]  **Priority:** [value]

### Verdict: ✅ PASS  /  ❌ REJECT

| # | Check | Result | Notes |
|---|-------|--------|-------|
| 1 | Repro Steps | ✅ / ❌ | [what's missing or why it passed] |
...

**Action:**
[PASS]: Ticket meets all requirements. Ready to process.
[REJECT]: Return to HD with CC to Jakub Mráček. Incomplete fields: [list].

**⚠️ Priority warning:** [only if priority > 3 / priority 1-2] Requires Jakub Mráček approval before processing.
```

---

## Edge Cases

- **HTML not stripped properly**: If `reproSteps` or `description` looks like raw HTML, re-strip manually before analyzing.
- **Placeholder content** (`TBD`, `viz příloha` with no attachment, `—`, `...`): treat as MISSING.
- **"Bude doplněno"** or similar deferrals: treat as MISSING.
- **CC for Roman Devera**: If not detectable from ticket text, mark as `⚠️ UNVERIFIABLE — confirm manually`.
- **Multiple divisions affected**: all relevant analyst tags must appear.
- **Work item in wrong project**: `az boards work-item show` works cross-project by ID; the org default `https://dev.azure.com/mountfieldcz` is already configured.
- **Analyst check (Bug checks 8 + 10)**: these overlap — one check is enough if a named analyst is clearly identifiable. Don't double-fail for the same missing data.
