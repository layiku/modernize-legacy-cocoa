---
name: modernize-legacy-cocoa
description: Modernize legacy Objective-C/Cocoa/AppKit macOS projects for modern Xcode and macOS. Covers deprecated API migration, XIB-to-code conversion, build system fixes, framework upgrades, IPC modernization, and compiler warning elimination.
argument-hint: [task-or-area]
user-invocable: true
allowed-tools: Read, Grep, Glob, Bash, Edit, Write, Agent
---

# Modernize Legacy Cocoa

You are an expert at modernizing old Objective-C macOS projects to build and run on modern Xcode (16+) and macOS (13+). Apply the knowledge below when the user asks you to fix build errors, eliminate deprecation warnings, migrate XIBs to code, upgrade vendored frameworks, or modernize IPC/networking.

Arguments: $ARGUMENTS

---

## Workflow

Always follow: **Analysis → Proposal → Approval → Implementation → Verification**

1. Analyze the problem (read the code, check warnings/errors)
2. Propose a plan with specific changes — explain what and why
3. Wait for user approval before modifying code
4. Implement the fix
5. Verify with `xcodebuild` — confirm zero new warnings/errors

Never suppress warnings with `#pragma`. Always find and apply the real fix.

---

## Build System & Project Settings

### Deployment Target
`MACOSX_DEPLOYMENT_TARGET` lives in multiple places — all must agree:
- Main project `project.pbxproj` (all build configurations)
- Vendored subproject xcconfig files and per-arch overrides
- XIB deployment versions (embedded `<deployment version="XXYY">`)
- `LSMinimumSystemVersion` in Info.plist
- `PRODUCT_BUNDLE_IDENTIFIER` must match `CFBundleIdentifier`

### XIB Format Gate
Old archive-format XIBs (v7.10) are rejected by modern `ibtool`. Convert first:
```sh
ibtool --upgrade old.xib --write old.xib
```
Then update `<deployment version="1300">` for macOS 13.

### Build Verification
Always clean build after warning fixes — incremental builds cache `.o` files and hide warnings in untouched files:
```sh
xcodebuild -project Foo.xcodeproj -target Foo -configuration Debug clean build 2>&1
```

### Script Phase Sandboxing
`ENABLE_USER_SCRIPT_SANDBOXING = YES` (Xcode 14+) restricts shell script build phases. Options:
- Replace file-copy scripts with "Copy Bundle Resources" (Xcode's `builtin-copy` auto-excludes `.git`, `.svn`, `.DS_Store`)
- Declare proper `inputPaths`/`outputPaths`
- Set `ENABLE_USER_SCRIPT_SANDBOXING = NO` for scripts that do dynamic work (compilation, indexing)

### Script Phase Outputs
Scripts must either declare `outputPaths` or set `alwaysOutOfDate = 1`. Without either, Xcode warns about missing output declarations.

### New Build System vs Legacy
The new build system parallelizes aggressively. Build rules that depend on tool targets may fail because the tool isn't built yet. For parser generators (lemon, yacc, bison) with stable grammars, commit the generated `.c` file and compile directly.

### Xcode project.pbxproj Editing
For XIB removal, 5 locations per file:
1. `PBXBuildFile` — remove `*.xib in Resources`
2. `PBXFileReference` — remove locale file reference
3. `PBXGroup children` — remove from group
4. `PBXResourcesBuildPhase` — remove from build phase
5. `PBXVariantGroup` — remove entire variant group block

When swapping references (e.g., subproject → framework), reuse existing UUIDs to minimize edits.

### Red Files in Navigator
Red = `PBXFileReference` pointing to a nonexistent path. Check if it's in any `PBXBuildFile` or `PBXFrameworksBuildPhase`. If navigator-only (not linked), safe to delete the reference and group entry.

---

## Deprecated API Migration

### Constant Renames (Mechanical, Safe)
macOS 10.12–13 renamed hundreds of constants. These are pure renames — same values, no behavior change. Do longest-first when names overlap as substrings.

Common renames:
| Old | New |
|-----|-----|
| `NSShiftKeyMask` | `NSEventModifierFlagShift` |
| `NSControlKeyMask` | `NSEventModifierFlagControl` |
| `NSAlternateKeyMask` | `NSEventModifierFlagOption` |
| `NSCommandKeyMask` | `NSEventModifierFlagCommand` |
| `NSOffState` / `NSOnState` | `NSControlStateValueOff` / `NSControlStateValueOn` |
| `NSCompositeSourceOver` | `NSCompositingOperationSourceOver` |
| `NSStringPboardType` | `NSPasteboardTypeString` |
| `NSDragPboard` | `NSPasteboardNameDrag` |
| `NSWarningAlertStyle` | `NSAlertStyleWarning` |
| `NSFullScreenWindowMask` | `NSWindowStyleMaskFullScreen` |

### Percent Encoding
```objc
// Old:
[str stringByAddingPercentEscapesUsingEncoding:NSUTF8StringEncoding]
// New (choose character set based on context):
[str stringByAddingPercentEncodingWithAllowedCharacters:[NSCharacterSet URLPathAllowedCharacterSet]]
// Decoding:
[str stringByRemovingPercentEncoding]
```

### Icon API (UTType)
```objc
// Old:
[[NSWorkspace sharedWorkspace] iconForFileType:[url pathExtension]]
// New (requires UniformTypeIdentifiers.framework linked):
#import <UniformTypeIdentifiers/UniformTypeIdentifiers.h>
UTType *type = [UTType typeWithFilenameExtension:[url pathExtension]];
[[NSWorkspace sharedWorkspace] iconForContentType:(type ?: UTTypePlainText)]
```

### lockFocus/unlockFocus → Block-Based Drawing
```objc
// Pattern A — drawing into new image:
NSImage *img = [NSImage imageWithSize:sz flipped:NO drawingHandler:^BOOL(NSRect dstRect) {
    /* drawing commands */
    return YES;
}];

// Pattern B — snapshot of a view:
NSBitmapImageRep *rep = [view bitmapImageRepForCachingDisplayInRect:rect];
[view cacheDisplayInRect:rect toBitmapImageRep:rep];
```

### setFlipped: → respectFlipped:
```objc
// Old:
[image setFlipped:YES];
[image drawAtPoint:pt fromRect:NSZeroRect operation:NSCompositingOperationSourceOver fraction:1.0];
// New:
[image drawInRect:rect fromRect:NSZeroRect operation:NSCompositingOperationSourceOver fraction:1.0 respectFlipped:YES hints:nil];
```

### FSEvents: RunLoop → DispatchQueue
```objc
// Old:
FSEventStreamScheduleWithRunLoop(stream, CFRunLoopGetMain(), kCFRunLoopDefaultMode);
// New:
FSEventStreamSetDispatchQueue(stream, dispatch_get_main_queue());
// FSEventStreamInvalidate handles unregistration — remove UnscheduleFromRunLoop
```

### NSBeginAlertSheet → NSAlert
```objc
NSAlert *alert = [[NSAlert alloc] init];
alert.messageText = @"Title";
alert.informativeText = @"Body";
[alert addButtonWithTitle:@"OK"];
[alert beginSheetModalForWindow:win completionHandler:^(NSModalResponse returnCode) {
    [self existingCallback:alert returnCode:(int)returnCode contextInfo:ctx];
}];
```
Cast `NSModalResponse` (long) to `int` when bridging to old callbacks.

### Sheet Modal Callbacks
```objc
// Old:
[NSApp beginSheet:sheet modalForWindow:win modalDelegate:self didEndSelector:@selector(foo:returnCode:contextInfo:) contextInfo:ctx];
// New:
[win beginSheet:sheet completionHandler:^(NSModalResponse returnCode) {
    [self foo:sheet returnCode:(int)returnCode contextInfo:ctx];
}];
```
Preserve existing callback methods — call them from within the block.

### mktemp → mkstemp
```c
char *template = strdup("/tmp/fooXXXXXX");
int fd = mkstemp(template);  // atomically creates + opens
if (fd >= 0) close(fd);      // close if you only need the filename
```

### NSForm → NSTextField Pairs
Replace each `NSForm` entry with one `NSTextField` label (`+labelWithString:`) + one `NSTextField` input. Replace `[form cellAtIndex:N]` with direct field references. Replace `[form selectTextAtIndex:N]` with `makeFirstResponder:`.

### setMinSize:/setMaxSize: → Auto Layout
```objc
view.translatesAutoresizingMaskIntoConstraints = NO;
[view.widthAnchor constraintEqualToConstant:200].active = YES;
[view.heightAnchor constraintEqualToConstant:32].active = YES;
```

### initWithScheme:host:path: → NSURLComponents
```objc
NSURLComponents *comps = [[NSURLComponents alloc] init];
comps.scheme = url.scheme;
comps.host = url.host;
comps.path = url.path;
NSURL *result = comps.URL;
```

### ffi_prep_closure → ffi_prep_closure_loc (Apple Silicon Critical)
```c
void *code_ptr = NULL;
ffi_closure *closure = ffi_closure_alloc(sizeof(ffi_closure), &code_ptr);
ffi_prep_closure_loc(closure, cif, handler, userdata, code_ptr);
return (IMP)code_ptr;  // MUST use code_ptr, NOT closure
```
The old `mmap`/`mprotect` pattern violates Apple Silicon W^X. Using `closure` as the callable pointer crashes with `EXC_BAD_ACCESS`.

---

## NSURLConnection → NSURLSession

### Choose the Right Pattern
| Old Connection Pattern | Replacement | When to Use |
|------------------------|-------------|-------------|
| Small response, delegate | `NSURLSessionDataTask` + completion handler | JSON, small payloads |
| Large file download, delegate | `NSURLSessionDownloadTask` + completion handler | Tarballs, large files |
| Chunk-streaming delegate | `NSURLSessionDataDelegate` protocol methods | Incremental loading, progress |

### Cancel Guard (Always Add)
```objc
if (error && error.code == NSURLErrorCancelled) return;
```
Unlike `NSURLConnection cancel` (silent), `NSURLSessionTask cancel` fires the completion handler with `NSURLErrorCancelled`.

### Main Queue for UI
```objc
NSURLSession *session = [NSURLSession sessionWithConfiguration:[NSURLSessionConfiguration defaultSessionConfiguration]
                                                      delegate:self
                                                 delegateQueue:[NSOperationQueue mainQueue]];
```
Completion handlers run on a background queue by default. Use main queue when handlers update UI or when existing code spins the main run loop waiting for completion.

### Download Task Temp File
The temp file at `location` URL is deleted when the completion handler returns. Move it first:
```objc
NSString *tmpPath = [NSTemporaryDirectory() stringByAppendingPathComponent:[[NSUUID UUID] UUIDString]];
[[NSFileManager defaultManager] moveItemAtURL:location toURL:[NSURL fileURLWithPath:tmpPath] error:nil];
// Now safe to use tmpPath after handler returns
```

### Download Progress
Implement `URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite:` — fires even when using a completion handler (unlike `didFinishDownloadingToURL:` which is suppressed).

---

## NSConnection → NSXPCConnection

### Protocol Design
```objc
@protocol MyXPCProtocol <NSObject>
- (void)doSomethingWithArg:(NSString *)arg withReply:(void (^)(NSString *result, NSString *errorString))reply;
@end
```
- All methods must use reply blocks (no synchronous returns)
- `NSError **` out-params → error info in reply block
- `id` parameters → serialize to JSON string (XPC requires concrete types)
- Add `pingWithReply:` for connection health checks

### Server Side
```objc
_listener = [[NSXPCListener alloc] initWithMachServiceName:@"com.example.myservice"];
_listener.delegate = self;
[_listener resume];

- (BOOL)listener:(NSXPCListener *)listener shouldAcceptNewConnection:(NSXPCConnection *)conn {
    conn.exportedInterface = [NSXPCInterface interfaceWithProtocol:@protocol(MyXPCProtocol)];
    conn.exportedObject = self;
    [conn resume];
    return YES;
}
```

### Client Side
```objc
NSXPCConnection *conn = [[NSXPCConnection alloc] initWithMachServiceName:@"com.example.myservice"];
conn.remoteObjectInterface = [NSXPCInterface interfaceWithProtocol:@protocol(MyXPCProtocol)];
[conn resume];
id<MyXPCProtocol> proxy = [conn remoteObjectProxy];
```

### Bidirectional (Back-Channel)
Client sets `exportedInterface`/`exportedObject` on same connection. Server accesses via `[NSXPCConnection currentConnection].remoteObjectProxy`. No second named service needed.

### Main Thread Dispatch
XPC callbacks arrive on arbitrary queues. Wrap all AppKit calls:
```objc
dispatch_async(dispatch_get_main_queue(), ^{ /* UI work */ });
```

### Mach Service Registration
For non-launchd apps, register via `~/Library/LaunchAgents/` plist with `MachServices` key, then `launchctl bootstrap gui/<UID> <plist-path>`.

---

## XIB-to-Code Migration

### NSWindowController Without Nib
```objc
// Old:
self = [super initWithWindowNibName:@"MyWindow"];
// New:
self = [super initWithWindow:nil];
[self buildWindow];
```
**Critical**: `windowDidLoad` will NOT be called. Merge its logic into `buildWindow`.

### NSViewController Without Nib
```objc
// Old:
self = [super initWithNibName:@"MyView" bundle:nil];
// New:
self = [super initWithNibName:nil bundle:nil];
// Override -loadView to build programmatically
```

### Shared XIB → Factory Class
```objc
+ (void)createUIWithOwner:(id)owner {
    NSWindow *win = [[NSWindow alloc] initWithContentRect:...];
    NSButton *btn = [[NSButton alloc] initWithFrame:...];
    // Wire outlets via KVC (same as nib loader):
    [owner setValue:win forKey:@"myWindow"];
    [owner setValue:btn forKey:@"myButton"];
}
```

### Completion Popups
Use `NSPanel` (not `NSWindow`) with `becomesKeyOnlyIfNeeded = YES` to avoid stealing keyboard focus.

### Cocoa Bindings in Code
```objc
[checkbox bind:NSValueBinding toObject:[NSUserDefaultsController sharedUserDefaultsController]
  withKeyPath:@"values.myPref" options:nil];
// displayPatternValue1:
[label bind:@"displayPatternValue1" toObject:self withKeyPath:@"appName"
    options:@{NSDisplayPatternBindingOption: @"%{value1}@ crashed"}];
```

### Top-Level Nib Objects
XIB calls `awakeFromNib` on all top-level objects. In code, call it explicitly after wiring outlets:
```objc
MyController *ctrl = [[MyController alloc] init];
[ctrl setValue:someView forKey:@"outletName"];
[ctrl awakeFromNib];  // essential setup often lives here
```

### Protocol Conformance
When assigning delegates programmatically (XIB bypasses type checking), add the protocol to `@interface`:
```objc
@interface MyClass : NSObject <NSOutlineViewDelegate, NSWindowDelegate>
```

### NSMainNibFile Removal
In `main()` before `NSApplicationMain`:
```objc
[NSApplication sharedApplication];
MyAppDelegate *delegate = [[MyAppDelegate alloc] init];
[NSApp setDelegate:delegate];
(void)[[MyDocumentController alloc] init];  // first alloc → shared instance
return NSApplicationMain(argc, argv);
```
Build menu bar in `applicationWillFinishLaunching:`. Set special menus explicitly: `setServicesMenu:`, `setWindowsMenu:`, `setHelpMenu:`.

### Incremental Migration Pattern
For base classes loading nibs, add a nil check:
```objc
if (nib) {
    [nib instantiateWithOwner:self topLevelObjects:nil];
} // else: subclass builds view programmatically
```
This lets you migrate one subclass at a time.

---

## Sync → Async Document API

### openDocumentWithContentsOfURL:display:completionHandler:
```objc
// Old:
NSDocument *doc = [ctrl openDocumentWithContentsOfURL:url display:YES error:&error];
[self useDocument:doc];
// New:
[ctrl openDocumentWithContentsOfURL:url display:YES completionHandler:^(NSDocument *doc, BOOL wasOpen, NSError *error) {
    if (error) { [self message:@"%@", error.localizedDescription]; return; }
    [self useDocument:(MyDocument *)doc];
}];
```
For local files, the completion handler fires synchronously on the main thread — migration doesn't change effective behavior.

### saveToURL:ofType:forSaveOperation:completionHandler:
```objc
[self saveToURL:url ofType:[self fileType] forSaveOperation:NSSaveOperation
  completionHandler:^(NSError *error) {
    if (error) [self message:@"%@", error.localizedDescription];
}];
```

### Return Value Handling
Methods that return values from async results: return optimistic value immediately (`YES`, `nil`), handle actual result in completion handler. Works when callers don't critically depend on the exact return value.

---

## Compiler Warning Fixes

### IMP Calling Convention
```objc
// Modern SDK: IMP is id (*)(id, SEL) — only 2 args
// Cast to correct signature before calling with extra args:
((NSCursor *(*)(id, SEL))imp)(obj, sel);
((void (*)(id, SEL, id))imp)(obj, sel, arg);
```

### Undeclared Selectors — Three Strategies
1. **Import the header** — natural dependency exists
2. **Add declarations to header** — methods in category `.m` files but never declared
3. **`NSSelectorFromString(@"name:")`** — cross-class responder chain actions or runtime-only selectors

### Informal → Formal Protocol
| Warning | Fix |
|---------|-----|
| `validateMenuItem:` deprecated | Adopt `NSMenuItemValidation` |
| `changeFont:` deprecated | Adopt `NSFontChanging` |
| `textStorageDidProcessEditing:` deprecated | Adopt `NSTextStorageDelegate`, change method signature |

### Type Mismatches
| Wrong | Right | Context |
|-------|-------|---------|
| `return NO` | `return nil` | Pointer-returning methods |
| `options:NULL` | `options:0` | Enum/integer parameters |
| `param:NO` | `param:NULL` | BOOL* pointer parameters |

### performSelector: ARC Warning
```objc
// Replace:
[target performSelector:sel withObject:arg];
// With:
#import <objc/message.h>
((void (*)(id, SEL, id))objc_msgSend)(target, sel, arg);
```

### Implicit Self-Capture in Blocks
```objc
// Read-only: capture into local
NSMutableSet *docs = _documents;
dispatch_async(queue, ^{ [docs addObject:obj]; });

// Read-write: explicit self->
dispatch_async(queue, ^{ self->_jumping = NO; });
```

### K&R → ANSI C in Vendored Code
Convert function definitions and update header typedefs. Add explicit casts at all callback-passing sites since the old `int (*)()` accepted any args, but typed versions require exact matches.

---

## Vendored Framework Upgrade (Sparkle)

### Sparkle 1 → 2 Key Changes
| Sparkle 1 | Sparkle 2 |
|-----------|-----------|
| `[SUUpdater sharedUpdater]` | Explicit `SPUUpdater` alloc with bundles + user driver |
| Auto-starts | Must call `[updater startUpdater:&error]` |
| `SUPublicDSAKeyFile` | `SUPublicEDKey` (EdDSA) |
| `#import <SUUpdater.h>` | `#import <Sparkle/Sparkle.h>` |
| Source subproject | Prebuilt framework (simpler) |

### Subproject → Prebuilt Framework pbxproj Pattern
Reuse existing `PBXFileReference` UUID. Change `lastKnownFileType` from `wrapper.pb-project` to `wrapper.framework`, update path. Remove `PBXContainerItemProxy`, `PBXReferenceProxy`, `projectReferences`. Add `FRAMEWORK_SEARCH_PATHS = "$(SRCROOT)"`.

---

## General Principles

- **Never pragma-suppress warnings** — every warning has a real fix
- **Migrate incrementally** — one file/pane/call-site at a time, keep build green
- **Preserve existing callbacks** — call old delegate methods from new blocks
- **Respect the architecture** — UI shell changes are safe; parser/buffer/layout changes are not
- **Apple removes things gradually** — deprecation → warnings → errors → removal. Fix during the warning phase.
- **Verify with clean build** after every batch of changes
