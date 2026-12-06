# code-alignment — zod-to-from v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/zod-to-from`
- Branch at generation: main
- HEAD: 59cffe7e728c36b78b7e453d7c9dfa3870e778bc
- Tracked files: 229
- Tracked docs markdown: 23

## Build manifests (tracked at the commit above)
- `package.json`
- `Justfile`
- `CLAUDE.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 16
- `.claude`: 65
- `.github`: 2
- `.lh`: 38
- `docs`: 23
- `examples`: 1
- `schemas`: 1
- `src`: 19
- `test`: 62
- `test-results`: 1
- `tests`: 1

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/zod-to-from
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
