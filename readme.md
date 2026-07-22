# Python Project Dumper

> **Archived hobby project.** This repository is preserved as an old experiment and is not actively
> maintained.

The script walks a Python project, collects selected source and context files, and writes a text
summary that can be reviewed or supplied to another tool. It also contains experimental macOS
launcher and application-bundle scripts.

Modern tools handle this workflow more reliably, and this repository has not been updated for
current Node.js packages or large-project privacy concerns. Review the source, exclusions, and
output carefully before running it against private code.

## Historical command

```bash
npm install
node python-dumper-script.js /path/to/python/project
```

Use `--help` to see the original depth, output-file, file-size, and preview options.

## License

ISC. See [LICENSE](LICENSE).
