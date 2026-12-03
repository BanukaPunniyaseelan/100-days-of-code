## Day 1 | 2026.11.13

- **Goal:** Run my first python code
- **Done:** Created the repo, ran print and variables in Colab
- **Learned:** A variable is a name that stores a value
- **Stuck on:** Nothing
- **Tomorrow:** Tip calculator

## Day 2 | 2026.11.14

- **Goal:** Learn arithmetic operators, 'float()', and number formatting.
- **Done:**  Built Day02_tip_calculator
- **Learned:** I learned how to use 'float()' for decimal numbers, 'int()' for whole numbers, and ':.2f' to show two decimal places.
- **Stuck on:** Nothing
- **Tomorrow:** Name Formatter

## Day 3 | 2026.11.17

- **Goal:** Learn string methods such as '.strip()', '.upper()', '.lower()', and '.title()'.
- **Done:** Built Day03_name_formatter
- **Learned:** I learned that '.strip()' remove extra spaces, '.title()' capitalizes each word, and 'len()' counts characters in a string
- **Stuck on:** Nothing
- **Tomorrow:** Age Category Checker

## Day 4 | 2026.11.18

- **Goal:** Learn conditional statements using 'if', 'elif', and 'else'.
- **Done:** Built Day04_age_category
- **Learned:** Python checks conditions from top to bottom. Once one condition is true, it runs that block and skips the remaining 'elif' and 'else' blocks.
- **Stuck on:** Nothing
- **Tomorrow:** Logical Operators

## Day 5 | 2026.11.21

- **Goal:** Practice `input()`, `float()`, arithmetic operators, and `if/elif/else`.
- **Done:** Built Day05_text-based_calculator.
- **Learned:** I learned how to compare text using `==`, convert user input with `float()`, and prevent division by zero.
- **Stuck on:** Nothing
- **Tomorrow:** Password strength checker

## Day 6 | 2026.11.21

- **Goal:**Learn string methods, `len()`, Boolean values, and combined conditions.
- **Done:** Built Day06_password_strength_checker.
- **Learned:** I learned that `len()` returns the number of characters, `.isdigit()` checks for numbers, and `.isupper()` / `.islower()` check letter cases.
- **Stuck on:** Nothing
- **Tomorrow:** Multiplication Table

## Day 7 | 2026.11.22

- **Goal:** Learn `for` loops and `range()` function.
- **Done:** Built Day07_multiplication_table.
- **Learned:** `range(0, 13)` creates numbers from 1 to 10. A `for` loop repeats code once for every value in the range.
- **Stuck on:** Nothing
- **Tomorrow:** Favorite Movies

## Day 8 | 2026.11.23

- **Goal:** Learn lists, `append()`, `len()`, indexing, `sort()`, and `remove()`.
- **Done:** Built Day08_favorite_movie_list.
- **Learned:** Lists store multiple values. `append()` adds an item, `movies[0]` gets the first item, `movies[-1]` gets the last item, and `remove()` deletes a matching item.
- **Stuck on:** I initially tried to remove a movie without checking whether it existed. I learned to use `if movie in movies:` before calling `remove()`.
- **Tomorrow:** Contact Book.

## Day 9 | 2026.11.24

- **Goal:** Learn dictionaries, adding data, searching data, updating data, and deleting data.
- **Done:** Built Day09_contact_book.
- **Learned:** Dictionaries use key-value pairs. I learned how to add a contact, check whether a key exists with `in`, update a value, delete a key with `del`, and loop through `contacts.items()`.
- **Stuck on:** I first tried to access a contact that did not exist, which caused an error.  I learned to check with `if name in contacts: ` before accessing it.
- **Tomorrow:**Word Counter

## Day 10 | 2026.11.25

- **Goal:** Learn `.lower()`, `.split()`, loops, dictionaries, and counting data.
- **Done:** Built Day10_word_counter.
- **Learned:** I learned that `.split()` separates a sentence into words, `.lower()` makes text lowercase, and a dictionary can store each word as a key with its count as the value.
- **Stuck on:** I initially counted uppercase and lowercase versions of the same word separately. I fixed this by converting the sentence to lowercase before counting.
- **Tomorrow:** Palindrome Checker.

## Day 11 | 2026.11.26

- **Goal:** Lear string cleaning, slicing, reversal, and comparison.
- **Done:** Built Day11_palindrome_checker.
- **Learned:** I learned that `[::-1]` reverses a string, `.lower()` makes text lowercase, and `.replace(" ", "")` removes spaces before comparison.
- **Stuck on:** At first, `Madam` did not work because uppercase and lowercase letters were different. I fixed it by converting the text to lowercase before comparing it.
- **Tomorrow:** Reusable Calculator.

## Day 12 | 2026.11.27

- **Goal:** Learn functions, parameters, `return`, and organizing code into reusable blocks.
- **Done:** Built Day12_reusable_calculator.
- **Learned:** `def` creates a function, parameters accept values, and `return` sends a result back to the part of the program that called the function.
- **Stuck on:** I initially printed results inside every function. I learned that returning a value is better because the main program can decide how to display it.
- **Tomorrow:** Rock, Paper, Scissors.

## Day 13 | 2026.11.28

- **Goal:** Learn `random.choice()`, lists, `while` loops, and combined conditions.
- **Done:** Built Day13_rock_paper_scissors.
- **Learned:** I learned that `random.choice()` selects one random item from a list. I also learned how to use `or` to check several winning conditions.
- **Stuck on:** I initially forgot to convert the user’s input to lowercase, so `Rock` was treated as invalid. I fixed it with `.lower().strip()`.
- **Tomorrow:** Simple Quiz Game.

## Day 14 | 2026.11.29

- **Goal:** Learn functions, dictionaries, lists, scoring, and user-input validation.
- **Done:** Built Day114_simple_quiz_game.
- **Learned:** I learned that a function can return `True` or `False`, and that dictionaries are useful for grouping related information such as a question, options, and answer.
- **Stuck on:** I initially compared the user’s answer directly with the correct answer, but lowercase input caused a problem. I fixed it using `.upper().strip()`.
- **Tomorrow:** Number Analyzer.

## Day 15 | 2026.11.30

- **Goal:** Learn list comprehensions, filtering, transforming lists, and basic statistics.
- **Done:** Built Day15_number_analyzer.
- **Learned:** I learned that a list comprehension can create a new list in one line. For example, `[number * 2 for number in numbers]` doubles every value.
- **Stuck on:** I initially used `=` instead of `==` when checking even numbers. I learned that `==` compares values, while `=` assigns a value.
- **Tomorrow:** Student Grade System

## Day 16 | 2026.12.01

- **Goal:** Learn functions, parameters, `return`, input validation, lists, and conditions.
- **Done:** Built Day16_student_grade_system.
- **Learned:** I learned how to create reusable functions with `def`, return values with `return`, and validate user input before adding it to a list.
- **Stuck on:** I initially allowed scores above 100. I fixed this by checking both `score.isdigit()` and whether the score was between 0 and 100.
- **Tomorrow:** Library Book Manager.

## Day 17 | 2026.12.02

- **Goal:** Learn dictionaries, functions, menus, `while` loops, and changing stored data.
- **Done:** Built Day17_library_book_manager
- **Learned:** I learned how to use a dictionary as a small database. Each book ID is a key, and its title, author, and availability are stored in a nested dictionary.
- **Stuck on:** I initially allowed a user to borrow a book that was already borrowed. I fixed this by checking `books[book_id]["available"]` before changing it.
- **Tomorrow:** Bank Account Manager

## Day 18 | 2026.12.03

- **Goal:** Learn dictionaries, functions, menu loops, input validation, and updating stored data.
- **Done:** Built Day18_bank_account_manager.
- **Learned:** I learned how to update a dictionary value using `account["balance"] += amount` and how to store transaction history in a list.
- **Stuck on:** I initially allowed withdrawals larger than the balance. I fixed this by checking whether the amount was greater than the current balance.
- **Tomorrow:** Expense Tracker CLI.
