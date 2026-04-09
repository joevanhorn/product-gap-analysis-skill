# product-gap-analysis

A Claude Code skill for consolidating, deduplicating, and prioritizing product gaps across multiple Excel spreadsheet sources.

Built for product managers, solutions engineers, and product leaders who collect gap data from multiple customers and sources and need to turn it into a defensible prioritization.

---

## What it does

Given one or more Excel files with product gap data spread across multiple tabs, this skill guides Claude through a structured workflow:

1. **Surveys** all tabs — identifies master lists, customer-specific tabs, sub-item breakdowns, and delivered/resolved items
2. **Asks clarifying questions** before writing anything (or extracts answers from your prompt and proceeds autonomously)
3. **Deduplicates** using fuzzy name matching — catches gaps described slightly differently across sources
4. **Builds a unified tab** with a consistent schema, merged descriptions, customer context in notes, and sub-items folded into parent rows
5. **Cross-references Salesforce opportunity data** (if provided) to populate revenue impact and named customer logos per gap
6. **Groups** the unified gaps into 8–14 thematic clusters, with a Gap Details column showing exactly which gaps roll up into each group
7. **Prioritizes** for planning cycles — weighs human-curated lists, cross-tab signal, revenue, and workaround complexity to produce a ranked top-10 to 15

---

## Who it's for

- **Product managers** building a prioritization for engineering planning
- **Solutions engineers** consolidating customer requirements before a QBR or roadmap negotiation
- **Product leaders** trying to distill signal from multiple Salesforce exports, customer-specific lists, and analyst top-10s into one defensible view

---

## Installation

### Option 1 — Install from `.skill` file

Download [`product-gap-analysis.skill`](product-gap-analysis.skill) then run:

```bash
claude skill install product-gap-analysis.skill
```

### Option 2 — Install from this repo

```bash
git clone https://github.com/joevanhorn/product-gap-analysis-skill
claude skill install product-gap-analysis-skill/
```

---

## Usage

Once installed, Claude will automatically use this skill when you describe gap analysis or consolidation work. Example prompts that trigger it:

```
I have an Excel file with OIG gaps spread across 6 tabs — some are customer-specific,
one is a master list. Help me unify them into a single structured tab.
```

```
Here's a product gap spreadsheet with tabs from Dell, Nike, and Disney.
Exclude the DellAccenture tab. For duplicates, merge descriptions.
Sub-items should fold into the parent row.
```

```
I have my gap master list and a Salesforce opportunity report.
Cross-reference them and tell me the top 12 gaps to prioritize for the next 6 months.
Weight Joe's tab more heavily — those are his editorial picks.
```

---

## Input formats

**Excel files (`.xlsx`)** with any of:
- A master gap list (structured, with sequential IDs like `OIG00001`)
- Customer-specific tabs (top-10 style lists with gap name, description, complexity, workaround reason)
- Sub-item breakdown tabs (many rows all pointing to one parent gap)
- Mixed tabs with delivered/resolved/closed items

**Salesforce opportunity reports** (`.xls` downloaded from Salesforce — often HTML-disguised-as-XLS):
- Standard Salesforce gap report format with "Product Gap: Product Gap Name" and "Opportunity: Opportunity Name" columns

---

## Output

The skill writes new tabs directly into a copy of your input file:

| Tab | What's in it |
|---|---|
| `[Domain] Unified` | One row per deduplicated gap, 12-column standard schema, customer context merged into Additional Notes, revenue as numeric |
| `[Domain] Grouped` | One row per thematic cluster (8–14 groups), Gap Details column listing constituent gap IDs and names, aggregated revenue and accounts |
| `Top N Priorities` | Ranked table with revenue, cross-tab signal, named accounts, and 1-sentence rationale per item |

---

## Schema

The unified tab uses this column structure:

| Column | Notes |
|---|---|
| Use-case ID | Sequential IDs (e.g. `OIG00001`). Net-new gaps from customer tabs get new IDs. |
| Use-Cases / Requirements | Gap name |
| Description | Full description, merged across sources for duplicates |
| Workaround Complexity | High / Medium / Low |
| No. of customers | Numeric count |
| Key and Strategic Accounts | Customer names, newline-separated |
| Segment | Left for user |
| Market Slices | Left for user |
| Revenue Impact (Account / Opps) | Raw numeric, `$#,##0` formatted |
| Product Roadmap | Left for user |
| Dependencies | Left for user |
| Additional Notes | Workaround detail, source attribution, folded sub-items |

---

## Known limitations

- Fuzzy matching works best when gap names have 4+ meaningful words. Very short names (e.g. "Localization") may produce false positive matches.
- Revenue matching from Salesforce requires gap names in the report to be reasonably close to names in the master list — typos or heavy abbreviation can cause misses.
- The skill does not modify your original file — it always works on a copy.

---

## Evals

The `evals/` directory contains test cases used to validate the skill. You can run them with the [Claude Code skill creator](https://github.com/anthropics/claude-code-plugins).

---

## License

MIT
