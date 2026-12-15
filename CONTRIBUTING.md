# Contributing

Run the check from the repository root with Bash installed.

```sh
for skill in skills/*/SKILL.md; do
  sed -n '1,4p' "$skill" | awk 'NR == 1 || NR == 4 { if ($0 == "---") valid++ } NR == 2 && /^name: .+/ { valid++ } NR == 3 && /^description: .+/ { valid++ } END { exit (valid != 4) }' || exit 1
done
```

Open an issue first for bigger changes so we can discuss the approach.
Keep pull requests small and focused.

The MIT license applies to contributions.
