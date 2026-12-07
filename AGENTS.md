# yamlctl: agent context

A command line tool reading and editing YAML data files entry by entry, every change checked against the file's JSON Schema.
It knows nothing about what a file describes: every rule comes from the schema, its standard keywords and the `x-yamlctl` extensions documented in `docs/schema-extensions.md`.

```txt
bin/yamlctl.js    the entry point, nothing but the exit status
src/cli.js        the grammar, `yamlctl <resource> <verb>`, and every command
src/document.js   reading and writing a YAML file without disturbing what is not edited
src/explain.js    the schema read back as text
src/resources.js  what a resource name points at: a file and a map of entries in it
src/reuse.js      the results of a validator's functions, kept for the length of one check
src/rules.js      the x-yamlctl checks spanning more than one entry
src/schema.js     finding, reading and applying a schema, and typing a value from it
src/store.js      every schema document by URI, fetching and caching the remote ones
```

Node.js 22 or later, plain JavaScript as ES modules, no build step.
Two dependencies, `yaml` for editing a document in place and `ajv` for validation, and adding a third needs a reason a small function cannot answer.

## Working rules

- **Every command runs in the foreground, and the agent waits for it.**
  No background command, no subagent, no fork, no parallel task, even for a long command, research or a read-only investigation.
- **The machine is left as it was found, apart from the intended changes.**
  What a check creates, a container, a process, a worktree, a scratch file, is removed whether it passes or fails.
- Linters are never run by an agent, and never imitated by hand: no `markdownlint`, no `yamllint`, no rewrapping a paragraph so a tool is quieter.
  The pipeline runs them, and the owner decides about every finding.
  Test commands are not linters.
- `neatmd` is a formatter, not a linter.
  If installed, as the npm package or in `~/repos/neatmd` (`node ~/repos/neatmd/bin/cli.js`), it runs with `--check` on every changed Markdown file,
  and each change it proposes is read: a right one is kept, a wrong one is reported as a neatmd issue instead of applied.
- Preserve existing comments and formatting when editing a file.
- If installed, the IstarCI daemon runs the pipeline on every commit by itself, so an agent never starts a run.
  `istarci wait` waits for the run of `HEAD` and prints the log of each job that failed, and the `pre-push` hook gates a push on it.
  It runs the linters and Sonar.
- Test before code when applicable: a regression test is seen failing for the stated reason before the fix.
- Commit only when asked, and **never push**.
  A commit goes on the current branch, and a feature branch is created only when a commit is asked for and the checkout is on `main`.
  A commit never names the agent (Claude, for example), so it has no `Co-Authored-By` line for it.
  Its first line is short and sums up the change, then an empty line, then the details.
- Shell scripts are `snake_case` and committed with the executable bit (`git update-index --chmod=+x`).
- Headers stay: short documentation still has sections.
- Documentation is as short as possible.

## Hard rules

- **A third-party container image is never run on this workstation.**
  No `docker run` and no `docker pull` of an image not published by Docker or by GitHub, scanners, linters and helper images included.
  A tool is installed as a local binary, and a tool with no local install path is left unwired and reported, never run from an image as a workaround.
  The images the repository already names, in `.istarci.yml`, a compose file or a task, were chosen by the owner and are the only exception.
- **Only GitHub Actions published by `github` or `docker` are used in workflows.**
  The reusable workflows and actions of `devpro/github-workflow-parts` are also allowed.
- **A tool is downloaded from its official release, and its SHA256 checksum is verified.**
  This holds for a workflow, a pipeline, a script and a Dockerfile, for every tool that no package manager of the runner or the image provides.
  An action outside the catalog becomes such an explicit download.
- **The tooling is bash and Node.js only.**
  A helper or a script is never written in Python.

## Writing style

Applies to Markdown, code comments, commit messages, command output, input descriptions, error messages and prose in scripts.

- **Natural, simple English, in the style of ASD-STE100.**
  Short sentences in the active voice, with common words.
- **A comment says why, not what, and the why is timeless.**
  The code says what it does.
  A comment records only what cannot be read off it: the failure it prevents, the constraint that made the obvious shape wrong, the alternative rejected and why.
  Never "used to", never "this replaced": a comment is not a conversation log.
- **A code comment starts with a verb and lower case, without a full stop when it is a single sentence.**
  "sets X for Y", "uses X, because Y", "does X, so that Y".
  Not "Read by X as Y, the Z being W".
- **One thought per line.**
  Every sentence starts on its own line, and a long one breaks at a clause boundary (after a comma, before "and" or "so"), never mid-clause.
  Lines follow `.editorconfig`: at most 180 characters, and 240 in Markdown.
- **No em dash, no en dash, nor a spaced hyphen standing in for one.**
  A colon, a comma, or a full stop.
- **No second person.**
  "The working tree", not "your working tree"; `<token>`, not `<your-token>`.
- Conventions are the repository's: a report states what the repository does, not what the reader asked for.
- `ini` is the fence language for `.properties` blocks, and `>` marks UI navigation, for example **Settings > General**.

## Design decisions

- **The schema is the only source of knowledge.**
  A rule about a particular kind of data never goes in the code: it goes in the schema, as a standard keyword or an `x-yamlctl` one,
  and a new `x-yamlctl` keyword is documented in `docs/schema-extensions.md` in the same change.
- **The file is found from the name, the schema from the file.**
  A resource is a file stem or a map name, and the schema is the one the file names on its `yaml-language-server` line, so an editor and yamlctl check against the same schema.
- **Every schema location is an absolute URI with a pointer fragment**, `file:` or `https:`, so a `$ref` into another file or onto the network needs no special case.
  Remote documents are all fetched by `prefetch` before a command runs, which is the only asynchronous step: everything after it, `run` included, stays synchronous.
  They are cached for a day, fall back to a stale copy when a fetch fails, and `--offline` never fetches.
- **A named schema that cannot be loaded blocks a write** and only warns on a read, since checking nothing where the file asked for a check is worse than stopping.
- **A failing alternative is reported through its closest branch**: the value validated against each branch on its own, ranked by type agreement,
  then by problems on the value itself, then by total, the way established validators pick a best match.
- **A check asks each question once**: ajv explores recursive alternatives in exponential time and repeats its errors as much,
  so the functions it generates remember their results for one check, through its `code.process` option, and so does the search for the closest branch.
  A value too deep for that to fit the stack is checked by a plain ajv.
- **A map of entries is recognised by shape**, a top-level property whose `additionalProperties` is an object schema, so a schema needs nothing added to be used.
- **A value is typed by the schema**, never by YAML: `005217217997` stays a string where the schema says string.
- **Nothing is written unless something changed**, and nothing is written at all when a check fails.
  A command run twice is a no-op the second time, which is what makes a sync safe to repeat.
- **Output is for people and pipelines alike**: data on stdout, warnings and errors on stderr, a non-zero exit on any refusal.

## Testing

`npm test` runs `node --test test/*.test.js`, `node:test` and `node:assert/strict`, one file per module.
`src/cli.js` exports `run`, which takes its output functions, so a command is tested in process against a copy of `test/fixtures/workspace`;
`test/cli.test.js` also runs the real binary for the shebang and the exit status.
`test/remote.test.js` serves schemas from a real local HTTP server and counts the requests, which is what proves the cache, `--offline` and the fallback rather than a stubbed fetch.
`npm run smoke` packs the tarball, installs it in an empty project and runs it, which is what catches a file left out of `files` or a missing dependency.

Test first whenever the expected behaviour is clear: a bug, a new keyword, a new option.
A test name describes behaviour, and a test asserts on the whole message a person reads rather than on a fragment of it wherever the message is stable.
