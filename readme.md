# Python Tutorial

Free, hands-on Python notebooks for people who've never written code before, built as the companion to the Python lessons of the *All About Data & More* curriculum. If you've never written Python, or know just enough to be dangerous and want a real foundation, start with the Course Overview and work through the notebooks in order.

The notebooks are numbered to match the newsletter lessons. The SQL lessons, 1 to 9, live in [SQL_Tutorial](https://github.com/all-about-data-and-more/SQL_Tutorial); Python picks up at lesson 10. Every notebook reuses the same small shop as the SQL course, four customers and five orders, so each Python idea can be checked against a SQL query you've already seen.

## Start here

**[00 - Course Overview](00-course-overview.ipynb)** explains what a notebook is and the three ways to use these ones: read them on GitHub, run them free in Google Colab with nothing to install, or run them on your own machine.

## The notebooks

| Notebook | What it covers |
| --- | --- |
| [10 - What Python Is](10-what-python-is.ipynb) | What Python is and why a data person needs it next to SQL, scripts vs notebooks, packages, and the restart-and-run-all habit. No code to write yet. |
| [11 - First Python](11-first-python.ipynb) | Your first code: values, variables and types, arithmetic, why `/` and `//` differ from SQL's division, the numbers-stored-as-text trap, and f-strings. |
| [12 - Lists](12-lists.ipynb) | A whole column of values under one name: counting and averaging, indexing from the start and the end, slices that stop before their end, sorting, the empty list, and the `.sort()` and two-names-one-list mistakes. |

More notebooks follow lesson by lesson: dictionaries, conditionals, loops, functions, errors, files, and two notebooks on pandas. The full plan is in the Course Overview.

Each notebook has worked answers in [`solutions/`](solutions/) and interview-style questions with model answers in [`study-guides/`](study-guides/).

## The earlier notebooks and datasets

The original eleven notebooks, from variables through pandas, plus object-oriented programming, NumPy, Matplotlib, Seaborn and file handling, are in [`legacy/`](legacy/), and the datasets they use are in [`data/`](data/). They'll be folded into the lesson-aligned notebooks and the later track lessons over time.

## License

This project is licensed under the [MIT License](LICENSE.md).
