# Git Merge, Rebase and Squash and Merge

## Introduction

Git mein **Merge, Rebase aur Squash and Merge** teen important concepts hain, jinka use different branches ke changes ko combine karne ke liye kiya jata hai.

Jab multiple developers ek project par kaam karte hain, toh har developer apni separate branch create karta hai. Development complete hone ke baad changes ko `main` branch mein integrate karna hota hai.

Git humein changes integrate karne ke different methods provide karta hai:

1. Git Merge
2. Git Rebase
3. Squash and Merge

---

# 1. Git Merge

## What is Git Merge?

Git Merge ka use ek branch ke changes ko doosri branch mein combine karne ke liye kiya jata hai.

Merge karne par Git dono branches ki history ko preserve karta hai.

Agar branches alag-alag develop hui hain, toh Git generally ek additional commit create karta hai, jise **Merge Commit** kehte hain.

## Practical Example

Suppose humare paas do branches hain:

- `main`
- `feature-login`

Developer `feature-login` branch par login functionality develop kar raha hai.

### Step 1: Create a Feature Branch

```bash
git switch -c feature-login
```

### Step 2: Make Changes and Commit

```bash
git add .
git commit -m "Login feature added"
```

### Step 3: Switch to Main Branch

```bash
git switch main
```

### Step 4: Merge Feature Branch

```bash
git merge feature-login
```

Ab `feature-login` ke changes `main` branch mein integrate ho jayenge.

## Git Merge Diagram

Before Merge:

```text
        D---E  feature-login
       /
A---B---C      main
```

After Merge:

```text
        D---E
       /     \
A---B---C-----M  main
```

Here:

- A, B, C = Main branch commits
- D, E = Feature branch commits
- M = Merge commit

## Advantages of Merge

1. Original commit history preserve hoti hai.
2. Dono branches ka development history track kar sakte hain.
3. Team collaboration ke liye useful hai.
4. Shared branches ke liye generally safe approach hai.

## Disadvantages of Merge

1. Multiple merge commits se history complicated ho sakti hai.
2. Git history graph cluttered dikh sakta hai.
3. Large projects mein commit history understand karna difficult ho sakta hai.

## When to Use Merge?

- Jab original commit history preserve karni ho.
- Jab team parallel branches par kaam kar rahi ho.
- Jab merge history track karna important ho.

---

# 2. Git Rebase

## What is Git Rebase?

Git Rebase ka use current branch ke commits ko kisi doosri branch ke latest commit ke upar replay karne ke liye kiya jata hai.

Rebase existing commits ko naye base ke upar dobara apply karta hai.

Isse Git history clean aur linear ban jaati hai.

Simple words mein:

**Rebase means moving your branch commits on top of the latest commit of another branch.**

## Practical Example

Suppose humare paas do branches hain:

- `main`
- `feature-login`

Feature branch par development chal raha hai, lekin isi beech main branch par bhi naye commits aa gaye.

Hum apni feature branch ko latest main ke according update karna chahte hain.

### Step 1: Switch to Feature Branch

```bash
git switch feature-login
```

### Step 2: Fetch Latest Changes

```bash
git fetch origin
```

### Step 3: Rebase Feature Branch

```bash
git rebase origin/main
```

Ab feature branch ke commits latest main branch ke upar replay ho jayenge.

## Git Rebase Diagram

Before Rebase:

```text
A---B---C  main
     \
      D---E  feature-login
```

After Rebase:

```text
A---B---C---D'---E'  feature-login
```

Here:

- A, B, C = Main branch commits
- D, E = Feature branch commits
- D', E' = Recreated commits after rebase

Note: Rebase ke baad commit IDs change ho sakti hain because Git commits ko dobara create karta hai.

## Advantages of Rebase

1. Clean aur linear commit history milti hai.
2. Unnecessary merge commits avoid hote hain.
3. Project history easy to understand hoti hai.
4. Feature branch ko latest main ke saath update karna easy hota hai.

## Disadvantages of Rebase

1. Existing commit history rewrite hoti hai.
2. Commit IDs change ho sakti hain.
3. Shared branches par rebase karne se team members ko problems ho sakti hain.
4. Multiple commits mein conflicts aa sakte hain.

## Handling Rebase Conflicts

Agar rebase ke time conflict aata hai, toh:

### Step 1: Check Conflict

```bash
git status
```

### Step 2: Resolve Conflict

Conflicting files ko manually edit karke correct changes rakho.

### Step 3: Stage Resolved Files

```bash
git add .
```

### Step 4: Continue Rebase

```bash
git rebase --continue
```

Agar rebase cancel karna hai:

```bash
git rebase --abort
```

## Important: Rebase Warning

**Golden Rule of Rebase:**

Never rebase commits that other developers may have already based their work on, unless your team coordinates the history rewrite.

Agar apni local feature branch rebase ki hai aur usko remote par push karna hai, toh kabhi-kabhi:

```bash
git push --force-with-lease
```

`--force-with-lease` normal `--force` se safer hai, lekin shared branches par bina coordination use nahi karna chahiye.

## When to Use Rebase?

- Jab feature branch ko latest main ke saath update karna ho.
- Jab clean linear history maintain karni ho.
- Jab local commits ko latest base ke upar replay karna ho.

---

# 3. Squash and Merge

## What is Squash and Merge?

Squash and Merge ka use multiple commits ko combine karke ek single commit banane ke liye hota hai.

Ye feature mostly GitHub aur GitLab jaise platforms par Pull Request merge karte time available hota hai.

Suppose developer ne ek feature develop karne ke liye multiple commits kiye:

```text
Commit 1: Login page created
Commit 2: Login CSS updated
Commit 3: Login validation added
Commit 4: Login bug fixed
Commit 5: Typo corrected
```

Agar hum normal merge karenge, toh ye saare commits main branch ki history mein aa sakte hain.

Lekin Squash and Merge use karne par ye saare commits combine hokar ek single commit ban jayenge.

```text
Login feature implemented
```

## Practical Example

Suppose humare paas:

- `main`
- `feature-login`

Feature branch mein 4 commits hain.

### Step 1: Create Feature Branch

```bash
git switch -c feature-login
```

### Step 2: Make Multiple Commits

```bash
git add .
git commit -m "Login page created"

git add .
git commit -m "Login CSS updated"

git add .
git commit -m "Login validation added"

git add .
git commit -m "Login bug fixed"
```

### Step 3: Push Feature Branch

```bash
git push -u origin feature-login
```

### Step 4: Create Pull Request

GitHub par Pull Request create karo:

```text
feature-login → main
```

### Step 5: Select Squash and Merge

GitHub Pull Request page par:

1. Merge button ke dropdown par click karo.
2. Squash and Merge select karo.
3. Commit message enter karo.
4. Confirm Squash and Merge.

Ab feature branch ke multiple commits combine hokar main branch mein ek single commit ke roop mein add ho jayenge.

## Squash and Merge Diagram

Before Squash:

```text
        D---E---F---G  feature-login
       /
A---B---C              main
```

After Squash and Merge:

```text
A---B---C---S  main
```

Here:

- D, E, F, G = Feature branch commits
- S = Single squash commit

S commit mein feature branch ke saare changes combine ho jaate hain.

## Advantages of Squash and Merge

1. Main branch ki history clean rehti hai.
2. Multiple small commits ek meaningful commit ban jaate hain.
3. Pull Request ka complete change ek commit mein track hota hai.
4. WIP aur unnecessary commits main branch mein nahi aate.

## Disadvantages of Squash and Merge

1. Individual commits ki history main branch mein preserve nahi hoti.
2. Original commit-by-commit development details lose ho jaati hain from the target branch history.
3. Complex features ke individual changes track karna difficult ho sakta hai.

## When to Use Squash and Merge?

- Jab feature branch mein multiple small commits hon.
- Jab main branch ki history clean rakhni ho.
- Jab Pull Request ke complete changes ko ek single commit mein represent karna ho.

---

# 4. Difference Between Merge, Rebase and Squash and Merge

| Feature | Merge | Rebase | Squash and Merge |
|---|---|---|---|
| Purpose | Branches combine karna | Commits replay karna | Multiple commits combine karna |
| History | Preserve hoti hai | Rewrite hoti hai | Single commit target branch mein |
| Merge Commit | Usually yes | No | No |
| Commit IDs | Existing commits retain | New IDs ho sakti hain | New squash commit |
| History Style | Non-linear ho sakti hai | Linear | Linear |
| Best For | Preserving history | Clean history | Clean PR history |

---

# 5. Real-World Git Workflow

Ab samajhte hain ki real-world software development mein in concepts ka use kaise hota hai.

Suppose ek team mein 3 developers hain:

- Developer 1: Login functionality
- Developer 2: Signup functionality
- Developer 3: Dashboard functionality

Har developer apni separate feature branch create karega.

```text
main
 |
 |--- feature-login
 |
 |--- feature-signup
 |
 |--- feature-dashboard
```

Development complete hone ke baad developers Pull Request create karenge.

Team ki Git strategy ke according changes merge honge.

### Common Workflow Using Rebase and Squash

**Step 1: Update Main Branch**

```bash
git switch main
git pull origin main
```

**Step 2: Create Feature Branch**

```bash
git switch -c feature-login
```

**Step 3: Develop and Commit Changes**

```bash
git add .
git commit -m "Login functionality added"
```

**Step 4: Push Feature Branch**

```bash
git push -u origin feature-login
```

**Step 5: Update Feature Branch**

```bash
git fetch origin
git rebase origin/main
```

**Step 6: Push Updated Branch**

Agar rebase ke baad remote branch ko update karna necessary ho:

```bash
git push --force-with-lease
```

**Step 7: Create Pull Request**

```text
feature-login → main
```

**Step 8: Squash and Merge**

Pull Request approve hone ke baad Squash and Merge select karo.

Ab feature ke saare commits main branch mein ek single commit ke roop mein add ho jayenge.

---

# 6. Important Git Commands

| Command | Description |
|---|---|
| `git branch` | Available branches show karta hai |
| `git switch main` | Main branch par switch karta hai |
| `git switch -c feature` | New branch create aur switch karta hai |
| `git merge feature` | Feature branch merge karta hai |
| `git rebase main` | Current branch ko main ke upar rebase karta hai |
| `git fetch origin` | Remote changes download karta hai |
| `git pull origin main` | Main branch ke changes fetch aur integrate karta hai |
| `git rebase --continue` | Rebase continue karta hai |
| `git rebase --abort` | Rebase cancel karta hai |
| `git log --oneline --graph --all` | Commit history graph show karta hai |
| `git push --force-with-lease` | Safer force push attempt karta hai |

---

# 7. Interview Questions and Answers

### Q1. What is the difference between Git Merge and Git Rebase?

**Answer:**

Git Merge combines two branches and generally creates a merge commit while preserving the existing commit history.

Git Rebase replays commits on top of another branch and creates a linear history. It can rewrite commit history.

### Q2. What is Squash and Merge?

**Answer:**

Squash and Merge combines multiple commits from a feature branch into one single commit before integrating the changes into the target branch.

### Q3. Does Rebase change commit history?

**Answer:**

Yes. Rebase recreates commits on top of a new base, so their commit IDs can change.

### Q4. Why should we avoid rebasing shared branches?

**Answer:**

Because rebase rewrites commit history. Other developers may have based their work on the old commits, which can create synchronization problems.

### Q5. Which method creates a clean Git history?

**Answer:**

Rebase creates a linear history, while Squash and Merge keeps the target branch history compact by combining multiple commits into one.

### Q6. Can Merge preserve the original commit history?

**Answer:**

Yes. Git Merge preserves the existing commits from both branches. A merge commit is generally created when the branches have diverged.

### Q7. What is the difference between Squash and Merge and Rebase?

**Answer:**

Rebase replays individual commits on a new base, whereas Squash and Merge combines multiple commits into one commit on the target branch.

---

# 8. Final Summary

Remember these three concepts:

### Git Merge

**Merge = Combine branches and preserve history.**

### Git Rebase

**Rebase = Replay commits on top of another branch and create linear history.**

### Squash and Merge

**Squash = Combine multiple commits into one single commit.**

## Conclusion

Git Merge, Rebase and Squash and Merge are all useful ways to integrate changes from different branches.

The correct approach depends on the team's Git workflow and how they want to maintain their commit history.

- Use Merge when you want to preserve branch history.
- Use Rebase when you want a clean and linear history.
- Use Squash and Merge when you want to combine multiple feature commits into one meaningful commit.

**Important:** Always follow your team's Git branching and merging strategy when working on shared repositories.