# Sorting
---
## `sort_3`

> Sorts a stack of three elements in ascending order:  
This function sorts exactly three elements in a stack by identifying the maximum and minimum values, then performing the necessary swaps and rotations to order the elements.

#### Original Function:
| **Library**    | None                                                                                                 |
|:---------------|:----------------------------------------------------------------------------------------------------|
| **Signature**  | `void sort_3(t_stack **stack_a);`                                                                    |
| **Parameters** | `stack_a`: A pointer to stack A, which contains exactly three elements.                              |
| **Return**     | None                                                                                                 |

#### **Usage Example:**

```c
// Initial stack A: 5 -> 3 -> 8 -> NULL
sort_3(&stack_a); 
// After sorting: 3 -> 5 -> 8 -> NULL
```

#### **Specifics:**

> - Uses comparisons to determine the maximum and minimum elements in the stack.
> - Applies `sa()`, `ra()`, and `rra()` operations to rearrange the elements in ascending order.

---

## `big_sort`

> Sorts a stack with more than three elements using an advanced sorting algorithm:  
This function handles large stacks by moving elements between two stacks (A and B), adjusting their positions based on calculated movements, and reordering the stacks until all elements are sorted.

#### Original Function:
| **Library**    | None                                                                                                 |
|:---------------|:----------------------------------------------------------------------------------------------------|
| **Signature**  | `void big_sort(t_stack **stack_a, t_stack **stack_b);`                                               |
| **Parameters** | `stack_a`: A pointer to stack A, which contains the elements to be sorted.  
|                | `stack_b`: A pointer to stack B, which serves as a temporary holding stack during sorting.            |
| **Return**     | None                                                                                                 |

#### **Usage Example:**

```c
// Initial stack A: 9 -> 4 -> 2 -> 8 -> 6 -> 5 -> NULL
// Initial stack B: (empty)
big_sort(&stack_a, &stack_b);
// After sorting stack A: 2 -> 4 -> 5 -> 6 -> 8 -> 9 -> NULL
// Stack B: (empty)
```

#### **Specifics:**

> - Applies the Turk Algorithm, transferring elements between stacks A and B using efficient movements.
> - Uses a combination of simultaneous rotations and independent movements to minimize the number of operations.

---

## `sort_cases`

> Sorts a stack based on its size using appropriate sorting strategies:  
This function selects the appropriate sorting strategy depending on the size of stack A, using a mix of sorting algorithms tailored for different cases.

#### Original Function:
| **Library**    | None                                                                                                 |
|:---------------|:----------------------------------------------------------------------------------------------------|
| **Signature**  | `void sort_cases(t_stack **stack_a);`                                                                |
| **Parameters** | `stack_a`: A pointer to stack A, which contains the elements to be sorted.                           |
| **Return**     | None                                                                                                 |

#### **Usage Example:**

```c
// Initial stack A: 7 -> 3 -> 4 -> 1 -> 6 -> 2 -> NULL
sort_cases(&stack_a);
// After sorting: 1 -> 2 -> 3 -> 4 -> 6 -> 7 -> NULL
```

#### **Specifics:**

> - For small stacks (2 or 3 elements), it uses simple swaps or `sort_3()`.  
> - For larger stacks (4 or more elements), it moves some elements to stack B, applies `big_sort()`, and then returns the sorted elements to stack A.

# Going
---