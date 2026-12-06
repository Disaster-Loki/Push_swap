*This project has been created as part of the 42 curriculum by sde-carv.*

# Push_swap

## Description

**Push_swap** is an algorithmic sorting project in the 42 curriculum. Given a list of unique integers in stack `a` and an initially empty auxiliary stack `b`, the program must sort stack `a` in ascending order using the minimum possible number of restricted stack operations (`sa`, `sb`, `ss`, `pa`, `pb`, `ra`, `rb`, `rr`, `rra`, `rrb`, `rrr`).

### Key Features

- **Doubly Linked List Stack Representation**: Uses `t_stack` nodes with `next`/`prev` pointers and precomputed rank indices (`index`).
- **Cost-Based Rotation Strategy ("Turk" / Cheapest-Move Optimization)**: Evaluates all four combined rotation cases (`rarb`, `rrarrb`, `rrarb`, `rarrb`) via `min_rot_ab` and `min_rot_ba` to push elements between stacks `a` and `b` in minimal operations.
- **Dedicated Small-Stack Sorters**: Specialized handling for 2 and 3 elements (`sort_three`) plus fast early exit if already sorted (`check_sorted`).
- **Strict Input Validation**: Rejects non-integers, integer overflows (`INT_MIN`/`INT_MAX`), empty arguments, and duplicate values by printing `Error` to `stderr`, while supporting both multi-argument and quoted space-separated inputs (`"3 2 1"`).

## Instructions

### Prerequisites

- A POSIX-compliant OS (Linux or macOS)
- `cc` (GCC or Clang)
- `make` (`GNU Make`)

### Compilation

1. Clone the repository and enter the directory:
   ```bash
   git clone https://github.com/Disaster-Loki/Push_swap.git
   cd Push_swap
   ```

2. Compile `push_swap`:
   ```bash
   make
   ```

3. Clean or rebuild:
   ```bash
   make clean
   make fclean
   make re
   ```

### Execution

Pass integers as separate arguments or inside quotes:

```bash
./push_swap 4 67 3 87 23
# or
./push_swap "4 67 3 87 23"
```

To count the number of operations generated or verify sorting with the 42 `checker` binary (if available on your system):

```bash
ARG="4 67 3 87 23"
./push_swap $ARG | wc -l
./push_swap $ARG | ./checker_linux $ARG
```

## Project Structure

- `inc/push_swap.h` — Stack structure and function prototypes.
- `src/` — Stack initialization, argument validation, indexing, and primitive stack operations (`push.c`, `swap.c`, `rotate.c`, `reverse.c`).
- `sort/` — Sorting algorithm (`stack_sort.c`, `case_stack_a.c`, `case_stack_b.c`, `rot_strat.c`, `rot_strat_utils.c`, `stack_utils.c`).
- `utils/` — String splitting (`ft_split.c`), printing (`ft_print.c`), and memory cleanup (`ft_free.c`).
- `Makefile` — Builds the `push_swap` executable.

## Resources

- [Push_swap Tutorial — Mechanical Turk Algorithm](https://medium.com/@ayogun/push-swap-c1f5d2d41e97)
- [Big-O Complexity Cheat Sheet](https://www.bigocheatsheet.com/)
- [42 Push_swap Visualizer (o-reo)](https://github.com/o-reo/push_swap_visualizer)

### AI Usage

AI tools were used occasionally to discuss rotation-cost edge cases and Big-O optimization ideas, as well as to format and draft this `README.md`. All sorting logic and C code were authored and tested by `sde-carv`.
