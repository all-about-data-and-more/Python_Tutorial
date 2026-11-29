# Study guide: 10 - What Python Is

Companion to [10 - What Python Is](../10-what-python-is.ipynb). Questions you might be asked in an interview or a first-week conversation, with model answers. Try answering each one out loud before reading the answer.

## What is the difference between SQL and Python?

SQL is a declarative language for asking a database questions: you describe the result you want, and the database works out how to get it. Python is a general-purpose, imperative language: you write the steps yourself. That makes Python more work for a simple question about tables, but it can do jobs SQL can't, like reading files, calling APIs, sending emails and building models. Most data work uses both.

## When would you use SQL instead of Python, and the other way round?

Use SQL for questions about data that's already in a database, like filtering, joining, grouping and ranking, because the database does that efficiently and the query is easy to read. Use Python for the work around it: getting data in from files or websites, cleaning it, automating a job on a schedule, charting the result, or modelling it.

## What is the Python interpreter?

The program that reads Python code and carries it out, one instruction after another. Running a script or a notebook cell means handing code to the interpreter.

## What's the difference between a script and a notebook?

A script is a `.py` file that runs from top to bottom every time, which makes it the right shape for scheduled jobs and pipelines. A notebook is made of cells you can run one at a time in any order, with each result shown underneath, which makes it good for exploring and teaching but risky if cells are run out of order.

## Why can a notebook give a wrong answer even when every cell looks right?

Because a notebook remembers what every cell has done since it started, in the order you ran them. If you edit an early cell and don't rerun it, later cells still use the old value. The habit that prevents it is to restart the notebook and run all cells from the top before trusting or sharing a result.

## What is a package or library?

Code other people have written and shared so you can use it instead of writing it yourself. Some, like `statistics` and `csv`, come with Python; others, like pandas for tables, NumPy for numbers and Matplotlib for charts, are installed separately.

## Why should you learn Python 3 and not Python 2?

Python 2 stopped receiving any fixes, including security fixes, on 1 January 2020, and Python 3 isn't fully compatible with it. A quick way to spot Python 2 code is `print` without brackets, which Python 3 rejects with a `SyntaxError`.
