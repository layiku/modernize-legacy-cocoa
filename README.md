# modernize-legacy-cocoa

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for modernizing legacy Objective-C/Cocoa/AppKit macOS projects to build and run on modern Xcode and macOS.

Born from the real-world experience of bringing [Vico](https://github.com/vicoapp/vico) (a Vim-like macOS editor, circa 2012) back to life on Xcode 16+ / macOS 13+ — fixing ~300+ warnings across 15 phases of work.

## What It Covers

- **Build system fixes** — deployment targets, XIB format upgrades, script phase sandboxing, pbxproj editing
- **Deprecated API migration** — constant renames, percent encoding, UTType, lockFocus, FSEvents, NSAlert, ffi closures (Apple Silicon W^X)
- **NSURLConnection → NSURLSession** — data tasks, download tasks, chunk-streaming delegates, cancel guards, main queue safety
- **NSConnection → NSXPCConnection** — protocol design, bidirectional communication, Mach service registration, main thread dispatch
- **XIB-to-code migration** — NSWindowController/NSViewController without nibs, factory classes, Cocoa bindings in code, NSMainNibFile removal, incremental migration
- **Sync → async document APIs** — openDocument/saveToURL completion handler patterns, return value handling
- **Compiler warning elimination** — IMP casting, K&R→ANSI C, undeclared selectors, informal→formal protocols, type mismatches, implicit self-capture, performSelector ARC warnings
- **Vendored framework upgrades** — Sparkle 1→2, subproject→prebuilt framework pbxproj patterns

## Installation

### Option A: Clone directly into Claude Code skills directory

```sh
git clone https://github.com/layiku/modernize-legacy-cocoa.git ~/.claude/skills/modernize-legacy-cocoa
```

### Option B: Add as a project-level skill

```sh
cd your-project
git clone https://github.com/layiku/modernize-legacy-cocoa.git .claude/skills/modernize-legacy-cocoa
```

### Option C: Manual

Download `SKILL.md` and place it at:
```
~/.claude/skills/modernize-legacy-cocoa/SKILL.md
```

## Usage

Invoke in Claude Code with:

```
/modernize-legacy-cocoa
/modernize-legacy-cocoa fix deprecation warnings
/modernize-legacy-cocoa migrate XIBs to code
/modernize-legacy-cocoa fix build errors
/modernize-legacy-cocoa upgrade Sparkle
/modernize-legacy-cocoa migrate NSURLConnection to NSURLSession
/modernize-legacy-cocoa migrate NSConnection to NSXPCConnection
```

Claude will follow the **Analysis → Proposal → Approval → Implementation → Verification** workflow — it will analyze the problem, propose a plan, wait for your approval, implement the fix, and verify with `xcodebuild`.

## Principles

- Never suppress warnings with `#pragma` — always find the real fix
- Migrate incrementally — one file at a time, keep the build green
- Preserve existing callbacks — call old delegate methods from new blocks
- Verify with clean build after every batch of changes
- Respect the architecture — UI shell changes are safe; core logic is not

## License

MIT
