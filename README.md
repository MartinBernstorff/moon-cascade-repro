# Moon cascade-invalidation repro

Demonstrates that Moon re-runs downstream tasks when an upstream task's
*inputs* change, even if its *outputs* are byte-identical — because
`deps` participate in the task hash.

## Layout

```
a/  -> check (depends on b's output)
b/  -> generate (depends on c's output)
c/  -> generate (writes a STABLE_OUTPUT regardless of input)
```

## Reproducing the cascade

```bash
moon run a:check                 # cold: c, b, a all run
printf 'v2\n' > c/src/c.txt      # change C's source; C still emits STABLE_OUTPUT
moon run a:check                 # ALL THREE re-run, even though b/out.txt is unchanged
```

Hashes change at every level:
- `c:generate` 8c54584d → 17818357 (legit, its inputs changed)
- `b:generate` 46ebbbfb → 6a2c47f3 (cascade — its file input is unchanged)
- `a:check`    bc01d670 → 22f18746 (cascade)

## Trade-off

Removing `deps:` removes Moon's automatic ordering guarantee. Downstream
tasks must be orchestrated explicitly — e.g. a CI pipeline that runs
`generate` first, then runs validators in parallel. For local dev,
keeping `deps:` is fine since cache-hit behaviour matters less.
