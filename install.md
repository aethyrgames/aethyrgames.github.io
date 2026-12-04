# Install or update Aethyr (for AI assistants)

This page is a plain-markdown playbook. If a user asked you to "get Aethyr from aethyr.gg", "install Aethyr", or "update Aethyr", follow it. It is written for Windows and an Unreal Engine 5.8 or later project.

Aethyr is an MCP server plus an Unreal editor plugin. It lets an AI assistant read and edit Blueprints and drive the live editor. The release zips are at <https://github.com/aethyrgames/aethyr-mcp-releases/releases>.

## Ground rules

- Work on one project at a time. Setup writes to these places and no others: `<Project>/Plugins/Aethyr/` (Aethyr's own files), `<Project>/Saved/` (generated and untracked), `<Project>/Config/DefaultAethyr.ini` (Aethyr's own settings file, and only when you pass `--deny`), for Claude Code, Copilot CLI and VS Code Copilot the `aethyr` entry in a `.mcp.json` plus Aethyr's own skill folders and agent file under `.claude/skills`, `.claude/agents` and `.github/agents`, in the folder your session started in unless the user picks another folder, `user` or `project` (see step 4), and the user's own config files in their profile (`~/.agents`, `~/.claude`, `~/.copilot`, `~/.codex`, `~/.gemini`, and each client's MCP config).
- Setup doesn't edit the `.uproject`, any other `Config/*.ini`, `Source/`, another plugin, or the engine. The only client files it writes outside the profile are the `aethyr` entry in a `.mcp.json`, Aethyr's own skill folders under `.claude/skills`, and its agent file under `.claude/agents` and `.github/agents`, and only for Claude Code, Copilot CLI and VS Code Copilot. It never writes `AGENTS.md`, `.agents/`, `.vscode/mcp.json`, `.cursor/`, `.codex/`, `.gemini/` or any other `.github/` file. Don't edit any of those yourself to finish an install, and never run a content commandlet (ResavePackages, FixupRedirects, Cook and the like).
- If the project's own build fails, or other plugins' binaries don't match the engine, stop and tell the user which target and which error. That isn't Aethyr's to fix.
- A user who asks you to install or set up Aethyr is asking for full tool access with reads and writes. Setup removes `AETHYR_READ_ONLY` from Aethyr's own client entries by default, so don't preserve it unless the user asks for a read-only install (`--read-only`).
- You don't need admin rights.
- Show the user the dry-run summary first and get one yes for the whole run. Don't ask again for each step it lists.
- Don't pipe anything into `iex`. Save the script, read it, then run it.

## Flow 1: "Get Aethyr from aethyr.gg" / "install Aethyr"

1. **Find the project.** Look for the `.uproject` in the current folder. If there isn't exactly one, ask the user which project. Note the folder that holds it.
2. **Ask which engine.** Ask the user: "Is this project on a stock Unreal Engine from the Epic Games Launcher, or on a source or custom-built engine?" The precompiled zip only fits a stock engine's BuildId, and the editor refuses modules built for another one. Setup checks this itself. It steers a mismatched engine to the source zip and refuses `--flavor precompiled` with `buildid_mismatch`. Asking first means you can tell the user what to expect before the dry run. On a source or custom engine, expect the source zip and a `build_editor` step. If the user isn't sure, carry on. The dry run settles it.
3. **Fetch the bootstrap and read it.** Download `https://aethyr.gg/install.ps1` and save it as `<Project>/Saved/Aethyr/install.ps1`. For example, in PowerShell:

   ```powershell
   New-Item -ItemType Directory -Force "<Project>\Saved\Aethyr" | Out-Null
   Invoke-WebRequest -UseBasicParsing https://aethyr.gg/install.ps1 -OutFile "<Project>\Saved\Aethyr\install.ps1"
   ```

   Read the file. Tell the user what it does: it downloads the release zip from `github.com/aethyrgames/aethyr-mcp-releases`, checks the SHA256, extracts it into the project's `Saved/Aethyr/setup-staging/`, and runs the bundled `AethyrMcp.exe setup`.
4. **Ask where the server and the skills go.** Ask the user two questions, each with the folder your session started in as the default, named by its path:

   - "Where should I register the Aethyr MCP server? This folder (`<session folder>`), another folder, `user` (your profile, for every project) or `project` (the Unreal project folder)?"
   - "Where should the Aethyr skills go? The same choices."

   That folder is the default because it's where your AI client looks for `.mcp.json`, `.claude/skills` and `.github/agents`. No answer, or the default, means no parameter. Otherwise pass `-McpDir <answer>` and `-SkillsDir <answer>`. Run the commands below from that folder, since setup takes its default from the folder it runs in. The entry's command is relative to its folder, so it reaches the project's exe from a folder above the project too.

   **Preview.** This downloads and stages the zip, then runs setup with `--dry-run`. It changes nothing else:

   ```powershell
   powershell -ExecutionPolicy Bypass -File "<Project>\Saved\Aethyr\install.ps1" -Project "<Project>\My.uproject" -DryRun
   ```

   The summary's `mcp_dir` and `skills_dir` say where each one goes. If the session's folder is a drive root, the profile folder itself, or inside the engine, the plugin or the project's `Saved` folder, setup uses the project folder and says so in a `session_folder_not_used` warning.

   Show the user the summary. Ask once: "Go ahead with all of this?"

   Also ask: "Install the Aethyr skills? (yes / no)". Only an explicit no skips them: add `-SetupArgs '--no-skills'`. If the user says yes, doesn't answer, gives an unclear answer, or the session runs without a human (autopilot or unattended), install them. That's setup's default, so you don't need a flag.
5. **Run it** after the yes. Same command without `-DryRun`.
6. **Act on the next steps** (below), then **verify** (below).

The script's parameters:

| Parameter | Meaning |
| --- | --- |
| `-Project <dir or .uproject>` | The project. Required, unless the current folder holds exactly one `.uproject`. |
| `-Release <tag>` | A release tag such as `v0.6.0`. Default is the latest. |
| `-Zip <path>` | Use a local release zip and skip the download. |
| `-DryRun` | Preview. Stages the zip, then runs setup with `--dry-run`. |
| `-SetupArgs '<string>'` | Extra `setup` flags as one quoted string, like `'--no-epic-mcp --deny StalePlugin'`. |
| `-McpDir <folder, user or project>` | Where Claude Code, Copilot CLI and VS Code Copilot get the `aethyr` entry. Default: the folder the script runs from. A path with spaces works here. |
| `-SkillsDir <folder, user or project>` | Where they get the skills and agent. Default: the folder the script runs from. |

`-SetupArgs` can't carry a path with a space, and it refuses `--zip` and `--project` (use `-Zip` and `-Project`).

Setup's exit code passes through: 0 when setup succeeded, 1 when it refused or failed. The bootstrap also exits 1 when it refuses on its own. An exit code of 2 means a usage error, such as a mistyped flag in `-SetupArgs`. It also shows up when the staged exe predates `setup` (older than 0.6.0), so the command wasn't recognized.

Each run stages into `Saved/Aethyr/setup-staging/<timestamp>-<pid>/`. The three newest folders are kept. A local zip passed with `-Zip` is copied into staging and the original is never touched.

## Flow 2: "Update Aethyr"

1. **Check whether Aethyr's MCP tools respond.** Call `health_check`.
2. **If they do:**
   1. Call `apply_update` with no arguments. This only previews.
   2. Tell the user what it reported and ask for a yes.
   3. After the yes, call `apply_update` with `confirm:true`. It downloads the matching zip, verifies it against `SHA256SUMS`, and swaps it in once every MCP client using the current exe has closed. A failed health check on the new exe rolls back on its own.
   4. Then follow "Next steps" below.
   A Fab build has `health_check` but no `apply_update`. It updates through Fab, not here.
3. **If they don't** (old server, the server won't start, or no tools in this session): run Flow 1. The bootstrap detects the existing install and updates it. `setup` stops this project's own Aethyr servers by pid so the files can be replaced.

`apply_update` swaps the server exe. `setup` does a fuller job: it also mirrors the whole plugin folder, refreshes skills and client configs, and sets up Epic's MCP. If the user wants those, or the update needs a new plugin build, prefer `setup`.

## What setup changes

- **The plugin folder** (`<Project>/Plugins/Aethyr`) is mirrored from the zip. Files the release doesn't contain are deleted.
- **`Plugins/Aethyr/Intermediate` is cleared**, so stale generated headers can't break the next build.
- **MCP client configs, in the session's folder for three clients and in the user's profile for the rest.** For Claude Code, Copilot CLI and VS Code Copilot, setup writes the `aethyr` entry into the `.mcp.json` of the folder chosen in step 4 (key `mcpServers`), so one entry serves all three. Its `command` is relative to that folder, `./Plugins/Aethyr/Binaries/Win64/AethyrMcp.exe` when it's the project folder, and its one argument, `--serve-installed-project`, makes the server serve the project that holds the exe. The file carries no absolute path, engine folder or user name. Setup writes no `.vscode/mcp.json`. The other clients, and these three with `--user-scope`, get their entry in the user's profile, for the clients the user has. In user scope Claude Code uses `claude mcp add --scope user` when `claude` is on PATH, and otherwise the `mcpServers` key of `~/.claude.json`. The user-scope files are Copilot CLI (`~/.copilot/mcp-config.json`), Cursor (`~/.cursor/mcp.json`), Codex (`~/.codex/config.toml`), Gemini CLI (`~/.gemini/settings.json`), Claude Desktop, Windsurf, and VS Code's user `mcp.json`. Only the `aethyr` key changes. Other servers and settings stay. A config that isn't valid JSON is refused and never overwritten. A user file keeps a `.bak`, and the project file gets none. A new user-scope entry doesn't pin `AETHYR_PROJECT`. One entry serves every project: it follows whichever project the client is opened in. With no `AETHYR_PROJECT` (and no `AETHYR_PLUGIN_DIR`) the server looks for a `.uproject` in its working directory and the folders above it first, and uses that project and its engine. `health_check` and `doctor` report which source won as `project_source`: `env` (`AETHYR_PROJECT`), `installed` (a project entry's `--serve-installed-project`, the project that holds the exe), `cwd` (the working directory), `cwd_child` (the only `.uproject` one level below it, used only when it has Aethyr installed and no `.uproject` is in the working directory or above it) or `exe` (command-line subcommands, and a pinned `AETHYR_PLUGIN_DIR`). A working-directory project with no `Plugins/Aethyr` is still used, and `health_check` warns "This project doesn't have Aethyr installed. Run setup for it." If there is no `.uproject` there and nothing is pinned, the server still starts and lists its tools, but puts "no Unreal project in <folder>. Open your AI client in the project folder, or set AETHYR_PROJECT." in its initialize instructions and answers every tool call with it (`health_check` included, which reports `project_source: none`) It never falls back to the project that owns the exe, because Aethyr's tools run without a prompt and an agent opened in an unrelated repo could otherwise write that project's assets. (Command-line subcommands like `doctor` still use the exe's project.) `health_check` and `doctor` also warn "this project has Aethyr X, the server is Y. Run setup in this project." when the project's `Plugins/Aethyr` is a different version than the running server. Each project gets its own hub, keyed by the resolved project. Terminal clients (Claude Code, Copilot CLI, Gemini CLI, Codex CLI) start the server in the folder you launched them from. VS Code's MCP configuration reference lists a `cwd` field for stdio servers that defaults to the workspace folder, but it doesn't say what a user-scope entry with no workspace of its own gets, and Cursor doesn't document where it starts servers. So setup pins `AETHYR_PROJECT` to the current project in a new Cursor entry and in a VS Code user-scope entry. That entry serves that one project. Setup run in another project leaves a pin to a different project alone and reports it, and `setup --clients vscode` (or `--clients cursor`) there re-pins it. Claude Desktop and Windsurf don't document it either, so pin `AETHYR_PROJECT` in those entries yourself. A pinned `AETHYR_ENGINE_DIR` applies to every project, so setup writes it only when the server can't find the engine on its own. An existing pin to this project stays, and a pin to another project is left alone and reported.
- **Full access.** Setup removes `AETHYR_READ_ONLY` (reported as "writes enabled (was read-only)") and any env that narrows Aethyr's tools (`AETHYR_TOOLS`, `AETHYR_TOOLS_EXCLUDE`, `AETHYR_TOOL_ALLOW`, `AETHYR_TOOL_BLOCK`) from Aethyr's client entries. `AETHYR_PLUGIN_DENYLIST` stays, since it's crash protection and not access. Claude Code gets `"mcp__aethyr"` added to `permissions.allow` in `~/.claude/settings.json` (a JSON merge with a `.bak`, touching only that key), Gemini CLI entries get `"trust": true`, and Copilot CLI entries carry `"tools": ["*"]`, which lists every Aethyr tool as enabled but isn't confirmed to skip its approval prompts. The other clients have no documented per-server approval setting, so setup leaves their prompts alone and says so. `--read-only` keeps or sets `AETHYR_READ_ONLY=1` and grants none of this.
- **Skills, agents, and guidance.** Setup installs the `aethyr-*` skills, the read-only `aethyr-bp-audit` agent and a short guidance section for the AI clients you use: the ones named with `--clients`, otherwise the ones it detects. Claude Code, Copilot CLI and VS Code Copilot all read `.claude/skills` in the folder they start in, so their skills go to `.claude/skills/aethyr-*` in the folder chosen in step 4. The agent goes to `.claude/agents` there for Claude Code and `.github/agents` for Copilot CLI. In user scope (Codex, Gemini CLI, Cursor, Windsurf, and the three clients above with `--user-scope`) skills go to `~/.agents/skills`, and to `~/.claude/skills` for Claude Code. The user-scope agent goes to `~/.claude/agents`, `~/.copilot/agents` and `~/.gemini/agents`. Setup adds a read-only `tools` line to the agent copies for Claude Code, Copilot CLI and Gemini CLI, each in that client's own tool names. Copilot CLI gets `["aethyr/*", "read", "search"]`, and Gemini CLI gets `mcp_aethyr_*`, `read_file`, `grep_search`, `glob` and `list_directory`. Codex has no agent, since it wants a different format. The guidance section (between `aethyr:start` and `aethyr:end`) is merged into `~/.copilot/copilot-instructions.md`, `~/.codex/AGENTS.md` and `~/.gemini/GEMINI.md`, appended when the file has no markers. Each folder Aethyr writes keeps an `aethyr-managed-assets.json` list, so a later run removes only what Aethyr put there. It also records a content hash per managed skill and agent. A copy you changed is left alone and reported as `user_modified`, and an unreadable copy is reported as `unreadable`. Setup creates `~/.agents/skills` when a client that reads it is selected, but never creates a client's own folder such as `~/.copilot`. `--no-skills` skips the skills and the agent, and `--no-guidance` skips the guidance section. Setup writes no project `AGENTS.md` or `.github/copilot-instructions.md`, so don't add them. Skills, agents, guidance or client entries in the project that setup doesn't manage are left alone. Setup lists them as `project_guidance_leftovers`, and the user can delete them.
- **Epic MCP is set up, with no project edit.** Aethyr's editor module switches on `ModelContextProtocol` and every Epic toolset whose own plugins are already on, once the editor has started, then starts Epic's server. When Epic's binaries are present or will be built, the step reports `active_via_plugin_dependency` (a C++ project, or a source install after its `build_editor` step) or `active_via_runtime_mount` (a Blueprint-only project using the precompiled zip), writes nothing, and adds a `restart_editor` next step. When the binaries are missing or stale, it reports `needs_launcher`, writes `Saved/Aethyr/Launch-Editor.bat` and adds a `launch_editor` next step. `--no-epic-mcp` skips the step, and `--epic-mcp=launch` forces the launcher (see "Start the editor with Epic's MCP on" below).
- **Running servers.** This project's Aethyr processes are stopped by pid so the exe can be replaced. `--no-stop-servers` makes setup refuse instead.
- **Perforce.** Read-only files that setup needs to replace are made writable. They are not checked out and Perforce is not touched. The user reconciles them in P4V afterward. A file another workspace has opened, for example as an exclusive add, can't be written. Setup then stops with `locked_files` (see "When setup refuses").
- **Engine floor.** Setup lists non-fatal heads-ups in a top-level `warnings` array, each `{code, message}`, in a dry run too. `engine_below_floor` means the engine is older than 5.8, which Aethyr can't compile against. Setup still goes ahead, and `doctor` reports the same engine as an error. Tell the user. The word `warnings` has other shapes elsewhere: `doctor.warnings` in setup's output is a count, the `warnings` on the `skills` and `denylist` steps and in `launch-editor` are arrays of strings, and only the top-level setup array holds `{code, message}` objects. Check whether a value is a number, an array of strings or an array of objects before you read `code` or `message`.

## Next steps

Setup ends with a `next_steps` list. Do these in order, and tell the user about the ones that need them:

1. `build_editor`: run the command setup gives, once the user agrees. It shows up for a source install, a custom engine, or a project with C++ modules. It builds the whole editor target, `Build.bat <EditorTarget> Win64 <Config> -Project="<uproject>"`, which compiles both `AethyrEditor` and `AethyrRuntime` and writes the manifest the editor needs. A build of one module leaves the headless editor unable to load the plugin, and the failure reads like a BuildId mismatch. On a source engine, this build can rewrite engine and third-party `.modules` manifests. `-NoEngineChanges` is an optional guard that makes the build fail instead of changing an existing engine file. It doesn't avoid the rewrite. If it fails because of the project's own source, another plugin, or other plugins' binaries built for a different engine build, stop and tell the user. Don't edit project source, other plugins or engine files to get past it. When `project_build_check.state` is `mismatch`, the project's existing build doesn't match the engine, so this step rebuilds the whole project, not only Aethyr. Say so and get a yes first. A plugin-only build (`RunUAT BuildPlugin`) won't get Aethyr working there, because its headless editor loads the project's own modules too.
2. `restart_clients`: close and reopen every AI client so it launches the new server and picks up the new skills.
3. `restart_editor`: ask the user to restart the Unreal Editor so it loads the plugins and Epic's MCP server.
   When Epic's plugin binaries are missing or stale for the engine you get `launch_editor` instead: the editor starts through `Saved/Aethyr/Launch-Editor.bat`. Its `why` field says what's wrong with the binaries.
   Never start, restart or close an editor yourself without the user's yes. A bridge that isn't reachable is not permission to start one, and Aethyr's own read tools don't need it.
4. `review_project_guidance`: only when `project_guidance_leftovers` is not empty. The project holds skills, agents, guidance or client entries that setup doesn't manage. Setup lists them and leaves them alone. Show the user the list and let them decide what to keep.
5. `reconcile_scc`: Perforce users reconcile the files setup made writable.

## Verify

Once the client has restarted, call `health_check`. It should report the new `current_version` and no errors. Read its `current` object first (`healthy`, `state`, `summary`, `warnings` as an array of strings, `notes`). What happened earlier in the session, such as a daemon start that has since recovered, sits in `history`. If you can't reach the tools yet, run `<Project>/Plugins/Aethyr/Binaries/Win64/AethyrMcp.exe doctor`. It prints findings and writes nothing.

That proves the install. Then prove it works with one real read, such as `find_asset` and then `read_blueprint` on the asset the user asked about, and report the two results separately. Don't call setup tested until that read comes back. With no editor open, the first call starts Aethyr's headless editor (`UnrealEditor-Cmd.exe`, no window) in the background, which exits after 120 seconds idle. Tell the user before that first call.

## Flags

These are `AethyrMcp.exe setup` flags. Pass them through the bootstrap with `-SetupArgs`.

| Flag | What it does |
| --- | --- |
| `--project <dir or .uproject>` | The project to set up. The bootstrap sets this for you. |
| `--zip <path>` | Install from this release zip and don't download. Setup uses it only when its flavor fits the engine. Otherwise it downloads and verifies the matching flavor of the same version and says so. The summary's `flavor` shows what was installed. |
| `--flavor auto\|precompiled\|source` | `auto` picks precompiled when `<Engine>/Engine/Build/InstalledBuild.txt` exists, then checks the zip's BuildId against the engine and steers to the source zip on a mismatch. `--flavor precompiled` on a mismatched engine stops with `buildid_mismatch`. |
| `--release <tag>` | Release to install. Default is the latest. |
| `--clients auto\|none\|<id>,...` | Which AI clients to set up: the MCP entry and the skills and agent (in the project for Claude Code, Copilot CLI and VS Code Copilot, otherwise in the client's user-scope folders), plus the guidance (always user scope). `auto` means every client with an existing user config file or a detected CLI, app or folder. |
| `--mcp-dir <folder>\|user\|project` | Where Claude Code, Copilot CLI and VS Code Copilot get the `aethyr` entry: that folder's `.mcp.json`, their user config, or the project's. Default: the folder setup runs in. The bootstrap's `-McpDir` passes it. |
| `--skills-dir <folder>\|user\|project` | Where they get the skills and agent. Default: the folder setup runs in. The bootstrap's `-SkillsDir` passes it. |
| `--user-scope` | The same as `--mcp-dir user --skills-dir user`. |
| `--no-ask` | Don't ask where they go. Setup asks only when a person runs it in a terminal with neither flag, and the bootstrap's `--json` run never asks. |
| `--read-only` | Opt in to a read-only install. Keeps or sets `AETHYR_READ_ONLY=1` in Aethyr's client entries and grants no tool permissions. Without it, setup gives full access. |
| `--epic-mcp[=on\|launch\|off]` | How Epic's MCP gets set up. `on` is the default, and a bare `--epic-mcp` means `on`. It leaves Epic's MCP to `Aethyr.uplugin`'s optional dependency and the editor module's mount, and writes `Saved/Aethyr/Launch-Editor.bat` only when Epic's binaries are missing or stale. `launch` always writes that script and adds a `launch_editor` next step. `off` skips the step. The last of the `--epic-mcp` and `--no-epic-mcp` flags wins. |
| `--no-epic-mcp` | Same as `--epic-mcp=off`. |
| `--private-epic-build` | Only with `--epic-mcp=launch`. The launcher builds private copies of Epic's plugins under `Saved/Aethyr/EpicMcp` and loads those, so a source engine's own plugin folders are never written to. |
| `--epic-toolsets core\|all\|none\|<Name>,...` | Which Epic toolset plugins the launcher enables. Default `core`, which is `EditorToolset`. |
| `--deny <Plugin>,...` | Append to the plugin denylist in `Config/DefaultAethyr.ini` (below). It is the only flag that makes setup write into `Config/`. |
| `--no-skills` | Skip the skills and the agent. Only pass it when the user explicitly says no. |
| `--no-guidance` | Skip the guidance section in the clients' global instruction files. |
| `--no-stop-servers` | Refuse instead of stopping this project's Aethyr processes. |
| `--dry-run` | Report every step as `dry_run`. No download, no write, no process stop. |
| `--json` | Print only the summary JSON on stdout. The bootstrap always sets this. |

## Start the editor with Epic's MCP on

You rarely need this. Epic's MCP comes up on a normal editor launch. Setup never edits the `.uproject` or the config files. Where Epic's plugin binaries are missing or stale for the engine, or when you pass `--epic-mcp=launch`, Epic's `ModelContextProtocol` plugin and its server are switched on for one editor session through command line arguments. Setup writes `<Project>/Saved/Aethyr/Launch-Editor.bat`, which runs the launcher. You can run it yourself too:

```
<Project>/Plugins/Aethyr/Binaries/Win64/AethyrMcp.exe launch-editor --project <Project> [--epic-toolsets core|all|none|<Name>,...] [--no-epic-mcp] [--build] [--private-epic-build] [--dry-run] [-- <extra editor args>]
```

It starts `UnrealEditor.exe` detached, so the command returns right away. Everything after a bare `--` goes to the editor, for example `-RenderOffScreen -unattended -nosplash`. `--dry-run` prints the command and starts nothing. It prints JSON with `ok`, `pid`, `command`, `engine` and `mcp_binaries`.

Before it starts the editor it checks that Epic's plugin binaries exist and were built for this engine, by comparing the `BuildId` in each plugin's `UnrealEditor.modules` with the engine's. `mcp_binaries` is `present`, `built_now`, `missing`, `stale` or `not_checked`.

- **Installed engine (Launcher build).** It ships the binaries, so launch arguments are enough. If they are missing or stale the launcher refuses and says why.
- **Source engine.** The launcher refuses with the exact build command, the project's editor target plus `-BuildPlugin=ModelContextProtocol+<toolsets>`. The target is the class in `Source/*.Target.cs` that sets `Type = TargetType.Editor`, named without its `Target` suffix, whatever the project is called. A project with none builds `UnrealEditor` with `-Project=`. `--build` runs it. That writes build output into the engine's plugin folders. Setup adds the same argument to its `build_editor` command on a source engine.
- **Source engine, plugin folders left clean (`--private-epic-build`).** The launcher copies Epic's plugins (source only) to a private folder and raises each copy's `Version` above the engine's so it wins. It also copies any dependency the engine hasn't built, such as `ToolsetRegistry`, so `BuildPlugin` doesn't compile it into the engine's plugin folders. It builds each copy with `RunUAT BuildPlugin`, dependencies first, and launches with `-PLUGIN=` pointing at the builds. The first build takes about 3 minutes per plugin. Later launches reuse it until the engine's BuildId changes. By default the copies live in `<Project>/Saved/Aethyr/EpicMcp`. BuildPlugin makes very long paths and Unreal Build Tool refuses anything over 260 characters, so a deep project path moves the build to `%LOCALAPPDATA%\AeMcp` on its own, shared by every project on that engine. `AETHYR_EPIC_PRIVATE_DIR` sets the folder yourself, and a folder inside the engine is refused. Nothing under `Engine/Plugins` is written. `RunUAT` still keeps its own logs under `Engine/Programs/AutomationTool/Saved`. After launching it waits up to a minute for the editor's log to say which copy it mounted.

`Launch-Editor.bat` uses paths relative to itself, so non-ASCII project paths are fine, and everything typed after its name goes to the editor. The editor module also starts Epic's server on its own when the module is loaded and nothing has. `AETHYR_EPIC_AUTOSTART=0` in the editor's environment turns that off.

`doctor` and `health_check` report the same check as `epic_mcp_binaries` (`present`, `missing`, `stale`, or `private_present` when a current private build exists).

## Plugin denylist

Some projects enable a plugin the headless editor can't load, such as a marketplace plugin built for another engine. Aethyr can leave named plugins out of its headless launch. The list lives in either place, and the server uses both:

- the `AETHYR_PLUGIN_DENYLIST` environment variable
- `Config/DefaultAethyr.ini` in the project:

  ```ini
  [Aethyr]
  PluginDenylist=StalePlugin,SomeOtherPlugin
  ```

Names are comma-separated and case-insensitive. Plugins that depend on a listed one are added automatically. It applies to the headless launch only and never edits the `.uproject`. `doctor` and `health_check` say whether each entry came from `env` or `ini`. `--deny` writes the ini for you.

## When setup refuses

Setup stops with a `refused.code` instead of guessing. Report the message to the user.

| Code | What to do |
| --- | --- |
| `fab_install` | Aethyr came from Fab. Setup refuses when the engine has a Fab copy under `Engine/Plugins/Marketplace` or the project's copy is a Fab package. **Update through Fab** (the Epic Games Launcher), because a GitHub zip would replace the binaries Fab ships. |
| `project_not_found` | Check the path. Pass the `.uproject` or its folder. |
| `engine_not_found` | Setup couldn't find the engine. Open the project once in the editor, or set `AETHYR_ENGINE_DIR` to the engine root. |
| `editor_running` | Ask the user to close the Unreal Editor for this project, then run it again. |
| `aethyr_source_checkout` | The folder is the maintainers' source repo. Setup won't overwrite it. |
| `download_failed` | Check the network, or download the zip by hand and use `-Zip`. Put the release's `SHA256SUMS` beside the zip so it gets verified. Without it the bootstrap warns that verification was skipped. |
| `checksum_mismatch` | The zip doesn't match `SHA256SUMS`. Don't use it. Download again. |
| `buildid_mismatch` | You asked for `--flavor precompiled`, and the zip's modules were built for another engine build than the user's. Nothing was written. Run setup with `--flavor source`, or leave `--flavor` off so setup picks the zip that fits. |
| `locked_files` | Something holds files in the plugin folder open, or a file is opened in another Perforce workspace (for example an exclusive add). Setup can only see that the write failed, because it never runs `p4`. Close the holder and retry. For Perforce, ask the owner to submit or revert the file, or run the `p4 opened -a "Plugins/Aethyr/..."` command setup prints, from the project folder, to see who has it. If setup refused in the preflight, the plugin folder was not changed. If the message says the folder is partial, it mixes files from two releases until the named files are fixed and setup runs again. |
| `servers_running` | Most often this is `--no-stop-servers` with Aethyr processes still running for the project. Close them, or drop the flag. It also fires when setup can't read a process's command line or can't stop a pid. The message names the pid, so stop it yourself and run setup again. |
| `internal_error` | Setup hit an unexpected error. The message says where. Run with `-DryRun` to see how far it gets, then report it. |

The bootstrap itself also refuses when it can't find the project or the checksum doesn't match, and it stops before it changes anything.

## Editor configuration and BuildId mismatches

Aethyr starts the headless editor in `Development`, `DebugGame` or `Debug`. Leave `AETHYR_EDITOR_CONFIG` out of the client entry. With it unset, Aethyr reads the project's manifests (`UnrealEditor.modules`, `UnrealEditor-Win64-DebugGame.modules`, `UnrealEditor-Win64-Debug.modules`) and picks the first configuration whose BuildId matches the engine and whose Aethyr module is built, preferring Development. A project built only in DebugGame needs no setting. `launch-editor` and the `build_editor` step use the same choice, so a DebugGame project gets the DebugGame editor and a DebugGame build command. `doctor`, `config` and `health_check` (`editor_config`) show the configuration, whether it came from `env`, `auto` or `default`, and the manifest and BuildIds compared. Other configurations are listed as inactive, and only the active one's mismatch is an error.

If a launch fails with out-of-date modules or a BuildId mismatch, work down this order and stop at the first step that explains it:

1. Read the `editor configuration` line of `doctor`.
2. If another built configuration matches, unset `AETHYR_EDITOR_CONFIG` or set it to that one.
3. If `doctor` says the engine wasn't found, or names another installed engine that matches, set `AETHYR_ENGINE_DIR`.
4. Only then rebuild the editor target in the active configuration. `doctor` prints the command with the real target name.

## Manual fallback

If you can't run PowerShell scripts, download `Aethyr-plugin-precompiled.zip` and `SHA256SUMS` from the latest release, check the hash, extract the zip, and run `Aethyr\Binaries\Win64\AethyrMcp.exe setup --project <Project> --zip <path to the zip>`. The manual install steps are at <https://aethyr.gg/download/>.

The bootstrap needs a release that has the `setup` command. It says "setup subcommand not found" if you point `-Release` at one without it.
