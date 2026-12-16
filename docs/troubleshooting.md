<!--
This file is part of Extractium™
docs/troubleshooting.md
Author(s): Gabriel Mongefranco
Created: 2026-09-08
Last Modified: 2026-12-15
Summary: Failures seen while installing, building, and publishing with Extractium:
what each looks like, what causes it, and how to fix it. Covers the
installer, the run scripts, the crawl, the scheduled build, publishing,
the search clients, and the local page.
Notes: See README file for documentation and full license information.

Copyright © 2026 The Regents of the University of Michigan

Licensed under the GNU Free Documentation License v1.3 or later.
See <https://www.gnu.org/licenses/fdl-1.3.html>. See README for full license information.

-->

# Extractium™

## Troubleshooting

[← Back to README](../README.md)


## Summary

This page lists known failures, with the cause and the fix for each. Find the symptom that matches yours and work from there. If your problem is not here, the [running a build](usage.md) page explains what each exit code means, which usually narrows it down quickly.


## Installing

### `does not appear to be a Python project: neither 'setup.py' nor 'pyproject.toml' found`

**Cause.** `pip install -e .` was run in a folder that does not hold the project. The `.` means "the folder I am in", so an empty folder you just created has nothing to install. This happens when the clone step is skipped, or when a folder is made for the project and the clone is never run inside it.

**Fix.** Get the project first, then install from inside it:

```
git clone https://github.com/DepressionCenter/extractium.git
cd extractium
pip install -e ".[dev]"
```

If you already made an empty folder, delete it or clone into it with `git clone https://github.com/DepressionCenter/extractium.git .` (note the trailing dot).

### `extractium: command not found`, or `The term 'extractium' is not recognized`

**Cause.** After the installer, one of three things. The terminal was open before the install, so it has the old `PATH`. On macOS or Linux, `~/.local/bin` is not on your `PATH`, which the installer said at the end and printed the line for. Or, in a pip development install, the folder pip put the command in is not on your `PATH`, which happens after a user install.

**Fix.** Open a new terminal first. If the command is still not found, run it by its full path, which always works:

```
%LOCALAPPDATA%\Extractium\bin\extractium.cmd build --config config.yaml    # Windows
~/.local/share/extractium/bin/extractium build --config config.yaml       # macOS and Linux
```

On macOS and Linux, add `~/.local/bin` to your `PATH` in your shell profile, `~/.bashrc` or `~/.zshrc`, with the line the installer printed, then open a new terminal. In a pip development environment run the module form instead, `python -m extractium.cli build --config config.yaml`, which is the same program.

### "Windows protected your PC" when you double-click `run.bat`

**Cause.** Windows marks a downloaded file, and Explorer copies that mark onto every file it unzips, so the scripts inside the zip look like downloads to SmartScreen.

**Fix.** Press "More info", then "Run anyway"; the prompt appears once per script. To avoid it, right-click the zip before unzipping, open Properties, tick "Unblock" on the General tab, and press OK. Nothing in the zip is changed by either answer.

### The installer says uv `could not start`, or stops at step 1

**Cause.** A policy on the computer refuses to run programs from a user folder, which is where the installer puts uv and its Python. The installer then tries a Python already on the computer, and stops when there is none.

**Fix.** Ask IT for one of the two things the installer names at the end: permission to run programs from your profile folder, or a standard Python 3.11.5 or newer installed for you. With the second, run the installer again and it uses that Python; the install then cannot be moved, which the installer says. On Windows, the release zip is the other way around this, because the zip carries everything.

### The installer says the uv download `does not match the SHA-256`

**Cause.** What was downloaded is not the archive the installer expects. Usually a proxy or a captive network answered with a sign-in page in place of the file; rarely, the release was replaced.

**Fix.** Check that a browser on the same computer can open `https://github.com/astral-sh/uv/releases` without a sign-in, and run the installer again. If the mismatch stays, do not use the download; report it, with both hashes the installer printed.

### The installer fails to download with a certificate error

**Cause.** A corporate proxy that inspects traffic signs it with its own certificate. Every uv call the installer makes trusts the certificates the computer trusts, so this only happens when that certificate is not in the system store either, or when the download is made by a tool that reads a different store.

**Fix.** Ask IT for the proxy's certificate and where the computer keeps it. On Windows the release zip needs no download at all.

### On Debian or Ubuntu, `The virtual environment was not created successfully` or `ensurepip is not available`

**Cause.** Debian and Ubuntu ship Python without the `venv` module, which the installer's third step needs.

**Fix.** The installer prints `sudo apt-get install python3-venv` and asks whether to run it. Answer yes, or run it yourself and then run the installer again. The first two steps, which use uv, do not need the module.

### The installer says `No Extractium install was found`

**Cause.** `--update` or `--uninstall` looked beside the script and under your profile and found no install in either place.

**Fix.** Run the copy of the installer that sits inside the Extractium folder, or run it from the folder that holds the `Extractium` folder.


### `ImportError: cannot import name '__version__' from 'extractium' (unknown location)`

**Cause.** Python found a folder named `extractium` where it expected the installed package. `python -m extractium.cli` looks in the folder you are standing in before it looks anywhere else, and a folder with that name wins, even though the real package is one level further down inside it.

You see this after an early version of the build script, which downloaded the tool into a folder called `extractium` next to your settings file, and only when you run the module form yourself. The `extractium` command the installer writes starts the tool in Python's isolated mode, which keeps the folder you are standing in off the import path, so it cannot pick that folder up.

**Fix.** Delete the old download folder, or run the installed command instead of the module form:

```
rm -rf extractium          # macOS and Linux
rmdir /s /q extractium     # Windows
```

The same rule holds in a development environment: do not name a folder after a Python package you have installed, or run the module form from the folder above one.


### The install fails with "Failed to build 'tree-sitter-..."

**Cause.** The packages are being installed into a free-threaded Python, the build the launcher lists as `3.13t` or `3.14t`. The python.org installer for 3.14 offers it as an optional part, and once it is installed the launcher picks it by default. Every code parser publishes compiled `abi3` wheels only, which a free-threaded interpreter cannot use, so pip fell back to the parser's source archive, which does not build. The Python uv installs for the installer is a standard build, so this happens only when the installer falls back to a Python already on the computer, or in a pip development install.

**Fix.** The installer looks for a standard build and skips a free-threaded one; set `PYTHON_EXE` to the path of a standard build to have it tried first, then run the installer again:

```
set PYTHON_EXE=C:\Program Files\Python314\python.exe
```

In a development environment, make the virtual environment with a standard build, or install without the parsers from the copy of the lock that `tools/lock_without_parsers.py` writes; code files are then recorded by name, language, and length, but what they define is not read.


## Running the build

### The installer says `No published release was found`

**Cause.** The installer downloads the newest release of Extractium™ by asking GitHub where `releases/latest` leads, and GitHub answered with the releases page rather than a release. Either no release has been published yet, or the network answered with something other than GitHub.

**Fix.** Pass a tag with `--version`, for example `bash install.sh --version v0.4`, or clone the repository and run the installer from inside the clone, which downloads no release.

### The installer says `Extractium could not be downloaded`

**Cause.** The download of the release archive did not reach GitHub. Usually the computer is offline, or a proxy is in the way.

**Fix.** Check that a browser on the same computer can open `https://github.com/DepressionCenter/extractium`. If it can, download the repository as a ZIP file from that page, unpack it, and run the installer from inside the unpacked folder. On Windows the release zip needs no download beyond itself.

### `run.sh` stops with `$'\r': command not found`

**Cause.** The script was saved with Windows line endings, so every line ends with a carriage return that the shell treats as part of the command.

**Fix.** The repository sets the line endings for `.sh` files, so a fresh clone is correct. If you have an older copy, or your editor rewrote the file, convert it back:

```
sed -i 's/\r$//' run.sh
```

### `In --require-hashes mode, all requirements must have their versions pinned`

**Cause.** Something is being installed that is not in `requirements-lock.txt`. This happens after adding a dependency to `pyproject.toml` without regenerating the lock file.

**Fix.** Regenerate it, keeping the licence header at the top:

```
uv pip compile pyproject.toml --universal --python-version 3.11.5 --generate-hashes --extra code --extra youtube --extra pdf --extra keywords --extra whisper -o requirements-lock.txt
```

### The first build seems to hang

**Cause.** It is downloading the embedding model, about 130 MB, and the progress of that download is not always visible.

**Fix.** Wait. Later builds reuse the model. If it fails, check that the machine can reach `huggingface.co`; some networks block it.

### The build stops with `label is required`

**Cause.** A source in your settings file has no `label`. Every source must give itself the name a reader sees, because two sources of the same type cannot be told apart without one.

**Fix.** Add one line to the entry the message names. The message suggests a name for that type:

```yaml
sources:
  - type: web
    label: Peer-to-Peer Program
    seed_url: 'https://peer.example.org/'
```

Keep it under 60 characters. See [configuration reference](configuration.md).

### The build ends with exit code 3 and writes nothing

**Cause.** The crawl found nothing worth indexing. Usually the seed URL is wrong, the include patterns exclude everything, or the site refused the crawler.

**Fix.** Run a small trial and read what it says:

```
python -m extractium.cli build --config config.yaml --max-pages 25 --out-dir trial
```

The progress lines name each page visited and each one skipped, with the reason.

### The build indexes one page and stops

**Cause.** The seed is a short link that redirects somewhere else. The crawl works out what it may visit from the address you wrote, so after the redirect every link on the page it received is out of scope.

**Fix.** The build catches this and names the address to use:

```text
SKIP https://example.edu/kb -- it redirects to https://portal.example/TDClient/210/Org/Home/,
which is outside what this source may crawl.
```

Put that address in the settings file instead of the short link. If you want the short link kept anyway, add an `include_patterns` entry that covers where it lands.

### The log says `Keywords: the keywords extra is not installed`

**Cause.** The build was asked to name sections with keywords, which is the default, but the extractor library is not in this Python environment. The build script installs it from the lock file; a developer install has to name the extra.

**Fix.** Install it and run the build again:

```
pip install -e ".[keywords]"
```

Or set `keywords: false` in the settings file to leave the fields empty on purpose. Either way the build finishes; the line is a notice, not an error.

### The build says it skipped pages an earlier source had already indexed

**Cause.** Two sources are covering the same ground. A website and a section of it, or a portal and a short link into one of its articles.

**Fix.** Often nothing: the page is indexed once, by whichever source reached it first, and the count is there so the overlap is visible rather than silent. If the count is large, the two sources are mostly duplicates of each other and one of them can go. If you want both, and want them separate, narrow one with `include_patterns` so their scopes do not meet.

### A Google Doc is skipped, and the message says the request landed on `accounts.google.com`

**Cause.** The file is not shared as "anyone with the link". Its export answers with a sign-in page instead of the text, and the build never signs in:

```text
SKIP https://docs.google.com/document/d/EXAMPLEID/export?format=txt -- answered text/html
where text was expected; the request landed on https://accounts.google.com/ServiceLogin?...
```

**Fix.** Share the file with the link, or accept that it stays out of the index. A file that is shared answers its export as plain text and is indexed under `https://docs.google.com/document/d/EXAMPLEID`.

### A page on another host that the site links to is not in the index

**Cause.** Off-site links are dropped unless a pattern covers them. A `leaf_patterns` entry covers a single page the site links to; an `include_patterns` entry covers a whole second site. A leaf is also only reached from a page inside the scope worked out from the seed, never from another leaf, and never from a second site that `include_patterns` added.

**Fix.** Add a `leaf_patterns` entry for the host, in single quotes with the dots escaped: `'^https://files\.example\.org/'`. The log then lists it as `Leaf pats:` at the start of the crawl and marks each page it reached with `(leaf; its links are not followed)`. The [configuration reference](configuration.md) explains the rule under "Single pages on another host".

### A Word or PDF file linked from a site is not in the index

**Cause.** One of three things. The source's `read_documents` setting is off, which is the default, so the link was dropped as a file that is not text. Or the file is on another host, such as a content-delivery network, and no `leaf_patterns` or `include_patterns` entry covers it. Or the file is in the old binary `.doc` format, which has no reader.

**Fix.** Set `read_documents: true` on the source, add a `leaf_patterns` entry for the host that serves the files, and save any `.doc` file as `.docx`. The files attached to an article on a TeamDynamix portal need no pattern, because they are served from inside the portal's own folder; the setting alone reads them. The log names every file it read (`document: <title>`) and every one it skipped, with the reason. The [configuration reference](configuration.md) explains the setting under "Reading document files".

### `reading a PDF needs pypdf, which is not installed`

**Cause.** A PDF was met and the PDF reader, which is the `pdf` extra, is not installed. The build scripts and the scheduled workflow install it from the lock file, so this line means a developer install that did not name the extra, or a lock file regenerated without it. Everything else in the build is still read.

**Fix.** `pip install "extractium[pdf]"` in a developer install. In a scripted install, regenerate the lock file with `--extra pdf`, as [how to install](how-to/install.md) shows.

### A PDF was skipped as `likely scanned images`

**Cause.** The file's pages hold no text a reader can see, which is what a scanned document looks like: each page is a picture of a page. There is no text recognition in the build.

**Fix.** Nothing, if the file is a scan. Run it through a text-recognition tool and publish the result, or publish the source document it was printed from, to have its words indexed. A PDF that does hold text but is skipped this way is worth reporting.

### A PDF was skipped saying `the reader gave up after 30 seconds`

**Cause.** Reading the file took longer than the limit. A malformed PDF can keep a parser busy for a very long time, so the reader runs in a separate process with a time limit, and a file that runs past it is skipped rather than allowed to stall the build. A very large ordinary file can reach the limit on a slow machine.

**Fix.** Nothing, if the file is one you do not need. Otherwise open it in a viewer and save a fresh copy, which rewrites its structure, and build again.

### Every page is skipped with a message about `robots.txt`

**Cause.** The site's `robots.txt` could not be read. Extractium fails closed: if the rules are unknown, no page on that site is fetched. One real example is a portal that answers a request for `robots.txt` with 406 when the request accepts only HTML.

**Fix.** Open the site's `robots.txt` in a browser and see what it says. If it genuinely disallows crawling, respect that; the answer is to ask the site owner, not to switch the check off. Switch `respect_robots_txt` off only for a site your own group runs.


## A site behind bot protection

### The log says a host was `served over the browser transport`

**Cause.** Nothing is wrong. The site answered the crawler's ordinary request with a bot-protection challenge, so the crawler asked once more over a browser-shaped connection, was served, and will read the rest of that site the same way. It still named itself Extractium. [Reading a site behind bot protection](bot-protection-transport.md) explains why the site does that and why this is the right answer.

**Fix.** None needed. To keep a challenged site unread instead, set `transport: plain`.

### The log says the browser transport `is not installed`

**Cause.** A site answered with a challenge, and the package that provides the browser handshake, `curl_cffi`, is missing from this Python environment. It is a required dependency, so this means an install that skipped it or an older environment.

**Fix.** `pip install -e .` in the repository, or `pip install curl_cffi`, then run the build again.

### Every page of a site is skipped with `403` and no transport line appears

**Cause.** The `403` carried no challenge header, so it is not a bot-protection challenge but a refusal of another kind: a block on the network the build runs from, a site that requires signing in, or a site that does not want crawlers. The transport cannot help with any of those, and does not try.

**Fix.** Open the page in a browser from the same network. If it opens, the site is refusing crawlers and the answer is to ask its owner, not to change a setting. If it does not, the block is on the network.


## Reading GitHub

### The build stops with `GitHub has no account ...`

**Cause.** The account or repository name does not exist on GitHub. Almost always a misspelling.

**Fix.** Check the spelling against the address in your browser. This one failure stops the build on purpose: if it quietly carried on, you would get an index that is empty for no visible reason.

### The summary says a repository was read at `tier 3 (documentation crawl)`

**Cause.** GitHub could not be read through its API for that repository, so the build fell back to crawling its documentation pages. Usually the request budget was spent; sometimes GitHub was unreachable.

**Fix.** Set `GITHUB_TOKEN` in the environment. Reading GitHub anonymously allows roughly sixty requests an hour, which one small organization can use up. A token raises that considerably and changes nothing else about what is indexed.

That line is not an error. It is telling you the index has that repository's documentation and not its code structure.

### The summary says the access token was refused

**Cause.** `GITHUB_TOKEN` is set to a value GitHub did not accept: expired, revoked, or copied incorrectly.

**Fix.** Replace the token. The build carried on reading GitHub anonymously, so you still have your documentation; you had the smaller request budget rather than the larger one. The message exists because a token that was silently ignored looks exactly like a token that worked.

### A repository you expected is missing from the index

**Cause.** One of the defaults left it out. Forks are skipped, so are empty repositories, repositories GitHub has disabled, and private ones. An account with more than a hundred repositories is read in alphabetical order up to `max_repositories`, and the rest are not read.

**Fix.** Read the progress log: every repository left out is named there with its reason. Set `include_forks: true` if forks are what you wanted. If the line says `not read; max_repositories is 100`, name the repositories you want in `include_repos`, or raise `max_repositories`. Private repositories are never indexed, whatever your token can read.

### The summary says a repository was cut at 1000 files by `max_files_per_repository`

**Cause.** The repository holds more indexable files than the ceiling, usually because it carries a large body of code. The build read its README first, then its other documentation and project files, and as much of the code as fit.

**Fix.** Nothing, if the documentation is what you wanted; the log line says what kinds of file were left out, and it is almost always code. Raise `max_files_per_repository` on that source to read more. If the files left out sit in a folder the rules should have skipped, such as a vendored tree under a name the list does not know, add that folder's contents to the count you expect and open an issue naming the folder.

### The summary says `Not read; add to github_owners to include: ...`

**Cause.** Something in the content linked to a GitHub account your configuration never named, and the build did not follow it.

**Fix.** Nothing, if that is what you wanted, which it usually is: the line is there so you can see the guardrail working. If you did want that account's pages, add its exact name to `github_owners`. That lets links into the account be followed; it does not index everything the account has published.


## Reading a repository's code

### The log says `the parser set is not installed`

**Cause.** The parsers are the `code` extra. The build scripts and the scheduled workflow install it from the lock file, so this line means a developer install that did not name the extra, or a lock file regenerated without it.

**Fix.** `pip install -e ".[code]"` in a developer install. In a scripted install, regenerate the lock file with `--extra code`, as [how to install](how-to/install.md) shows. Until then every source file is still indexed, with its path, language, length, and link, but not what is inside it.

### No definitions were found in your R files

**Cause.** No R grammar is published for Python. This is the one language in the wanted set with nothing to install, and it is a real gap rather than a setting you got wrong.

**Fix.** Install Universal Ctags, which reads R, and leave `ctags_fallback` on. Without it, R files are recorded by name and nothing more. The repository's own summary record says which of the two happened.

### The log says `the ctags on this machine is not Universal Ctags`

**Cause.** Several unrelated programs have been called `ctags`. The one on your path is one of the others, and reading its output as if it were Universal Ctags would put invented records into the index.

**Fix.** Install Universal Ctags, or ignore the line: unparsed files keep their outline either way. Set `ctags_fallback: false` if you would rather the build never launched another program at all.

### The index file is much larger than it used to be

**Cause.** Code analysis writes a record per source file and a record per definition in it, so a code-heavy repository multiplies the record count. Reading this project's own repository produces about 135 records without it and about 1,900 with it.

**Fix.** Set `include_code: false` on sources where the code is not what people search for. There is no partial setting: a repository's code is read or it is not.

### A definition you can see in a file is not in the index

**Cause.** One of a few deliberate limits. A definition nested more than three levels deep is skipped as a helper inside a helper; a name like `__author__` is skipped as header boilerplate; a file over about 1.5 million characters is not parsed at all; and a file whose language has no grammar keeps its outline only.

**Fix.** Read the progress log, which names every file left out and why, and the repository summary record, which says how many files each reader handled. If the file is one the parser met a syntax error in, its record says so, and the definitions on either side of the error are still there.


## Reading a document repository

### The build stops saying an address `answered a web page rather than data`

**Cause.** `api_url` is pointing at the site a reader opens rather than at the interface behind it. A repository's reader site answers with its own page for any address it does not recognize, so the build received markup where it expected data.

**Fix.** The two are different hosts, and the interface address is not guessable from the reader's. Open the reader site and look for its `dspaceServer` setting; that value is `api_url`. For Deep Blue it is `https://backend.production.deepblue-documents.lib.umich.edu/server/api`, while a reader opens `https://deepblue.lib.umich.edu`.

### The build stops with `the repository has no collection ...`

**Cause.** The collection identifier or handle does not exist in that repository. Usually a typo, or a collection from a different repository.

**Fix.** Open the collection in a browser and copy either the handle link it publishes or the address the browser shows; both are accepted. This failure stops the build on purpose. A search scope a repository does not recognize is answered with every deposit it holds, so a build that carried on would index the whole repository instead of your collection.

### A deposit is in the index but its file contents are not

**Cause.** The repository has no extracted text for that deposit's files. It happens with a poster deposited as an image, with a PDF that is really a picture of a page, and occasionally with a file whose extraction produced nothing at all.

**Fix.** Nothing to fix in the build, and nothing is hidden: the deposit is still indexed from its abstract and metadata, and the record says its file contents are not in the index. If the file does hold selectable text, the repository can be asked to extract it again; that is a message to the library rather than a change here.

### The progress log says an extracted text file is `over the ... byte ceiling`

**Cause.** The text file is larger than `max_file_bytes`, which is two megabytes by default.

**Fix.** Raise `max_file_bytes` if you want that deposit's contents. The next build reads it: a file left out for its size is not stored as read, so raising the ceiling takes effect without waiting for the deposit itself to change.

### A rebuild downloads every deposit's text again

**Cause.** The cache folder was deleted or moved, or `cache_dir` changed between builds. Stored text is kept under the deposit's identifier and the change stamp the repository reported for it, both of which live in that folder.

**Fix.** Keep `cache_dir` pointed at the same folder between builds. A collection nobody has touched then costs one request per hundred deposits and downloads nothing.


## The scheduled build

### The run ends with a notice saying there is nothing to build

**Cause.** The workflow found no `config.yaml`. In the Extractium repository itself, that is expected: it holds the tool, not an organization's content.

**Fix.** Copy [examples/data-repo/](../examples/data-repo/README.md) into your own repository and put your settings file there.

### The run fails at "Check out Extractium"

**Cause.** The `EXTRACTIUM_REF` value in the workflow names a branch, tag, or commit that does not exist.

**Fix.** Set it to a reference that does. `main` always exists; a release tag is better for a scheduled build.

### The rebuild takes as long as the first one

**Cause.** The crawl cache was not restored. The cache key includes a hash of the settings file, so any change to `config.yaml` starts a fresh cache on purpose.

**Fix.** Nothing, if you just changed the settings: the next run after that one will be fast again. If the settings have not changed, check the "Restore the crawl cache" step in the log; a cache entry expires after GitHub's own retention period of inactivity.


## Publishing

### The published address returns 404 after a successful run

**Cause.** Pages is not set to publish from Actions, so the deploy had nowhere to go.

**Fix.** Open **Settings → Pages** and set **Source** to **GitHub Actions**, then run the workflow again. [How to publish to GitHub Pages](how-to/publish-to-github-pages.md) has the details.

### The publishing job fails with a permissions error

**Cause.** The repository or organization restricts what a workflow may do, so the job cannot claim the Pages permissions it asks for.

**Fix.** In **Settings → Actions → General**, check that workflows are allowed to run and that the default permissions are not set to a level below what the workflow requests. The workflow asks for `contents: read` overall, and `pages: write` with `id-token: write` in the publishing job alone.

### An index file under `llms/` lists pages that should not be indexed

**Cause.** An include pattern is broader than intended, or a listing page is being indexed rather than only crawled.

**Fix.** Tighten `include_patterns`, add a `crawl_exclude_patterns` entry for pages that should not be fetched at all, or an `index_exclude_patterns` entry for pages worth following links from but not indexing. The [configuration reference](configuration.md) explains all three.


### The `okf` folder holds a page that no longer exists on the site

**Cause.** Either the build runs with `rebuild: incremental` and the page was kept because no server confirmed it gone, or the file was added to the folder by hand. A build removes only the files it wrote itself, for pages that are no longer in the compendium.

**Fix.** For a kept page, run the build with `rebuild: full`, which publishes exactly what was read, and the file is removed. For a file added by hand, delete it yourself. Check `okf/log.md` first: it names the date of the build that last wrote the folder.

### A page appears twice in the `okf` folder under two names

**Cause.** The same page was reached at two addresses, such as one with a trailing slash and one without. Each address is its own page, so each gets its own file.

**Fix.** Look at the `resource` line at the top of each file to see which addresses were read. Add a `crawl_exclude_patterns` entry for the form you do not want.


## Searching a compendium

### `container version 2 is not supported`

**Cause.** The file is a version 2 index, the format Field Station AI ships. The clients here read version 4 only.

**Fix.** Rebuild the index with Extractium, or use that project's own reader for its own file.

### `container version 3 is not supported`

**Cause.** The index was built by an earlier Extractium, before every section carried the name of the source it came from. A version 3 file has no `source_label`, so a client that groups results by source cannot read it correctly.

**Fix.** Rebuild the index. Nothing else is needed: the settings file only has to gain a `label` on each source, which the build will ask for.

### `file was built with ... the vectors are not comparable`

**Cause.** The loader was told which embedding model will embed queries, and the file was built with a different one. Vectors from two models cannot be compared, and the results would be quietly wrong rather than obviously broken.

**Fix.** Use the model the file names in `embedding.model`, or rebuild the index with the model you intend to query with.

### Every search returns an empty list

**Cause.** Usually one of four things. The query is being embedded without the file's query prefix. The embedder is not the model the file was built with. The embedder runs with 16-bit arithmetic on a graphics card, which can distort the query vector; see [how to search a compendium](how-to/search-a-compendium.md). Or the client is an older copy: before this was fixed, both clients built their cutoff from the file's `calibration` figures, which no query can reach in a large or repetitive compendium, so every search of such a file came back empty. The first three leave every score below the relevance floor.

**Fix.** Use the current `extractium/search.py` or `clients/js/extractium-client.js`; a hosted or local search server carries its own copy of the client, so deploy it again after you update. Let the client add the prefix. `index.search(...)` in Python and `index.search(...)` in JavaScript both do it for you; only pass a pre-embedded vector to `searchWithVector` if you have added `index.queryPrefix` yourself. To see what the nearest sections were, search again with `no_threshold` set, which skips the relevance test.

### `vector bytes ... do not match ... children`

**Cause.** The file is truncated or was altered in transit. A common way to cause it is downloading the container with a tool that treats it as text.

**Fix.** Download it again as binary. In a browser, use `response.arrayBuffer()`, never `response.text()`.


## The local page

### The terminal prints an address but no browser opens

**Cause.** The computer has no default browser the standard library can find, or the page was started with `--no-browser`, or it is running on a machine you reach over a remote shell.

**Fix.** Copy the whole address the terminal printed, including the part after `#`, into a browser on the same computer. The page works only on the computer that runs it.

### The page says it has no session token

**Cause.** The page was opened without the token, which travels after the `#` in the address the terminal prints. A bookmark of the bare address, or an address typed by hand, has none, and each start makes a new token.

**Fix.** Open the address the terminal printed for this start, or start the page again and let it open the browser itself.

### `the page could not listen on port`

**Cause.** The port given with `--port` is in use, or is one your account may not open.

**Fix.** Leave `--port` out and the page takes a free port, or give another one.

### Windows asks whether to allow Python through the firewall

**Cause.** Windows shows the prompt for any program that starts listening, even on the loopback address.

**Fix.** Either answer works. The page listens on `127.0.0.1` only, and Windows does not filter traffic to that address, so the page runs whether you allow it or not. Allowing it opens nothing to the network, because the page never listens on a network address.

### The page stopped on its own

**Cause.** No tab of the page has checked in for ten minutes. The page stops itself so a forgotten tab does not leave a program running for days.

**Fix.** Start it again from the menu entry, with `extractium ui`, `run.bat ui`, or `./run.sh ui`, or with `python -m extractium.cli ui` in a development environment.

### The page opened in the wrong folder

**Cause.** The page works in the folder `--folder` names, else the current folder when it holds a settings file, else the folder it used last. The menu entry has no current folder, so it opens the last one.

**Fix.** Run `extractium ui --folder <the folder>` once from a terminal, or run `extractium ui` inside the folder that holds the settings file. The page remembers the folder it was last opened in.

### Saving says a build would refuse the file

**Cause.** The message is the settings loader's own, the same one a build prints. The field it names holds a value a build cannot act on: a short name with capitals, a page limit below 1, a pattern that is not a valid regular expression.

**Fix.** Change the field the message names and save again. Nothing was written, and the file is as it was.

### The form is empty and only the advanced view works

**Cause.** The file is not valid YAML, so the form cannot show it. The message above the views names the line.

**Fix.** Fix the text in the advanced view and save. The form returns once the file loads.


## A local search server

### The server prints one line and then seems to hang

**Cause.** That is what it is supposed to do. The server waits for a client to write requests to its standard input, and prints nothing else until one does.

**Fix.** Nothing. Drive it from an assistant, or send it a request yourself as [the how-to page](how-to/connect-an-mcp-client.md) shows.

### The server exits at once with code 2

**Cause.** Nothing named a compendium. `extractium mcp` was started without `--index`, and neither `EXTRACTIUM_INDEX_PATH` nor `EXTRACTIUM_INDEX_URL` is set. A client that starts the server with its own environment often does not pass yours through.

**Fix.** Give `--index` the full path of the compendium file, or its published address, in the client's configuration. `extractium connect` writes that entry for you.

### `the index address must be https://`

**Cause.** The address is plain HTTP somewhere other than this machine, or is not an address at all. A compendium fetched over an open connection can be replaced in transit, and the assistant would read the replacement as your organization's documentation.

**Fix.** Publish over HTTPS and use that address. While testing a build you are serving yourself, `http://localhost:...` is accepted.

### The assistant lists no tools

**Cause.** The client could not start the command. A relative path is the usual reason: the client starts the server from a folder you did not choose. The other is that the `extractium` command is not on the path the client uses, because it lives inside the environment the package was installed into.

**Fix.** Use the full path of the compendium in `--index`, and check the same command runs in a terminal. If the client cannot find `extractium`, give the full path of the command inside that environment, or use `python` with `-m extractium.cli mcp` as the arguments. For the Node example, use a full path to `server.js`.

### The first search takes minutes

**Cause.** The embedding model, about 130 MB, is downloaded the first time a search runs. The index may be downloading too.

**Fix.** Wait once. Later searches reuse both. Run one search from a terminal before adding the server to an assistant, so the wait does not look like a failure.

### The answer is older than the published index

**Cause.** The host could not be reached, so the server used its cached copy rather than failing. The reason is on its error stream, which most clients show as the server's log.

**Fix.** Check the address answers, then restart the server. To start from nothing, delete the cache folder: `~/.cache/extractium-mcp`, or whatever `EXTRACTIUM_CACHE_DIR` names.

### `npm install` reports high-severity advisories

**Cause.** You are installing without the lockfile, or with an older copy of it. The embedding package reaches `sharp` and `adm-zip` through version ranges that stop short of the releases that fix them.

**Fix.** Install from this folder, so npm reads both `package.json` and `package-lock.json`. The `overrides` block in `package.json` lifts those two packages to patched versions, and `npm audit` then reports nothing. If you see advisories anyway, check that you ran `npm install` inside `examples/mcp/local-node` rather than copying `server.js` elsewhere and installing by hand.


## A hosted search server

### `wrangler dev` stops with `Incorrect type for map entry ... is not of type 'function or ExportedHandler'`

**Cause.** The Workers runtime accepts only handlers as the entry module's exports, and `worker.js` gained a named export that is not one: a constant, an object, or a re-export from another module.

**Fix.** Keep `worker.js` to its default export. Put anything a test needs to import in `d1-search.js`, which is where the search already lives.

### The hosted search says the database was exported from an older build

**Cause.** The SQLite output's keyword tables changed shape: a posting now names its term by number, and the term's text is stored once. The Worker reads the new shape, and the database in D1 was loaded from a build made before the change. The export script stops for the same reason, with `this database was written by a version of Extractium with a different table layout`.

**Fix.** Build again with the current version, so that `dist/compendium.sqlite` has the new tables. Then run `export_d1.py` on it and load the file into D1 again with `npx wrangler d1 execute`. The export begins by dropping the old tables, so nothing has to be deleted by hand.

### The Worker logs `which Workers AI does not serve; using keyword search alone`

**Cause.** The `AI` binding is on, but the `meta` table says the index was built with a model other than `bge-small-en-v1.5`, so Workers AI's vectors would not be comparable with the stored ones.

**Fix.** Nothing is broken: the Worker answers by keywords. To get hybrid search, rebuild with the default model, or leave the binding off.

### The val logs `could not be kept in the blob store`

**Cause.** The container is larger than the plan's blob quota, 10 MB on the free plan. The val still answers, from the copy in memory, but downloads the file again on every cold start.

**Fix.** Move to a plan with a larger quota, publish a smaller index, or accept the download; it costs a few seconds on a cold start and nothing while the val stays warm.

### The endpoint answers `401` to every request

**Cause.** `EXTRACTIUM_BEARER_TOKEN` is set on the platform and the client is not sending it, or is sending a different one.

**Fix.** Add an `Authorization: Bearer <token>` header in the client configuration, as [the how-to page](how-to/deploy-a-remote-mcp-server.md) shows, or unset the token if the endpoint is meant to be open.

### `node --test examples/mcp/cloudflare/worker.test.js` fails with `Cannot find module 'node:sqlite'`

**Cause.** The Cloudflare tests stand in for D1 with Node's built-in SQLite module, which arrived in Node 22.5.

**Fix.** Use Node 22.19.0 or newer for the Cloudflare example and its development tools.


## A YouTube source

### `no source named 'youtube'`

**Cause.** An older version of Extractium™, from before the video source existed. Such a version accepts the type in the settings file, but no code answers to it.

**Fix.** Update Extractium™. In a data repository built from the template, `EXTRACTIUM_REF` in its workflow names the version of the tool it installs. Move it forward.

### The summary says YouTube refused this machine after 0 videos

**Cause.** You are building somewhere YouTube blocks. That means almost any cloud runner, including GitHub Actions, and often a laptop on a phone hotspot or another shared network, because YouTube refuses caption requests from cloud-provider addresses and from addresses that many people share. A Data API key does not help: it lists channels and playlists, and captions never go through it. The build finishes anyway. It keeps every other source and every transcript already stored, and the YouTube section of the summary says `INCOMPLETE`.

**Fix.** Make sure the audio packages are installed on the machine that builds, and build again: a refused video is then transcribed from its audio, which YouTube does not gate the same way, and the transcript is stored like any other. The build scripts and the scheduled workflow install them from the lock file; a developer install names them with `pip install -e ".[whisper]"`. The summary says when they are missing. The [configuration reference](configuration.md) says what that costs. Or build from a machine on a home or office network. Either way, commit the cache folder afterwards so later builds read the transcripts instead of asking for them; [the cache README](../examples/data-repo/kb-cache/README.md) says what to commit.

### The summary says YouTube refused first the captions, then the audio download

**Cause.** The build fell back to transcribing audio and did so for a while, and then YouTube put a sign-in wall on the audio downloads too. The line under the summary, `last refusal`, quotes it: "Sign in to confirm you're not a bot". YouTube does this to an address that downloads many videos in one run, and a shared address such as a mobile carrier's reaches that point sooner. Every transcript made before the wall is stored.

**Fix.** Commit the cache folder and build again in a few hours. A stored transcript is never asked for again, so each build picks up more of the channel until every video is stored. The build already waits a random few seconds between downloads; there is no setting that avoids the wall.

### The summary says a video's audio could not be transcribed either

**Cause.** YouTube refused the caption request, the audio packages are installed, and the audio download or the transcription failed too. The message names which. A download fails when the network cannot reach YouTube's audio servers, when the video has no audio-only rendition under the 500 MB ceiling, or when yt-dlp is too old for the pages YouTube now serves. A transcription fails when the file could not be decoded.

**Fix.** Update yt-dlp first, because YouTube changes its pages often and the downloader tracks them: `pip install --upgrade yt-dlp`. If the download still fails, open the video in a browser from the same network; if it plays there, the block is on the address and only another network helps. A transcript stored by hand, one JSON file per video as the cache README describes, is always read in preference to either path.

### `fetching captions needs youtube-transcript-api`

**Cause.** A transcript has to be fetched and the caption package is not installed. The build scripts and the scheduled workflow install it from the lock file, so this line means a developer install that did not name the `youtube` extra, or a lock file regenerated without it.

**Fix.** `pip install "extractium[youtube]"` in a developer install. In a scripted install, regenerate the lock file with `--extra youtube`, as [how to install](how-to/install.md) shows. You need the package on the machine that fetches transcripts, not on one that only reads stored ones.

### `listing a channel or playlist needs a YouTube Data API key`

**Cause.** The source names a `channel_id` or `playlist_ids`, and `YOUTUBE_API_KEY` is not set. Only the Data API can say what a channel holds.

**Fix.** Set the variable, or name the videos individually under `video_ids`, which needs no key. If the listing was read before and stored, the build uses the stored copy and says so instead of stopping.

### `is not a handle` or `does not look like a channel`

**Cause.** The value in `channel_id` is not a channel. A handle, a channel address, a custom address, and the id itself are all accepted, so this usually means an address for something else: a search results page, a watch page, or a different site.

**Fix.** Open the channel in a browser and copy the address from the bar. `https://www.youtube.com/@ExampleChannel` and `.../@ExampleChannel/videos` both work.

### The build says YouTube links were not crawled

**Cause.** Not an error. A crawl found links to YouTube and left them alone, because a video's words are in its caption track and a crawled YouTube page gives a title and nothing else.

**Fix.** Nothing, if you did not want those videos. To index them, add a `youtube` source naming the channel, or put the YouTube address in a `web` source's `seed_url` and the build will read captions from it.

### The build says a listing stopped at its first page

**Cause.** Not an error. YouTube's `robots.txt` disallows `/youtubei/`, the address a page calls for its next batch, and this build honors `robots.txt`. So a listing longer than one page gives its newest 100 videos and stops.

**Fix.** Set `YOUTUBE_API_KEY` to read the whole listing through the documented API. Failing that, `respect_robots_txt: false` pages the way the page itself does, for content you own or have permission to read. See the [configuration reference](configuration.md).

### A video in one of the channel's playlists was left out

**Cause.** Another channel published it. A playlist holds whatever its owner chose, which often includes other people's videos, and indexing those would put another organization's words in your compendium under your name. The build counts what it left out.

**Fix.** Nothing, if that is what you wanted. To index them anyway, set `only_channel_videos: false`. To name another organization's channel as one you do index, add it as its own `youtube` source.

### The build says YouTube refused this machine after N videos

**Cause.** Rate limiting. YouTube starts refusing a machine that has asked for a lot of transcripts in a short time. The build keeps what it read and stops asking, rather than throwing the work away.

**Fix.** Wait, then build again: the transcripts already stored are reused and it carries on from there. Repeat until the channel is covered. To make it less likely, raise the source's `delay_seconds` above the one-second floor. Each run is cheaper than the last, because what is stored is never fetched twice.

### YouTube answered 403 for a channel page

**Cause.** A filter refused this machine rather than saying the page is missing. Cloud runners see this most.

**Fix.** Set an API key, which uses a different host altogether. Or set `respect_robots_txt: false`, which allows one retry with a browser identity, the same fallback a challenged web page gets. If neither is possible, build on a machine YouTube answers and commit the cache.

### The Data API answered 403

**Cause.** Usually one of three things: the key is expired, the YouTube Data API v3 is not enabled for the key's project, or the project is over its daily quota.

**Fix.** Check the key in the Google Cloud console. Quota resets daily; a build that only needs stored transcripts is unaffected by it.

### A video is in the channel but not in the compendium

**Cause.** Most often it has no captions, or none in the languages asked for. The build counts these and says how many were skipped.

**Fix.** Add the language to `languages` if the captions exist in another one, which is the usual cause: `languages: ["en", "es"]` covers a channel that publishes in both. A video with captions turned off cannot be indexed. There is no fallback that reads speech from the audio. The [specification](extractium-spec.md) explains why.

### A corrected transcript is not picked up

**Cause.** A stored transcript has no expiry date, by design. A build uses it because it exists, since checking it against YouTube is what a cloud runner cannot do.

**Fix.** Delete that video's file from `<cache_dir>/youtube/videos/` and build again on a machine YouTube answers. To pick up videos newly added to a playlist, delete the playlist's file from `<cache_dir>/youtube/listings/`.

### The cache folder is not in the repository

**Cause.** `cache_dir` is at its default, `.kb_cache`, and that folder is ignored by most projects, this one included.

**Fix.** Set `cache_dir` to a visible folder such as `kb-cache` and commit it. A YouTube build is the one case where the cache is content rather than a convenience.


## Conclusion

Most failures come down to three things: a pattern that is broader or narrower than you meant, a file that did not arrive intact, or a mismatch between the model that built an index and the model searching it. If you hit something that is not here and work out the cause, add it to this page.


## Additional Resources

* [Extractium™ README](../README.md): project overview and quick start.
* [Running a Build](usage.md): options, the summary, and what each exit code means.
* [Configuration Reference](configuration.md): every setting, including the crawl patterns.
* [How to Run a Weekly Build](how-to/run-a-weekly-build.md): the local and scheduled builds.
* [How to Publish to GitHub Pages](how-to/publish-to-github-pages.md): publishing settings and checks.
* [How to Search a Compendium](how-to/search-a-compendium.md): using the index from Python or JavaScript.
* [How to Connect an MCP Client](how-to/connect-an-mcp-client.md): running the search as a tool an assistant calls.
* [Container Format](container-format.md): the reader checks the error messages come from.


[← Back to README](../README.md)

----

Copyright © 2026 The Regents of the University of Michigan
