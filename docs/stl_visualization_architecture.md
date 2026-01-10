# RAD Debugger Type Visualization Architecture

This document captures findings from investigating the type visualization system for GitHub Issue #2 (STL Type Visualization).

## Current System Overview

### Data Flow

```
Variable in Watch Window
    |
    v
Auto-Hook Matching (by type pattern)
    | [type_views[] or config]
    v
Expression String (e.g., "array(ptr, count)")
    |
    v
Expression Parser -> E_Expr tree
    |
    v
IR Generation (eval_ir.c) -> E_IRNode tree
    | [Resolve identifiers, apply lenses]
    v
Type Wrapping (E_TypeKind_Lens)
    |
    v
Expand Handler (eval_types.c)
    | [E_TYPE_EXPAND_INFO/RANGE functions]
    v
Row Count + Value Generator
    |
    v
Watch Window Display
```

### Key Files

| File | Purpose |
|------|---------|
| `src/raddbg/raddbg_core.c` | `type_views[]` table (lines ~11825-11848) |
| `src/eval/eval_core.h` | `E_AutoHookNode`, `E_AutoHookMap` structures |
| `src/eval/eval_core.c` | Lens definitions, auto-hook registration |
| `src/eval/eval_types.c` | Lens implementations (array, list, slice, only, omit, etc.) |
| `src/eval/eval_types.h` | Lens function macros (`E_TYPE_EXPAND_*`) |
| `src/eval/eval_ir.c` | IR generation, identifier resolution |
| `src/eval/eval_parse.c` | Expression parsing |
| `src/eval/eval_interpret.c` | Bytecode interpretation |
| `src/config/config_core.h` | CFG_Node tree-based config format |

### Type Views Table

Located in `raddbg_core.c`, the `type_views[]` table maps type patterns to expressions:

```c
type_views[] =
{
  { 1, 0, str8_lit_comp("std::vector<?>"),        str8_lit_comp("array(...)") },
  { 1, 0, str8_lit_comp("std::basic_string<?>"),  str8_lit_comp("...") },
  // ...
};
```

These get registered via `e_auto_hook_map_insert_new()` and matched against variable types.

### Lens Architecture

Lenses are type transformation functions. Each lens implements three handlers:

```c
// Returns row count for expansion
E_TYPE_EXPAND_INFO_FUNCTION_DEF(name) {
  return (E_TypeExpandInfo){start_idx, count};
}

// Maps indices to display values
E_TYPE_EXPAND_RANGE_FUNCTION_DEF(name) {
  for(idx in range) {
    evals_out[idx] = e_eval_wrapf(eval, "$[%I64u]", idx);
  }
}

// Optional: Parse-time IR extension
E_TYPE_IREXT_FUNCTION_DEF(name) {
  // Build user_data for expand functions
}
```

### Existing Lenses

| Lens | Purpose | Arguments |
|------|---------|-----------|
| `array(ptr, count)` | Display pointer as array | pointer, element count |
| `list(head, next, value, count)` | Follow linked list | head ptr, next member, value member, max count |
| `circular_list(sentinel, next, value)` | Follow circular linked list | sentinel ptr, next member, value member |
| `slice(struct)` | Display struct with ptr+count members | single struct (auto-discovers members) |
| `rows(cols, stride)` | 2D array view | column count, row stride |
| `sequence(count)` | Numbered sequence | count |
| `only(f1, f2, ...)` | Show only specified fields | field names |
| `omit(f1, f2, ...)` | Hide specified fields | field names |

### New: `circular_list` Lens (Added for Issue #2)

The `circular_list` lens was added to support MSVC STL containers that use circular doubly-linked lists with a sentinel node (e.g., `std::list`, `std::unordered_map`).

**Syntax**: `circular_list(sentinel, next_member, value_member)`

**How it works**:
1. Takes a pointer to the sentinel node (e.g., `_Myhead`)
2. Reads `sentinel->next_member` to get the first real element
3. Iterates following `next_member` until returning to `sentinel`
4. Does NOT include the sentinel node in the results
5. Optionally displays `value_member` for each node

**Implementation**: `src/eval/eval_types.c` (lines ~2944-3252)

## Limitations Discovered

### 1. Expression Context Loss

**Problem**: When lens arguments contain expressions like `_List._Mypair._Myval2._Mysize`, they lack the parent variable context (e.g., `mappy_nums.`).

**Symptom**: Count limits in `list()` return 0 because the expression can't resolve.

**Location**: Expression evaluation in `E_TYPE_EXPAND_INFO_FUNCTION_DEF` doesn't have access to the original variable's full path.

### 2. Nested Type View Crashes

**Problem**: Applying `only(first, second)` to `std::pair` when nested inside `list()` crashes the debugger.

**Symptom**: Adding `{ "std::pair<?>", "only(first, second)" }` to type_views crashes when viewing `unordered_map`.

**Likely cause**: Recursion or context corruption when type views are applied to lens-generated values.

### 3. Circular List Detection

**Problem**: MSVC's `std::list` (used by `unordered_*`) is circular with a sentinel node. The `list()` lens follows pointers until count is reached, but if count expression doesn't evaluate, it may include the sentinel.

**Symptom**: `unordered_map` with 2 elements shows 3 entries.

### 4. No Conditional Expansion

**Problem**: Natvis has `<If Condition="...">` for different expansion paths. Current system only has ternary operator in expressions.

**Workaround**: Used ternary for `std::basic_string` SSO detection:
```c
"_Mypair._Myval2._Myres <= 15 ? array(..._Buf...) : array(..._Ptr...)"
```

## Implementation Options

### Option 1: Fix Expression Context (Recommended - Do First)

**Goal**: Pass parent expression context to lens argument evaluation.

**Approach**:
1. In `E_TYPE_IREXT_FUNCTION_DEF`, store the parent expression path
2. When evaluating count expressions in `E_TYPE_EXPAND_INFO_FUNCTION_DEF`, prepend the parent path
3. Alternatively, modify `e_value_from_expr()` to accept an evaluation context

**Files to modify**:
- `src/eval/eval_types.c` - `E_ListIRExt` struct, expand functions
- `src/eval/eval_ir.c` - IR generation context passing

**Effort**: ~100-300 LOC

**Success probability**: High

### Option 2: Circular List Lens (Recommended - Do First)

**Goal**: Create a lens that detects circular list termination by pointer comparison.

**Approach**:
1. Add `circular_list(head, next, value)` lens
2. In IR extension, store the head pointer address
3. In expand range, stop iteration when `next` equals `head`
4. No count argument needed - termination is automatic

**Files to modify**:
- `src/eval/eval_types.c` - Add new lens implementation
- `src/eval/eval_core.c` - Register lens

**Effort**: ~50-100 LOC

**Success probability**: High

### Option 3: Extend Config Format (Natvis-lite)

**Goal**: Add structured attributes beyond just `expr`.

**New format**:
```
type_view {
  type "std::unordered_map<?>"
  display_string "size={_List._Mypair._Myval2._Mysize}"
  expand "list(...)"
  count "_List._Mypair._Myval2._Mysize"
}
```

**Files to modify**:
- `src/raddbg/raddbg_core.c` - Extended type_views structure
- `src/eval/eval_core.h` - Extended E_AutoHookNode
- `src/eval/eval_core.c` - Registration with new fields

**Effort**: ~500-1000 LOC

**Success probability**: High

### Option 4: Full Natvis Parser

**Goal**: Parse actual `.natvis` XML files from MSVC.

**Approach**:
1. Add XML parser (or use simple hand-rolled parser for natvis subset)
2. Convert natvis elements to internal format:
   - `<Type>` -> type pattern
   - `<DisplayString>` -> display expression
   - `<Expand>` -> lens specification
   - `<ArrayItems>` -> array lens
   - `<LinkedListItems>` -> list lens
3. Could ship with converted versions of MSVC natvis files

**Files to add**:
- `src/natvis/natvis_parse.c` - Parser
- `src/natvis/natvis_convert.c` - Conversion to internal format

**Effort**: ~1500-2500 LOC

**Success probability**: Medium (complex mapping)

## MSVC STL Internal Structures

Reference for implementing visualizations:

### std::vector<T>
```
_Mypair._Myval2._Myfirst  -> T* (data pointer)
_Mypair._Myval2._Mylast   -> T* (end pointer)
_Mypair._Myval2._Myend    -> T* (capacity end)
count = _Mylast - _Myfirst
```

### std::basic_string<CharT>
```
_Mypair._Myval2._Mysize   -> size_t (length)
_Mypair._Myval2._Myres    -> size_t (capacity, <= 15 means SSO)
_Mypair._Myval2._Bx._Buf  -> CharT[16] (SSO buffer)
_Mypair._Myval2._Bx._Ptr  -> CharT* (heap pointer when _Myres > 15)
```

### std::shared_ptr<T>
```
_Ptr -> T* (managed pointer)
_Rep -> control block (ref counts)
```

### std::unordered_map<K,V> / std::unordered_set<T>
```
_List._Mypair._Myval2._Myhead -> _List_node* (sentinel node)
_List._Mypair._Myval2._Mysize -> size_t (element count)

Each node:
  _Next -> _List_node*
  _Prev -> _List_node*
  _Myval -> std::pair<const K, V> (for map) or T (for set)

Note: List is CIRCULAR - _Myhead->_Next is first element,
      iteration ends when _Next == _Myhead
```

### std::pair<T1, T2>
```
first  -> T1
second -> T2
```

## Current Working Visualizations

As of this writing (after implementing `circular_list` lens):

| Type | Status | Notes |
|------|--------|-------|
| `std::vector<T>` | Working | Both Debug and Release builds |
| `std::basic_string<T>` | Working | SSO detection via ternary |
| `std::basic_string_view<T>` | Working | Simple array |
| `std::unique_ptr<T>` | Working | Direct member access |
| `std::shared_ptr<T>` | Working | Dereference _Ptr |
| `std::list<T>` | Testing | Uses new `circular_list` lens |
| `std::unordered_map<K,V>` | Testing | Uses new `circular_list` lens (should fix count) |
| `std::unordered_set<T>` | Testing | Uses new `circular_list` lens |
| `std::unordered_multimap<K,V>` | Testing | Uses new `circular_list` lens |
| `std::unordered_multiset<T>` | Testing | Uses new `circular_list` lens |
| `std::pair<T1,T2>` | Not working | `only(first, second)` crashes - needs investigation |

## Next Steps

1. ~~**Implement circular_list lens**~~ - DONE! Solves count issue for unordered_* types
2. **Fix expression context** - Enables count limits and potentially fixes std::pair
3. **Test nested visualizations** - Verify std::pair works after context fix
4. **Consider natvis-lite** - If more complex scenarios arise

## References

- MSVC natvis files: `C:\Program Files\Microsoft Visual Studio\...\VC\Auxiliary\VS\crt\x64\stl.natvis`
- Natvis documentation: https://docs.microsoft.com/en-us/visualstudio/debugger/create-custom-views-of-native-objects
