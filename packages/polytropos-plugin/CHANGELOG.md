# Changelog for polytropos-plugin

## 0.1.1.5 — 2026-11-22

- Add GHC 10.1 AST and wired-in type compatibility in `Polytropos.Plugin.Compat`.
- Implement `sourceStmtPlugin` and `sourceDeclsPlugin` interactive GHCi hooks in `Polytropos.Plugin.Source` with `interactiveOpenDeclsRef` state persistence across prompts.
- Provide turnkey GHCi runner script `bin/polytropos-repl` with `--smoke-test` verification.
- Preserve field order under `OpReplace` and fix source lookup under `OpRestrict` in `Polytropos.Plugin.MergeMorph`.
- Unwrap type synonyms in `parseMergeOp` to support Skew Boolean row operators on type-aliased rows.
- Use `walkRowWithTypes_maybe` in `solveRowEq` and `solveRowShow` for safe handling of unresolved row variables.
- Enforce parenthesized lambda desugaring in `desugarRecordPat`.

## 0.1.1.0 — 2026-11-18

- Add `solveKnownMergeMorph` constraint solver in `Polytropos.Plugin` solving Skew Boolean row algebra at compile time.
- Add `IsLabel` instance for `#field val` single-field record construction.

## 0.1.0.3 — 2026-11-03

- Add `KnownRowMorph` constraint solver emitting literal `RowMorph` index arrays for static channel permutations.
- Add `FrameWire` constraint solver synthesizing automatic gather and scatter plans for frame-rule register wiring.
- Generalize `ConstructorIndex` solver to poly-kinded constructors (`k -> Type` and `Type -> Type`).

## 0.1.0.0 — Initial Release

- GHC typechecker plugin synthesizing literal dictionaries and $O(1)$ jump tables directly into Core AST
- Solves `FieldIndex` by emitting literal slot index integers
- Solves `ConstructorIndex` by emitting literal tag integers
- Solves `RowEq` and `RowShow` by synthesizing unrolled per-field comparison and formatting routines without inductive search
- Solves `RowEqSum` and `RowShowSum` by synthesizing Core pattern match expressions over constructor tags
- Solves `AllFields` by synthesizing dictionary arrays
- Human-centric compile-time `TypeError` diagnostics with Levenshtein-distance fuzzy field name suggestions
- Multi-GHC compatibility covering GHC 9.6 through GHC 9.14 via `Polytropos.Plugin.Compat`
