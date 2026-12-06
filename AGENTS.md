Effect: read `node_modules/effect/AGENTS.md` and follow its guides.
Intent: use `vp run intent list` and `vp run intent load <package>#<skill>` before relevant edits.

Before finishing, run `vp check --fix --continue-on-error` to fix what it can
and list every remaining format, lint and type error. Then run `vp run check`.

The collection version lives in `package.json`. For release changes, add a note with
`vp run changeset`; Changesets maintains the root changelog and release PR.
