# Project 3 – Keyword Co-occurrence Network Analysis

## Overview
This project builds a network from the keywords of academic articles. Two
keywords are connected when they appear in the same article. The goal is to
find the most important keywords and keyword pairs.

## Repository contents
| File | Description |
|---|---|
| `notebook.ipynb` | Jupyter Notebook with all code, outputs, and comments |
| `report.md` | Short report that explains the results |
| `data/keywords_data.csv` | Dataset with the article keywords |

## How to run
1. Install the libraries: `pip install pandas nltk networkx matplotlib`
2. Open `notebook.ipynb` and run all cells.
   The data is loaded with the relative path `data/keywords_data.csv`.

## Git commands used in this project
| Command | What it does |
|---|---|
| `git init` | Starts a new git repository in the project folder |
| `git branch -M main` | Names the main branch `main` |
| `git remote add origin <url>` | Connects the local folder to the GitHub repository |
| `git status` | Shows which files changed and are not committed yet |
| `git diff --stat` | Shows a short summary of what changed in each file |
| `git add <file>` | Selects a file to include in the next commit |
| `git commit -m "message"` | Saves the selected changes with a message that explains them |
| `git push` | Sends the commits from my computer to GitHub |
| `git log --oneline` | Shows the list of commits, one per line |

## Tools
Python, pandas, nltk, networkx, matplotlib, Git, GitHub
