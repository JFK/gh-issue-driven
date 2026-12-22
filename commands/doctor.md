---
description: Diagnose the gh-issue-driven environment — verifies gh CLI auth, required plugins, git repo, configuration, and cache directory. Mostly read-only; the only mutation is the bounded Copilot setup confirmation cache (see Trust boundary).
arguments:
  - name: input
    description: "Optional: 'verbose' for full output, 'fix' to print 'try this' hints next to failures (never auto-remediates)."
    required: false
---

## Output language

`lang` comes from the effective config (default `"en"` — also when the file is missing or unparseable), read just-in-time here, separately from the step-13 configuration health check (the same pattern as the Copilot setup section's read of `copilot.skip_setup_prompt`). When `lang != "en"`, the diagnostic prose is localized — check descriptions, fail reasons, the text around `try:` hints, and the Copilot review setup section's AskUserQuestion options — while the ✅/⚠️/❌ labels stay the literal emoji. Always English: file paths, environment variable names, command names (`gh`, `git`, `jq`, `python3`), the `try:` commands themselves (e.g. `apt install jq`, `/plugin install ...`), the cache file's JSON content and the state schema field names.

## Trust boundary

This command is **mostly read-only**. It must not modify any file outside its **single permitted file target**:

- `~/.claude/cache/gh-issue-driven/<repo-flat>.copilot-setup.json` — the bounded confirmation cache for the "Copilot review setup" check below. Permitted actions on this single file: **create, refresh (atomic temp + mv), and delete** — and nothing else. The check uses the AskUserQuestion tool to confirm Mode A status; on "Yes" it refreshes the cache, on "No, Mode B" it deletes the cache, on "Skip" it does neither. No other section of doctor writes file content anywhere.

The single permitted file target requires its parent directory `~/.claude/cache/gh-issue-driven/` to exist. doctor may **create that parent directory** via `mkdir -p` as a precondition for the permitted file actions. The cache directory writable check at step 6 below is the canonical place where this `mkdir -p` runs. No other directory creation is permitted anywhere in doctor.

It must not install anything, change git state, or call any non-read-only tool. Print only `set` / `unset` for token-shaped environment variables — never echo their values.

## Steps

Parse `$ARGUMENTS` for the optional flags `verbose` and `fix`.

Run each check in the order below. For each check print one of:
- `✅ <name>` (passed)
- `⚠️  <name>: <reason>` (warning, recommended but not required)
- `❌ <name>: <reason>` (failed, blocks gh-issue-driven from working)
- `ℹ️  <name>: <detail>` (informational — optional enhancement, never blocks or warns)

If `fix` flag is set, append a single `   try: <command>` line beneath each `❌` (and beneath `⚠️` when there's an obvious remediation).

Group checks under three headings: **Required**, **Recommended**, **Informational**.

### Required checks

1. **Inside a git repository**
   ```bash
   git rev-parse --is-inside-work-tree
   ```
   Fail → `not inside a git repo`. fix: `cd into a repository`.

2. **gh CLI installed and authenticated**
   ```bash
   gh --version && gh auth status
   ```
   Fail → `gh missing` or `gh not authenticated`. fix: `gh auth login`.

3. **Current dir resolves to a GitHub repo**
   ```bash
   gh repo view --json nameWithOwner
   ```
   Fail → `not a GitHub repo (or no remote configured)`. fix: `git remote add origin <url>`.

4. **Required PATH dependencies**
   - `git`, `gh`, `jq` must all be on PATH.
   - `python3` is recommended (used by some helper checks).
   For each missing one print a `❌` and `try: apt install <pkg>` / `brew install <pkg>` hint when `fix` is set.

### Copilot review setup (interactive — only when `review.provider` is `copilot` or `both`)

> **Note:** Review is opt-in: `review.provider` defaults to `none`, and the Copilot review loop lives in `/gh-issue-driven:review` (step 5), not in `/gh-issue-driven:ship`. This section therefore **depends on `review.provider`** (read from the effective config as described under "Check logic" below):
>
> - `none` or `code-review` → print one line `ℹ️  Copilot setup: skipped (review.provider=<value> — the Copilot reviewer is not enabled)` and skip the **whole** section: no prompt, no cache write, no gh version check, never a `⚠️` or `❌`.
> - `copilot` or `both` → run the section as written below.

The Copilot review loop in `/gh-issue-driven:review` works in two modes. **One must be true** for the loop to function end-to-end:

- **Mode A — Automatic Copilot code review (recommended)**: a per-repo setting at `https://github.com/<owner>/<repo>/settings/code-review`. When enabled, GitHub auto-requests Copilot's review on PR open AND on every push to the PR. The plugin's `--add-reviewer` call becomes redundant (in the good sense). **Works on any `gh` CLI version.**
- **Mode B — Manual via `gh pr edit --add-reviewer @copilot`**: requires `gh` CLI **>= 2.88.0** (the version that added real Copilot reviewer support per the March 2026 changelog). Earlier `gh` versions silently no-op (exit 0, no error, but the API server-side never queues Copilot — see issue #15).

The plugin **cannot** query Mode A's status via REST or GraphQL (verified 2026-04-09: `GET /repos/{o}/{r}` has no field, `code-review-settings` returns 404, `repository` GraphQL type lacks the field). So this check uses a **bounded confirmation cache** instead of an API probe:

#### How the cache works

Cache file: `~/.claude/cache/gh-issue-driven/<repo-flat>.copilot-setup.json` where `<repo-flat>` is `<owner>-<repo>` (slash → dash, lowercased).

Schema:

```json
{
  "schema_version": 1,
  "repo": "<owner>/<repo>",
  "mode_a_confirmed": true,
  "confirmed_at": "<UTC ISO-8601>",
  "expires_at": "<UTC ISO-8601, confirmed_at + 7 days>"
}
```

The 7-day TTL is a fixed const in this command, not a config knob — re-confirming repo settings every 1-day vs 14-day is not a meaningful user preference, and adding a config key would just expand the surface for nobody. To force a re-prompt, delete the cache file directly.

#### Check logic

Load the effective configuration just-in-time for this section: read `~/.claude/gh-issue-driven-config.json` if it exists and parses cleanly, then deep-merge user values over the built-in defaults documented in `/gh-issue-driven:config`. If the file is absent or unparseable, use the defaults silently — the broader Configuration file health check at step 13 (informational) will surface the parse error separately. The just-in-time load is necessary because this Copilot setup section runs in the Required-checks zone, **before** step 13; the two reads do not conflict because step 13 is informational and never blocks.

From the merged config, read `review.provider` (default `"none"`) first and apply the Note at the top of this section — for `none` / `code-review` print the informational line and skip everything below. Otherwise read `copilot.skip_setup_prompt` (default `false`). If true, print one line `✅ Copilot setup: prompt skipped (copilot.skip_setup_prompt=true)` and skip to the gh version check at the bottom of this section.

Otherwise:

1. Compute `<repo-flat>` from `gh repo view --json nameWithOwner -q .nameWithOwner` (slash → dash, lowercased).
2. Resolve the cache state into one of two paths:

   **Path A — Cache present and fresh** (cache file exists AND current UTC < `expires_at`):
   - Print one line and skip the prompt:
     ```
     ✅ Copilot setup: Mode A confirmed <confirmed_at> (re-check on <expires_at>)
     ```
   - Continue to the gh version check.

   **Path B — Needs prompt** (cache absent OR cache expired):
   - On expired only, print a one-line preamble:
     ```
     ⚠️  Copilot setup: previous Mode A confirmation expired on <expires_at>
     ```
   - On absent (first run for this repo), print the **full** Copilot setup explanation block:
     ```
     ### Copilot code review setup

     The Copilot review loop in /gh-issue-driven:review works in two modes. ONE must be enabled:

       Mode A — Automatic (recommended)
         Repo setting: https://github.com/<owner>/<repo>/settings/code-review
         Toggle: ☑ Automatic Copilot code review
         Result: Copilot reviews every PR automatically on create AND on every push.
         Works on any gh CLI version. No manual reviewer add ever needed.

       Mode B — Manual via gh pr edit --add-reviewer @copilot
         Requires: gh CLI >= 2.88.0
         Earlier gh versions silently no-op (issue #15).
     ```
   - On expired (cache existed), skip the long block and print only:
     ```
     Is "Automatic Copilot code review" still enabled at:
       https://github.com/<owner>/<repo>/settings/code-review
     ```
   - In both expired and absent sub-cases, then use the **AskUserQuestion tool** with the same question and options:
     - Question: "Mode A still enabled?"
     - Options: `["Yes", "No, Mode B (gh CLI)", "Skip — set copilot.skip_setup_prompt=true in config to silence"]`
   - Handle the answer (identical for both sub-cases):
     - **"Yes"** → refresh the cache (atomic temp + mv) with `confirmed_at=now`, `expires_at=now + 7 days`. Continue to the gh version check.
     - **"No, Mode B (gh CLI)"** → delete the cache file (so the next run re-prompts). Fall through to the gh version check, which will hard-fail if `gh < 2.88.0`.
     - **"Skip"** → do not refresh, do not delete. Print a hint that setting `copilot.skip_setup_prompt=true` will silence this prompt permanently. Continue to the gh version check.

3. **gh CLI version check** (always runs after the cache logic resolves). Use the same portable POSIX-awk compare as the "gh CLI version check" at the start of the Copilot loop in `commands/review.md` to keep the two paths in lockstep:

   ```bash
   # Strip a leading "v" so a future "gh version v2.88.0" output still parses cleanly.
   GH_VER=$(gh --version 2>/dev/null | awk 'NR==1 {sub(/^v/,"",$3); print $3}')
   # Portable POSIX awk version compare. `sort -V -C` is GNU-only and silently
   # breaks on macOS/BSD (it would mark every version as "older", which would
   # FALSELY trip the hard-fail "neither mode is available" path below for
   # macOS users on perfectly good gh CLI versions). awk's numeric coercion is
   # POSIX-mandatory and works identically on macOS, Linux, BSD, WSL.
   if [ -n "$GH_VER" ] && awk -v ver="$GH_VER" 'BEGIN {
     sub(/^v/, "", ver);
     split(ver, v, ".");
     # exit 0 = OK (>= 2.88.0), exit 1 = too old.
     # NOTE: this is OPPOSITE polarity to review.md's gh CLI version check
     # (which uses awk-true=older because review.md emits a warning while
     # doctor.md sets a positive flag). Same idiom, different sense.
     if ((v[1]+0) > 2)  exit 0     # major > 2 → newer → OK
     if ((v[1]+0) < 2)  exit 1     # major < 2 → older → not OK
     if ((v[2]+0) >= 88) exit 0    # major == 2, minor >= 88 → OK
     exit 1                        # major == 2, minor < 88 → not OK
   }'; then
     GH_VER_OK=true
   else
     GH_VER_OK=false
   fi
   ```

   Three outcomes:

   - `GH_VER_OK=true` → print `✅ gh CLI: $GH_VER (Mode B available)`.
   - `GH_VER_OK=false` AND **Path A** (Mode A confirmed) → print `⚠️  gh CLI: $GH_VER (older than 2.88.0; Mode B unavailable but Mode A is confirmed, so loop will work)`.
   - `GH_VER_OK=false` AND NOT Path A (Mode A unconfirmed / declined / cache absent) → print `❌ gh CLI: $GH_VER (older than 2.88.0; neither mode is available — the Copilot loop will silently skip)`. **This is the only hard error in the Copilot setup section.** Append a `try:` line if `fix` flag is set:
     ```
        try: enable Mode A at https://github.com/<owner>/<repo>/settings/code-review
             OR upgrade gh: https://cli.github.com/
     ```

### Recommended checks

5. **Default branch detection**
   ```bash
   gh repo view --json defaultBranchRef -q .defaultBranchRef.name
   ```
   Warn if empty.

6. **Cache directory writable** — this is the canonical place where the trust-boundary-permitted `mkdir -p` runs. The cache directory is intrinsic to gh-issue-driven (it holds state files, gate1/gate2 markdowns, and the Copilot setup confirmation cache from the section above), so doctor creates it on first run rather than requiring the user to set it up manually.
   ```bash
   mkdir -p ~/.claude/cache/gh-issue-driven && test -w ~/.claude/cache/gh-issue-driven
   ```
   Fail → `cannot write to ~/.claude/cache/gh-issue-driven`.

#### Plugin Metadata Resolution Procedure

This procedure is called by each plugin check (steps 7-11) to probe presence, read metadata, and verify origin. Run it in the same shell context as the calling step.

**Cache layout**: Claude Code caches a plugin at `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/` — the marketplace directory name is arbitrary and often differs from the plugin name (e.g. `kagura-plugins/claude-c-suite/1.6.0`, `claude-plugins-official/superpowers/7.0.2`). A plugin `<p>` is installed when this probe prints a path (the second glob covers the legacy flat layout `cache/<p>*`):

```bash
ls -d ~/.claude/plugins/cache/*/<p> ~/.claude/plugins/cache/<p>* 2>/dev/null | head -1
```

**Inputs** (supplied by the calling step):
- `PMRP_SKILL` — plugin name `<p>`, used for the probe above, for display, and as the lookup key in `doctor.expected_origins` (e.g. `claude-c-suite`)

`PMRP_OFFICIAL` is derived, not supplied: `true` when the resolved root lies under `claude-plugins-official/`.

**Outputs** (read by the calling step to decide the emoji line):
- `PLUGIN_FOUND` — `true`/`false`
- `PLUGIN_ORIGIN_DISPLAY` — formatted string for the output line
- `PLUGIN_ORIGIN_STATUS` — one of: `official`, `expected`, `unexpected`, `unchecked`, `no-metadata`, `corrupt`, `absent`
- `PLUGIN_VERSION` — version string or `unknown`
- `PMRP_REPO` — raw repository URL or empty string; left in scope for callers that emit verbose `origin=...` lines

**Algorithm**:

```bash
set -euo pipefail

# The block is one if/elif chain (no `return` — it runs inline, not inside a
# function, and must stay valid under `set -e`).
PMRP_REPO=""
PMRP_JSON=""

# Step 1 — Find the plugin root in the cache (marketplace layout first, then
# the legacy flat layout). `|| true` keeps an unmatched glob from tripping set -e.
PMRP_ROOT=$(ls -d ~/.claude/plugins/cache/*/"$PMRP_SKILL" ~/.claude/plugins/cache/"$PMRP_SKILL"* 2>/dev/null | head -1 || true)

# Step 2 — Locate plugin.json candidates under the root. The versions are the
# subdirectories of the plugin directory (<root>/<version>/.claude-plugin/plugin.json).
# Step 3 — Select the newest by VERSION sort (`sort -V`; a lexical sort would
# rank 0.9.0 above 0.17.0).
if [ -n "$PMRP_ROOT" ]; then
  PMRP_JSON=$(find "$PMRP_ROOT" -maxdepth 4 -path '*/.claude-plugin/plugin.json' 2>/dev/null | sort -V | tail -1 || true)
fi

if [ -z "$PMRP_ROOT" ]; then
  PLUGIN_FOUND=false
  PLUGIN_ORIGIN_DISPLAY="(not installed)"
  PLUGIN_ORIGIN_STATUS="absent"
  PLUGIN_VERSION="none"          # caller emits the ⚠️ missing line
elif [ -z "$PMRP_JSON" ]; then
  PLUGIN_FOUND=true
  PLUGIN_ORIGIN_DISPLAY="installed (no plugin.json found)"
  PLUGIN_ORIGIN_STATUS="no-metadata"
  PLUGIN_VERSION="unknown"
elif ! jq empty "$PMRP_JSON" 2>/dev/null; then
  # Step 4 — Parse the JSON. Surface parse errors without aborting.
  PLUGIN_FOUND=true
  PLUGIN_ORIGIN_DISPLAY="installed (plugin.json corrupt)"
  PLUGIN_ORIGIN_STATUS="corrupt"
  PLUGIN_VERSION="unknown"
else
  PLUGIN_FOUND=true
  PMRP_REPO=$(jq -r '.repository // empty' "$PMRP_JSON")
  PMRP_VER=$(jq -r '.version // empty' "$PMRP_JSON")
  PLUGIN_VERSION="${PMRP_VER:-unknown}"

  case "$PMRP_ROOT" in
    */claude-plugins-official/*) PMRP_OFFICIAL=true ;;
    *)                           PMRP_OFFICIAL=false ;;
  esac

  # Step 5 — Classify origin.
  if [ "$PMRP_OFFICIAL" = "true" ]; then
    PLUGIN_ORIGIN_DISPLAY="claude-plugins-official (official)"
    PLUGIN_ORIGIN_STATUS="official"
  elif [ -z "$PMRP_REPO" ]; then
    PLUGIN_ORIGIN_DISPLAY="installed (no repository field in plugin.json)"
    PLUGIN_ORIGIN_STATUS="no-metadata"
  else
    # Look up expected origin from effective config.
    PMRP_EXPECTED=$(jq -r --arg k "$PMRP_SKILL" \
      '.doctor.expected_origins[$k] // empty' <(merged-effective-config-json))

    # Strip https:// for display.
    PMRP_DISPLAY_URL=$(echo "$PMRP_REPO" | sed 's|^https://||')

    if [ -z "$PMRP_EXPECTED" ]; then
      PLUGIN_ORIGIN_DISPLAY="${PMRP_DISPLAY_URL}@v${PLUGIN_VERSION}"
      PLUGIN_ORIGIN_STATUS="unchecked"
    elif [ "$PMRP_REPO" = "$PMRP_EXPECTED" ]; then
      PLUGIN_ORIGIN_DISPLAY="${PMRP_DISPLAY_URL}@v${PLUGIN_VERSION}"
      PLUGIN_ORIGIN_STATUS="expected"
    else
      PMRP_EXP_DISPLAY=$(echo "$PMRP_EXPECTED" | sed 's|^https://||')
      PLUGIN_ORIGIN_DISPLAY="origin mismatch: expected ${PMRP_EXP_DISPLAY}, got ${PMRP_DISPLAY_URL}@v${PLUGIN_VERSION}"
      PLUGIN_ORIGIN_STATUS="unexpected"
    fi
  fi
fi
```

**Output line format** (caller emits after the procedure returns). Uses the same `✅ <name>` / `⚠️  <name>: <reason>` format as all other doctor checks (the list at the top of "Steps"):

| `PLUGIN_ORIGIN_STATUS` | Emoji | Line |
|---|---|---|
| `official`, `expected`, `unchecked` | `✅` | `✅ <PMRP_SKILL>: <PLUGIN_ORIGIN_DISPLAY>` |
| `no-metadata`, `corrupt` | `⚠️` | `⚠️  <PMRP_SKILL>: <PLUGIN_ORIGIN_DISPLAY>` |
| `unexpected` | `⚠️` | `⚠️  <PMRP_SKILL>: <PLUGIN_ORIGIN_DISPLAY>` |
| `absent` | `⚠️` | `⚠️  <PMRP_SKILL>: <degradation message from calling step>` |

When the `verbose` flag is set, also emit a machine-readable line **before** each emoji line:

```
PLUGIN_CHECK skill=<PMRP_SKILL> found=<true|false> status=<PLUGIN_ORIGIN_STATUS> version=<PLUGIN_VERSION> origin=<raw-repository-url-or-empty>
```

CI scripts can parse with `grep '^PLUGIN_CHECK'` and fail on `status=unexpected`.

---

7. **Reviewer plugin: `claude-c-suite`**
   - Probe: the cache probe of the procedure above (`ls -d ~/.claude/plugins/cache/*/claude-c-suite ~/.claude/plugins/cache/claude-c-suite* 2>/dev/null | head -1`), or the `/claude-c-suite:ask` skill being listed among the session's available skills.
   - Run the Plugin Metadata Resolution Procedure with:
     - `PMRP_SKILL=claude-c-suite`
   - If `PLUGIN_FOUND=false`: emit `⚠️  claude-c-suite: not installed — gate1/gate2 will degrade to advisory-only`.
   - Otherwise: emit the status line per the procedure's output format.
   - When `fix` flag is set AND missing, append a 2-line `try:` block:
     ```
        try: /plugin marketplace add JFK/claude-c-suite-plugin
             /plugin install claude-c-suite@claude-c-suite
     ```

8. **Reviewer plugin: `claude-phd-panel`** (optional — no command invokes it by default; useful as a custom `gate2.advisors` entry)
   - Probe via the plugin cache probe.
   - Run the Plugin Metadata Resolution Procedure with:
     - `PMRP_SKILL=claude-phd-panel`
   - If `PLUGIN_FOUND=false`: emit `⚠️  claude-phd-panel: not installed — optional, no default workflow depends on it`.
   - Otherwise: emit the status line per the procedure's output format.
   - When `fix` flag is set AND missing, append a 2-line `try:` block:
     ```
        try: /plugin marketplace add JFK/claude-phd-panel-plugin
             /plugin install claude-phd-panel@claude-phd-panel
     ```

9. **Memory plugin: `kagura-memory`**
   - Probe: the plugin cache probe, or check if the `mcp__kagura-memory__recall` tool is callable.
   - Run the Plugin Metadata Resolution Procedure with:
     - `PMRP_SKILL=kagura-memory`
   - If `PLUGIN_FOUND=false` via the cache probe but the MCP tool is callable: emit `✅ kagura-memory: installed via MCP (cache path not found, origin not verified)`.
   - If both miss: emit `⚠️  kagura-memory: not installed — recall and session-start/summary will be skipped`.
   - Otherwise: emit the status line per the procedure's output format.
   - When `fix` flag is set AND missing, append a 2-line `try:` block:
     ```
        try: /plugin marketplace add kagura-ai/memory-cloud
             /plugin install kagura-memory@kagura-memory-cloud
     ```

10. **Workflow plugin: `feature-dev`** (optional — enhances the implementation phase between `/start` and `/ship`; also provides the `code-reviewer` agent used by `/gh-issue-driven:ship --review=code-reviewer`)
   - Probe via the plugin cache probe (it normally resolves to `~/.claude/plugins/cache/claude-plugins-official/feature-dev`).
   - Run the Plugin Metadata Resolution Procedure with:
     - `PMRP_SKILL=feature-dev`
   - If `PLUGIN_FOUND=false`: emit `⚠️  feature-dev: not installed — guided feature development (/feature-dev:feature-dev) will not be surfaced in /start step 17, and /gh-issue-driven:ship --review=code-reviewer will fall back to the gate2 cascade`.
   - Otherwise: emit the status line per the procedure's output format.
   - When `fix` flag is set AND missing, append:
     ```
        try: /plugin install feature-dev
     ```
     (Available from the Claude Code official marketplace — no marketplace add needed.)

11. **Worktree plugin: `superpowers`** (optional — enhances `/gh-issue-driven:start --worktree`, `--with-plan`, and `--parallel` with smart directory selection, plan generation, and subagent-driven implementation respectively)
   - Probe via the plugin cache probe. `start.md` step 13b uses the **identical probe** (`ls -d ~/.claude/plugins/cache/*/superpowers ~/.claude/plugins/cache/superpowers* 2>/dev/null | head -1`) so the two commands answer "is superpowers installed?" the same way — they MUST NOT drift. When changing the probe here, update `commands/start.md` step 13b in the same commit. Steps 12a (`--with-plan` → `/superpowers:writing-plans`) and 18b (`--parallel` → `/superpowers:subagent-driven-development`) rely on the same plugin; this single probe answers for all three flags.
   - Run the Plugin Metadata Resolution Procedure with:
     - `PMRP_SKILL=superpowers`
   - If `PLUGIN_FOUND=false`: emit ⚠️  `superpowers: not installed — /gh-issue-driven:start --worktree will fall back to direct git worktree add .worktrees/<branch> (still works); --with-plan and --parallel will degrade with a warning and continue without invoking the missing skills`.
   - Otherwise: emit the status line per the procedure's output format.
   - When `fix` flag is set AND missing, append a 2-line `try:` block:
     ```
        try: /plugin marketplace add obra/superpowers-marketplace
             /plugin install superpowers@superpowers-marketplace
     ```

11a. **Review skill: `/code-review`** (only when the effective `review.provider` is `code-review` or `both`; skip silently otherwise)
   - `/gh-issue-driven:review` step 4 invokes `/code-review` for these providers. It is available when a `code-review` skill is listed among the session's available skills (recent Claude Code versions bundle it), or when the plugin cache probe finds it: `ls -d ~/.claude/plugins/cache/*/code-review ~/.claude/plugins/cache/code-review* 2>/dev/null | head -1`.
   - Available → `✅ code-review: available`.
   - Neither → `⚠️  code-review: not available — review.provider=<value> needs it; /gh-issue-driven:review will skip the /code-review portion`.
   - When `fix` flag is set AND missing, append:
     ```
        try: /plugin install code-review
     ```

> Note: the second token in `/plugin install <plugin>@<marketplace>` is the **marketplace name** (the `name` field in the marketplace's `marketplace.json`), NOT the GitHub repository slug. The README's [Install section](../README.md#60-second-quickstart) is the canonical place where the marketplace-name-vs-repo-slug distinction is documented; this `try:` block intentionally mirrors that exact form. If the exact `<plugin>@<marketplace>` syntax differs in your Claude Code version, the marketplace add line is the load-bearing part — you can then use the interactive `/plugin install` UI to pick the plugin from the just-added marketplace.

### Informational checks

12. **Working tree clean**
    ```bash
    test -z "$(git status --porcelain)"
    ```
    Warn if dirty (but `start` would refuse anyway — this is an early heads-up).

13. **Configuration file**
    ```bash
    test -f ~/.claude/gh-issue-driven-config.json && jq empty ~/.claude/gh-issue-driven-config.json
    ```
    - Missing → informational, defaults will be used. Hint: `/gh-issue-driven:config init`.
    - Present but unparseable → warn with the `jq` error.

14. **gh API scope check**
    ```bash
    gh api user --jq .login
    ```
    Just to confirm the auth has API access.

15. **Copilot reviewer reachability** (informational, may be unsupported on some plans; skip when `review.provider` is `none` or `code-review`)
    ```bash
    gh api repos/:owner/:repo/collaborators 2>/dev/null | grep -q copilot
    ```
    Print `✅` / `⚠️ Copilot reviewer not detected — may still work via @copilot mention`.

16. **Stale state files**
    List `~/.claude/cache/gh-issue-driven/*.json`, **skipping every file that is not a branch state file**: skip `*.copilot-setup.json` (this command's own confirmation cache) and any file whose JSON has no string `branch` field (`jq -e '.branch | type == "string"'` fails). For the remaining files, read the branch from the `branch` field (the filename is lossy — `/` was flattened to `-`) and check whether it still exists locally:
    ```bash
    git show-ref --verify --quiet refs/heads/<branch>
    ```
    Print a count of stale entries. Suggest cleanup:
    ```
       try: rm ~/.claude/cache/gh-issue-driven/<stale-file>.json  (manual)
    ```
    Never auto-delete.

17. **Copilot review instructions**
    ```bash
    test -f .github/copilot-instructions.md
    ```
    - Present → `✅ copilot-instructions: .github/copilot-instructions.md found`
    - Absent → `ℹ️  copilot-instructions: .github/copilot-instructions.md not found — Copilot review quality improves with project-specific instructions. See: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review`

    This is informational only — never `⚠️` or `❌`. The file is optional but recommended for repos that use the Copilot review loop (`/gh-issue-driven:review` step 5).

18. **Worktree gitignore entry** (informational — only relevant when `/gh-issue-driven:start --worktree` is used without `superpowers` installed)

    Resolve the repo root first so the check works regardless of which subdirectory doctor is invoked from — `.gitignore` is anchored to the repo root, so reading the cwd-relative file would false-negative for any invocation outside the top level. Three outcomes must be distinguishable in the caller (match, missing, absent), so an `if / elif / else` with an explicit status variable is clearer than relying on the exit status of a nested `grep` inside an `if`:

    ```bash
    REPO_ROOT=$(git rev-parse --show-toplevel 2>/dev/null)
    if [ -z "$REPO_ROOT" ] || [ ! -f "$REPO_ROOT/.gitignore" ]; then
      WORKTREE_GITIGNORE_STATUS=absent         # not in a git repo, or no repo-root .gitignore
    elif grep -qE '^/?\.worktrees/?$' "$REPO_ROOT/.gitignore"; then
      WORKTREE_GITIGNORE_STATUS=match          # entry present
    else
      WORKTREE_GITIGNORE_STATUS=missing        # .gitignore exists but no /.worktrees/ entry
    fi
    ```

    - `match` → `✅ worktree gitignore: /.worktrees/ entry present in repo-root .gitignore`
    - `missing` → `ℹ️  worktree gitignore: .gitignore has no /.worktrees/ entry — add one if you plan to use /gh-issue-driven:start --worktree and superpowers is not installed (the fallback path creates worktrees under .worktrees/<branch> inside this repo and they should not be committed)`
    - `absent` → `ℹ️  worktree gitignore: repo-root .gitignore not present — skipped`

    This is informational only, never `⚠️` or `❌`. The entry only matters for the superpowers-less fallback in `start.md` step 13b; with superpowers installed, worktrees typically live outside the repo (smart directory selection) and the entry is moot. When `fix` flag is set AND `WORKTREE_GITIGNORE_STATUS=missing`, append a single `try:` line. The suggested command is **idempotent** — it strips comment lines and then uses the **same anchored pattern as the check above** to grep-guard, so re-running it is safe and the guard cannot false-positive on comment lines or substring matches in unrelated paths (e.g. `foo/.worktrees/bar`):
    ```
       try: gitignore="$(git rev-parse --show-toplevel)/.gitignore" && grep -vE '^[[:space:]]*#' "$gitignore" 2>/dev/null | grep -qxE '^/?\.worktrees/?$' || printf '%s\n' '' '# Git worktrees from /gh-issue-driven:start --worktree (local-only)' '/.worktrees/' >> "$gitignore"
    ```

### Final summary

After all checks, print one of:

```
All required checks passed. (X warnings, Y informational notes)
```

or:

```
N required check(s) failed — see above. gh-issue-driven will not run until these are resolved.
```

If `verbose` flag is set, also dump the effective configuration (deep-merged user + defaults) at the end.

---

> ⚠️ **Mostly read-only diagnostic**: doctor's only mutations are (a) the bounded Copilot setup confirmation cache file declared in the Trust boundary at the top of this command, and (b) `mkdir -p ~/.claude/cache/gh-issue-driven` as a precondition for that cache file (also covered by the Trust boundary). It never installs anything, never touches git state, never edits source files, and never writes outside the plugin's own cache directory. The `fix` flag only adds suggested commands to the output — you must run them yourself.
