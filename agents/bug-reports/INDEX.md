# Bug Reports Index

> **Purpose:** Track known issues with detailed analysis and status.

*This is a template - create bug reports as issues are discovered.*

---

## 🔴 Active Issues

*No active issues yet - this is a template.*

---

## 🔄 In Progress

*Issues currently being worked on.*

---

## ✅ Resolved Issues

*Fixed bugs with resolution details.*

---

## Template for New Bug Reports

Create `BUG_<component>_<short_desc>.md` with:

```markdown
# Bug: [Title]

**Component:** [e.g., parser, API, database]  
**Severity:** Critical / High / Medium / Low  
**Status:** Active / In Progress / Resolved  
**Discovered:** YYYY-MM-DD  
**Reporter:** [Name or "Agent"]

## Summary
Brief description of the bug (1-2 sentences).

## Root Cause
Technical explanation of why it happens.

## Evidence
- Code locations: `file.ext:line`
- Test failures: [test names]
- Error messages: [exact error text]
- Reproduction steps:
  1. Step 1
  2. Step 2
  3. Expected vs actual result

## Impact
- Who is affected?
- What functionality breaks?
- Workarounds available?

## Fix Options

### Option 1: [Approach Name]
**Pros:**
- Pro 1
- Pro 2

**Cons:**
- Con 1
- Con 2

**Effort:** Small / Medium / Large

### Option 2: [Alternative Approach]
**Pros:**
- Pro 1

**Cons:**
- Con 1

**Effort:** Small / Medium / Large

## Recommended Solution
[Which option and why]

## Related Files
- `path/to/file1.ext`
- `path/to/file2.ext`

## Related Issues
- [BUG_other_issue.md](BUG_other_issue.md)
- GitHub issue #123

## Resolution
*(Add after fix):*
- **Fixed:** YYYY-MM-DD
- **Commit:** [hash]
- **Solution:** [description]
- **Guide created:** [link to guide if pattern documented]
```

---

## Index Entry Format

```markdown
### [BUG_component_desc](BUG_component_desc.md)
**Status:** 🔴 Active / 🔄 In Progress / ✅ Resolved  
**Severity:** Critical / High / Medium / Low  
**Summary:** One-line description  
**Discovered:** YYYY-MM-DD
```

---

## Guidelines

1. Create bug report immediately upon discovery
2. Include reproduction steps and evidence
3. Update status as work progresses
4. After fix: Update guides/ with pattern learned
5. Move to "Resolved" section with resolution details
6. Cross-reference related bugs and issues

---

## Severity Levels

- **Critical:** System down, data loss, security breach
- **High:** Major functionality broken, no workaround
- **Medium:** Functionality impaired, workaround exists
- **Low:** Minor issue, cosmetic, or edge case
