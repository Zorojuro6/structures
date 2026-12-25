[Français](README.fr.md) | English

# Data Structures

A Python implementation of three classic data structures: a stack, a queue, and a linked list. A small additional program checks whether the parentheses in a text are properly balanced using a stack.

## Contents

- **Stack** (`pile.py`): Last In, First Out (LIFO). Methods: `empiler`, `depiler`, `sommet`, `est_vide`, `taille`.
- **Parentheses Checker** (`parentheses.py`): `est_equilibre(texte)` checks `()`, `[]`, and `{}` using a stack.
- **Queue** (`file_attente.py`): First In, First Out (FIFO). Methods: `enfiler`, `defiler`, `premier`, `est_vide`, `taille`.
- **Linked List** (`liste_chainee.py`): Nodes that point to the next node. Methods: `ajouter_en_tete`, `ajouter_en_queue`, `vers_liste`.
- **Benchmark** (`mesure.py`): Compares removing the first element from a Python list and a `deque`.

## Installation

Tested with Python 3.14 on Windows. No external libraries are required to use the project.

To run the tests, install `pytest`:

```bash
py -m pip install pytest
```

## Usage

Each data structure is implemented as a class that can be imported into your own programs:

```python
from pile import Pile
from parentheses import est_equilibre

p = Pile()
p.empiler("a")
p.empiler("b")
print(p.depiler())                 # prints b
print(est_equilibre("(a[b]c)"))    # prints True
print(est_equilibre("(]"))         # prints False
```

The `pile.py` and `file_attente.py` files also contain a small demonstration:

```bash
py pile.py
py file_attente.py
py mesure.py
```

<<<<<<< HEAD
## Why Use a `deque`-Based Queue?

Removing the first element from a Python list requires shifting all the remaining elements, so the execution time increases quickly as the list grows.

`collections.deque` is designed to remove elements from the beginning without shifting anything.

On my machine, for 50,000 elements, `mesure.py` takes approximately 0.178 seconds for `list.pop(0)` compared to 0.003 seconds for `deque.popleft()`: a speed difference of about 25 times.

Increasing the size to 100,000 elements makes the execution time of the list operation grow by much more than a factor of two.

## Operation Complexity

| Operation | Structure | Complexity |
|---|---|---|
| `empiler` / `depiler` | Stack (Python list) | Constant time, O(1) |
| `enfiler` / `defiler` | Queue (`deque`) | Constant time, O(1) |
| `ajouter_en_tete` | Linked list | Constant time, O(1) |
| `ajouter_en_queue` | Linked list | Proportional to the length, O(n), because the list must be traversed |

## Tests

From the project root directory, run:

```bash
py -m pytest
```

The tests check:

- The removal order: Last In, First Out for the stack and First In, First Out for the queue.
- Errors when attempting to use an empty stack or queue.
- Parentheses validation, including incorrectly nested brackets, unclosed brackets, closing brackets without matching opening brackets, and empty text.
- Adding elements to the beginning and end of the linked list, including when the list is empty.

## Project Structure

<<<<<<< HEAD
- `pile.py`, `file_attente.py`, `liste_chainee.py`: data structure implementations.
- `parentheses.py`: parentheses balance checker.
- `mesure.py`: performance comparison.
- `test_pile.py`, `test_file.py`, `test_liste_chainee.py`: automated tests.
- `.gitignore`: excludes Python caches and temporary working files.

## Known Limitations

- The `Pile` uses a Python list and the `File` uses a `deque`: only the linked list is implemented manually using nodes.
- The linked list does not support deletion, searching, or size calculation.
- `ajouter_en_queue` traverses the entire list every time it is called.
- `est_equilibre` only checks `()`, `[]`, and `{}`. It cannot ignore brackets inside quotation marks or comments.
- None of the data structures is designed for simultaneous use by multiple programs.

## Future Improvements

- Add deletion, searching, and size calculation to the linked list.
- Maintain a pointer to the tail to make `ajouter_en_queue` a constant-time operation.
- Add a doubly linked list.
- Use the stack to evaluate mathematical expressions.
=======
## Améliorations futures
- Ajouter la suppression, la recherche et la taille à la liste chaînée.
- Garder un pointeur vers la queue pour rendre `ajouter_en_queue` constant.
- Ajouter une liste doublement chaînée.
- Utiliser la pile pour évaluer une expression mathématique.
>>>>>>> ad5065ee4bf227ad1ae5e926a2386ec82404dc98
