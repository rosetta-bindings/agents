# Agent context for rosetta

Context files that teach a coding agent how to bind a C++ library with rosetta: the manifest, the annotations, `rosetta_gen` and the toolchain.

For example, launching claude at the root of your library, it allows you to write:
```txt
Bind the classes and functions of my library to Python, nodejs and WebAssembly with rosetta.
```

## Installing them

You need Git and Python 3.8+. Clone this repo next to or inside your project, then run the installer from your project's root (the folder that will hold `manifest.json`):

```sh
cd my_lib
git clone https://github.com/rosetta-bindings/agents.git
python3 agents/install.py
```

Then, you can remove the fetched folder `agents/`.

On Windows, type `py` instead of `python3`. The installer can also be given the project folder instead of being run from it: `python3 agents/install.py my_lib`. To update the files later, `git pull` in `agents/` and run it again.

It writes the three files and leaves your own files alone:

- a missing file is written, and a file from an earlier install is updated;
- an existing `CLAUDE.md` of yours gets an `@AGENTS.md` line; nothing else in it changes;
- an existing `AGENTS.md` or skill of yours is kept (`--force` replaces it);
- files the `agents` target generated for your project (below) are kept: `rosetta_gen` refreshes those.

`--dry-run` shows what it would do.

From a coding agent, ask for exactly that: *"Clone github.com/rosetta-bindings/agents next to this project and run `python3 ../agents/install.py` here."* Do not ask it to copy the files by hand: an agent that fetches them through a web tool may rewrite them, and it would overwrite your own `CLAUDE.md`. Then restart the agent: it reads `CLAUDE.md` when it starts.

Without Git, the installer can fetch the files itself from GitHub:

```sh
python3 -c "import urllib.request as u; exec(u.urlopen('https://raw.githubusercontent.com/rosetta-bindings/agents/main/install.py').read())"
```

(`--ref <tag>` then installs a given version. If you get a certificate error on macOS with a Python from python.org, run *Install Certificates.command* from its folder in `/Applications`, then retry.)

## Using them

Start your agent at the root of the project; it reads the context on its own:

- **Claude Code** loads `CLAUDE.md` (and through it `AGENTS.md`) at startup, and loads the `rosetta` skill when a task touches the manifest, an annotation or a failing `rosetta_gen`. Type `/rosetta` to load it yourself.
- **Codex, Cursor, GitHub Copilot and other agents that read `AGENTS.md`** get the ground rules and the commands; `AGENTS.md` points them to `.claude/skills/rosetta/SKILL.md` for the full guide. If yours does not follow the pointer, mention the file in the prompt.

You don't need rosetta installed: the skill's *Starting from nothing* section gives the agent a bootstrap `CMakeLists.txt` that fetches rosetta into `extern/` and builds `rosetta_gen` (Git, CMake 3.28+ and a C++17 compiler are enough). Generating the bindings then needs a C++26 reflection compiler: clang-p2996, or GCC 16+.

For a first binding, say where the library is and how it builds, so the agent does not have to guess:

> Bind mylib to Python, Node.js, WebAssembly and TypeScript with rosetta. The public headers are in `include/`, the library builds with CMake as `libmylib`. Put the binding project in `rosetta/`. Report which targets were built or skipped, and why.

- **Where the headers are**: the agent scans them to write the starter manifest.
- **How the library builds**: unless it is header-only, the bindings must link it (`user_sources` or `user_lib`); otherwise the build ends with undefined symbols.
- **Where the binding project goes**: a `rosetta/` subfolder keeps its bootstrap `CMakeLists.txt` apart from the library's own.
- **Built or skipped**: a target whose toolchain is missing (npm for Node.js, an activated emsdk for WebAssembly) is skipped, not failed, so ask for the summary.

The agent bootstraps rosetta, runs `rosetta_gen --init`, prunes the manifest, sets the targets (`python`, `node`, `wasm`, `typescript`) and runs `--build`. That last step needs the reflection compiler: without clang-p2996 or GCC 16+, the generator does not compile.

Then ask for what you need in plain words. For example:

| Ask | What the agent does |
|---|---|
| *"For my lib, write the CMakeLists.txt that fetches rosetta and builds `rosetta_gen`, then create the manifest."* | writes the bootstrap `CMakeLists.txt` (in a `rosetta/` subfolder if the library has its own), builds the tool, `rosetta_gen --init`, prunes the manifest |
| *"Also expose `geo::dist` as `distance`."* | adds a `functions` entry with `expose`, regenerates |
| *"Document `Solver::maxIter` and limit it to 0–200."* | a doc comment or a side-car entry (`doc`, `range`), never the binding |
| *"Add a C# target."* | appends `csharp` to `targets`, `--build --only csharp` |
| *"`Mesh::vertices` is missing from the Python module."* | reads `bindings/coverage.json`, fixes the cause (`sequences`, `out_params`, …) |
| *"Change `Point::move` to take a `Vec3`; what breaks?"* | saves `bindings/api.json`, regenerates, `--api-diff` |
| *"The build fails with undefined symbols."* | adds `user_sources` / `user_lib` to the manifest |

The agent edits only the headers, the side-cars and `manifest.json`; `gen/` and `bindings/` are always regenerated, never patched.

These files are generic: they describe rosetta, not your library. Once the project has a manifest, add the `agents` target to it:

```json
{ "lang": "agents", "out_dir": "." }
```

Each generation then rewrites `AGENTS.md`, `CLAUDE.md` and the `rosetta` skill for that project (its manifest, its `rosetta_gen` path, its classes and side-cars), and adds the library's API reference and per-language rules. These files carry rosetta's stamp, so the `agents` target replaces them. See [docs/AGENT_CONTEXT.md](https://github.com/rosetta-bindings/rosetta/blob/main/docs/AGENT_CONTEXT.md).

## Regenerating them

These files are generated, not hand-written: the text lives in rosetta's [`include/rosetta/agents_guide.h`](https://github.com/rosetta-bindings/rosetta/blob/main/include/rosetta/agents_guide.h), which the `agents` target shares. Edit it there, then, from the rosetta checkout:

```sh
bin/rosetta_gen --agents-guide agents          # rewrite this folder
bin/rosetta_gen --agents-guide agents --check  # exit 1 if it is out of date
```

`tests/agents_gen.cpp` (`CheckedInGuideIsUpToDate`) fails while this folder is stale. In your own project, `rosetta_gen --agents-guide` (no folder: the current directory) writes the same files, in place of the installer.
