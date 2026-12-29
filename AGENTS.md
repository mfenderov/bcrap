# bcrap

Blood package (`package.blood` + `.blood` files). CRAP scores for Blood functions.

- Entry: `bcrap.main` (`main.blood`); orchestration in `cli/run.blood`.
- Modules: `cli/args.blood`, `scan/analyzer.blood`, `reach/query.blood`, `score/crap.blood`,
  `report/format.blood`, shared helpers in `paths.blood`.
- Plain subfolders keep `namespace bcrap` (Blood's current folder rule); tests live in sibling
  `*_tests.blood` files.

Run `blood check` and `blood test` after edits. Build with `blood build bcrap.main -o bcrap`.
`blood guide` prints syntax/laws, `blood guide std` the typed stdlib signatures, and
`https://github.com/anomalyco/blood` has the full language reference.

Coverage comes from Blood test reachability (`blood test --list <symbol>`), so `--reach` is
required and `blood` must be on `PATH`. Complexity counts `if`/`for`/`while`/`loop`, `&&`/`||`/`??`,
and `match`/`catch` arms. Keep the complexity rules in sync with `scan/analyzer.blood` and the README.
