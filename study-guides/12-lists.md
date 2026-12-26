# Study guide: 12 - Lists

Companion to [12 - Lists](../12-lists.ipynb). Questions you might be asked in an interview or a first-week conversation, with model answers. Try answering each one out loud before reading the answer.

## What is a Python list?

An ordered, changeable collection of values under one name, written with square brackets, like `[40, 60, 80, 90, 140]`. It keeps its values in the order you add them, lets you pick them out by position, and can grow, shrink or change after it's made.

## Why does indexing start at 0?

An index is the distance from the start of the list, and the first value is zero steps from the start. So a list of five values has indexes 0 to 4, and asking for index 5 raises an `IndexError`. Negative indexes count from the end, so `-1` is always the last value.

## What does `orders[1:3]` return, and why?

The values at indexes 1 and 2. A slice includes its start and stops before its end, so the number of values is always end minus start. Leaving out the start begins at 0, and leaving out the end runs to the end of the list.

## What happens when a slice runs past the end of a list?

Nothing fails. `orders[3:10]` on a five-value list gives the two values that exist, and `orders[10:]` gives an empty list. Only a single index past the end raises an `IndexError`, which makes a wrong slice easy to miss.

## What's the difference between `sorted()` and `.sort()`?

`sorted(orders)` returns a new sorted list and leaves `orders` unchanged. `orders.sort()` sorts `orders` in place and returns `None`, so `orders = orders.sort()` replaces the list with `None`. Both accept `reverse=True`.

## What does `backup = orders` do?

It gives the same list a second name; it doesn't copy it. Any change made through `orders`, like an `append`, is visible through `backup`. To get an independent list, use `orders.copy()` (or `list(orders)`, or `orders[:]`).

## How do you average a list, and what can go wrong?

`sum(values) / len(values)`, since core Python has no `avg()`. On an empty list that divides by zero and raises a `ZeroDivisionError`, where SQL's `AVG` over no rows would return `NULL`. Check the length first.
