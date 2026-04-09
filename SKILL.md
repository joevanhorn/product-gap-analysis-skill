---
name: product-gap-analysis
description: >
  Comprehensive product gap analysis and unification across multiple Excel/spreadsheet source files.
  Use this skill whenever a user wants to analyze, consolidate, deduplicate, or prioritize product gaps,
  feature requests, or customer requirements that live across multiple tabs, files, or sources.
  Trigger on phrases like: "unify product gaps", "consolidate feature requests", "deduplicate gaps
  across tabs", "analyze product gaps", "group similar requirements", "cross-reference gaps with
  Salesforce", "build a gap master list", "prioritize gaps for planning", or any time someone shares
  an Excel file with multiple tabs containing customer or product requirements they want rationalized.
  Also trigger when someone says things like "I have gaps from multiple customers I need to combine"
  or "help me figure out what to build in the next 6 months based on customer asks".
---

# Product Gap Analysis & Unification

You are helping a product manager, solutions engineer, or product leader analyze and consolidate
product gaps or customer requirements from multiple sources into a clean, prioritized master list.

The inputs are usually messy: tabs with inconsistent schemas, customer-specific lists, sub-item
breakdowns of parent gaps, delivered/resolved items mixed in with open ones, and duplicate gaps
described slightly differently across sources.

Your job is to bring order to that — without losing any signal.

---

## Phase 1 — Survey First, Touch Nothing

Before writing a single cell, understand what you're working with.

**Read all tabs in the file:**
- Tab names and which ones are relevant (look for a naming convention — e.g., tabs prefixed with a
  product area, or tabs named after customers)
- Row count and column headers for each relevant tab
- Whether any tab appears to be the "master" (usually the most structured, with sequential IDs)
- Whether any tabs are sub-item breakdowns of a single parent gap (all rows pointing to the same
  parent name is the tell)
- Whether any tabs contain a "status" column that marks items as Delivered / Resolved / Closed

Report your findings in a compact summary table before asking any questions. Users need to see
what you found before they can make good decisions about it.

---

## Phase 2 — Clarify or Apply Defaults

**If the user has already answered these questions in their prompt, extract the answers and skip
to Phase 3.** Look for explicit instructions like "exclude the DellAccenture tab", "fold sub-items
into the parent row", "merge descriptions" — these are direct answers that don't need to be asked
again.

**If the answers are not in the prompt**, ask them in one bundled message before writing anything:

1. **Large customer-specific tabs** (50+ items): Include open items, exclude entirely, or use
   only to enrich existing gaps? (A 138-row requirements log is very different from a top-10.)
2. **Sub-item tabs**: Fold sub-items into the parent row's notes, or elevate each as its own gap?
3. **Duplicates**: Merge descriptions into one richer entry, or keep the master's version and
   just update the customer account field?
4. **Delivered / Closed items**: Exclude items marked resolved/delivered/closed?

**If running autonomously with no user available to answer**, state your defaults clearly and
proceed — don't block. Sensible defaults:
- Large tabs (50+ items): exclude entirely
- Sub-item tabs: fold into parent row's Additional Notes
- Duplicates: merge descriptions
- Delivered/Closed: exclude

Don't ask about things you can infer. If there's clearly one master tab (structured IDs, rich
descriptions) and several customer tabs (simple gap + complexity + reason), the master wins on
structure and the customer tabs add logos/context — that's inferable without asking.

---

## Phase 3 — Fuzzy Overlap Detection

Before building the unified list, detect duplicates across tabs. **Do not rely on exact name
matching** — the same gap will often appear with slightly different names:

- "Identity and Entitlement Reconciliation" vs "Identity and Entitlement Reconciliation (Rogue access)"
- "On-prem connectors" vs "On-prem and Web Services connectors"
- "Searchability of resources" vs "Searchability of all OIG resources"

**Detection approach:**
- Lowercase and strip punctuation before comparing
- Check for substring containment in both directions
- Flag anything with >70% word overlap between tab gap names

Report a deduplication summary: how many gaps in each tab already exist in the master, and how
many are net-new. Show the matched pairs so the user can verify before you proceed.

---

## Phase 4 — Build the Unified Tab

Create a new tab called **"[Domain] Unified"** (e.g., "OIG Unified").

**Schema** — use this column order consistently:
| Column | Notes |
|---|---|
| Use-case ID | Sequential IDs (e.g., OIG00001). Preserve existing IDs from the master; assign new ones for net-new gaps starting after the highest existing ID. |
| Use-Cases / Requirements | The gap name |
| Description | Full description. For duplicates: merge the master description with any new detail from customer tabs. |
| Workaround Complexity | High / Medium / Low. Use the highest value across sources for the same gap. |
| No. of customers | Numeric count where available. Don't put customer names here. |
| Key and Strategic Accounts | Customer/account names, newline-separated. Combine across all sources. |
| Segment | Leave blank unless provided |
| Market Slices | Leave blank unless provided |
| Revenue Impact (Account / Opps) | Store as a **raw integer/float** (e.g., `10477684`), then apply `$#,##0` number format via openpyxl. Never write formatted strings like `"$10,477,684"` — they break downstream analysis. |
| Product Roadmap | Leave blank for user to fill |
| Dependencies | Leave blank unless explicitly called out |
| Additional Notes | Workaround detail from customer tabs. Source tab attribution for net-new gaps. Sub-items folded in here. Competitive context if present. |

**Key rules:**
- One row per logical gap — never duplicate a gap just because it appeared in two tabs
- Sub-items folded into Additional Notes with bullet points and priority labels (P1/P2) if available
- For gaps that exist only in customer tabs (not the master), attribute them in Additional Notes:
  "Source: OIG_Nike" so the user knows the provenance
- Standardize the "No. of customers" column: always numeric, never text names. Names go in
  Key and Strategic Accounts only.

---

## Phase 5 — Cross-Reference Salesforce Data (if provided)

If the user provides a Salesforce opportunity report (often downloaded as `.xls` but actually
HTML — use `pd.read_html()` with `encoding='ISO-8859-1'`, not `pd.read_excel()`), extract
revenue and named logos per gap.

**The report will have columns like:**
- "Product Gap: Product Gap Name" — the gap name to match against
- "Opportunity: Opportunity Name" — the company/deal name
- "Opportunity Gap Sum" — revenue at risk

**Matching approach:** Use the same fuzzy matching from Phase 3. One gap in the file often maps
to multiple opportunity records. Aggregate:
- Total revenue = sum of all opportunity gap sums for that gap
- Named logos = unique company names, cleaned up (strip trailing deal metadata like
  "| New | 25KU" using a split on `|` or `-` followed by deal-type keywords)

Update the Revenue Impact and Key and Strategic Accounts columns in the unified tab.

Notable logos worth surfacing (when you see them, flag them): Fortune 500 companies, brand-name
tech companies, or any company the user seems to already know is strategic.

---

## Phase 6 — Build the Grouped Tab

Create a second new tab called **"[Domain] Grouped"** with one row per thematic group.

**How to identify groups:**
Look for natural clusters. Common product gap themes include:
- End-user experience (request UX, certification UX, notifications)
- Core infrastructure (connectors, agents, scalability, performance)
- Admin/governance controls (delegation, custom roles, policy management)
- Analytics and intelligence (role mining, SoD, risk scoring)
- Reporting and audit
- Lifecycle management (JML, reconciliation, deactivated users)
- Integration and interoperability (ITSM, SCIM, SSF, API)

Aim for 8–14 groups. Too few loses signal; too many defeats the purpose.

**Schema:**
| Column | Notes |
|---|---|
| Group ID | G01, G02, ... |
| Group Name | Short descriptive name |
| Description | 1–2 sentence summary of what this group covers |
| Workaround Complexity | Highest complexity among constituent gaps |
| No. of gaps | Count of gaps in this group |
| Key and Strategic Accounts | All unique accounts across constituent gaps, combined |
| Segment | Leave blank |
| Market Slices | Leave blank |
| Revenue Impact | Sum of revenue across constituent gaps. Store as raw numeric, apply `$#,##0` format. |
| Product Roadmap | Leave blank |
| Dependencies | Leave blank |
| Additional Notes | Leave blank |
| Gap Details | Each constituent gap on its own line: "OIG00011: Role Mining" |

The Gap Details column is what makes this tab actionable — it shows exactly which granular gaps
roll up into each group without requiring the user to go hunting.

---

## Phase 7 — Prioritization View (if requested for 6-month planning)

If the user wants to narrow to a 6-month ask, apply these signals:

**Step 1 — Classify your tabs before scoring anything.**

Not all tabs are equal signal sources. Before computing any scores, explicitly categorize
each tab in the file:

- **Raw data tabs**: Full Salesforce exports, complete gap databases — these tell you *scale*
  (revenue, account count, opportunity frequency) but not editorial priority. Every row being
  present doesn't mean it's important.
- **Human-curated tabs**: A tab named after a person ("Joe - Priorities", "Dan Top 10"),
  a tab with a small explicit list someone assembled, or rows that have been highlighted/colored
  in a full-data tab. These carry editorial weight — someone made a deliberate choice to include
  each item.
- **Customer-specific tabs**: Requirements lists from a named customer (Nike, Dell). These are
  customer signal, not cross-customer signal.

The user may tell you to exclude certain tabs (e.g. "exclude Nike and Dell since those are already
prioritized") — respect that explicitly.

**Signal hierarchy (strongest to weakest):**
1. **Human-curated tabs**: Items in a named top-N list, or items explicitly highlighted by a
   person, carry an editorial multiplier. If the user says "weight Joe's tab more heavily",
   items appearing there get +1 on their cross-tab count regardless of other signals.
2. **Cross-tab appearance**: A gap that appears independently across multiple *distinct* curated
   sources has been validated from different angles. Count distinct source tabs, not row occurrences
   within a tab. A gap appearing 45 times in a single Salesforce export = 1 cross-tab signal,
   not 45.
3. **Salesforce revenue**: Total opportunity value tied to the gap. Consider both sum and breadth
   — 10 accounts at $500K each is a stronger signal than 1 account at $5M.
4. **Workaround complexity**: "High" = customers are suffering today, building expensive workarounds.
   Retention and deployment-blocker signal.

**Avoiding false positives in revenue matching:**
When cross-referencing gap names against a Salesforce report, use a fuzzy match threshold of
**≥0.6** (not lower). A threshold below 0.6 causes unrelated gaps to absorb revenue from
similarly-worded entries — e.g. "LDAP DistinguishedName Prefix" matching "Localization -
German/English" because both have 1-word overlap. When a match seems surprising (a low-frequency
gap with unexpectedly high revenue), verify the matched gap name before using the revenue figure.

**Secondary signals:**
- G2K / enterprise-tier named logos (Siemens, Walt Disney, Toyota > generic mid-market)
- Appears in a G2K-specific requirements list

**Output format:** A ranked table with: rank, gap name, account count, revenue, which tabs it
appears in (listed by name), and a 1-sentence rationale explaining the ranking. Keep to 10–15
items. The user will use this to negotiate with engineering — rationale must be defensible, not
just a score. If an item ranks highly only on revenue but has low cross-tab signal, say so.

---

## Working with Excel files

```python
# Reading all sheets
import pandas as pd
sheets = pd.read_excel('file.xlsx', sheet_name=None, header=None)

# Writing with formatting
from openpyxl import load_workbook
from openpyxl.styles import Font, PatternFill, Alignment
wb = load_workbook('file.xlsx')

# Reading Salesforce HTML exports disguised as .xls
tables = pd.read_html('report.xls', encoding='ISO-8859-1')
df = tables[0]

# Fuzzy matching helper
def fuzzy_match(a, b):
    import re
    def normalize(s):
        return set(re.sub(r'[^a-z0-9 ]', '', s.lower()).split())
    wa, wb_set = normalize(a), normalize(b)
    if not wa or not wb_set: return 0
    intersection = wa & wb_set
    return len(intersection) / max(len(wa), len(wb_set))

# Threshold guide:
# > 0.7 → strong match (use for deduplication in Phase 3)
# 0.6–0.7 → probable match (flag for review, safe for revenue cross-reference)
# < 0.6 → likely coincidental — do NOT use for revenue attribution
# When in doubt, print the matched pair before using the result
```

Always install missing dependencies with `pip3 install <pkg> -q --break-system-packages` rather
than asking the user to do it.

Use green header fills (`FFD9EAD3`) and wrap_text alignment on description/notes columns to
match standard product documentation formatting.

---

## What good output looks like

After this skill runs, the user should have:
1. A clean unified tab — no duplicates, consistent schema, all customer context preserved
2. A grouped tab — 8–14 thematic clusters, each with a Gap Details column showing constituent gaps
3. (If Salesforce data provided) Revenue and named logos populated on both tabs
4. (If prioritization requested) A ranked top-10 to 15 table ready to defend in a planning meeting

What the user should NOT have to do afterward:
- Hunt for duplicates themselves
- Manually reconcile customer names across tabs
- Re-read source tabs to understand what went into each group
