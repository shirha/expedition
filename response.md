I've read both files. Before I touch a single line, let me tell you what I actually see, because a refactor plan that starts with "move things into functions" would be the wrong prescription here.

---

## 1. What the problem really is

`pipk.py` isn't badly written in the stylistic sense — it's a working program that grew. The problems are structural, and they cluster into four groups.

### Group A — There is no program, only a script that happens to run

Everything lives at module scope inside a `with open(f'{title}.json')` block. Consequences:

- **It cannot be imported.** `import pipk` executes the whole thing: it reads argv, deletes log files, shells out to `class_a5.py`, reads `hostile.json`, and writes HTML. So you can't unit-test any piece of it.
- **The `with` block is not doing what you think.** It's not scoping data; it's accidentally scoping *500 lines of logic*, which is why indentation is inconsistent (2, 4, and 6 spaces all appear) and why `h` has to be a list of fragments rather than a document.
- **No `main()`, no `if __name__ == "__main__":`**, so there's no single place to describe the pipeline.

### Group B — The renderer and the parser are coupled through regexes

This is the most serious design flaw, and it will bite you the first time you change the CSS.

```python
# you *emit* HTML...
h.append(f'<div class="bc" id="_b{inc()}">{j}</div>')

# ...then you scrape it back out to build the link map
m = re.search(r'<div class="bc" id="(_b\d+)">Biome: ([^<]+)</div>', i)
```

You generate a document, throw it away as a string, then re-parse it with eight sequential `re.search` fallbacks to recover the structure you already had in memory. Every `<div class="...">` change in the detail renderer silently breaks `links`, which silently breaks the JS. Notice the code already reflects this pain — the `continue` inside the tech branch, the `if not m:` cascade, and the fact that `links` values are *sometimes 2 elements and sometimes 3*:

```python
links[idn] = [name, link, cls]   # 3 elements
# vs
links[idn] = [key, link]         # 2 elements
```

The JavaScript then has to defensively check `const cls = entry[2]; // undefined for ...`. That inconsistency is a symptom: the parser doesn't know what a link *is*, so it guesses.

**The fix is not better regexes.** It's to record links *as you generate them*, as data, and never re-derive them.

### Group C — Business rules are duplicated in three places

"Dangerous" is decided independently in:

1. `_make_div` / `contraband` / `dissonance` / `biome` (summary columns)
2. the inline `if m and m.group(1) == "Sentinels" and ...` cascade in the detail loop
3. `if i in dangerous:` in the `Buy Sell` detail branch

Change the rule in one place and the other two drift. Also note `biome()` exists purely to satisfy a call signature:

```python
def biome(items):
    return [_make_div(i, "b", lambda x: False) for i in items]   # the predicate is a lie
```

That's a design forcing itself into a shape it doesn't fit.

### Group D — Small things that add up to daily friction

| Issue | Where | Why it matters |
|---|---|---|
| `sum = {}` shadows the builtin `sum` | line ~"sum = {}" | Any future `sum(...)` in that scope raises `TypeError` |
| `type` used as a loop variable | `for type in routes[route]` | Same problem, builtin `type` |
| `"file ="` in getopt long opts | `["file =", "title =", "dbug ="]` | This is a bug — getopt wants `"file="`, so `--title X` never matches |
| bare `except:` | around `getopt.getopt` | Swallows real errors, prints usage for the wrong reason |
| `lno()` via `inspect.stack()` | used ~25 times | `inspect.stack()` is expensive (walks frames, reads source). `logging` already knows the line