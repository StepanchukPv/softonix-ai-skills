---
name: generate-test-cases
description: Generates a nicely formatted HTML test-cases file at prd/[branch-name]-test.html based on the current branch's changes (committed + uncommitted) and any PRD found in prd/. Each case has a short description, steps, expected result, and an interactive checkbox to mark it as tested (state persists in localStorage). Covers happy path, edge cases, and negative scenarios. Use when the user asks for "test cases", "QA cases", "test plan", or invokes /generate-test-cases.
---

# Generate Test Cases

Produces a self-contained HTML file listing manual test cases derived from the diff between the current branch and `main` (or `dev`), informed by any PRD in `prd/`. Each case has a checkbox so the tester can mark progress; state is saved in `localStorage` keyed per branch. Ultrathink about possible cases beyond code implementation.

**The git diff is the primary source of truth.** The plan and PRD describe what was *intended* — but intent drifts during implementation, and a PRD can be outdated by the time code lands. What actually shipped is in the diff. Use the PRD for background and to spot gaps (intended behavior that the diff doesn't seem to cover), but when the two disagree, test what the code does.

**Take a wide look.** Don't test the diff in isolation. Consider the full context: what the code does now, what it did *before* the change, and what could go wrong around it. Read the surrounding code — the functions that call the changed code, the code paths it touches, shared state, and adjacent behavior that the change could break — not just the changed lines.

## Inputs

1. **Branch name** — `git rev-parse --abbrev-ref HEAD`. Sanitize for filename: replace `/` with `-`.
2. **Changes (primary source)** — what actually shipped, both committed (vs `main`/`dev`) and uncommitted:
   - `git diff main...HEAD` (committed on branch; falls back to `dev` if `main` missing)
   - `git diff HEAD` (unstaged) and `git diff --cached` (staged)
   - `git ls-files --others --exclude-standard` (new untracked files — read each)
   - **Surrounding code** — the changed files read in full, plus their callers and the paths they touch (per the wide-look guidance above), not just the diff hunks.
3. **PRD (secondary, may be outdated)** — read the PRD documents in `prd/`. If multiple, pick the one whose name overlaps the branch ticket/keywords; otherwise list them and ask. Use it for background and to surface intended behavior the diff might have missed — but never let it override what the code actually does.

## Output

Write to `prd/<sanitized-branch>-test.html`. Overwrite if it exists; warn the user before overwriting.

## Workflow

1. Resolve branch name and sanitized filename.
2. Verify `prd/` exists; create if missing.
3. Collect changes (committed + staged + unstaged + untracked) — the primary source. Read modified files in full (see the wide-look guidance above), not just whitespace shifts.
4. Locate PRD candidates (`ls prd/`). Read the most relevant for background. Treat it as secondary and possibly outdated: use it to catch intended behavior the diff doesn't appear to cover, but when it conflicts with the code, trust the code. If unclear which PRD applies, ask the user, or proceed without one and note that in the HTML header.
5. Derive test cases by feature area. For each affected user-visible behavior produce:
   - **Happy path** — golden flow.
   - **Edge cases** — boundary inputs, empty states, max lengths, slow network, offline, role/permission variants, locale.
   - **Negative** — invalid input, server errors, conflicts, cancellation, back-navigation mid-flow.
   - **Security** — permission/role gating (e.g. button hidden when user lacks permission), unauthorized API access, tenant isolation, PII exposure, IDOR, injection-prone inputs. Mark these with the `Security` pill in addition to (or instead of) Happy/Edge/Negative.
6. Write HTML using the template below. Keep it self-contained (inline CSS + JS, no external assets).
7. Report the absolute path of the generated file.

## Authoring rules for cases

- **The case** — short title, action-oriented (e.g. "Submit deny-change-request with empty reason").
- **Short description** — one sentence on what is being verified and why.
- **Steps** — numbered, each starting with a verb. Include preconditions as step 0 if needed.
- **Expected result** — concrete and observable (UI state, toast text, navigation target, API call). No vague "works correctly".
- Group cases under `<section>`s by feature/screen. Number cases `TC-001`, `TC-002`, ... globally.
- Tag each case with `Happy` / `Edge` / `Negative` via a colored pill. Add a `Security` pill for any case that exercises permissions, auth, data-isolation, or other security-sensitive behavior — a case can carry multiple pills (e.g. `Negative` + `Security`).
- Each `<article class="case">` MUST have a unique `data-id="TC-XXX"` so per-case state persists correctly.

## HTML template

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Test cases — {{BRANCH}}</title>
<style>
  :root { color-scheme: light dark; }
  body { font: 14px/1.5 -apple-system, system-ui, sans-serif; max-width: 980px; margin: 2rem auto; padding: 0 1rem; }
  h1 { margin-bottom: .25rem; }
  .meta { color: #666; margin-bottom: 1rem; font-size: 13px; }
  section { margin-bottom: 2.5rem; }
  h2 { border-bottom: 1px solid #ddd; padding-bottom: .25rem; }
  .case { border: 1px solid #e1e1e1; border-radius: 8px; padding: 1rem 1.25rem; margin: .75rem 0; background: #fafafa; transition: opacity .15s, background .15s, border-color .15s; }
  .case header { display: flex; align-items: center; gap: .5rem; margin-bottom: .5rem; flex-wrap: wrap; }
  .case.passed { opacity: .65; background: #eef7ee; }
  .case.passed .title { text-decoration: line-through; }
  .case.failed { background: #fdecec; border-color: #e88; }
  .id { font-family: ui-monospace, monospace; color: #888; font-size: 12px; }
  .title { font-weight: 600; font-size: 15px; flex: 1; min-width: 0; }
  .pill { font-size: 11px; padding: 2px 8px; border-radius: 999px; text-transform: uppercase; letter-spacing: .04em; }
  .pill.happy    { background: #d4edda; color: #155724; }
  .pill.edge     { background: #fff3cd; color: #856404; }
  .pill.neg      { background: #f8d7da; color: #721c24; }
  .pill.security { background: #e0d4f7; color: #432874; border: 1px solid #b9a3e6; }
  .status-btns { display: flex; gap: .25rem; flex-shrink: 0; }
  .status-btns button { font-size: 12px; padding: 4px 10px; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #fff; }
  .status-btns button.pass.active { background: #4caf50; color: #fff; border-color: #3d8b40; }
  .status-btns button.fail.active { background: #d9534f; color: #fff; border-color: #b53e3a; }
  .fail-note { display: none; margin-top: .5rem; }
  .case.failed .fail-note { display: block; }
  .fail-note textarea { width: 100%; min-height: 60px; padding: .5rem; font: inherit; border: 1px solid #d9534f; border-radius: 4px; box-sizing: border-box; resize: vertical; background: #fff; }
  .fail-note label { display: block; font-size: 12px; color: #721c24; margin-bottom: .25rem; font-weight: 600; }
  .desc { color: #444; margin-bottom: .5rem; }
  ol { margin: .25rem 0 .5rem 1.25rem; padding: 0; }
  .expected { background: #eef6ff; border-left: 3px solid #4a90e2; padding: .5rem .75rem; border-radius: 4px; }
  .expected b { color: #2a5a9c; }
  .progress { position: sticky; top: 0; background: #fff; padding: .5rem 0; margin-bottom: 1rem; font-size: 13px; color: #555; border-bottom: 1px solid #ddd; z-index: 10; }
  .progress .bar { display: inline-block; width: 200px; height: 8px; background: #e1e1e1; border-radius: 4px; vertical-align: middle; margin-left: .5rem; overflow: hidden; }
  .progress .bar > span { display: block; height: 100%; background: #4caf50; width: 0; transition: width .25s; }
  .actions { float: right; }
  .actions button { font-size: 12px; padding: 4px 10px; margin-left: .5rem; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #fff; }
  @media (prefers-color-scheme: dark) {
    body { background: #1a1a1a; color: #e8e8e8; }
    .case { background: #242424; border-color: #333; }
    .case.passed { background: #1e2a1e; }
    .case.failed { background: #3a1f1f; border-color: #a55; }
    .fail-note textarea { background: #1a1a1a; color: #e8e8e8; border-color: #a55; }
    .fail-note label { color: #f5b5b5; }
    .status-btns button { background: #2a2a2a; color: #e8e8e8; border-color: #444; }
    .meta, .id, .desc, .progress { color: #aaa; }
    .expected { background: #1f2a3a; }
    h2 { border-color: #333; }
    .progress { background: #1a1a1a; border-color: #333; }
    .progress .bar { background: #333; }
    .actions button { background: #2a2a2a; color: #e8e8e8; border-color: #444; }
  }
</style>
</head>
<body>
<h1>Test cases</h1>
<div class="meta">
  Branch: <code>{{BRANCH}}</code> · Generated: {{DATE}} · PRD: {{PRD_OR_NONE}}
</div>

<div class="progress">
  <span id="progress-text">0 / 0 tested</span>
  <span class="bar"><span id="progress-bar"></span></span>
  <span class="actions">
    <button onclick="resetAll()">Reset</button>
  </span>
</div>

<section>
  <h2>{{Feature area}}</h2>

  <article class="case" data-id="TC-001">
    <header>
      <span class="id">TC-001</span>
      <span class="title">{{Case title}}</span>
      <span class="pill happy">Happy</span>
      <!-- Add <span class="pill security">Security</span> for security-sensitive cases -->
      <span class="status-btns">
        <button type="button" class="pass" data-action="pass" aria-label="Mark TC-001 as passed">Pass</button>
        <button type="button" class="fail" data-action="fail" aria-label="Mark TC-001 as failed">Fail</button>
      </span>
    </header>
    <div class="desc">{{Short description}}</div>
    <ol>
      <li>{{Step}}</li>
    </ol>
    <div class="expected"><b>Expected:</b> {{Expected result}}</div>
    <div class="fail-note">
      <label for="note-TC-001">What went wrong?</label>
      <textarea id="note-TC-001" placeholder="Describe the failure: actual behavior, repro notes, screenshots/links…"></textarea>
    </div>
  </article>

</section>

<script>
  const STORAGE_KEY = 'test-cases:{{BRANCH}}';
  const cases = document.querySelectorAll('.case');
  // Schema: { [TC-id]: { status: 'pass' | 'fail' | null, note: string } }
  // Migrates legacy boolean-per-id format ({TC-001: true}) to {status:'pass'}.
  const raw = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
  const saved = {};
  for (const [k, v] of Object.entries(raw)) {
    saved[k] = (typeof v === 'boolean')
      ? { status: v ? 'pass' : null, note: '' }
      : { status: v.status || null, note: v.note || '' };
  }

  function persist() { localStorage.setItem(STORAGE_KEY, JSON.stringify(saved)); }

  function updateProgress() {
    const total = cases.length;
    const passed = document.querySelectorAll('.case.passed').length;
    const failed = document.querySelectorAll('.case.failed').length;
    const tested = passed + failed;
    document.getElementById('progress-text').textContent =
      `${tested} / ${total} tested · ${passed} passed · ${failed} failed`;
    document.getElementById('progress-bar').style.width = total ? `${(tested / total) * 100}%` : '0%';
  }

  function applyState(el, state) {
    el.classList.toggle('passed', state.status === 'pass');
    el.classList.toggle('failed', state.status === 'fail');
    el.querySelector('button.pass').classList.toggle('active', state.status === 'pass');
    el.querySelector('button.fail').classList.toggle('active', state.status === 'fail');
    const ta = el.querySelector('.fail-note textarea');
    if (ta) ta.value = state.note || '';
  }

  cases.forEach(el => {
    const id = el.dataset.id;
    const state = saved[id] || { status: null, note: '' };
    saved[id] = state;
    applyState(el, state);

    el.querySelectorAll('.status-btns button').forEach(btn => {
      btn.addEventListener('click', () => {
        const action = btn.dataset.action;
        state.status = (state.status === action) ? null : action;
        if (state.status !== 'fail') state.note = '';
        applyState(el, state);
        persist();
        updateProgress();
      });
    });

    const ta = el.querySelector('.fail-note textarea');
    if (ta) {
      ta.addEventListener('input', () => {
        state.note = ta.value;
        persist();
      });
    }
  });

  function resetAll() {
    if (!confirm('Clear all pass/fail marks and failure notes?')) return;
    cases.forEach(el => {
      const id = el.dataset.id;
      saved[id] = { status: null, note: '' };
      applyState(el, saved[id]);
    });
    localStorage.removeItem(STORAGE_KEY);
    updateProgress();
  }

  updateProgress();
</script>
</body>
</html>
```

## Don't

- Don't invent features that aren't in the diff or PRD.
- Don't include implementation details (class names, bloc events) in steps — write from a user/QA perspective.
- Don't truncate steps; if a flow has 12 steps, list 12.
- Don't run `git push`, `git commit`, or any state-changing git command — read-only.
