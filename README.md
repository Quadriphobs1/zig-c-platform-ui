# Findings from a Native UI Runtime Built with Zig, C, and Swift

Zig owns the runtime. It owns application state, window definitions, scenes,
component identity, event routing, menu intent, and the rendered view tree.
Swift owns the macOS host. It owns `NSApplication`, `NSWindow`, AppKit and
SwiftUI view objects, system panels, focus notifications, and native rendering.
C sits between them as a small, explicit ABI.

```mermaid
flowchart LR
    Zig["Zig runtime\nstate, scenes, windows, UI tree"] --> C["C ABI\ninclude/ui_runtime.h"]
    C --> Swift["Swift host\nAppKit / SwiftUI / native services"]
    Swift --> C
    Swift --> OS["macOS objects\napp, menu, window, view"]
```

## The Ownership Rule

The rule is simple:

- Zig decides what should happen.
- Swift decides how macOS performs it.
- C defines the exact contract between them.

That means the Zig runtime creates window intent, menu intent, view trees, and
requests. The Swift host turns those into `NSMenu`, `NSWindow`, SwiftUI view
hierarchies, dialogs, focus changes, and native service calls.

This separation keeps the core testable and portable. It also keeps the native
side honest: Swift is allowed to be deeply native, but it does not become the
place where application state quietly accumulates.

## Why C Is the Boundary

Swift and Zig can both speak C well. Instead of trying to make Swift understand
Zig internals, or making Zig depend on Swift details, the shared boundary is a C
header.

The C ABI contains:

- exported lifecycle functions, such as app creation, ticking, surface creation,
  and frame pulling
- request and notification envelopes
- payload structs for windows, menus, surfaces, documents, view nodes, events,
  and render frames
- opaque pointer wrappers for host-owned native objects
- numeric ids for tags, event kinds, node kinds, payload kinds, and response
  kinds

Swift imports the header through the normal bridging-header path. Zig imports
the same header through `addTranslateC`, then wraps translated types in
domain-oriented ABI modules.

That shape gives both languages one source of truth for memory layout while
still letting Zig expose nicer helper APIs internally.

```mermaid
flowchart TD
    Header["include/ui_runtime.h\nC structs, callbacks, functions"] --> SwiftImport["Swift bridging header"]
    Header --> TranslateC["Zig translate-c"]
    TranslateC --> ZigABI["src/abi/*\ntyped Zig facade"]
    ZigABI --> Runtime["Zig runtime"]
    SwiftImport --> Host["Swift host"]
```

## Direct Calls vs Messages

Only a small set of operations are direct C function calls. They are the calls
where synchronous lifetime or borrowed data matters:

- create and free the app
- start the app
- process queued events
- ask which windows are dirty
- render a dirty window
- create a surface
- check whether a surface needs redraw
- borrow the current render frame

Everything else is a message.

Messages use tag-plus-data envelopes:

```c
typedef struct {
    int32_t tag;
    const void *data;
} ui_runtime_request_s;
```

There are two directions:

- App to host: Zig asks Swift to create windows, set menus, open panels, update
  native document state, close windows, or open URLs.
- Host to app: Swift reports app actions, surface events, window lifecycle,
  focus changes, file-open requests, and native completion events.

There are two delivery styles:

- Requests expect a response.
- Notifications are fire-and-forget.

That distinction matters. Creating a window is a request because Zig needs the
native window pointer back before it can finish wiring the window record. A
surface click is a notification because Swift can queue it and return to the
event loop immediately.

## Startup

At startup, the native host boots the process and creates the Zig app with two
callbacks: one for requests and one for notifications.

Then Zig starts. During startup it builds the menu tree and asks the host to
create the initial window. Swift handles the native work, returns a stable
native window pointer, and later attaches a surface once the native view
hierarchy exists.

```mermaid
sequenceDiagram
    participant Swift as Swift host
    participant C as C ABI
    participant Zig as Zig runtime
    participant AppKit as AppKit

    Swift->>C: ui_runtime_app_new(config with callbacks)
    C->>Zig: create runtime
    Swift->>C: ui_runtime_app_start(app)
    C->>Zig: start()
    Zig->>Swift: request set_menu
    Zig->>Swift: request create_window
    Swift->>AppKit: create NSWindow/controller
    Swift-->>Zig: response window_created(native pointer)
    Swift->>C: ui_runtime_surface_create(app, window_id, view_ptr)
    C->>Zig: attach surface to window
```

The important detail is that the window id comes from Zig. Swift never invents a
scene. It receives a window specification, creates native objects for it, and
connects the native view back to the Zig-owned window id.

## Windows and Surfaces

A window is the top-level container for one scene. It has:

- a stable numeric id
- a window definition
- a scene instance
- a borrowed native window pointer returned by the host
- an optional surface handle

Window creation is two-phase.

First, Zig allocates a window record and creates its scene. The scene receives
the window pointer as initialization context, which lets root components capture
their owning window without asking Swift for it later.

Second, Zig sends a `create_window` request to the host. Swift creates the
native window and returns a native pointer payload. When the native view tree is
ready, Swift calls `ui_runtime_surface_create` with the Zig window id. Zig looks up
the window and attaches the surface.

This avoids a common source of complexity: the native host does not need to know
how to build a scene, and the Zig runtime does not need to know how to build an
`NSWindow`.

## Scenes and UI Composition

The UI is composed in Zig as a tree of nodes. A scene owns the root component,
a component runtime, and a double-buffered frame arena.

A component is just a Zig struct with lifecycle methods. It can implement:

- `init`
- `beforeRender`
- `render`
- `afterRender`
- `deinit`

Only `render` is required. It returns a node tree.

```zig
const Counter = struct {
    count: u32 = 0,

    fn increment(self: *Counter, _: *const types.Event) void {
        self.count += 1;
    }

    pub fn render(self: *Counter, allocator: std.mem.Allocator, ctx: Context) types.Node {
        return kit.col(ctx, .{ .gap = .md }, ctx.nodes(.{
            kit.text(ctx, ctx.fmt("Count: {d}", .{self.count})),
            kit.button(ctx, "Increment", .{
                .userdata = self,
                .on_click = ui.on(Counter, increment),
            }),
        }));
    }
};
```

The UI builder is fluent, but it produces plain ABI-facing view nodes. Kit
helpers provide reusable controls and layout primitives, while the low-level
builder can express raw nodes directly when needed.

The node tree is not a SwiftUI tree. It is a borrowed Zig tree. Swift receives
it through the ABI and copies it into host-owned snapshot values before
returning to the native event loop.

## Component Identity

Stateful child components are mounted through the render context:

```zig
ctx.mount(allocator, MyComponent, "my_component", .{})
ctx.mount(allocator, Div, "row", .{ .key = item.id })
```

The component runtime identifies mounted components by:

```text
(component_id, key)
```

The component id describes the site. The key disambiguates runtime instances,
especially in data-driven lists. This means a reordered list can keep focus,
signals, and component state attached to the right logical item.

Root components are for window-level orchestration. Mounted child components are
for reusable stateful UI. Embedded fields are used for fixed parent-owned state.
Free functions and kit helpers are used for pure presentational layout.

That gives the architecture four state shapes:

- root component state for window-level setup
- mounted component state for reusable retained UI
- embedded struct fields for tightly coupled child state
- external runtime/document state for persistent domain data

## Context and State

Every render receives a context. The context carries:

- the runtime pointer
- the frame arena allocator
- the component runtime
- typed values provided by the app before rendering
- helpers for formatting strings and allocating child arrays
- `ctx.mount` for stateful child components

Context values are typed. A parent or the app can provide a pointer, and a child
component can consume it during initialization:

```zig
ctx.provide(DocumentHandle, &handle);

pub fn init(self: *Panel, _: std.mem.Allocator, ctx: Context) void {
    self.document = ctx.consume(DocumentHandle);
}
```

That avoids long prop chains. It also keeps component initialization explicit:
stable dependencies are captured in `init`, while `render` stays a pure read of
component state and context.

Per-frame allocations go into the frame arena. The arena is double-buffered:
one buffer holds the current frame being borrowed by the host, while the other
builds the next frame. On commit, the buffers flip. The old frame is not reset
until it is safe for the host to have finished copying it.

This is the core memory contract behind the UI tree:

- Zig owns frame memory.
- Swift borrows it only during the render-frame call.
- Swift copies anything it needs after that call returns.

## How Rendering Works

The rendering path is a translation pipeline. Zig does not emit SwiftUI code,
and Swift does not execute Zig components. Zig emits a data tree. Swift copies
that tree and interprets it into SwiftUI and native AppKit-backed views.

The high-level path is:

```mermaid
flowchart TD
    Component["Zig component render()"] --> NodeSpec["Builder node\nkind, payload, style, events, children"]
    NodeSpec --> Lower["Lower to C ABI view node"]
    Lower --> Frame["Render frame\nborrowed root pointer"]
    Frame --> Snapshot["Swift value snapshot\nowned copy of tree"]
    Snapshot --> Model["Observable surface state"]
    Model --> SwiftUI["Recursive SwiftUI renderer"]
    SwiftUI --> Native["Text, Button, TextField,\nScrollView, List, canvas, native views"]
```

### 1. Zig Builds a View Description

During a render, the scene instance resets the inactive frame arena and gives
that allocator to the render context. Components then build a tree using kit
helpers and builder calls.

Those helpers produce a Zig-side node description. A node carries:

- `kind`, such as text, button, input, scroll, element, canvas, list, or popover
- identity fields: node id, component id, component key, and node key
- payload union data, such as text, href, input value, choice options, or canvas
  commands
- style data: layout, spacing, size, colors, typography, borders, animation,
  and interaction states
- event table pointers for click, change, submit, pointer, dismiss, lifecycle,
  drag/drop, and timer events
- child node pointers

Inline children are lowered into the frame arena as C ABI nodes:

```zig
return kit.col(ctx, .{ .gap = .md }, ctx.nodes(.{
    kit.text(ctx, "Title"),
    kit.button(ctx, "Run", .{ .on_click = ui.on(State, run) }),
}));
```

`ctx.nodes` allocates a child slice in the frame arena and lowers each builder
node into the C ABI shape. At the root, the component scene lowers the root node
the same way and stores a pointer to it in the scene result.

The important part is that component state is not serialized. The rendered tree
contains enough data for the host to display and dispatch events, while the
actual component instances remain in Zig.

### 2. Zig Commits a Render Frame

After the root component renders, the scene commits the frame arena. The just
built buffer becomes the active borrowed frame, and the previous active buffer
becomes the inactive buffer for the next render.

The renderer records:

- root view-node pointer
- frame index
- frame size
- background color role/value
- focus state
- render change kind: full or partial
- dirty component ids when the change is partial
- scene generation

The host sees this as one render-frame struct with a borrowed `root` pointer.
That pointer is only valid while the host is snapshotting it, unless the host
explicitly pins the frame generation for a longer copy.

### 3. Swift Copies the Borrowed Tree

The Swift host pulls the render frame only after Zig marks a surface dirty. It
then copies the borrowed tree into host-owned value storage.

This is not shared ownership. It is a short borrow followed by a deep enough
copy for rendering. Zig still owns the arena allocation that backs the frame.
Swift only receives pointers long enough to walk them.

The snapshot pass walks the C ABI tree and copies:

- node records
- payloads
- styles
- event tables
- drag/drop configs
- animation data
- canvas commands
- child indices
- toolbar items
- sidebar and inspector slots
- component boundary metadata

This is the point where raw C pointers stop mattering to SwiftUI. After the
snapshot, Swift owns arrays of records and payloads. A `SurfaceNodeSnapshot` is
a lightweight handle into that store, not a retained Zig pointer.

Internally, the Swift snapshot buffer is shaped like a compact tree store:

- one array for fixed node records
- one array for payload enum values
- one array for copied event tables
- one array for copied styles
- side arrays for drag/drop configs, animation keyframes, canvas commands, and
  other payload-specific data
- one flat child-index array that stores parent-child relationships

Instead of every Swift node owning its own child array, each node record stores a
start offset and count into the flat child-index buffer. A `SurfaceNodeSnapshot`
is just a `(store, index)` pair. Asking for `node.children` reads the record's
child range and returns lightweight handles into the same store.

That structure matters for memory behavior. The host gets one owned snapshot
store per frame, with dense arrays that are cheap for SwiftUI to traverse. The
host is not retaining a forest of C pointers, and it is not asking Zig to keep
old node allocations alive indefinitely.

This is also where the host computes useful rendering metadata:

- whether any node needs raw `NSView` input forwarding
- whether lifecycle handlers exist
- how many nodes were copied
- a component-id index for partial updates

The copied event tables still point at Zig callback trampolines and callback
userdata. That is intentional: Swift is not executing business logic. It only
keeps enough event metadata to say, "this native control interaction corresponds
to this node event." When the user interacts, Swift sends that event metadata
back through the ABI. Zig validates and dispatches it against the live component
runtime.

### 4. Swift Publishes the Snapshot

The surface has an observable state object that owns the latest snapshot. When a
fresh full snapshot arrives, it publishes the new root snapshot. SwiftUI sees
the published change and recomputes the root view.

The root SwiftUI view is a stack of two layers:

- an AppKit surface bridge used for lifecycle and raw-input forwarding
- the SwiftUI node layer built from the current snapshot

The raw-input layer only receives hits when the current tree asks for raw input,
such as a canvas. Normal controls are SwiftUI/native controls and send events
through the regular view-event path.

### 5. Swift Interprets Nodes into SwiftUI

The recursive renderer receives a `SurfaceNodeSnapshot` and switches on its
kind. That switch is the translation from the Zig-authored tree to SwiftUI.

Conceptually:

```swift
switch node.kind {
case .text:
    Text(node.text)
case .button:
    Button(node.text) { dispatchClick() }
case .input:
    SurfaceInputView(node: node, surface: surface)
case .slider:
    SurfaceSliderView(node: node, surface: surface)
case .scroll:
    ScrollView(...) { renderChildren(node.children) }
case .element:
    renderLayoutContainer(node)
case .canvas:
    SurfaceCanvasView(node: node)
default:
    EmptyView()
}
```

The real renderer does more than this sketch:

- text nodes become `Text`
- buttons and links become SwiftUI `Button` views
- inputs, sliders, toggles, steppers, pickers, combo boxes, and segmented
  controls become native SwiftUI/AppKit-backed controls
- image and video payloads use specialized native views
- scroll nodes become `ScrollView`
- list nodes become SwiftUI `List`
- lazy stack/grid nodes become `LazyVStack` and `LazyVGrid`
- canvas nodes use a native canvas or Metal-backed view
- overlay and popover nodes use SwiftUI presentation APIs
- generic element nodes become layout containers

After creating the content view, the renderer applies style and event modifiers.
Style turns the Zig style record into SwiftUI layout, sizing, padding,
background, border, typography, animation, hover, focus, and pressed-state
behavior. Event modifiers attach the handlers that package user interactions
back into host-to-Zig notifications.

Children are rendered recursively with `ForEach`, using host-side identities
derived from node id, component boundary, key, and tree position. That identity
is what lets SwiftUI keep native control state stable across normal rerenders.

### 6. Layout Is Host-Native

Zig describes layout intent; SwiftUI performs the platform layout.

A generic `element` node with column direction becomes a `VStack`. A row becomes
an `HStack`. Wrapped rows use a custom flow layout. Absolute children are
partitioned into a `ZStack`. Scroll containers, lists, lazy grids, sheets,
popovers, toolbars, and canvas views use native SwiftUI or AppKit mechanisms.

This keeps layout declarative on the Zig side while still letting the host pick
the right native primitive for the job.

### 7. Partial Rendering Uses Component Boundaries

Full rendering publishes a new root snapshot. Partial rendering is narrower.

When a signal or event marks a component dirty, Zig includes dirty component ids
in the render frame. Swift uses the previous snapshot's component index to find
where those component boundaries lived. It then copies only the replacement
subtrees from the new borrowed frame.

The host keeps observable models for component boundaries. If a replacement
matches an existing component boundary, Swift updates that component model
instead of publishing a whole new root snapshot.

That gives two levels of reuse:

- Zig keeps the component instance and its state by `(component_id, key)`.
- Swift keeps the native subtree wrapper stable for that same boundary and only
  swaps the node snapshot under it.

If the partial update cannot be applied safely, the host falls back to publishing
a full root snapshot. Correctness wins over cleverness.

## Events and Callbacks

Events start in native views but end in Zig state.

When Swift renders a control, it also snapshots the event metadata attached to
that node. When the user interacts with the native control, Swift sends a
surface event notification through the ABI. Zig queues the event, drains it on
the next tick, resolves the callback, and runs it against the original Zig
component state.

```mermaid
sequenceDiagram
    participant User
    participant SwiftView as Swift native view
    participant C as C ABI
    participant Zig as Zig runtime
    participant Scene as Scene instance

    User->>SwiftView: click / change / resize / focus
    SwiftView->>C: ui_runtime_notify_app(surface_event)
    C->>Zig: queue event
    Zig->>Zig: process events on tick
    Zig->>Zig: run callback, mutate state
    Zig->>Scene: render dirty scene
    Scene-->>Zig: new frame in arena
    Zig-->>SwiftView: surface marked dirty
    SwiftView->>C: ui_runtime_surface_render_frame
    C-->>SwiftView: borrowed frame
    SwiftView->>SwiftView: copy snapshot and update native UI
```

The redraw signal is intentionally pull-based. Zig does not push a tree into
Swift. Instead, Zig marks surfaces dirty. The host asks whether a surface needs
redraw, then pulls the frame.

The split tick path looks like this:

1. Swift calls `ui_runtime_app_process_events`.
2. Zig drains queued notifications and runs callbacks.
3. Swift calls `ui_runtime_app_dirty_windows`.
4. Zig returns a borrowed list of dirty window ids.
5. Swift renders each dirty window by id.
6. Swift drains dirty surfaces.
7. Swift pulls fresh frames and copies snapshots.

This design keeps the native event loop in charge of scheduling while keeping
application behavior in Zig.

## Snapshot Copying

The host cannot keep borrowed Zig pointers. It copies the render frame into a
Swift snapshot.

The memory model has three phases:

```mermaid
sequenceDiagram
    participant Zig as Zig frame arena
    participant ABI as C ABI frame
    participant Swift as Swift snapshot store
    participant UI as SwiftUI renderer

    Zig->>Zig: build nodes in inactive arena buffer
    Zig->>Zig: commit buffer as active frame
    Swift->>ABI: request current render frame
    ABI-->>Swift: borrowed root pointer + metadata
    Swift->>Zig: optionally pin frame generation
    Swift->>Swift: copy tree into arrays
    Swift->>Zig: release pinned generation
    Swift->>UI: render from Swift-owned snapshot
    Zig->>Zig: reuse old arena buffer on a later render
```

Zig owns two arena buffers per scene. A render builds into the inactive buffer
and commits it as the active frame. The previous active buffer becomes inactive
and can be reset for a later render.

Swift only borrows the active frame. If copying is synchronous, the borrow ends
as soon as the frame has been walked. If the host needs to copy on a background
path, it can pin the frame generation before copying and release that generation
afterward. The pin prevents Zig from resetting the arena buffer that still backs
the borrowed frame.

Once the snapshot exists, SwiftUI renders from Swift-owned memory:

- node records live in Swift arrays
- payload strings and option arrays are copied
- styles are copied as value structs
- child relationships are represented by Swift indices
- canvas commands and animation keyframes are copied into Swift arrays
- toolbar and slot nodes become snapshot handles

The only data that remains conceptually Zig-owned is behavior: event callbacks
and component state. Swift stores event metadata so it can route native events
back to Zig, but it does not own the component instances those callbacks mutate.

That snapshot includes:

- node ids and identity
- child arrays
- text payloads
- styles
- event tables
- tooltips
- component boundaries
- dirty component metadata

This copy is deliberate. It creates a clean lifetime boundary. Swift can diff,
render, and dispatch native events using host-owned data, while Zig can reuse
the frame arena on the next render.

The cost of this copy is measurable. In the current benchmark suite, tiny
Swift-to-C-to-Zig calls are in the tens of nanoseconds, while full Swift snapshot
copying is hundreds of microseconds for the current app frame and roughly
hundreds of nanoseconds per node in synthetic stress frames.

That is a healthy tradeoff for now: the boundary calls are cheap, and the larger
cost sits exactly where expected, in the host-owned deep copy of the borrowed UI
tree.

## Some finds from benchmark

The benchmark suite has two halves.

The Zig core benchmark drives the runtime directly. It avoids the C ABI and the
Swift host. It measures:

- app startup/create/start/destroy
- no-op event processing
- dirty window collection
- surface redraw flag checks
- borrowed frame reads
- no-op tick sequences
- host-config-triggered rerenders
- resize/redraw/tick sequences
- synthetic Zig tree build/lower stress

The Swift bridge benchmark starts the same runtime through the C ABI and a fake
Swift host. It measures:

- small Swift -> C -> Zig calls
- dirty window and redraw checks through the ABI
- borrowed frame reads through the ABI
- full Swift snapshot copying
- no-op host tick sequences
- host-config-triggered rerenders
- resize/redraw/tick sequences
- synthetic Swift snapshot copy stress

The suite runs with:

```sh
zig build bench -Doptimize=ReleaseFast -Dcpu=baseline
```

It prints human-readable tables and validates every metric against a committed
JSON baseline. If a metric is missing or exceeds its `max`, the build fails.

That turns the benchmark from a throwaway measurement into a regression guard.
The baseline records the expected performance envelope, while the output still
shows the current value, baseline value, maximum allowed value, and pass/fail
status.

Example rows from the current shape of the suite:

```text
Zig Core Benchmark
==================

Metrics
  metric                                iterations         total      per call
  ----------------------------------------------------------------------------
  app_process_events_noop                1,000,000     44.847 ms     44.847 ns
  host_config_rerender_sequence              1,000     50.326 ms     50.326 us

Zig Render Stress
       nodes  components      text   depth   iterations         total    per render      per node
  -----------------------------------------------------------------------------------------------
      10,000         157     4,539       7           30     39.747 ms      1.325 ms    132.491 ns

Validation
  metric                                    current      baseline           max    status
  ---------------------------------------------------------------------------------------
  app_process_events_noop                 44.847 ns     48.915 ns     90.000 ns      PASS
  host_config_rerender_sequence           50.326 us     59.889 us    110.000 us      PASS
  stress_10000_nodes                     132.491 ns    164.026 ns    320.000 ns      PASS
```

```text
Swift/C/Zig Host Benchmark
==========================

Metrics
  metric                                iterations         total      per call
  ----------------------------------------------------------------------------
  process_events_noop                    1,000,000     43.947 ms     43.947 ns
  snapshot_copy_full                        10,000        3.21 s    321.035 us

Snapshot Stress
       nodes  components      text   depth   iterations         total    per snapshot      per node
  -------------------------------------------------------------------------------------------------
      10,000         157     4,539       7           30    160.475 ms        5.349 ms    534.916 ns

Validation
  metric                                    current      baseline           max    status
  ---------------------------------------------------------------------------------------
  process_events_noop                     43.947 ns     43.661 ns     90.000 ns      PASS
  snapshot_copy_full                     321.035 us    338.940 us    600.000 us      PASS
  stress_10000_nodes                     534.916 ns    593.263 ns      1.000 us      PASS
```
