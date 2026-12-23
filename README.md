https://codefinity.com/

### Codefinity – Python from Zero to Hero


## The exercises in these courses were completed on the Codefinity website using interactive exercises and learning videos. Since copying and pasting my practise codes isn't possible, this README summarizes what I learned in each course.

## Courses

* **01 – Introduction to Python:** [Folder](courses/01-introduction-to-python/) · [Certificate](courses/01-introduction-to-python/introduction-to-python.png) · [PDF](courses/01-introduction-to-python/introduction-to-python.pdf)
* **02 – Data Types in Python:** [Folder](courses/02-data-types-in-python/) · [Certificate](courses/02-data-types-in-python/data-types-in-python.png) · [PDF](courses/02-data-types-in-python/data-types-in-python.pdf)
* **03 – Python Data Structures:** [Folder](courses/03-python-data-structures/) · [Certificate](courses/03-python-data-structures/python-data-structures.png) · [PDF](courses/03-python-data-structures/python-data-structures.pdf)
* **04 – Control Flow in Python:** [Folder](courses/04-control-flow-in-python/) · [Certificate](courses/04-control-flow-in-python/control-flow-in-python.png) · [PDF](courses/04-control-flow-in-python/control-flow-in-python.pdf)
* **05 – Python Loops Tutorial:** [Folder](courses/05-python-loops-tutorial/) · [Certificate](courses/05-python-loops-tutorial/python-loops-tutorial.png) · [PDF](courses/05-python-loops-tutorial/python-loops-tutorial.pdf)
* **06 – Python Functions Tutorial:** [Folder](courses/06-python-functions-tutorial/) · [Certificate](courses/06-python-functions-tutorial/python-functions-tutorial.png) · [PDF](courses/06-python-functions-tutorial/python-functions-tutorial.pdf)
* **07 – Object-Oriented Programming in Python:** [Folder](courses/07-object-oriented-programming-in-python/) · [Certificate](courses/07-object-oriented-programming-in-python/object-oriented-programming-in-python.png) · [PDF](courses/07-object-oriented-programming-in-python/object-oriented-programming-in-python.pdf)


## (1) Introduction to Python

# **Getting Started**
* **Print Statements:** How to use `print()` to output text and numbers to the screen.
* **Comments:** Lines starting with `#` are ignored by Python and are used to document code. You can quickly comment/uncomment lines with `Ctrl + /` (Windows).
* **Simple Math Operations:** Basic arithmetic operators for calculations: addition (`+`), subtraction (`-`), multiplication (`*`), and division (`/`).

# **Variables and Types**
* **Data Types:** Every piece of data has a type, which can be checked with `type()`:
  * `int` (integers): whole numbers without decimals (e.g., `3`, `10`).
  * `float` (floating-point numbers): numbers with decimals (e.g., `1.99`, `2.50`).
  * `str` (strings): sequences of characters/text enclosed in quotes (e.g., `"apple"`).
  * `bool` (booleans): `True` or `False` values used for conditions.
* **Variables & Reassignment:** Storing data in variables using `=` and updating them by assigning a new value. Using a variable before assigning it raises a `NameError`.
* **Variable Naming Rules:**
  * Must start with a letter or an underscore (`_`), never a number.
  * Can only contain letters, numbers, and underscores (no dashes `-` or special characters).
  * Case-sensitive (`item` and `Item` are different variables).
  * Cannot use Python's reserved keywords (e.g., `print`, `if`, `type`).
* **String Indexing & Length:** Indexing starts at `0` (positive) and `-1` from the end (negative). `len()` counts all characters in a string, including spaces.
* **String Slicing & Concatenation:** Extracting substrings using `string[start:end]` (`end` is excluded) and joining strings together using the `+` operator.
* **F-Strings:** Placing an `f` before the opening quote lets you embed variables and expressions directly inside curly braces `{}` (e.g., `f"Total: {total_cost:.2f}"`).

# **Conditional Statements**
* **Boolean Comparison Operators:** Expressions that evaluate to `True` or `False`: equal (`==`), not equal (`!=`), greater than (`>`), less than (`<`), greater than or equal (`>=`), less than or equal (`<=`).
* **Logical Operators:** Combining multiple conditions with `and` (both must be `True`), `or` (at least one must be `True`), and `not` (reverses the boolean value).
* **Membership Operators:** Using `in` and `not in` to check if a substring or item exists inside an iterable object.
* **Type Comparisons:** Verifying data types using `type(variable) == str` (or `int`, `float`, etc.).
* **Conditional Expressions:** Using `if`, `elif`, and `else` (including nested `if-else` blocks) to run different code depending on conditions. Remember colons (`:`) and consistent indentation.

# **Other Data Types (Lists, Tuples & Dictionaries)**
* **Lists (`list`):** Created with `[]` or `list()`. Ordered, **mutable** (changeable), and allow duplicates. Can hold mixed data types and nested lists (accessed via `list[i][j]`).
  * **Common List Methods:** `append()` (add to end), `remove()` (remove first occurrence), `sort()` (sort in place).
* **Tuples (`tuple`):** Created with `()` or `tuple()`. Ordered, **immutable** (unchangeable), and allow duplicates. Mutable objects nested *inside* a tuple (like a list) can still be modified.
  * **Tuple Operations & Methods:** Concatenation with `+`, indexing (out-of-range raises `IndexError`), unpacking into variables (`a, b, c = my_tuple`), `count()`, and `index()`.
* **Dictionaries (`dict`):** Created with `{key: value}`. Preserve insertion order and are **mutable**. Keys must be unique and immutable; values can be any type.
  * **Common Dictionary Methods:** `get()` (returns `None` if key is missing instead of raising an error), `update()` (adds/overwrites key-value pairs), `pop()` (removes a key and returns its value).

# **Loops**
* **For Loops (Definite Iteration):** Iterate over sequences (`list`, `tuple`, `str`, `dict`). On dictionaries, looping directly iterates over keys; use `.values()` for values and `.items()` for key-value pairs.
* **While Loops (Indefinite Iteration):** Run continuously as long as a condition remains `True`. The counter/condition variable must be updated inside the loop (e.g., `+=`, `-=`) to avoid infinite loops.
* **`range()` Function:** Generates sequences of numbers using `range(start, stop, step)` (`stop` is excluded).
* **Iterating Over Indexes:** Combining `range(len(list))` allows modifying list elements directly by their index.
* **Nested Loops:** Placing one loop inside another to process multi-dimensional data like lists of lists.

# **Functions**
* **Built-in Functions:** Ready-to-use functions such as `sum()`, `max()`, `min()`, `float()`, `int()` (truncates decimals), `sorted()` (returns a new sorted list without modifying the original), and `zip()` (pairs elements from multiple iterables into tuples).
* **User-Defined Functions:** Created with `def function_name(parameters):` and exited with `return`. Parameters are the placeholders in the definition; arguments are the actual values passed when calling.
* **Void Functions / No Return:** Functions that perform actions (like printing or modifying a data structure) without a `return` value automatically return `None`.
* **List Behavior in Functions:** Because lists are mutable, modifying a list inside a function changes the original. Use `.copy()` to work on a copy instead.
* **Default & Keyword Arguments:** Parameters can have default values (e.g., `discount=0.10`). Keyword arguments let you pass values by parameter name in any order for better readability.


## (2) Data Types in Python

# **Numbers**
* **Numeric Types (`int` & `float`):** Whole numbers (`int`, arbitrarily large) vs. decimal numbers (`float`, stored as binary fractions, so tiny rounding differences like `0.1 + 0.2` are normal). In boolean contexts, `0` and `0.0` are falsey and all other numbers are truthy.
* **Scientific Notation & Readability:** Compact power-of-ten literals like `1e-3` or `6.02e23` are always `float`. Use underscores (`1_000_000`) instead of commas or spaces for readability.
* **Basic Arithmetic & Precedence:** Addition (`+`), subtraction (`-`), multiplication (`*`), division (`/` — always returns a `float`), and exponentiation (`**` — right-associative). Precedence follows `**` > unary `+/-` > `*`, `/` > `+`, `-`, with parentheses making intent explicit.
* **Advanced Arithmetic:** Floor division (`//`) rounds down toward $-\infty$ (useful for chunking or full groups), and modulo (`%`) returns the remainder with the same sign as the divisor (useful for clocks and cycling).
* **Rounding & `math` Module:** Built-in `round(x, ndigits)` uses round-half-to-even. The `math` module provides `floor()`, `ceil()`, `trunc()`, `sqrt()`, constants `pi` and `e`, plus `isfinite()`, `isnan()`, and `isinf()`.

# **Booleans and Comparisons**
* **Boolean Basics & Truthiness:** `True` and `False` power control flow. Common falsey values are `False`, `None`, `0`, `0.0`, `""`, and empty containers (`[]`, `()`, `{}`, `set()`); non-empty strings—even `"0"` or `"False"`—are truthy.
* **Comparison Operators & Chaining:** `==`, `!=`, `>`, `<`, `>=`, `<=` (remember `=` assigns while `==` compares). Chained comparisons like `0 < x < 10` evaluate ranges naturally; string comparisons are case-sensitive and lexicographic.
* **Identity vs. Equality:** `is` / `is not` check object identity (memory reference), while `==` / `!=` check value equality. Use `is None` for singletons, `==` for numbers/strings, and direct truthiness for booleans.
* **Logical Operators & Short-Circuiting:** Precedence is `not` > `and` > `or`. `not` always returns a `bool`, whereas `and` and `or` short-circuit and return one of their operands (enabling fallbacks like `username or "Guest"`).

# **Strings**
* **Creating & Inspecting Strings:** Unicode text sequences created with single/double quotes or triple quotes for multiline text. Escape sequences handle special characters like `\n`, raw strings (`r"..."`) preserve backslashes (e.g., Windows paths), and `len()` counts all characters including spaces/newlines.
* **Indexing & Slicing:** Zero-based and negative indexing (`-1` is last); out-of-range indices raise `IndexError`. Slicing (`[start:stop:step]`) stops before `stop`, trims out-of-bounds slices safely, and reverses with `[::-1]`.
* **Searching & Measuring:** Substring checks via `in`/`not in`, position lookups with `find()`/`rfind()` (`-1` if missing) and `index()` (raises `ValueError`), occurrence counts with `count()`, and boundary checks with `startswith()`/`endswith()`.
* **Immutability & Building:** Strings cannot be edited in place (`s[0] = ...` raises `TypeError`); methods like `replace()` and `strip()` return new strings. Collect pieces in a list and join once with `"".join(...)` for efficient building.
* **Concatenation, Repetition & Formatting:** Combine a few strings with `+` (converting numbers via `str()`), repeat with `*`, join iterables with `"sep".join(...)`, and format values/decimals (`:.2f`) or escaped braces (`{{}}`) with f-strings.

# **Cross-Type Interactions**
* **Type Conversion Essentials:** `int()` truncates floats toward zero and parses integer strings (`int("2.5")` and `int("42a")` raise `ValueError`); `float()` rejects commas (`"2,5"` raises `ValueError`); `str()` creates text representations; `bool()` applies truthiness rules.
* **Comparing Strings Safely:** Normalize input with a repeatable pipeline—`.strip()` for whitespace and `.casefold()` (stronger than `.lower()` for international text like `"straße"`)—before `==`, `in`, `startswith()`, or `endswith()`.
* **None & Binary Data:** Use `None` (and `is None`) to represent missing values distinctly from `0` or `""` (e.g., `tag=None` defaults). Use `bytes` (immutable) and `bytearray` (mutable) for binary data, opened with `"rb"`.
* **Encoding & Decoding:** Convert between `str` and `bytes` explicitly using `.encode("utf-8")` and `.decode("utf-8")`; mixing them directly with `+` raises `TypeError`, and byte length can differ from character length for multi-byte characters. 


## (3) Python Data Structures

# **Mastering Python Lists**
* **Creating & Measuring Lists:** Ordered, mutable collections created with `[]` (empty or mixed types). `len()` returns the top-level item count, treating any nested list as a single element.
* **Indexing & Nested Lists:** Zero-based and negative indexing (`-1` for the last item). Multi-dimensional data (matrices, records) uses sequential indices like `cities[1][0]`.
* **Modifying & Slicing:** Update single items (`cities[2] = "Rome"`), replace ranges/slices (`cities[-2:] = [...]`), or insert multiple elements in one step.
* **Adding Elements:** `append()` adds one item to the end (great for building lists in loops); `insert(index, element)` places one item at a specific position and shifts subsequent items.
* **Removing Elements:** `del list[index]` deletes by position; `remove(value)` deletes the first matching value and raises `ValueError` if missing (guard with `if value in list:`).

# **Mastering Python Dictionaries**
* **Creating & Key Rules:** Ordered (insertion-preserving), mutable `{key: value}` mappings. Keys must be unique (duplicates overwrite earlier values) and immutable (`str`, numbers, tuples); values can be any type.
* **Accessing & Checking Keys:** Retrieve values by key (`book["year"]`), inspect keys via `.keys()` (`dict_keys`), iterate over keys, and check membership with `in`.
* **Adding & Updating:** Assign `book["genre"] = "Romance"` to insert a new key or reassign `book["year"] = 1815` to update an existing one.
* **Removing & Clearing:** `del dict[key]` removes an entry (and `del dict` deletes the variable itself, causing `NameError`); `pop(key)` removes and returns the value (raises `KeyError` if absent); `popitem()` removes and returns the last inserted pair; `clear()` empties the dictionary.

# **Mastering Python Tuples**
* **Creating Tuples:** Ordered, immutable sequences enclosed in `()` with commas. Single-element tuples require a trailing comma (`("Inception",)`), empty tuples use `()`, and `tuple(iterable)` converts other sequences.
* **Indexing & Concatenation:** Supports positive and negative indexing just like lists, and merges sequences into a new tuple using `+` (or `+=`).
* **Workarounds for Mutation:** Elements cannot be changed, added, or removed in place (`del tuple_name` removes the whole reference). To edit items, convert to a `list`, modify, and convert back with `tuple()`.
* **Tuple Methods:** `count(value)` returns how often a value appears; `index(value)` returns the first matching index or raises `ValueError` if not found.

# **Mastering Python Sets**
* **Creating Sets:** Unordered, mutable collections of unique, immutable elements created with `{...}` or `set(iterable)` (passing multiple separate arguments to `set()` raises `TypeError`; duplicates are removed automatically).
* **Adding Elements:** `add()` inserts one element at a time; `update()` merges multiple elements from a list, tuple, or another set without creating duplicates.
* **Membership & Iteration:** Indexing is not supported because order is arbitrary. Use `in` for membership checks and `for` loops to iterate through elements.
* **Removing & Clearing:** `remove()` deletes an element and raises `KeyError` if missing; `discard()` safely ignores missing elements; `clear()` removes all items. 


## (4) Control Flow in Python

# **Mastering Python if Statements**
* **Conditional Statements & Syntax:** Execute indented blocks only when a condition evaluates to `True`; lowercase `if` and trailing colons (`:`) are mandatory.
* **Comparison Operators & Chaining:** `==`, `!=`, `>`, `<`, `>=`, `<=` compare values (remember `=` assigns while `==` compares). Use direct boolean checks (`if morning_run_completed:`) instead of `== True`, and chained comparisons (`5000 <= daily_steps <= 10000`) for readable range checks.
* **Logical Operators:** Combine multiple conditions with `not` (inversion), `and` (all true), and `or` (at least one true), which is generally cleaner than heavily nested `if` blocks.
* **Operator Precedence:** Arithmetic (`*`, `/` before `+`, `-`) evaluates before comparisons, which evaluate before logical operators (`not` > `and` > `or`); use parentheses `()` to make intent explicit.

# **Mastering Python if-else Statements**
* **Syntax & Flow:** `else` acts as the fallback branch when the `if` condition is `False` (no condition on `else`, lowercase keyword, colon, and proper indentation required).
* **Conditional Expressions (Ternary Operator):** Compact single-line assignment using `true_value if condition else false_value` (e.g., `status = "Goal Reached" if steps_taken >= 10000 else "Keep Going"`); stick to full `if-else` blocks for complex logic.

# **Mastering Python if-elif-else Statements**
* **Mutually Exclusive Branching:** Evaluates conditions sequentially from top to bottom and executes only the first matching `if`/`elif` block, skipping remaining checks.
* **Efficiency & Clarity:** Preferred over independent `if` statements when selecting among ranges or categories because it avoids redundant checks and guarantees one fallback `else` branch runs if none match.


## (5) Python Loops Tutorial

# **The For Loop**
* **Syntax & Sequence Iteration:** Repeat code for each item in a sequence (`list`, `str`, `tuple`, `range`) using meaningful loop variable names; can also build new lists incrementally with `append()`.
* **Iterating with `range()`:** Control start, exclusive end, and step (`range(start, end, step)`), including reverse index iteration (`range(len(list) - 1, -1, -1)`).
* **Counting & Accumulators:** Initialize a counter/total variable before the loop and update it with shorthand operators like `+=`.
* **Loop Control Statements:** `break` exits the loop early, `continue` skips the rest of the current iteration, and `pass` acts as a no-op placeholder.
* **Loop `else` Clause:** Runs only if the loop completes without hitting `break`; pair with `in`/`not in` for membership checks.
* **`enumerate()`:** Retrieves both zero-based index and value simultaneously (`for index, value in enumerate(seq):`).

# **The while Loop**
* **Condition-Driven Repetition:** Checks the boolean condition before each iteration; requires explicit index/counter initialization and updates (`+= 1`).
* **Infinite Loops:** Occur when a condition stays permanently `True` or the control variable is never updated; `while True:` requires an explicit exit condition like `break`.
* **Conditionals & Control Flow:** Combine `if`/`else`, `break`, and `continue` inside `while` loops (remember to advance the index before `continue` when manually indexing).
* **Loop `else` Clause:** Executes only when the condition becomes `False` normally, not when interrupted by `break`.
* **Choosing `for` vs. `while`:** Prefer `for` for known iteration counts or sequences (cleaner, lower infinite-loop risk) and `while` for dynamic conditions or indefinite loops.

# **Nested Loops**
* **Nested `for` Loops:** Run an inner loop completely for each outer iteration to generate patterns or traverse lists of lists.
* **Nested `while` Loops:** Handle multi-dimensional data (such as trips and expense lists) with nested index counters (`i`, `j`) when iteration counts are dynamic.
* **Conditions & Early Exits:** Add `if`/`else` to filter or label entries, and use `break`/`continue` to stop or skip within the active inner loop.

# **List and Dictionary Comprehensions**
* **List Comprehensions:** Concise single-line list construction (`[expr for elem in iterable]`), optionally filtered with a trailing `if condition`.
* **Dictionary Comprehensions:** Build `{key_expr: val_expr for item in iterable}` mappings in one expression, including conditional filtering.
* **Unpacking Pitfall:** Match the tuple/list unpacking target count to each element's length (e.g., `city, country, budget`), or Python raises `ValueError`. 


## (6) Python Functions Tutorial

# **What Is a Function in Python?**
* **Definition & Purpose:** Named, reusable blocks of code defined with `def` and `snake_case` names that break large programs into smaller, maintainable steps.
* **Arguments & Function Body:** Inputs passed on call (values, lists, dicts, etc.) processed inside an indented body using loops, conditionals, or built-ins (`print()`, `len()`, `sum()`, `max()`, `min()`).
* **Return Values & Early Exit:** `return` sends a result back to the caller and immediately terminates function execution; functions without a return value implicitly return `None`.

# **Positional and Optional Arguments**
* **Positional Arguments:** Passed in parameter order; can also be invoked via keyword arguments or dictionary unpacking (`func(**args)`) for clarity and order independence.
* **Optional (Default) Arguments:** Parameters assigned fallback values in the signature; must appear after all required non-optional parameters.
* **Combining Both:** Required positional parameters come first, followed by optional/named parameters that can be overridden positionally or by name.

# **Arbitrary Arguments**
* **Arbitrary Positional Arguments (`*args`):** Collects any number of extra positional inputs into a tuple (empty tuple `()` when none are passed).
* **Arbitrary Keyword Arguments (`**kwargs`):** Collects any number of named inputs into a dictionary for flexible settings (e.g., `settings.get("discount", 0)`).
* **Combining `*args` and `**kwargs`:** Allows a single function to accept variable sequences of values alongside arbitrary named options.

# **Function Return Value Specification**
* **Single & Multiple Returns:** Return one value or multiple comma-separated values (unpacked on call) or packed collections (`list`/`tuple`); includes string helpers like `join()` and `strip()`.
* **Sentinel `None` Returns:** Explicitly signals missing results (e.g., failed lookups) or parse errors (`ValueError` caught and converted to `None`), checked with `is None`.
* **Generator Functions (`yield`):** Produces values lazily one at a time via `next()`/iteration, saving memory on large datasets or streams.

# **Recursion and Lambda Functions**
* **Recursion:** Self-calling functions using a base case to stop and a recursive case to shrink the problem on the call stack (e.g., traversing nested dicts with `isinstance(content, dict)`).
* **Lambda Functions:** Concise anonymous single-expression functions (`lambda args: expr`), including immediately invoked expressions (IIFE) like `(lambda x: x**2)(5)` to isolate scope.
* **Writing Maintainable Functions:** Use descriptive names, follow the single responsibility principle, and keep functions short and focused—refactoring oversized logic into smaller helpers. 


## (7) Object-Oriented Programming in Python

# **Introduction to Python OOP**
* **Classes vs. Dictionaries:** Dictionaries only store key-value data, while classes bundle data (attributes) and behavior (methods) into reusable blueprints.
* **Objects, `__init__` & `self`:** Instances hold concrete values and independent state; `__init__(self, ...)` initializes attributes, and `self` references the calling instance.
* **Functions vs. Methods & Variables:** Functions are standalone, whereas methods operate on object/class state; instance variables (`self.attr`) are unique per object, while class variables are shared across all instances.

# **Inheritance**
* **Base Classes & Subclasses:** Models `is-a` relationships so subclasses reuse and extend parent behavior (DRY), using `super()` to call parent constructors and overridden methods.
* **Multiple Inheritance & Deep Chains:** Allows combining behaviors across multiple parents or layering specializations, while trading off readability, tight coupling, and refactoring effort.
* **Abstract Base Classes (ABCs):** Use `ABC` and `@abstractmethod` to define formal contracts that concrete subclasses must implement and cannot be instantiated without.

# **Composition**
* **Has-a Relationships:** Embeds component instances inside a class (e.g., `Car` with `Engine`, or an RPG `Warrior` holding `Weapon`, `Armor`, `Helmet`, `Shield` and interacting with `Enemy`) for flexible runtime behavior.
* **Modular Design & Pitfalls:** Keeps responsibilities separated and swappable, while avoiding god objects, leaking component APIs, and hidden coupling.

# **Polymorphism**
* **Common Interface, Distinct Behavior:** Lets different types respond to the same call via duck typing, method overriding (with `super()`), operator overloading, ABCs, and `Protocol` structural typing.
* **Practical Applications:** Scales media players, game systems, web frameworks, data processing pipelines, and UI components without rigid conditionals.

# **Encapsulation**
* **Access Conventions & Name Mangling:** Uses public names, `_protected` conventions, and `__private` attributes (name-mangled to `_ClassName__attr`) to protect internal state.
* **Properties & Data Hiding:** Combines validated methods, `@property` getters/setters/computed properties, and layered access boundaries to expose clean APIs while hiding internals

