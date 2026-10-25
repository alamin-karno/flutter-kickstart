# How Flutter Kickstart Works

> A plain-language explanation of what happens inside Flutter Kickstart when
> it creates an app. How to *use* it is in the [README](../README.md) and on
> the [docs site](https://alamin-karno.github.io/flutter-kickstart/). This page
> explains how it works inside.

---

## Contents

1. [The short answer](#1-the-short-answer)
2. [Think of a form letter](#2-think-of-a-form-letter)
3. [Where everything lives](#3-where-everything-lives)
4. [What a template file looks like](#4-what-a-template-file-looks-like)
5. [The four tricks that make fixed files produce different apps](#5-the-four-tricks-that-make-fixed-files-produce-different-apps)
6. [What happens when you run `fks create`](#6-what-happens-when-you-run-fks-create)
7. [How the AI files (AGENTS.md and skills) are made](#7-how-the-ai-files-agentsmd-and-skills-are-made)
8. [Adding a feature later](#8-adding-a-feature-later)
9. [Fixed or dynamic? The full table](#9-fixed-or-dynamic-the-full-table)
10. [How the skills reach your AI tools (installation)](#10-how-the-skills-reach-your-ai-tools-installation)
11. [For reviewers: design choices and known limits](#11-for-reviewers-design-choices-and-known-limits)

---

## 1. The short answer

- **No code is written by AI.** Every file in the new app comes from a
  ready-made **template file** stored in this repository.
- **The template files are fixed.** They are plain text files that a person
  wrote by hand and keeps in `skills/flutter-kickstart/templates/`.
- **The output is dynamic.** A Python script reads your answers (app name,
  Bloc or Riverpod, which router, and so on), **picks** the right template
  files, **fills in the blanks** in them, and writes them into your new app.
- **The AI agent only asks the questions.** When you use Claude, Cursor or
  another agent, it asks the setup questions and then runs the same Python
  script you would run from the terminal.

So: **same answers → exactly the same app, every time, for everyone.**

---

## 2. Think of a form letter

Imagine a letter template:

```text
Dear {{name}},
Your order {{order_id}} has shipped.
```

You write it once. To send it to 100 people, you only change the blanks.
Flutter Kickstart works the same way, just with ~120 template files
instead of one letter:

```mermaid
flowchart LR
    A["Your answers<br/>name: Acme Wallet<br/>state: bloc<br/>router: go_router"] --> S
    T[("Template files<br/>(fixed, hand-written)")] --> S
    S["Python script<br/>1. pick the right files<br/>2. fill in the blanks<br/>3. write them out"] --> APP["Your new Flutter app"]
```

---

## 3. Where everything lives

```text
flutter-kickstart/
├── bin/flutter-kickstart              ← the `fks` command (asks you questions)
└── skills/
    ├── flutter-kickstart/
    │   ├── SKILL.md                   ← instructions for AI agents ("ask these questions, then run scaffold.py")
    │   ├── scripts/
    │   │   ├── scaffold.py            ← creates a whole new app (the main script)
    │   │   ├── add_feature.py         ← adds one feature (e.g. "orders")
    │   │   ├── setup_ai.py            ← writes AGENTS.md, skills, rules into the app
    │   │   └── _common.py             ← the "fill in the blanks" engine, used by all three
    │   └── templates/                 ← ALL the fixed template files
    │       ├── lib/                   ← app code: core/, app/, bootstrap, main
    │       ├── test/                  ← tests for that code
    │       ├── feature/               ← one feature's files (used for every new feature)
    │       ├── ai/                    ← AGENTS.md, CLAUDE.md, skills, Cursor/Windsurf rules
    │       ├── ci/                    ← GitHub Actions + Fastlane (only if you choose CI)
    │       └── project/               ← quality_gate.sh, Figma token map, asset folders
    └── flutter-figma-to-flutter/      ← a second skill, copied into every app
```

Only standard Python 3 is needed. Nothing to `pip install`.

---

## 4. What a template file looks like

A template is a normal Dart (or Markdown, or YAML) file with:

- `.tmpl` added to the end of its name, and
- `{{blanks}}` where something must change.

**Real example** — the entity template
`templates/feature/common/lib/features/__feature__/domain/entities/__entity__.dart.tmpl`:

```dart
/// {{Entity}} as the app sees it. Plain Dart: no JSON, no Flutter.
@immutable
class {{Entity}} {
  const {{Entity}}({required this.id, required this.title});

  final String id;
  final String title;
}
```

When you add a feature called `orders`, the script works out
`Entity = Order` and writes `lib/features/orders/domain/entities/order.dart`:

```dart
/// Order as the app sees it. Plain Dart: no JSON, no Flutter.
@immutable
class Order {
  const Order({required this.id, required this.title});

  final String id;
  final String title;
}
```

That is the whole idea. The template text never changes; only the blanks and
the file name do.

---

## 5. The four tricks that make fixed files produce different apps

All of this lives in two functions in `scripts/_common.py`:
`render()` (fills blanks) and `render_tree()` (copies a whole template folder).

### Trick 1 — Blanks: `{{key}}`

The script builds a dictionary of values from your answers, for example:

| Blank | Example value |
| --- | --- |
| `{{package}}` | `acme_wallet` |
| `{{app_name}}` | `Acme Wallet` |
| `{{Entity}}` / `{{entity}}` | `Order` / `order` |
| `{{flutter}}` | `flutter` (or `fvm flutter` if the project uses FVM) |

Every `{{key}}` in a template is replaced with its value. If a key is **not**
in the dictionary, it is left untouched on purpose — that is how GitHub
Actions expressions like `${{ secrets.TOKEN }}` survive.

### Trick 2 — Choosing between versions of the same file

Some files must be completely different for Bloc vs Riverpod, or for each
router. Instead of putting `if` statements inside one template, there is
**one template per choice**, with the choice in the file name:

```text
templates/lib/core/routing/
├── app_router.go_router.dart.tmpl
├── app_router.auto_route.dart.tmpl
└── app_router.navigator.dart.tmpl
```

If you chose `go_router`, only the first file is used, and the `.go_router`
part is removed from the name. You get one `lib/core/routing/app_router.dart`.
The other two are skipped.

```mermaid
flowchart LR
    F["app_router.go_router.dart.tmpl"] --> Q{"Did the user<br/>pick go_router?"}
    Q -->|no| SKIP(["skip this file"])
    Q -->|yes| N1["remove '.go_router'<br/>→ app_router.dart.tmpl"]
    N1 --> N2["remove '.tmpl'<br/>→ app_router.dart"]
    N2 --> N3["fill in the {{blanks}}"]
    N3 --> OUT["lib/core/routing/app_router.dart"]
```

The choice words that work this way are: `bloc`, `riverpod`, `viva`, `dio`,
`go_router`, `auto_route`, `navigator`.

More examples:

| Template | Used when |
| --- | --- |
| `bootstrap.bloc.dart.tmpl` / `bootstrap.riverpod.dart.tmpl` | your state choice |
| `core/di/injector.bloc.dart.tmpl` | Bloc only (Riverpod uses `providers.riverpod.dart.tmpl`) |
| `core/network/dio_api_client.dio.dart.tmpl` | network = dio |
| `core/network/viva_api_client.viva.dart.tmpl` | network = viva |
| `core/network/app_api_client.dart.tmpl` | always (no choice word in the name) |

### Trick 3 — Blanks in folder and file names: `__name__`

Folder and file names can't contain `{{ }}`, so they use double underscores:

```text
templates/feature/common/lib/features/__feature__/domain/entities/__entity__.dart.tmpl
                                     ↓                              ↓
             lib/features/orders/domain/entities/order.dart
```

### Trick 4 — Adding lines to files that already exist (markers)

Some files are shared by every feature, like the router. When a new feature
is added, the script can't overwrite the router — it has to **add** a line.
So the router template contains special comments called **markers**:

```dart
import 'package:acme_wallet/features/orders/orders.dart';   // ← added by the script
// scaffold:imports

abstract final class AppRoutes {
  static const orders = '/orders';                            // ← added by the script
  // scaffold:route-paths
}
...
    GoRoute(path: AppRoutes.orders, ...),                     // ← added by the script
    // scaffold:routes
```

The script finds `// scaffold:routes` and puts the new line just **above**
it. If the line is already there, it does nothing, so running it twice is safe.

| Marker | In file | What gets added |
| --- | --- | --- |
| `scaffold:imports` | `app_router.dart` | import of the feature |
| `scaffold:route-paths` | `app_router.dart` | the `AppRoutes.xxx` constant |
| `scaffold:routes` | `app_router.dart` | the route entry |
| `scaffold:model-imports` | `register_module.dart` / `providers.dart` | import of the model |
| `scaffold:parsers` | same | the JSON parser registration |

> These few inserted lines are the **only** code written from inside Python
> (for example `route_entry()` in `_common.py` builds the `GoRoute(...)`
> line). Everything else comes from template files.

---

## 6. What happens when you run `fks create`

There are two ways to start, and both end up running the **same command**:

- **Terminal:** `fks create` asks the questions, then runs
  `scaffold.py --name … --state … --router …`
- **AI agent:** you say *"Create a Flutter app called Acme Wallet"*. The agent
  loads `SKILL.md`, which tells it which questions to ask, in what order, and
  to run `scaffold.py` instead of writing code itself.

Then `scaffold.py` does these steps in order. If any step fails, it stops.

| # | Step | What it does in plain words |
| --- | --- | --- |
| 0 | Check answers | Validate the name, org, locales; fill in defaults. |
| 1 | Create the base app | Runs `very_good create flutter_app`. This gives a normal Flutter project with dev/staging/prod flavors already set up for Android and iOS. **This part is not from our templates.** |
| 2 | Clean the base | Deletes the counter demo; fixes a Kotlin Gradle version. |
| 3 | Write the core code + tests | `render_tree(templates/lib)` and `render_tree(templates/test)` with your choices (tricks 1–3). |
| 4 | Write one `main_<flavor>.dart` per flavor | Uses `main_flavor.dart.tmpl` once per flavor, each time with that flavor's name and API URL. |
| 5 | Languages | One `.arb` file per extra language (English text as a start). |
| 6 | Home screen | Writes the home feature and registers its route (trick 4). |
| 7 | Project files + CI | `quality_gate.sh`, Figma token map, and GitHub Actions + Fastlane if you said yes to CI. |
| 8 | Assets | Adds `assets/images` and `assets/icons` to `pubspec.yaml`. |
| 9 | Packages | `flutter pub add …` for the packages your choices need. |
| 10 | Starter features | Runs `add_feature` for each feature you listed (see section 8). |
| 11 | AI files | Runs `setup_ai` (see section 7). |
| 12 | Code generation | `gen-l10n`, `build_runner`, `dart fix`, `dart format`. |
| 13 | Verify | `flutter analyze` and `flutter test --coverage`, and checks coverage is above the minimum. Only if all pass does it print "done" and a summary. |

**How your answers change the result:**

| Answer | What changes |
| --- | --- |
| State: `bloc` / `riverpod` | Which DI, bootstrap, feature presentation (Cubit vs `@riverpod` controller) and test files are picked; which packages are added; which state skill the AI gets. |
| Network: `viva` / `dio` | Only the API client in `lib/core/network/`. Features never see the difference. |
| Router: `go_router` / `auto_route` / `navigator` | `app_router.dart`, route lines, `@RoutePage()` on screens, navigation skill. |
| Crash: `none` / `sentry` / `crashlytics` | Which crash reporter is kept and its packages. |
| CI: `github` / `none` | Whether workflows, Fastlane and the deployment skill are written. |
| Locales, features, agents, coverage floor | Extra `.arb` files, extra features, which AI tool files are written, the coverage minimum. |

---

## 7. How the AI files (AGENTS.md and skills) are made

This is done by `scripts/setup_ai.py`. **It uses exactly the same "fill in
the blanks" engine as the code.** The skills are not written by AI either —
they are template files in `templates/ai/`.

### 7.1 The template files

```text
templates/ai/
├── AGENTS.md.tmpl                         ← main rules for every AI tool
├── CLAUDE.md.tmpl                         ← just "@AGENTS.md" + 2 Claude tips
├── GEMINI.md.tmpl                         ← just "@AGENTS.md"
├── rules/
│   ├── cursor.mdc.tmpl
│   ├── windsurf.md.tmpl
│   └── copilot-instructions.md.tmpl
├── agents/                                ← Claude Code reviewer subagents
│   ├── architecture-reviewer.md
│   └── test-reviewer.md
└── skills/                                ← one folder per skill, each with a SKILL.md
    ├── flutter-feature-architecture/
    ├── flutter-error-handling/
    ├── flutter-theming/
    ├── flutter-assets/
    ├── flutter-testing/
    ├── flutter-architecture-review/
    ├── flutter-test-review/
    ├── flutter-deployment/                ← only if CI = github
    ├── flutter-state-management-bloc/     ┐ only ONE of these two
    ├── flutter-state-management-riverpod/ ┘
    ├── flutter-navigation-go_router/      ┐
    ├── flutter-navigation-auto_route/     ├ only ONE of these three
    └── flutter-navigation-navigator/      ┘
```

### 7.2 Is a skill fixed or dynamic?

**Both — it depends on the part:**

- **Most of a skill's text is fixed.** The rules, the "Wrong / Right" code
  examples, the checklists — these are written by hand in the template and
  come out exactly the same in every app.
- **A few blanks are filled per app.** For example the skill's description
  says `Navigation conventions for {{app_name}}`, which becomes
  `Navigation conventions for Acme Wallet`.
- **Which skills you get depends on your answers.** You only get the
  state-management skill and navigation skill for the stack you chose.

Example — the start of `templates/ai/skills/flutter-navigation-go_router/SKILL.md`:

```markdown
---
name: flutter-navigation
description: Navigation conventions for {{app_name}}: go_router only, path
  constants in AppRoutes, redirects for guards. ...
---

# Navigation (go_router)

// Wrong
Navigator.push(context, MaterialPageRoute(builder: (_) => const OrdersScreen()));

// Right
context.push(AppRoutes.orders);
```

Only `{{app_name}}` changes. The rest is fixed text.

### 7.3 How the skills are picked

`setup_ai.install_skills()` loops over every folder in `templates/ai/skills/`:

```mermaid
flowchart TD
    START(["For each folder in templates/ai/skills/"]) --> Q1{"Is it flutter-deployment<br/>and CI = none?"}
    Q1 -->|yes| SKIP(["skip"])
    Q1 -->|no| Q2{"Is it a 'choice' skill?<br/>flutter-state-management-*<br/>flutter-navigation-*"}
    Q2 -->|no| FILL
    Q2 -->|yes| Q3{"Does the ending match<br/>your choice?<br/>e.g. -go_router"}
    Q3 -->|no| SKIP
    Q3 -->|yes| REN["Remove the ending from the name<br/>flutter-navigation-go_router<br/>→ flutter-navigation"]
    REN --> FILL["Fill in the {{blanks}}<br/>write to .agents/skills/&lt;name&gt;/"]
    FILL --> END(["Then copy flutter-figma-to-flutter too"])
```

So in a Bloc + go_router app, the AI sees **one** skill called
`flutter-state-management` (with Bloc rules) and **one** called
`flutter-navigation` (with go_router rules). It never sees the Riverpod or
auto_route versions, so it can't mix them up.

### 7.4 What the blanks in AGENTS.md and skills become

`setup_ai.build_values()` builds one dictionary from your answers. Some
values are short words; some are whole sentences that were written by hand
in `setup_ai.py`, one version per choice:

| Blank | Bloc + go_router app | Riverpod + auto_route app |
| --- | --- | --- |
| `{{app_name}}` | Acme Wallet | Acme Wallet |
| `{{state_label}}` | Bloc / Cubit (flutter_bloc, get_it + injectable) | Riverpod (flutter_riverpod + riverpod_generator) |
| `{{state_rule}}` | "State lives in Cubits with sealed states…" | "State lives in `@riverpod` controllers…" |
| `{{flutter}}` | `flutter` (or `fvm flutter`) | same |
| `{{deployment_skill_row}}` | a table row for the deployment skill | empty when CI = none |

The **same dictionary** fills `AGENTS.md`, every skill, the Cursor/Windsurf/
Copilot rules and the reviewer subagents. That is why they never contradict
each other.

Example — the top of `AGENTS.md.tmpl`:

```markdown
# {{app_name}}
Flutter app, package `{{package}}`.
State management: **{{state_label}}**. Network: **{{network_label}}**.
```

becomes:

```markdown
# Acme Wallet
Flutter app, package `acme_wallet`.
State management: **Bloc / Cubit (flutter_bloc, get_it + injectable)**. Network: **plain Dio**.
```

### 7.5 One set of rules, shared by every AI tool

Different AI tools look for instructions in different places. Instead of
writing the rules seven times, there is **one real copy** and the rest point
to it:

```mermaid
flowchart TB
    subgraph REAL["The real files"]
        AGM["AGENTS.md"]
        SKD[".agents/skills/"]
    end
    CL["CLAUDE.md<br/>(contains @AGENTS.md)"] --> AGM
    GE["GEMINI.md<br/>(contains @AGENTS.md)"] --> AGM
    CU[".cursor/rules/…mdc"] --> AGM
    WS[".windsurf/rules/…md"] --> AGM
    CP[".github/copilot-instructions.md"] --> AGM
    L1[".claude/skills"] -. "shortcut (symlink)" .-> SKD
    L2[".cursor/skills"] -. "shortcut (symlink)" .-> SKD
    L3[".windsurf/skills"] -. "shortcut (symlink)" .-> SKD
```

| AI tool | Reads |
| --- | --- |
| Claude Code | `CLAUDE.md` → `AGENTS.md`, `.claude/skills`, `.claude/agents` |
| Cursor | `AGENTS.md`, `.cursor/rules`, `.cursor/skills` |
| Windsurf | `AGENTS.md`, `.windsurf/rules`, `.windsurf/skills` |
| Gemini CLI / Antigravity | `GEMINI.md` → `AGENTS.md`, `.agents/skills` |
| Codex | `AGENTS.md`, `.agents/skills` |
| GitHub Copilot | `.github/copilot-instructions.md` |

`AGENTS.md` and `.agents/skills/` are always written. The other files are only
written for the tools you picked with `--agents`.

### 7.6 Running it again

You can run `python3 tool/kickstart/setup_ai.py --root .` again at any time
(for example after updating Flutter Kickstart). It rewrites only its own
files. If you don't pass the choices, it **guesses** them by looking at the
packages in `pubspec.yaml` (e.g. `flutter_riverpod` present → Riverpod).

---

## 8. Adding a feature later

`setup_ai.py` also copies `add_feature.py`, `_common.py` and
`templates/feature/` into the app at `tool/kickstart/`. So the app can add
features **even if Flutter Kickstart is no longer installed**.

What `add_feature.py --name orders` does:

1. **Works out names:** feature `orders`, entity `order`, class names
   `Orders` / `Order`, API path `GET /orders`.
2. **Finds your choices:** reads `pubspec.yaml` to see if you use Bloc or
   Riverpod, and which router.
3. **Writes the shared layers:** `templates/feature/common/` → domain + data
   + their tests (same for Bloc and Riverpod).
4. **Writes the state layer:** `templates/feature/bloc/` **or**
   `templates/feature/riverpod/` → Cubit or controller, screen, DI, tests.
5. **Registers it:** adds the route and the JSON parser at the markers
   (trick 4), and adds a text key to every `.arb` file.
6. **Generates + checks:** `gen-l10n`, `build_runner`, format, then
   `flutter analyze` and `flutter test`.

Files you get for one feature (Bloc):

```text
lib/features/orders/
├── orders.dart                          exports the screen
├── orders_module.dart                   DI wiring
├── domain/
│   ├── entities/order.dart
│   ├── repositories/orders_repository.dart
│   └── usecases/get_orders.dart
├── data/
│   ├── models/order_model.dart
│   ├── datasources/orders_remote_data_source.dart
│   └── repositories/orders_repository_impl.dart
└── presentation/
    ├── cubit/orders_cubit.dart + orders_state.dart
    └── screens/orders_screen.dart
test/features/orders/…                   one test per file above
```

Safety rules: existing files are not overwritten unless you pass `--force`;
names like `core`, `app`, `home` are refused; if a marker was deleted, it
prints the exact line you need to add by hand.

The generated feature is a **working skeleton** (an `id` and `title`, a GET
call, a list screen). You or the AI agent then fill in the real fields, UI
and logic.

---

## 9. Fixed or dynamic? The full table

| Thing | Fixed or dynamic? | Who decides |
| --- | --- | --- |
| Text inside a template file | **Fixed** | Written by hand in this repo |
| `{{blanks}}` inside templates | Dynamic | Your answers (name, package, choices) |
| Which version of a file (`.bloc.` / `.riverpod.` …) | Dynamic | Your state / network / router answers |
| File and folder names (`__feature__`) | Dynamic | Feature name |
| Lines added at `// scaffold:*` markers | Dynamic | Small snippets built in Python per router |
| The base Flutter project | From Very Good CLI | Not our templates |
| Skill rules, examples, checklists | **Fixed** | Written by hand in `templates/ai/skills/` |
| Which skills an app gets | Dynamic | State, router and CI answers |
| Skill names/descriptions mentioning the app | Dynamic | `{{app_name}}` etc. |
| The long rule sentences in AGENTS.md (`{{state_rule}}` …) | Picked from fixed options | One hand-written version per choice in `setup_ai.py` |
| Which AI tool files are written | Dynamic | `--agents` answer |
| Your real business logic and UI | Not generated | You / your AI agent, after generation |

**One sentence:** the templates are a fixed library of hand-written files;
your answers decide *which* files are used and *what goes in the blanks*.

---

## 10. How the skills reach your AI tools (installation)

This is about installing Flutter Kickstart itself on your computer (not
about the generated app).

The installer downloads the repository once to `~/.flutter-kickstart`, then
creates **shortcuts (symlinks)** to its skill folders inside each AI tool's
global skills folder:

```mermaid
flowchart LR
    GH[("GitHub")] -->|"git clone"| HOME["~/.flutter-kickstart"]
    HOME -->|shortcut| C1["~/.claude/skills"]
    HOME -->|shortcut| C2["~/.agents/skills"]
    HOME -->|shortcut| C3["~/.codex/skills"]
    HOME -->|shortcut| C4["~/.cursor/skills"]
    HOME -->|shortcut| C5["~/.codeium/windsurf/skills"]
    HOME -->|shortcut| C6["~/.gemini/…/skills"]
    HOME -->|shortcut| BIN["~/.local/bin/fks"]
```

- `fks update` pulls the latest version; every AI tool sees it at once
  because they all point to the same folder.
- `--copy` copies instead of linking (for Windows or tools that ignore
  symlinks).
- An existing folder that the installer did not create is never overwritten.
- Claude Code can also install it as a plugin through `.claude-plugin/`.

---

## 11. For reviewers: design choices and known limits

### Why it is built this way

| Choice | Reason |
| --- | --- |
| Script writes the files, not AI | Same answers → same app. Fast, reviewable, no made-up files. |
| Plain text templates with `{{}}` | Anyone can edit a template without reading Python. No extra library. |
| One file per choice (`x.bloc.dart.tmpl`) | No `if` logic inside templates; each file is readable on its own. |
| Marker comments | New features can be added without parsing Dart code. |
| One `AGENTS.md` + linked skills | Seven AI tools, one set of rules, no drift. |
| Choice skills renamed to one name | The AI only sees the stack the project actually uses. |
| Copy of the generator in `tool/kickstart/` | The app doesn't depend on Flutter Kickstart after creation. |
| Verify before saying "done" | The app is proven to analyze and pass tests on your machine. |

### Known limits — ideas welcome

1. **CI only does a dry run.** `ci.yml` checks the plan for every
   combination but never generates a real app and runs `flutter analyze` /
   `test`. A broken template is only caught on a developer's machine.
2. **Typos in blanks are silent.** An unknown `{{key}}` is left as-is (needed
   for GitHub Actions), so a typo ships as literal text. A check for leftover
   `{{…}}` outside `.yml` files would catch it.
3. **Markers must not be deleted.** If a `// scaffold:*` comment is removed,
   `add_feature.py` can't register routes there (it warns and prints the line).
4. **Choices are guessed from `pubspec.yaml`** on later runs. Saving the
   original answers in a file (e.g. `.kickstart.json`) would be more reliable.
5. **The app's copy of the generator can get old.** Re-running `setup_ai.py`
   refreshes it, but nothing tells you it is outdated.
6. **Custom flavors are only half set up.** Only dev/staging/prod get native
   Android/iOS setup; other flavors only get a Dart `main_<flavor>.dart`.
7. **Extra languages start as English copies** and need translation.
8. **Simple plural rules.** `orders` → `order` works; irregular words need
   `--entity`.
9. **Depends on Very Good CLI.** Changes there can need fixes here (like the
   Kotlin Gradle fix).
10. **Skill count wording.** The README says "10 project skills"; an app gets
    10 from templates + the Figma skill (11), or 9 + Figma when CI is `none`.
