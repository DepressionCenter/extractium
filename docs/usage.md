<!--
This file is part of Extractium™
docs/usage.md
Author(s): Gabriel Mongefranco
Created: 2026-09-08
Last Modified: 2026-12-15
Summary: How to run an Extractium build from the command line: the build
command and each of its options, what lands in the output folder, what the
summary tells you, the record every build leaves behind, what each exit code means, how to try a small run
before a full one, and the command that opens the local page.
Notes: See README file for documentation and full license information.

Copyright © 2026 The Regents of the University of Michigan

Licensed under the GNU Free Documentation License v1.3 or later.
See <https://www.gnu.org/licenses/fdl-1.3.html>. See README for full license information.

-->

# Extractium™

## Running a Build

[← Back to README](../README.md)


## Summary

This page shows you how to build your compendium, the searchable collection of everything you publish, from the command line. You write one settings file, run one command, and get a folder of files you can publish anywhere that serves static files. You do not need to write code. For what every setting in the file means, read the [configuration reference](configuration.md).


## Before you start

You need three things:

1. Extractium™ installed. The [installation guide](how-to/install.md) covers the release zip, the installer, and `pip install -e .` in a Python development environment. The first two bring their own Python; the third needs Python 3.11.5 or newer. It also explains the optional extras.
2. A settings file. The `init` command below writes one for you, and so does the first run of `extractium`. You can also copy [examples/config.example.yaml](../examples/config.example.yaml), name it `config.yaml`, and change `seed_url` to your own site.

After the installer, the command is `extractium`. In a development environment it is `python -m extractium.cli`, and this page writes it that way; the two are the same program. The first build downloads the embedding model, about 130 MB, unless the install came from the Windows zip, which carries it. Later builds reuse it.


## One command

```
extractium
```

With no arguments, or as `extractium start`, the command does what a first run needs. When `config.yaml` is in the current folder it builds from it and then prints what to commit. When there is no settings file it asks whether to set up in the browser or in the terminal. The browser answer opens the local page, described below, and the next run builds; the terminal answer asks the three `init` questions here and then builds with a limit of 25 pages. With no terminal attached, as on a scheduled run, it sets up in the terminal without asking, so a run with no settings file fails fast rather than waiting for a browser. `--config FILE` names another settings file. The run scripts `run.bat` and `run.sh` run this command when given no argument.


## Writing a first settings file

```
python -m extractium.cli init
```

This asks three questions and writes `config.yaml` in the current folder:

```
Creating config.yaml. Press Enter to accept a default shown in brackets.

Name of your compendium [Compendium]: Example Org Compendium
Short name for the output files (lowercase letters, digits, hyphens) [example-org-compendium]:
Website to start crawling from, such as https://example.edu/docs/: https://example.edu/kb/

Wrote config.yaml. Every setting is explained in its comments; add more sources or outputs there.
Next: python -m extractium.cli build --config config.yaml --max-pages 25
```

The file it writes is the commented example that ships with the project, with those three values filled in, so every other setting is explained where you would change it. The one web source is labelled `Website`. Rename it in the file if you like.

`extractium` with no arguments runs this command for you when there is no `config.yaml` and you choose the terminal, then builds with a page limit. The local page, below, asks the same three questions in your browser, plus where the compendium should live, and writes the same file, with three outputs switched on at the end.

| Option | What it does |
|---|---|
| `--name TEXT` | The name, without asking. |
| `--slug TEXT` | The short name, without asking. When `--name` is given and this is not, the short name is derived from the name. |
| `--seed-url URL` | The website, without asking. Must start with `http://` or `https://`. |
| `--output FILE` | Where to write the file. `config.yaml` by default. |
| `--force` | Replace the file if it already exists. Without it, an existing file is left alone. |

Give all three values as flags and the command asks nothing, which is the form for a script. It exits with code 2 for a value it cannot accept or a file it will not replace, and 4 when the file cannot be written.


## The local page

```
python -m extractium.cli ui
```

This starts a small web page on your own computer, prints its address, and opens your browser at it. The page works in one compendium folder: the one `--folder` names, else the current folder when it holds a settings file, else the folder the page used last, when the tool was installed by the installer and remembers it. With none of those, the page asks four questions, the three above and where the compendium should live, and writes `config.yaml` there. With a settings file, it shows every setting as a form, and the file's own text in an advanced view, and saves either through the same checks a build applies. The menu entry the installer makes opens this page, and so do `run.bat ui` and `./run.sh ui`. The page does not run a build yet; you build from the terminal as below. [How to use the local page](how-to/use-the-local-page.md) walks through it.

| Option | What it does |
|---|---|
| `--folder DIR` | The compendium folder the page works in. It is created if it does not exist. |
| `--config FILE` | The settings file the page reads and writes. `config.yaml` in the folder by default. It need not exist yet. |
| `--port N` | Listen on this port of `127.0.0.1`. A free port is taken when omitted. |
| `--no-browser` | Print the address without opening a browser. |

The page listens on this computer only, stops on its own ten minutes after its last tab was closed, and exits with code 2 when the port it was given is in use.


## The build command

```
python -m extractium.cli build --config config.yaml
```

This reads the settings file, visits your sources, and writes every output into the folder the file names (`dist` unless you change it).

After the installer the form is shorter:

```
extractium build --config config.yaml
```

The installer puts that command on your `PATH`; a terminal opened before the install does not see it yet, and [Troubleshooting](troubleshooting.md) covers a command that is not found. The module form above is the one for a development environment.

### Options

| Option | What it does |
|---|---|
| `--config FILE` | Path to the settings file. Required. |
| `--out-dir DIR` | Write the outputs here instead of the folder the settings file names. |
| `--max-pages N` | Read at most N pages per source: web pages, videos, deposits, or files, whichever the source reads. Overrides the setting in the file. |
| `--float32-vecs` | Store the vectors at full precision instead of the compressed default. The file grows about four times. Use it only if you are comparing search quality. |
| `--version` | Print the version and stop. |

### Environment variables

Two settings are read from the environment and never from the settings file. Both are optional.

| Variable | Used by | Without it |
|---|---|---|
| `GITHUB_TOKEN` | The `github_api` source, and a GitHub address used as the seed of a `web` source | The same content is read through the public API, at a lower request limit. Either way, an account contributes at most `max_repositories` repositories of `max_files_per_repository` files each; the [configuration reference](configuration.md) explains both. |
| `YOUTUBE_API_KEY` | The `youtube` source | Listings come from YouTube's own pages and stop at the newest hundred videos of each one. |

Neither value reaches a log line, an error message, a cache file, or an output. See [how to crawl a site](how-to/crawl-a-site.md) for when each one is worth setting.

The installer and the run scripts read one more, `EXTRACTIUM_REPO`, which names the repository the release is downloaded from, for a fork. The installer's `--version` flag picks a release. The build itself never reads either. The `extractium` command the installer writes sets `EXTRACTIUM_HOME`, the folder it lives in, and `HF_HOME`, the model cache inside that folder, for the tool it starts; a tool started any other way leaves both alone.


## Try a small run first

A first run against a new site is the best time to catch a URL pattern that is broader than you meant. Limit it:

```
python -m extractium.cli build --config config.yaml --max-pages 25 --out-dir trial
```

Open `trial/llms.txt`, then the file it links to under `trial/llms/`. That file lists every page that was indexed from the source, one line each. If you see pages you did not expect, tighten `include_patterns` or add a `crawl_exclude_patterns` entry, and run again. When the list looks right, remove the limit.


## What you get

With the default settings, the output folder holds the search index and the llms.txt index files:

| File | What it is |
|---|---|
| `compendium.json.gz` | The light search index: one entry per page, holding the page's description and keywords, with vectors and keyword statistics. Small enough for a search box on a web page or a free hosted server. Despite the name it is partly binary, and it is compressed with gzip; the clients inflate it for you. The [container format](container-format.md) page describes it byte by byte. |
| `compendium-full.json.gz` | The full search index: the text of every section, in the same format. For a client that needs to quote the page text and can afford a larger download. |
| `llms.txt` | A short index of your sources, for a language model that browses the web. Each entry names a source, says what it is, and links to that source's index file. |
| `llms/` | One index file per source, listing its pages with a link and a description each. A source with more than 500 pages gets a folder of files, one per section of the source. |

The llms.txt files are meant to be read whole inside a language model's context window, so they are kept short and they list documentation only, never source code. The full text of every page is in the full search index, and in the `okf` folder if you add that output. Neither search index holds source code either. Code analysis from a GitHub source is written to the `sqlite` and `okf` outputs only, and the summary at the end of the build says so.

Add a `sqlite` output for [a database](sqlite-database.md) with the same content, or an `okf` output for a folder of Markdown files. See the [configuration reference](configuration.md).

Publish the folder as it is. Nothing in it needs a server or a database.


## Reading the summary

When a build finishes it prints a summary:

```
Built 'Example Org Knowledge Base' at 2026-09-08T14:30:00Z
  sections : 812
  windows  : 1944
  sources  : 233
  wrote    : dist/compendium.json.gz (0.12 MB)
  wrote    : dist/compendium-full.json.gz (0.84 MB)
  wrote    : dist/llms.txt (0.00 MB)
  wrote    : dist/llms/example-org-website.txt (0.04 MB)
  wrote    : dist/okf (235 files, 1.18 MB)
```

- Sections are the blocks of text a search returns and an answer cites.
- Windows are the smaller pieces that are searched. There are usually more windows than sections.
- Sources is how many pages contributed at least one section. Pages that were visited but held nothing to index do not count.
- Each `wrote` line names a file and its size. An output that writes a folder of files, such as the Open Knowledge Format output, is named once as a folder with a count.
- A `coverage` line reports something about how the build went: how completely a GitHub account was read, which transport served a host, and how many sections were given a lower weight because their text repeats on three or more pages, such as `297 section(s) whose text repeats on 3 or more pages were given weight 0.5 (37 distinct text(s))`. Those sections stay in the index; they rank below a section that is not repeated when the two would otherwise tie.

While the build runs, it prints progress to the error stream and the summary to the output stream, so you can save the summary and still watch the run:

```
python -m extractium.cli build --config config.yaml > build-summary.txt
```

Sources run several at a time by default, so their progress lines arrive mixed together. Each line then starts with the label of the source it belongs to:

```
U-M Health Research Resource Library | [  12] https://portal.example/TDClient/000/ExampleOrg/KB/ArticleDet?ID=12
Depression Center Website | [   3] https://example.org/about
```

Set `parallel_sources: 1` in the settings file to run the sources one after another with the plain log. The [configuration reference](configuration.md) explains both settings under "Reading sources at the same time".

If any output contains content read from a local folder, the summary says so on its own line. That only happens when you set `include_local: true` on that output.

### The run record

Every build also writes the same figures to a file, so a history of builds can be read without keeping the terminal output. The file goes into the `runs` folder beside the output folder, or the folder `runs_dir` names in the settings file, and is named after the moment the build started, in UTC: `runs/2026-09-28T14-05-33Z.json`. A build that fails leaves one too, with the exit code and the message the terminal showed, and so does a build whose settings file could not be read at all.

```json
{
  "version": 1,
  "tool_version": "0.2",
  "started_at": "2026-09-28T14:05:33Z",
  "ended_at": "2026-09-28T14:11:02Z",
  "duration_seconds": 329,
  "config_path": "config.yaml",
  "config_sha256": "3f1a...c9e2",
  "max_pages": 10000,
  "exit_code": 0,
  "status": "succeeded",
  "name": "Example Org Knowledge Base",
  "built_at": "2026-09-28T14:10:40Z",
  "totals": {"pages": 233, "sections": 812, "windows": 1944},
  "sources": [{"label": "Example Org Website", "pages": 233, "sections": 812, "windows": 1944}],
  "outputs": [
    {"type": "container", "include_local": false,
     "files": [{"path": "dist/compendium.json.gz", "bytes": 125829},
               {"path": "dist/compendium-full.json.gz", "bytes": 880803}]},
    {"type": "okf", "include_local": false, "folder": "dist/okf", "file_count": 235, "bytes": 1237319}
  ],
  "notices": [],
  "notes": [],
  "errors": []
}
```

Every time is UTC. `config_sha256` is a digest of the settings file as it was when the build ran, so two records can be compared to see whether the settings changed between them; it is null when the file could not be read. `max_pages` is the ceiling in force, whether it came from the file or from `--max-pages`. `sources` has one entry per source label, in the order the labels first appear. An output that wrote a handful of files names each one with its size; one that wrote a folder of them is recorded as the folder with a count, the same rule the summary follows. `notices` holds the lines about outputs that include local content, `notes` the coverage and transport lines, and `errors` the reason a build stopped.

The record holds counts, names from your settings file, output paths, and messages. It never holds a page's text, a list of addresses, a token, or a name taken from a local file. A record that cannot be written is reported on the error stream and does not change the exit code.


## Indexing a folder on your own computer

A `local` source reads Markdown, plain text, and HTML files from a folder. Use it for material that is not on a website. Two rules keep it safe:

- Nothing from a local folder reaches an output unless that output asks for it with `include_local: true`. You cannot leak local content by forgetting a setting.
- No path from your disk travels with the content. A file is recorded as `local:` plus its path relative to the folder you named.

Every build also checks what it read for likely protected health information (PHI), and writes two reports to the folder you ran the build from:

```
phi-lint-report.txt    for you to read
phi-lint-report.json   for a program or an AI assistant
```

The text report lists each file and line to look at, and what to do about it. Neither report copies what it found, so the report never becomes a second copy of the identifiers. Read it, fix what needs fixing, and delete it when you are done. A clean report does not mean the content is safe to publish. Only a person can decide that. See the [configuration reference](configuration.md) for the `phi_lint` setting and the [compliance page](compliance.md) for what the check does not cover.


## Exit codes

The exit code tells a scheduled build what went wrong without anyone reading the log.

| Code | Meaning | What to do |
|---|---|---|
| 0 | The build finished and wrote its outputs. | Nothing. |
| 1 | Something unexpected failed. | Read the message. It names the failure without printing an internal trace. |
| 2 | The settings file is missing, or holds a value the build cannot act on. Also used when a source or output names a plug-in that is not installed. | Fix the file. The message names the setting. |
| 3 | The sources produced nothing worth indexing, so nothing was written. | Check the seed URL and the include and exclude patterns. A trial run with `--max-pages 25` usually shows why. |
| 4 | An output could not be written. | Check that the output folder is writable and that the disk has room. |


## Running it again

Extractium™ keeps fetched pages in a cache folder, `.kb_cache` unless you change it. A second run asks each site whether its pages changed and downloads only the ones that did, so a weekly rebuild is much faster than the first one.

Add `.kb_cache/` and `runs/` to your `.gitignore`. Deleting the cache folder is safe; the next build downloads everything again. Deleting the runs folder loses only the history of past builds.

The one exception is a build that reads YouTube. Captions are stored under `<cache_dir>/youtube/`, and a scheduled build cannot fetch them again, because YouTube refuses caption requests from cloud-provider addresses. Such a build names a visible folder as its `cache_dir` and commits it. See the `youtube` section of the [configuration reference](configuration.md).


## Conclusion

You can now run a build, limit it for a trial, read what it produced, and tell from the exit code what went wrong. Next, read the [configuration reference](configuration.md) to tune what gets crawled, or [how to deploy](how-to/deploy.md) to decide where the build should run and where its outputs should live.


## Additional Resources

* [Extractium™ README](../README.md): project overview and quick start.
* [Installation guide](how-to/install.md): the two ways to install, and the optional extras.
* [How to crawl a site](how-to/crawl-a-site.md): choosing source types, tuning patterns, and reading what a build reports.
* [How to use the local page](how-to/use-the-local-page.md): the settings page in your browser.
* [Configuration reference](configuration.md): every setting in `config.yaml`.
* [Data flow](data-flow.md): where content enters, how it is changed, and where it lands.
* [Container format](container-format.md): the index file, byte by byte.
* [examples/config.example.yaml](../examples/config.example.yaml): a commented settings file to copy.
* [llmstxt.org](https://llmstxt.org/): the convention the `llms.txt` files follow.


[← Back to README](../README.md)

----

Copyright © 2026 The Regents of the University of Michigan
