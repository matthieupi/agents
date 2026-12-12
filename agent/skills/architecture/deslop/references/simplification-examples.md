# Simplification examples

Read the premise first. Without it the same edit may introduce a bug.

## Remove a guard only where the guarantee holds

All paths use a runtime parser that requires a string `name`. The parsed
record is immutable and consumed directly. The private helper has no other
callers or effects.

```python
# Before
def display_name(record):
    if record is None:
        return ""
    return str(getattr(record, "name", "") or "")

title = display_name(record)

# After
title = record.name
```

Check a valid empty name and rejection of missing names at the parser.
If old records bypass parsing, this proof fails. Do not silently replace
the fallback with a crash or invent a migration as part of the cleanup.

## Replace patch ordering with a visible decision

The flags are plain booleans. Suspension always wins; reading either flag
has no effects. The strings are the existing public values.

```python
# Before
status = "inactive"
if active:
    status = "active"
if suspended and active:
    status = "suspended"
if suspended and not active:
    status = "suspended"

# After
if suspended:
    status = "suspended"
elif active:
    status = "active"
else:
    status = "inactive"
```

Check all four combinations, especially both true. A nested ternary saves
lines but makes precedence harder to scan.

## Delete a synchronization problem

The list must always show the current visible items. It has no edits of its
own, the filter is cheap, and consumers do not rely on array identity.

```tsx
// Before
const [visible, setVisible] = useState<Item[]>([]);
useEffect(() => {
  setVisible(items.filter(item => item.visible));
}, [items]);

// After
const visible = items.filter(item => item.visible);
```

Remove unused imports. Check first render and updates. This eliminates the
stale intermediate render; confirm that delay was not a required state.
Do not apply this to a draft that must survive incoming updates.

## Keep a real fallback, remove the ceremony

Only null and undefined mean absent. A configured zero is meaningful and
the local variable is stable.

```ts
// Before
const limit = value === null || value === undefined ? defaultLimit : value;

// After
const limit = value ?? defaultLimit;
```

Check zero, a positive value and both missing cases. `||` would change zero.

## Keep a guard that looks redundant

A user opens an editable record. Between opening and saving, another writer
can update it. The version check on save is not duplicated UI validation.
Keep the atomic compare-and-write and the conflict result. Remove a redundant
local copy of the version only if the original snapshot still exists.
Verify that a stale save cannot overwrite a newer one.

## Changelog

- 2026-12-12: Add before/after examples with premises and rejection cases.
