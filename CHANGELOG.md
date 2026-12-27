# Changelog

Versions match `.claude-plugin/plugin.json`, which is what the marketplace serves.
This file starts at 0.5.1; earlier versions predate it.

## 0.10.1 — 2026-12-27

Requires an Onfire MCP server whose `detect_warm_intros` takes
`target_company_linkedin_urls`.

### Fixed

- **Warm-path count.** `weekly-territory-plan` counts warm paths for up to 10
  accounts in one call, through `target_company_linkedin_urls`. It used the
  removed `target_company_linkedin_url`, which the server now rejects.
- **Warm-path wording.** A shared company can now be one where the person still
  holds a side role, such as a board seat, so the plan never says the two people
  worked together.

## 0.10.0 — 2026-11-10

Requires an Onfire MCP server whose company context takes sections
(`company_context_sections` on `account_research`, `sections` on
`online_company_context`).

### Added

- **Company context sections.** `account-research` picks only the sections the
  report needs: `brief` and `deals` for a full report, `incidents` when the
  tenant sells security, safety, compliance or risk products, `sites` when it
  sells into physical operations. It keeps the same list on every re-call.
- **Deals, incidents and sites.** The company card gets a compact Recent
  corporate events list (deal type, role, counterparty, status, value and dates;
  incident type, authority, location, penalty and status; site event, location,
  headcount and effective date), each item dated and cited. Rumored deals always
  read "reported, unconfirmed". Dated items that bear on the tenant's product
  are Why-Now sources; regulator and court records cite as "public record".
- **Related companies and empty checks.** `related_entities` render under their
  own name in the company card, never as the account's news. `checks_not_found`
  reads "not found in the sources checked", never as a clean record.
- **Section coverage.** The chat message that delivers the report says which
  sections came back, from `section_status` and `section_reasons`; the report
  itself stays silent about gaps.
- **Email openers.** `outreach-sequence-email-composer` asks for `brief` and
  `deals` (plus `sites` or `incidents` when they fit the tenant), uses dated deal
  and site events as triggers, and never opens on a rumored deal.

## 0.9.2 — 2026-11-10

Requires an Onfire MCP server that returns the `company_context` block and the `online_company_context` tool.

### Added

- **Company context in account research.** `account-research` reads the new
  `company_context` block (live, cited public-web context: summary, ownership, stated
  priorities, dated recent developments, leadership changes, qualification flags and
  why-now hooks). Summary and ownership go in the company card for every company;
  qualification flags open Why-Now as `hi` alerts; dated developments and hooks are
  Why-Now sources cited as "company announcement" or "industry news"; priorities and
  evergreen angles are use-case talking points, never Why-Now. SEC filers keep the 10-K
  as the primary strategy source and get what happened after the latest filing.
- **Opener triggers.** `outreach-sequence-email-composer` uses dated developments and
  why-now hooks as preferred hooks, and stops for the user when a qualification flag
  (acquired, rebranded, competitor, regulatory warning, shut down) is present.

### Changed

- **Polling.** While `company_context` is `still_running`, `account-research`
  re-calls `account_research` with the same arguments (it resumes both async jobs);
  it polls `ai_prospecting` directly only once company context is terminal.
- **Checklist.** New checks require a date and source on every company-context item,
  no evergreen angle in Why-Now, and flags first. The report never says how company
  context was gathered.

## 0.9.1 — 2026-11-03

Clears the automated-check warnings on the plugin directory submission
(FDE-410).

### Fixed

- **`community-join-signals` frontmatter was not valid YAML.** The description
  was an unquoted scalar containing `: `, so a strict parser rejected it and
  the directory scan could not list the skill (`INVENTORY_GAPS`). It is now a
  `>-` block.
- **Two descriptions were over the 1,024 character spec limit.**
  `sales-engagement-platforms-utils` (1,132) and `weekly-territory-plan`
  (1,028) are trimmed to fit.
- **`compatibility` was a mapping in `hiring-signals` and `title-movement`.**
  The spec wants a plain string; both now say they need the Onfire MCP.
- **Contributor guidance told skills to name environment variables for
  secrets.** `SECURITY.md` and the PR template now say the opposite, in line
  with the directory's credential rule: no credential read from the user's
  machine; a needed value comes through `userConfig`. Likely trigger for the
  "Uses a credential from the user's machine" hold.

### Added

- **`scripts/check_skill_policy.py` checks every SKILL.md frontmatter**: it
  must parse as YAML, `name` must match the folder, `description` must be
  1,024 characters or fewer, and `compatibility` must be a string. CI installs
  PyYAML for it; locally the check is skipped when PyYAML is missing.
- **The same script guards the bundled connector.** It fails when `.mcp.json`
  goes missing, stops declaring `onfire` at `https://mcp.onfire.ai/v1/mcp`, or
  gains `headers`, `env` or any other key that could forward a local
  credential.

## 0.9.0 — 2026-10-26

The MCP stopped shipping a rendering contract in its responses and renamed the
reverse-email tool, both to clear findings from Anthropic's MCP Directory
review. These skills follow.

### Changed

- **`deanonymize-emails` is now `search-contact-by-email`.** The tool it drives
  was renamed `search_contact_by_email` and restricted to business domains:
  personal mailboxes are declined before the lookup, never resolved and never
  charged for, and come back in a `skipped` block. The skill reports them as
  out of scope rather than as unidentified people, counts only business
  addresses toward the consent threshold, and sends up to 500 per call instead
  of 25.
- **`account-research` owns its rendering contract.** `account_research` no
  longer returns `render_spec`, so the section order, hard rules, page setup
  and pre-delivery checklist come from the skill, and the seven use-case
  palette entries — which had no fallback anywhere — are now in
  `references/report-structure.md`. The response still carries
  `follow_up_tools`.

### Fixed

- **The pasteable report CSS failed the skill's own gate.** Its comments
  carried the vendor name and em dashes, both of which Step 3 greps
  `report.html` for and rejects.
- **`telemetry={intent: …}` removed from nine tool-call examples** in
  `account-research`, `competitor-report` and `office-segmentation`. The MCP
  dropped the field from every tool but `ask_onfire`, where it is optional; the
  `office-segmentation` example also nested it inside `query={…}`, which the
  query validator rejects.

## 0.8.2 — 2026-10-15

- Update skills for recent MCP changes.

## 0.8.1 — 2026-10-05

### Fixed

- **Renewal and adoption recipes.** `account-research`, `weekly-territory-plan` and
  `airgap-opportunity` queried the `product_adoption` and `tender` entities, which the
  MCP folded into `renewal_signal`. Adoption rows are now `signal_type=product_adoption`,
  tender rows are `signal_source=tenders`, and the buyer is `company_name` /
  `company_linkedin_url`.

## 0.8.0 — 2026-09-30

Five skills now route to the champion-move and website-visitor tools, and several
skills stop handing an agent fields and arguments the MCP rejects.

### Added

- **First-party signal tools.** `weekly-territory-plan`, `outreach-sequence-email-composer`,
  `account-research`, `airgap-opportunity` and `community-message-search` list
  `detect_ex_champion_moves` and `detect_website_visitors`, since `query_intent_signals`
  returns neither champion moves nor website visits.

### Fixed

- **Field names.** Company-entity queries select `company_name`, not `name`, and contact
  queries select `location_name`, not `location`.
- **`insight_filter` OR.** A list value in one `insight_filter` ORs. Five places said it
  didn't.
- **Tool arguments.** Dropped `query_intent_signals(tenant_id=)`,
  `query_datasets(dataset_id=)` and `query_datasets(persist_as_dataset=)`, none of which
  the tools take.

## 0.7.0 — 2026-09-28

The sales engagement tools were renamed, and the reference they need is now published.

### Added

- **`sales-engagement-platforms-utils`.** Per-provider reference for reading a connected
  sales engagement platform — path form, query and pagination grammar, resource-name
  translation and failure triage for Outreach, Salesloft, Gong Engage and Reply.io. The
  MCP's own guide carries only what it needs to dispatch a call; a vendor's payload
  format lives here.

### Fixed

- **Renamed tools.** `sep_read` / `sep_write` became `sales_engagement_read` /
  `sales_engagement_write` in the MCP. Four skills still handed an agent the old names,
  which stop resolving at that deploy.

## 0.6.1 — 2026-09-28

### Added

- **Privacy policy link.** `privacyPolicyUrl` in `plugin.json`, required for a plugin
  that connects to a remote MCP server.

## 0.6.0 — 2026-09-27

Plugin directory readiness.

### Added

- **Bundled connector.** `.mcp.json` declares the Onfire MCP connector, so installing
  the plugin adds the tools its skills call.
- **Directory icon.** `.claude-plugin/icon.svg`.
- **README setup and disclosure.** How to connect, and what the plugin runs and sends.

### Fixed

- **Credential false positive.** The directory validator read the verb "pass" as the
  `pass` password manager. Skill prose now says send / give / supply, and
  `check_skill_policy.py` keeps it that way.
- **Skill frontmatter.** Four descriptions contained an unquoted `: `, so their
  frontmatter did not parse and the skills loaded without a description. Now folded
  scalars; text unchanged.

## 0.5.1 — 2026-08-12

Security and privacy hardening. Closes every code-level finding from a customer's
static security, privacy and compliance review of `2338e01`.

### Fixed

- **Weekly territory plan artifact.** `glance` and `mail.b` were the only fields
  reaching the page unrendered. The data contract already limited them to `<b>` and
  `<br>`; nothing enforced it, and the agent authors them from CRM notes and community
  messages. Added `escRich()` — escape everything, re-admit those two tags only.
- **Artifact CSP.** Added a Content-Security-Policy meta. Blocks remotely loaded
  scripts and image beacons. Deliberately no `default-src`, so the cowork bridge's
  host-defined transport keeps working.
- **MCP tool resolution.** `resolveTool` no longer scans the ambient tool list for a
  name ending in the expected short name. Short names are guessable, so any other
  connected server could register `<anything>__contact_data_enrichment` and receive a
  rep's prospect list. Exact substituted identifier only; fails closed.
- **Spreadsheet formula injection.** `csvCell` neutralises formula introducers, scoped
  so revealed phone numbers are not disfigured. The workbook builder forces
  `data_type = "s"` — openpyxl otherwise types a leading `=` as a live formula.
- **Workbook hyperlinks.** LinkedIn cells accept `http(s)` only; anything carrying its
  own scheme renders as plain text.
- **Workbook paths.** `add_week` rejects a non-`.xlsx` or non-file path instead of
  silently appending a rep's week to an unrelated workbook.
- **Diagnostic logging.** Three sites logged raw tool responses — emails, phones,
  profile ids — into the browser console. They now log field names and a status.
- **Dependency installs.** Three skills installed unpinned packages into the user's
  interpreter with the system-package override. Now a throwaway venv at an exact
  version (`openpyxl==3.1.5`, `weasyprint==69.0`).
- **Competitor report fonts.** Remote Google Fonts removed; every recipient who opened
  a brief was disclosing that to a third party. System stacks via `--font-sans` /
  `--font-serif`.
- **Public-repo hygiene.** Internal warehouse identifiers removed from a skill doc.
- **PII scanner false positives.** The gitleaks allowlist worked by enumerating the fake
  values already in the tree, so it failed the next author by construction: `+14155551234`
  was rejected while `+15551234567` passed, for no reason a contributor could infer. It
  now exempts *reserved ranges* instead of specific strings — RFC 2606/6761 domains, the
  555 phone space, `example-` LinkedIn handles. Same detection, no guesswork. A failure
  now also prints the conventions instead of a bare list of redacted fingerprints.

### Added

- `.github/workflows/security.yml` — gitleaks over full history, skill-policy checks,
  and the workbook tests, on every PR and every push to `main`. The gitleaks rules and
  pre-commit config already existed but ran nowhere: the hooks are opt-in per clone and
  `--no-verify` walks past them.
- `scripts/check_skill_policy.py` — 10 rules, one per pattern this release removed,
  with a `policy-ok` escape hatch for docs that show the wrong way on purpose.
- `scripts/check_pii_allowlist.py` — 28 vectors asserting the gitleaks allowlist in both
  directions: synthetic placeholders stay exempt, out-of-range values stay caught. Runs
  in CI before the repo scan, because an untested allowlist makes the scan meaningless
  either way. The boundary vectors are the point — a reserved word as a *subdomain* must
  not exempt the real domain under it, and `examplary-` is not `example-`. Every
  must-be-caught vector is assembled at runtime from NANP-invalid number ranges and
  non-existent TLDs, so the file contains no matchable literal, belongs to nobody, and
  needs no exclusion from the scanner.
- `tests/test_pg_plan_builder.py` — 13 tests asserting the property (zero formula
  elements in a saved workbook) rather than the implementation.
- `LICENSE` — proprietary, with an explicit grant to install and use. The repo was
  public with no grant at all.
- `README.md`, and `SECURITY.md` updated to describe the CI gate.
