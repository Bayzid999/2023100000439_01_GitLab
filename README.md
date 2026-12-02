# Git Lab Assignment: Branching and Merging

A simple HTML and CSS project created to practise Git branching, commits, merging, and merge-conflict resolution.

## Student Information

| Field | Details |
|---|---|
| Name | Md. Bayzid |
| Roll Number | 2023100000439 |
| Section | 01 |

## Project Overview

This project contains a small student-information webpage. It demonstrates how Git can be used to manage changes in separate branches and combine those changes into the main branch.

### Main Features

- Displays the assignment title: **Git Lab Assignment**
- Shows the subtitle: **Learning Git Branching and Merging**
- Displays student information in a card.
- Uses CSS to style the page and the information card.

## Project Structure

```text
2023100000439_01_GitLab/
├── index.html
├── index.css
└── README.md
```

- `index.html` — contains the webpage structure and student information.
- `index.css` — contains the page and card styling.
- `README.md` — explains the project and the Git workflow.

## Git Branches

This assignment uses three branches:

| Branch | Purpose and work |
|---|---|
| `main` | Main integration branch. The heading colour was changed on this branch. |
| `branch-1` | Updated the card styling, including a larger border radius and a box shadow. |
| `branch-2` | Changed the heading (`h1`) colour to green. |

## Branching and Merging Workflow

### 1. Create the feature branches

```bash
git branch branch-1
git branch branch-2
git branch
```

### 2. Make changes on `branch-1`

The card styling was updated in `index.css`:

- `border-radius` changed from `8px` to `15px`.
- A `box-shadow` was added.

The changes were staged and committed:

```bash
git switch branch-1
git add index.css
git commit -m "Update card styling on branch-1"
```

### 3. Merge `branch-1` into `main`

```bash
git switch main
git merge --no-ff branch-1 -m "Merge branch-1 into main"
```

### 4. Make a different change on `branch-2`

The `h1` colour was changed to green in `index.css`:

```bash
git switch branch-2
git add index.css
git commit -m "Change heading color to green on branch-2"
```

### 5. Make a conflicting change on `main`

The same `h1` colour declaration was changed on `main` to red:

```bash
git switch main
git add index.css
git commit -m "Change heading color to red on main"
```

## Merge Conflict Resolution

When `branch-2` was merged into `main`, Git reported a merge conflict in `index.css`. The conflict happened because both branches changed the same `h1` colour declaration:

- `main` changed the heading colour to red.
- `branch-2` changed the heading colour to green.

### Resolution steps

1. Open `index.css` in Visual Studio Code.
2. Find the conflict section marked by Git.
3. Choose or manually write the final style.
4. Remove all conflict markers (`<<<<<<<`, `=======`, and `>>>>>>>`).
5. Save the file.

For this assignment, the final resolved heading colour was set to **purple**:

```css
h1 {
    color: purple;
}
```

Then the resolved file was staged and committed:

```bash
git add index.css
git commit -m "Resolve merge conflict in index.css"
```

## Useful Git Commands

| Command | Purpose |
|---|---|
| `git status` | Shows the current branch and working-tree status. |
| `git branch` | Lists local branches. |
| `git switch main` | Switches to the `main` branch. |
| `git switch branch-1` | Switches to `branch-1`. |
| `git add index.css` | Stages the specified file. |
| `git add .` | Stages all changed files in the current project. |
| `git commit -m "message"` | Saves staged changes as a commit. |
| `git diff index.css` | Shows unstaged changes in `index.css`. |
| `git log --oneline` | Shows a short commit history. |
| `git log --graph --oneline --all --decorate` | Displays the branch and merge history as a graph. |
| `git merge branch-1` | Merges `branch-1` into the current branch. |
| `git remote -v` | Shows configured remote repository URLs. |
| `git push` | Pushes committed changes to the configured remote branch. |
| `git push -u origin --all` | Pushes all local branches to `origin` and sets upstream tracking. |

## GitHub Repository

**Repository:** [2023100000439_01_GitLab](https://github.com/Bayzid999/2023100000439_01_GitLab)

The `main`, `branch-1`, and `branch-2` branches were pushed to GitHub.

## How to View the Webpage

1. Open the project folder in Visual Studio Code.
2. Open `index.html`.
3. If the Live Server extension is installed, right-click `index.html` and select **Open with Live Server**.
4. Otherwise, open `index.html` in a web browser.

## Learning Outcomes

Through this assignment, I practised:

- Creating and switching between Git branches.
- Making commits on separate branches.
- Merging one branch into another.
- Identifying and resolving a merge conflict.
- Reviewing changes and commit history.
- Pushing local branches to a GitHub repository.