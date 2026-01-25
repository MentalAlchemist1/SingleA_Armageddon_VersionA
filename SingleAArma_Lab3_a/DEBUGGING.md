# 🐛 DEBUGGING.md — Lab 3 Collaborative Debugging Report

**Repository:** [SingleA_Armageddon_VersionA](https://github.com/MentalAlchemist1/SingleA_Armageddon_VersionA)  
**Working Folder:** `SingleAArma_Lab3_a/`  
**Team:** Alex, Joey, William, Eugene  
**Date Completed:** January 25, 2025  
**Branch Strategy:** Feature branches → Pull Requests → Merged to `main`

---

## 📋 Team Roles & Responsibilities

| Team Member | GitHub Username     | Role                      | File Assigned     |
|-------------|---------------------|---------------------------|-------------------|
| Alex        | MentalAlchemist1    | Git/Integration Lead      | `index.html`      |
| Joey        | Silvergorilla1509   | Lead Debugger + Reviewer  | `python_app.py`   |
| William     | Wsteward504         | Debugger                  | `script.js`       |
| Eugene      | GenoBCU             | Debugger                  | `script.sh`       |

---

## 🔧 Bug Fixes by File

### 1. `index.html` (Alex)

| Bug # | Bug Description | Line | Fix Applied |
|-------|-----------------|------|-------------|
| 1 | Off-by-one error in loop (`<=` instead of `<`) | 25 | Changed `i <= items.length` to `i < items.length` |
| 2 | `parseInt()` drops decimals | 28 | Changed `parseInt()` to `parseFloat()` |
| 3 | Missing closing brace `}` for `window.onload` | 44 | Added missing closing brace `}` |
| 4 | Missing semicolon | 50 | Added semicolon after `count++` |
| 5 | Assignment `=` instead of comparison `===` | 57 | Changed `x = 5` to `x === 5` in conditional |

**Commit Message:** `fix: completed all bug fixes for index.html`

---

### 2. `python_app.py` (Joey)

| Bug # | Bug Description | Line | Fix Applied |
|-------|-----------------|------|-------------|
| 1 | Fibonacci starting values incorrect | 7 | Changed starting values to `a, b = 0, 1` |
| 2 | Even number labeled as "odd" | 21 | Changed label from `"odd"` to `"even"` |
| 3 | Odd number labeled as "even" | 23 | Changed label from `"even"` to `"odd"` |
| 4 | Factorial range starting at 0 (causes multiply by 0) | 96 | Changed `range(n)` to `range(1, n+1)` |

**Commit Message:** `fix: completed all bug fixes for python_app.py`

---

### 3. `script.js` (William)

| Bug # | Bug Description | Line | Fix Applied |
|-------|-----------------|------|-------------|
| 1 | Assignment `=` instead of comparison `==` | 33 | Changed `sum % 2 = 0` to `sum % 2 == 0` |
| 2 | Missing closing parenthesis in `else` block | 49 | Added missing `)` to close condition |
| 3 | Infinite loop — increment instead of decrement | 79 | Changed `counter++` to `counter--` |
| 4 | Missing closing brace `}` in function | 96 | Added missing closing brace |
| 5 | Function `main()` defined but never invoked | 103 | Added `main();` to call the function |
| 6 | Subtraction `-=` instead of addition `+=` | 126 | Changed `total -= arr[k]` to `total += arr[k]` |

**Commit Message:** `fix: completed all bug fixes for script.js`

---

### 4. `script.sh` (Eugene)

| Bug # | Bug Description | Line | Fix Applied |
|-------|-----------------|------|-------------|
| 1 | Addition `+` instead of multiplication `*` | 14 | Changed `result + i` to `result * i` |
| 2 | Missing closing brace `}` for function | 32 | Added missing `}` to close `sum_numbers()` |
| 3 | Infinite loop — increment instead of decrement | 48 | Changed `counter + 1` to `counter - 1` |
| 4 | Assignment `=` instead of comparison `==` | 73 | Changed `i % 2 = 0` to `i % 2 == 0` |
| 5 | Missing `then` keyword after `if` condition | 84 | Added `then` after `if [ $n -gt 10 ]` |

**Commit Message:** `fix(script.sh): final cleanup and testing`

---

## 🔀 Git Workflow Summary

### Branch Strategy
```
main
 ├── MentalAlchemist1/fix/index-html
 ├── Silvergorilla1509/fix/python-app
 ├── Wsteward504/fix/script-js
 └── GenoBCU/fix/script-sh
```

### Workflow Steps Followed
1. **Clone:** Each member cloned the repo locally
2. **Branch:** Created individual feature branches
3. **Debug:** Fixed assigned bugs in respective files
4. **Commit:** Committed changes with descriptive messages
5. **Push:** Pushed branches to remote
6. **PR:** Created Pull Requests targeting `main`
7. **Review:** Team reviewed each other's PRs
8. **Merge:** PRs approved and merged
9. **Sync:** All members ran `git pull origin main`

---

## ✅ Verification & Testing

| File | Tested? | Method | Result |
|------|---------|--------|--------|
| `index.html` | ✅ | Opened in browser, checked console | No errors, correct output |
| `python_app.py` | ✅ | Ran `python3 python_app.py` | Expected Fibonacci + factorial output |
| `script.js` | ✅ | Ran with `node script.js` | Correct factorial calculation |
| `script.sh` | ✅ | Ran `bash script.sh` | Correct output, no infinite loops |

---

## 📝 Lessons Learned

1. **Syntax matters** — Missing colons, braces, and semicolons cause silent failures or runtime errors
2. **Operator confusion** — `=` vs `==` vs `===` is a common source of bugs across all languages
3. **Off-by-one errors** — Always double-check loop boundaries (`<` vs `<=`)
4. **Infinite loops** — Verify increment/decrement direction matches loop termination condition
5. **Test incrementally** — Run code after each fix, not all at once
6. **Git discipline** — Feature branches + PRs prevent merge conflicts and enable code review

---

## 🔗 References

- **Repository:** [https://github.com/MentalAlchemist1/SingleA_Armageddon_VersionA](https://github.com/MentalAlchemist1/SingleA_Armageddon_VersionA)
- **Working Folder:** `SingleAArma_Lab3_a/`
- **Pull Requests:** All merged to `main`
- **Final Sync:** All team members confirmed `git pull origin main`