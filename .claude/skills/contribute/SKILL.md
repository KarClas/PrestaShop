---
name: contribute
description: Prepare a contribution for the PrestaShop project. Validates commits, branch targeting, PR description, dependencies, code quality, database changes, autoupgrade requirements, and all official contribution guidelines before submission. Use before creating a PR or when reviewing your own work against project standards.
disable-model-invocation: true
---

Prepare and validate a contribution to the PrestaShop project for: $ARGUMENTS

## Current State
- Branch: !`git branch --show-current`
- Base branch: !`git merge-base --fork-point develop HEAD 2>/dev/null && echo "Based on: develop" || echo "Check base branch manually"`
- Commits on branch: !`git log develop..HEAD --oneline 2>/dev/null | head -20`
- Commit details: !`git log develop..HEAD --format="%H %s%n  Author: %aN <%aE>%n  Parents: %P" 2>/dev/null | head -40`
- Changed files: !`git diff develop...HEAD --name-only 2>/dev/null | head -50`
- Diff stats: !`git diff develop...HEAD --shortstat 2>/dev/null`

---

## Phase 1: Branch Targeting

Determine the correct base branch per official PrestaShop rules:

| Change Type | Target Branch |
|------------|---------------|
| New features, improvements, non-critical bug fixes | `develop` — released in the next minor or major version |
| All bug fixes including critical, security, and regressions | Patch branch (e.g., `9.0.x`, `9.1.x`) — if the branch is still open |

**Key rules:**
- The `develop` branch is ALWAYS open to contributions
- Each minor version has its own patch branch (e.g., `9.0.x` for 9.0 patches, `9.1.x` for 9.1 patches)
- A patch branch is CLOSED once the next minor version is released (e.g., `9.0.x` closes when 9.1 is released)
- PRs targeting closed branches will NOT be accepted
- **When in doubt, target `develop`** — maintainers will ask you to rebase if necessary
- If fixing a regression in a version that no longer receives patches, verify the bug still exists in `develop` and submit there

**New hooks in patch branches:** Normally not accepted, but exceptions exist for hooks that are critical for module functionality or help avoid overrides. Discuss with maintainers before submitting.

**Flag if**: Branch appears to target the wrong base, or targets a potentially closed patch branch.

---

## Phase 2: Commit Quality

For each commit on the branch, verify:

### Atomic Commits
- [ ] Each commit addresses exactly ONE complete fix or change
- [ ] No commit bundles unrelated modifications together
- [ ] If multiple files changed in one commit, they all relate to the same logical change
- [ ] Consider: "Is what I did one task or several tasks?" — each task should be its own commit

### Commit Messages (Official PrestaShop Standards)

The commit message should give an idea of the nature and context of the change. The more details, the better.

**Subject line rules:**
- [ ] Limit to 50 characters
- [ ] Capitalize the subject line
- [ ] Use imperative mood ("Fix cart calculation", NOT "Fixed", "Fixes", or "Fixing")
- [ ] Descriptive and unique — should identify this specific change
- [ ] NO generic messages: "fix bug", "update code", "WIP", "changes", "add cli new", "fix useless code", "fix code review comments" are all BAD
- [ ] Separate subject from body with a blank line

**Body rules (if present):**
- [ ] Explains WHAT was done and WHY — not just HOW
- [ ] Provides context about the nature of the change
- [ ] Describes any non-obvious implementation details

**Good example:**
```
Make Source.indexOf(ByteString) significantly faster

Previously the algorithm was extremely inefficient, with worst case
runtime of O(N * S * S). The new code runs in O(N * S) by not
restarting each search at the first segment.
```

**Bad examples:** "add cli new", "fix useless code", "fix code review comments"

### Git Hygiene
- [ ] No merge commits in the branch — they make history harder to understand and can hide changes from reviewers. Use `git rebase` instead of `git merge` to sync with the base branch
- [ ] Author name and email are real (not "root@localhost", not default Git user). Should use real name and ideally work email if contributing on company time
- [ ] No fixup commits that only fix previous commits on the same branch — these should be squashed using interactive staging
- [ ] Used interactive staging (`git add -p`) when a file contains changes for multiple commits

**Flag if**: Merge commits detected — recommend `git rebase develop`. Suggest squashing fixup commits with `git rebase -i`.

---

## Phase 3: PR Size Assessment

Evaluate whether the PR is appropriately scoped. PrestaShop maintainers explicitly warn:
- A PR with a lot of changed lines takes a long time to review
- The reviewer might miss possible issues in large PRs
- Large PRs may be rejected due to risk of regressions
- The longer a PR takes to merge, the more likely it gets blocked by merge conflicts
- Each rebase forces re-review, increasing time to merge further

**Guideline: "Smaller, tested, and well-described changes are easier to review, easier to verify and easier to merge."**

| Metric | Assessment |
|--------|-----------|
| < 200 lines changed | Good — focused and reviewable |
| 200-500 lines | Acceptable if genuinely one concern |
| 500-1000 lines | Needs strong justification — is this really one issue? |
| > 1000 lines | Almost certainly too large — split into multiple PRs |

**Flag if**: PR is large. Analyze if it addresses multiple issues and suggest how to split into smaller, independently reviewable PRs. Each PR should solve one issue.

---

## Phase 4: Code Quality Checks

Run these checks and report results:

### PHP-CS-Fixer
Run on changed PHP files only:
```bash
php vendor/bin/php-cs-fixer fix --dry-run --diff --config=.php-cs-fixer.dist.php
```

### PHPStan
```bash
php vendor/bin/phpstan analyse --no-progress
```

### Debug Leftovers
Search changed files for:
- `var_dump(`, `print_r(`, `dump(`, `dd(` in PHP files
- `console.log(`, `debugger` in JS/TS files
- `TODO`, `FIXME`, `HACK` without linked issue references

### License Headers
This is MANDATORY per project rules:
- **Core files** (`src/`, `classes/`, `controllers/`, `app/`, `config/`): Must have **OSL-3.0** license header
- **Module files** (`modules/`): Must have **AFL-3.0** license header
- Module files can use the `header-stamp` binary from PrestaShop developer tools to apply headers

---

## Phase 5: Third-Party Dependencies

If `composer.json` or any `package.json` has new dependencies added:

### Compatible Licenses (Official List)
Software dependencies MUST use one of these licenses:
- AFL, Apache, BSD, CC-0, EPL, EUPL, ISC, MIT, Unlicense

Artwork (icons, pictures, fonts) may use:
- Art Libre, Artistic, CC-0, CC-by, CC-by-sa, Unlicense, OFL (fonts)

**Note:** "Public domain" is NOT acceptable — it does not exist in all jurisdictions.

### Dependency Assessment
- [ ] Identify each new dependency added in the diff
- [ ] Verify license is on the compatible list above
- [ ] Check for special license clauses that restrict use (legal compliance required)
- [ ] Assess stability — is the library mature or recently created with frequent breaking changes?
- [ ] Assess support — maintained by active team or single person with risk of abandonment?
- [ ] Flag dev-version pinning without justification
- [ ] Note: adding new dependencies should be discussed with maintainers first

**Flag if**: Incompatible license, questionable stability/support, or undiscussed new dependency.

---

## Phase 6: Database & Autoupgrade Impact

Check if changes affect database structure or upgrade process:

### Database Structure Changes
Search the diff for:
- Changes to `install-dev/data/db-structure.sql`
- New or modified Doctrine entities (`@ORM\Entity`, `@ORM\Table`, `@ORM\Column`)
- New hooks added to hook registration
- New feature flags or configuration values
- New base fixtures

If ANY of these are found:
- [ ] The PR will be labeled "Needs Autoupgrade PR" automatically by CI
- [ ] A corresponding PR MUST be created in the Autoupgrade module repository with migration scripts
- [ ] Run `prestashop:schema:update-without-foreign --dump-sql` to get the SQL queries needed for migration
- [ ] The migration must handle upgrading from the previous version cleanly

### Module Database Changes
If modifying a module that manages its own tables:
- [ ] Migration files MUST be included in the same PR (no automatic checking exists for modules)

**Flag if**: Database structure changes detected without mention of autoupgrade PR.

---

## Phase 7: BC Break & Deprecation Assessment

Check each changed file for backwards compatibility impact. These are BC breaks:

- [ ] Changed public method signature (renamed, return type changed, parameter removed or type changed)
- [ ] Changed public property in any class
- [ ] Renamed, moved, or deleted any class or namespace
- [ ] Added new requirements (PHP version, server libraries, browser support)
- [ ] Replaced subsystem (library major version update, library replacement)

**Important:** BC breaks may force maintainers to reject the PR even when justified. If introducing a BC break, it must be for a very good reason:
- Fixing a security issue
- Fixing a major issue with no BC-compatible fix
- Introducing a high-value feature

For module contributions specifically:
- [ ] Changes respect `ps_versions_compliancy` scope — if module supports PS 1.7 through PS 9, the PR must work across that full range
- [ ] No SemVer violations — BC breaks only in major version bumps
- [ ] Module version number NOT updated in the PR (maintainers handle this)

**Flag if**: BC breaks detected — they must be explicitly documented with justification.

---

## Phase 8: Architecture Compliance

For changed PHP files, verify:

- [ ] New domain logic is in `src/Core/Domain/`, not `classes/`
- [ ] CQRS handlers use `#[AsCommandHandler]` / `#[AsQueryHandler]` attributes
- [ ] No `ObjectModel` usage in `src/Core/Domain/` (only in `Adapter/`)
- [ ] Value objects for domain IDs with constructor validation
- [ ] `ShopConstraint` parameter on multistore-aware commands/queries
- [ ] Controllers use `dispatchCommand()` / `dispatchQuery()` — never instantiate handlers directly
- [ ] Exceptions follow hierarchy: `CoreException` > `DomainException` > `{Entity}Exception`

---

## Phase 9: Testing Coverage

Check that the contribution includes appropriate tests. PrestaShop maintainers explicitly state: "Including automated tests that verify your changes can significantly increase the chances that your PR is accepted."

- [ ] Unit tests for pure logic changes (`tests/Unit/`)
- [ ] Integration tests for DB-touching code (`tests/Integration/`)
- [ ] Behat scenarios for CQRS flow changes (`tests/Integration/Behaviour/`)
- [ ] UI tests if frontend behavior changed (`tests/UI/`)

### UI Tests Note
- UI tests simulate real user behavior via browser automation against a Docker instance
- They must pass on BOTH MySQL AND MariaDB
- If UI tests fail, determine if failure is due to:
  1. Known failing test (pre-existing issue on the branch)
  2. Timeout/flaky test (rerun to confirm)
  3. Actual regression introduced by this PR (must fix)
- Post the GitHub Actions run link in the PR for reviewers

**Flag if**: No tests included for non-trivial code changes.

---

## Phase 10: Related PRs Check

Determine if companion PRs are needed:

- [ ] **Autoupgrade PR**: Required if database structure changes (Phase 6)
- [ ] **Theme PRs**: If PR needs theme changes, provide PRs for BOTH `hummingbird` AND `classic` themes
- [ ] **Module PRs**: If changes affect module APIs or hooks, check for impacted modules

---

## Phase 11: PR Description Draft

Generate a PR description following PrestaShop's MANDATORY template format.

**Title rules:**
- Short but precise — describes the changes and their impact
- Full sentences, imperative mood ("Add", "Fix", "Prevent" — not "Added", "Fixing")
- NO issue references in the title ("#12314 Fix issue on…" is wrong)
- NO tags in the title ("[BO] Fix bug where…" is wrong)
- Descriptive — avoid "Fix bug" or "Update file.php"

**Why title matters:** PR titles are used to build the release Changelog.

**PR body — fill out the mandatory table:**

```markdown
| Questions         | Answers                                                    |
|-------------------|------------------------------------------------------------|
| Branch?           | [target branch name]                                       |
| Description?      | [Clear summary of what this PR does and why]               |
| Type?             | [bug fix / improvement / new feature / refacto]            |
| Category?         | [See category codes below]                                 |
| BC breaks?        | [yes/no — if yes, explain what breaks and why]             |
| Deprecations?     | [yes/no — if yes, list them]                               |
| Fixed ticket?     | [Fixes #XXXX or Resolves #XXXX, Resolves #YYYY]           |
| Related PRs       | [Links to autoupgrade PR, theme PRs, module PRs]           |
| How to test?      | [Step-by-step instructions for QA team]                    |
| Possible impacts  | [Other areas of the software that might be affected]       |
```

**Type codes:**
| Type | Scope |
|------|-------|
| bug fix | Changes fix a bug |
| improvement | Enhance existing feature (UX, performance, cosmetic) |
| new feature | Introduce behavior that didn't exist before |
| refacto | Refactor code without changing side effects |

**Category codes:**
| Code | Scope |
|------|-------|
| FO | Front Office |
| BO | Back Office |
| IN | Installer |
| WS | Web Services |
| CO | Core (non-visible functionality) |
| LO | Localization |
| TE | Automated tests |
| ME | Git branch merge |
| PM | Project management |

**Below the table, add:**
- Detailed description explaining reasoning behind technical choices
- Explanation of any tricky code parts
- Bullet list of changes
- Screenshots (before/after) if UI changes
- Links, files, or anything that helps reviewers understand the change

**Use "Fixes #XXXX" syntax** to auto-link and auto-close issues on merge. Multiple issues: "Resolves #XXXX, Resolves #YYYY".

---

## Final Report

Produce a contribution readiness report:

```
CONTRIBUTION READINESS REPORT
═════════════════════════════
Branch: [branch name] → [target branch]
Commits: [count] (atomic: [YES/NO], messages: [GOOD/NEEDS WORK])
Git Hygiene: [CLEAN / HAS MERGE COMMITS / HAS FIXUP COMMITS]
PR Size: [X files, Y insertions, Z deletions] — [assessment]
Code Quality: [PASS/FAIL]
  - PHP-CS-Fixer: [PASS/FAIL]
  - PHPStan: [PASS/FAIL]
  - Debug leftovers: [NONE/FOUND]
  - License headers: [OK/MISSING]
Dependencies: [NONE / OK / INCOMPATIBLE LICENSE / NEEDS DISCUSSION]
Database Impact: [NONE / CHANGES DETECTED — autoupgrade PR needed]
BC Breaks: [NONE / DETECTED — must document]
Deprecations: [NONE / DETECTED — must document]
Architecture: [PASS/FAIL]
Tests: [PRESENT / MISSING — specify which types needed]
Related PRs Needed: [NONE / autoupgrade / theme / module]
Overall: READY TO SUBMIT / NEEDS WORK

Issues to fix before submitting:
1. [issue with specific remediation]
2. [issue with specific remediation]

Suggested PR title: [generated title in imperative mood, no refs]

Suggested PR description:
[Full description in the mandatory template format above]
```
