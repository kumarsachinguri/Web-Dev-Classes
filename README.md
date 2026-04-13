# Web Dev Classes

This repository contains the class starter code, assets, and assignments for students.

## Repo Structure

- `Html Basics/src/` - base code for the HTML/CSS class
- `Html Basics/images/` - image assets used in the project
- `Html Basics/logo.png` - logo asset
- `Html Basics/assignments/` - assignment references and expected output material

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/kumarsachinguri/Web-Dev-Classes.git
cd Web-Dev-Classes
```

### 2. Pull the latest code

Before starting classwork each day, always pull the latest changes from the default branch:

```bash
git checkout master
git pull origin master
```

Note: this repository currently uses `master` as the main/default branch. If that changes later, follow the default branch shown on GitHub.

### 3. Open the base code

Start your work from:

```text
Html Basics/src/
```

Main files:

- `Html Basics/src/index.html`
- `Html Basics/src/style.css`
- `Html Basics/src/script.js`

You can open `index.html` directly in the browser, or use a tool like VS Code Live Server for a better development experience.

## Student Workflow

### 1. Create your own branch

Do not work directly on `master`.

Create a branch using this format:

```bash
git checkout -b yourname/feature-name
```

Examples:

```bash
git checkout -b sachin/basics-of-html
git checkout -b sachin/navbar-homework
```

### 2. Make your changes

Update the files inside `Html Basics/src/` unless your instructor tells you otherwise.

### 3. Check your work

Before pushing:

- Make sure the page runs correctly
- Make sure file paths for images and CSS are correct
- Make sure your code is clean and readable
- Compare your result with the assignment/output reference if one is provided

### 4. Commit your work

```bash
git add .
git commit -m "Complete HTML basics assignment"
```

### 5. Push your branch

```bash
git push origin yourname/feature-name
```

## How to Raise a Pull Request

After pushing your branch:

1. Open the repository on GitHub.
2. GitHub will usually show a button to create a pull request for your recently pushed branch.
3. Create a pull request from your branch into `master`.
4. Add a clear title and short description of what you completed.
5. Add a screenshot of your output in the pull request comment or description.

Target branch:

```text
master
```

If your instructor later changes the default branch to `main`, then create the PR against `main`. For now, use `master`.

## Where to Find Code, Output, and Assignments

### Base code

- `Html Basics/src/`

### Assets

- `Html Basics/images/`
- `Html Basics/logo.png`

### Assignments / output references

- `Html Basics/assignments/`

If an assignment image or mock is shared by the instructor, use that as the reference for your final UI/output.

## Daily Class Routine

Use this checklist before you begin:

1. Open the repo folder.
2. Switch to `master`.
3. Pull latest changes.
4. Create a new branch for your task.
5. Complete your work.
6. Commit and push your branch.
7. Raise a pull request to `master`.

## Basic Git Commands

```bash
git checkout master
git pull origin master
git checkout -b yourname/feature-name
git add .
git commit -m "your message"
git push origin yourname/feature-name
```

## Class Expectations

- Use meaningful branch names
- Push your own branch, not `master`
- Raise a pull request for review
- Add a screenshot with your pull request
- Follow the provided folder structure
- Do not modify unrelated files
- AI-generated work is not allowed unless your instructor explicitly says otherwise

## If You Are Behind

If the class repo has new updates and you already have an older local copy:

```bash
git checkout master
git pull origin master
git checkout yourname/feature-name
git merge master
```

If you are not comfortable with merge conflicts, ask in class before continuing.

## Need Help?

Before asking for help, share:

- The branch name you are working on
- The file you changed
- A screenshot of the issue
- The exact error message, if any
- Push your issue to Whatsapp group chat

That makes it much easier to help you quickly.
