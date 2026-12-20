# Lab 3 report

Name:

## 1. Test output

Paste what your file (`.ts` or `.py`) printed, from the `STEP 1` line to the last line.

```
PASS  STEP 1   15/15
PASS  STEP 2   7/7
PASS  STEP 3   9/9
PASS  STEP 4   8/8

DONE
```

## 2. if

`if 2 > 1 then 1 else "a" * 2` gives `1`, although `"a" * 2` has no rule.

Which line of your `if` case keeps the else branch from running? Write the rule E-IfTrue and show that the else expression is in none of its premises.

The lines:
```python
if as_bool(evaluate(cond, env)):
    return evaluate(then, env)
```
When the condition evaluates to `True`, the function returns the result of `evaluate(then, env)` immediately, so `evaluate(else_, env)` is never reached.

Rule **E-IfTrue**:

$$\frac{E \vdash e_1 \Downarrow \text{true} \quad E \vdash e_2 \Downarrow v}{E \vdash \text{if } e_1 \text{ then } e_2 \text{ else } e_3 \Downarrow v}$$

Only $e_1$ (the condition) and $e_2$ (the `then` branch) appear in the premises. The `else` expression $e_3$ does not appear in any premise, so it is never evaluated when $e_1$ evaluates to `true`.

## 3. let

`let x = 10 in (let x = x + 1 in x) + x` reads `x` three times. For each read: the environment at that moment, and the value.

| read | E | value |
| --- | --- | --- |
| `x + 1` | `{x: 10}` | `10` |
| inner body `x` | `{x: 11}` | `11` |
| last `+ x` | `{x: 10}` | `10` |

Value of the whole program: `21`

Which line of your `let` case keeps `x = 10` alive for the last read?

```python
return evaluate(body, {**env, name: v})
```
This passes a fresh copy of `env` with the updated binding rather than mutating `env` in place, so the outer environment still holds `x: 10` once the inner `let` finishes.

## 4. run

`run("x + 1")` throws `CheckError`. `evaluate(parse("x + 1"), {})` throws `Stuck`. Why not the same class?

They fail in different stages of the pipeline. `run` runs `check` before `evaluate`, so the type checker catches the unbound variable statically and raises `CheckError` before evaluation starts. Calling `evaluate` directly skips `check`, so the evaluator encounters the unbound variable at run time with no applicable rule and raises `Stuck`.

Why can `run` never throw `Stuck`, as long as `check` is sound?

Type soundness guarantees that any program accepted by `check` will not get stuck during evaluation (every step has an applicable rule and produces a value of the expected type). Because `run` only invokes `evaluate` if `check` succeeds, `Stuck` can never be raised.