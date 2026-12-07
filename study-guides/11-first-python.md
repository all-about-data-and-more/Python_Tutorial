# Study guide: 11 - First Python

Companion to [11 - First Python](../11-first-python.ipynb). Questions you might be asked in an interview or a first-week conversation, with model answers. Try answering each one out loud before reading the answer.

## What are Python's basic built-in types?

`int` for whole numbers, `float` for numbers with a decimal point, `str` for text, `bool` for `True` and `False`, and `None`, which means no value, like `NULL` in SQL. `type()` tells you the type of any value.

## What's the difference between `/` and `//` in Python?

`/` is true division and always returns a float, so `6 / 2` is `3.0` and `170 / 200` is `0.85`. `//` is floor division: it divides and rounds down to the nearest whole number, so `7 // 2` is `3`. Rounding down means towards minus infinity, so `-7 // 2` is `-4`, not `-3`.

## How does Python's division differ from SQL's?

In SQLite and PostgreSQL, dividing one integer by another gives an integer with the decimal part cut off, so `170 / 200` is `0`, and the cut goes towards zero, so `-7 / 2` is `-3`. Python's `/` keeps the decimal, and its `//` rounds down rather than towards zero. To cut towards zero in Python, use `int(-7 / 2)`.

## Why is `0.1 + 0.2` not equal to `0.3`?

Floats are stored in binary, and most decimal fractions can't be represented exactly in binary, so `0.1 + 0.2` is `0.30000000000000004`. Round floats for display, compare them with a tolerance rather than `==`, and use the `decimal` module when exact decimal arithmetic matters, like money.

## What happens when you add `'40'` and `'60'`?

You get `'4060'`, because both are strings and `+` joins strings together. It doesn't raise an error, which makes it a silent bug when numbers arrive as text from a file or a form. Convert first with `int()` or `float()`. Adding a string to an integer, as in `'40' + 60`, raises a `TypeError`.

## What does `=` mean in Python?

Assignment: work out the value on the right, then attach the name on the left to it. That's why `count = count + 1` is valid. It isn't a comparison; comparing two values for equality uses `==`.

## What does a `NameError` usually mean?

That Python can't find a variable with that name: a typo, a difference in capital letters (names are case-sensitive), or, in a notebook, a cell that defines it hasn't been run in this session.
