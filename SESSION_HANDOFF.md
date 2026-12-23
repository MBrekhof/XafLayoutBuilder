# Session handoff

Updated 2026-12-23 (PKG-004: release 0.4.0 for DevExpress 26.2; before that 2026-09-20, MODELEDITOR-012: the runtime Model Editor split out into its own repository; before that
2026-09-19: MODELEDITOR-009, -011, -014, -015 and -016, all Done since). Session plan:
`XafLayoutBuilder-START.md` section 9.

## Session 2026-12-23: PKG-004, release 0.4.0 for DevExpress 26.2

- **DevExpress 26.2.3; the packages accept `[26.2.3,26.3)`.** An application on 26.1 stays on 0.3.0. No builder code
  changed. 160 unit tests, gate exit 0 with 102 assertions.
- **The sample needed more than the card's two lines:** EF Core 10.0.16, `Microsoft.CodeAnalysis.*` 5.6.0 and SqlClient
  6.1.8, because the older pins fail restore with NU1605 (downgrade).
- **One gate step was red first:** the grid header menu says "Hide Column" on 26.2 where 26.1 said "Hide This Column".
  26.2 replaced XAF's own menu with DxGrid's built-in one; no package code uses it, so only the test changed.
- **The Cryptography.Xml pin (PKG-003) is gone:** DevExpress 26.2.3 requires the patched 10.0.16 itself.
- **XafModelEditor is still on 26.1.6;** its bump is DX-003 on its own board.
- **Reviewer:** Mistral Vibe's monthly quota was used up (resets 2027-01-01), so an in-session Anthropic reviewer did the
  round: `docs/reviews/2026-12-23-PKG-004/`.

## Where things stood at the end of 2026-09-20

- **The runtime Model Editor is gone from this repository.** It moved to
  [XafModelEditor](https://github.com/MBrekhof/XafModelEditor) (private, `main`) on 2026-09-20, MODELEDITOR-012, with
  its 133 unit tests, its gate steps, a sample host of its own and its docs. Plan, with both Codex review rounds:
  `docs/plans/2026-09-20-modeleditor-012-split-to-xafmodeleditor.md`. **The MODELEDITOR sections further down are
  history**; the plans they link to now live in the new repository's `docs/plans/`, as do `model-editor-scope.md`, the
  DevExpress support request draft and the "Runtime Model Editor" half of `docs/api-notes.md`.
- **This repository is the builder and nothing else:** Core, Module, Blazor, Appearance, the sample, 157 unit tests (then) and
  a gate of 102 assertions, all green after the removal (`dotnet build` clean, gate exit 0).
- **Two repositories now, and they collide if run together.** Both pinned DevExpress 26.1.6 then — move them together — and
  both gates use port :5100, so never run them at the same time. Their LocalDB catalogs are separate
  (`XafLayoutBuilder.Sample` and `XafModelEditor.Sample`), which is what keeps one gate from clearing the other's
  `ModelDifferences` rows.
- **What the split cost, for the next time one is done:** six gate runs to green, and every failure was the copied
  sample's fixture rather than the moved code — a module name in a selector, a column that was generated here and not
  there, a view the builder used to declare, a readiness marker that depended on which tab was open. The add-on itself
  produced no failure after the move.
- **Codex found one P1 in the move and one miss in the removal.** The P1: replacing the layout designer's
  "Live group caption" marker with default field names let a designer that ignores the user layer pass — that caption
  existed because an earlier step wrote it into Admin's differences. The gate now makes that customization itself. The
  miss: `docs/api-notes.md` kept its whole Runtime Model Editor section after the copy; it is a pointer now.
- **Open on the board (project 32):** MODELEDITOR-012 itself (this split, ready for Confirm Done), REL-001,
  DXSUPPORT-001 (sixteen items, now in the new repository and to be sent from there), and the phase 2 card.
  RUNTIME-001 was closed 2026-09-20 with its conclusion.
- **The loop, unchanged:** plan in `docs/plans/`, Codex plan review, tests red first, build, unit tests, E2E gate, Codex
  diff review, fix and re-review, stop the broker after every review, commit with exact files. Gate and Codex never at
  the same time. Codex on this machine is flaky: "setup refresh had errors" means it read nothing and reported nothing —
  retry rather than believe a clean result.

**State: the POC is complete.** All seven sessions are done, `dotnet build` is clean, 160 unit tests pass, and the E2E
gate exits 0. The repository is public on GitHub, MIT licensed. Open work lives on ContextBoard, project
**XafLayoutBuilder** (id 32).

## Session 2026-09-19: MODELEDITOR-009 (differences XML, modules, Generate content, Merge to shared)

Plan with both Codex plan-review rounds and the diff review: `docs/plans/2026-09-19-modeleditor-009-differences-merge-modules.md`.
Facts with file and line: `docs/api-notes.md` (two new bullets at the end of the Model Editor section).

- **Differences** shows what the writable layer holds of the node as XML, one block per language; **Modules** lists
  `Application.Modules`. In the running app a caption is saved in the circuit's language (en-US), not the default aspect.
- **Generate content** (`ModelEditorHelper.GenerateContent`, works on a collapsed model) is offered only on a node added in
  the current session, or under one: there the generated nodes go with the node on close and `Saved` records the subtree
  for the replay. On a stock view WinForms offers it too; Reset node covers that here. A sibling the helper leaves behind
  when a generator throws is removed.
- **Merge to shared** moves a node's saved differences from the user's record into the shared one. WinForms' route
  (`ModelNode.MoveNodeToOtherLayer`) is internal and refuses a layer of another model, so the editor moves XML: the user
  layer written per aspect, pruned to the node's path (the writer's own keys), read into the shared layer before it joins
  its model (`SharedModelSession`'s `preload`), saved with the MODELEDITOR-010 `Persist` (snapshot, verify, version bump).
  Shared first, then Reset node (or Delete for a node the user added) and the user's own save, whose stored record is
  checked. Refused, because XML read over a layer is no structural move: a node under one the user added, a replaced node,
  an added node the model also has of its own (its Delete would leave a tombstone), an added or deleted node the shared
  layer already holds, and any node of the subtree the shared model no longer has. Not done: several nodes at once, a
  choice of values, a merge into Model.xafml.
- **Bug found in the existing editor, reproduced in a test:** once the shared differences hold a node, XAF reports the
  user's own differences on it as unmodified (`HasModification`, `IsValueModified` false) and `Undo()` does nothing. Node
  level fixed here through the writable layer's own node (bold mark, Reset node, Merge). **Value level is open:
  MODELEDITOR-014 (#1755)**, where whether `ClearValue` is affected too is not measured yet. Support request item 15;
  item 14 is the merge API.
- **MODELEDITOR-016 (#1757), fixed the same day, in Review:** `ModelEditorController.SuppressUserModelSave` stops the
  circuit storing its user model at all, and both ways of discarding (Reload, and the second close) use it and reload the
  page; the guard used to hang off the popup's view, so closing lost it. The gate step (a check constraint makes one save
  fail) was red first and found a second bug on the way: Reload right after a failed Save was refused by the
  stale-selection guard and did nothing until a second click (`Run(..., checkSelection: false)` now). Codex's plan review:
  no P1s, two revisions taken (the shared editor must not suppress the user's model; the gate must prove the close
  reloads). Plan: `docs/plans/2026-09-19-modeleditor-016-failed-save-then-close.md`. **Was, before the fix:** after a Save whose store write fails, closing the
  editor twice ("close again to discard") unsubscribes `BeforeSave` without `Discard` (`ModelEditorController.cs` 114-121),
  and XAF's deferred save stores the abandoned edit at the next logon. Measured with a throwaway gate step (a temporary
  SQL check constraint made one save fail): nothing stored right after the failed save, the caption stored and shown after
  log off and on. The recipe is on the card and becomes the gate step with the fix.
- **Known leftover:** if the store refuses the user's own save after the shared save went through, the differences are in
  both records; for values a second Merge settles it, an added node's left-over copy needs an administrator to reset that
  user's differences (the refusal says so).
- Screenshot 17 was retaken from this gate run (the open step of 2026-09-15); e2e-32 (differences and modules) and e2e-33
  (generated columns) are new and not in the README.

15 unit tests (277 in total), gate exit 0. Codex: two plan-review rounds (five P1s, settled by refusing what the XML route
cannot express and by narrowing Generate content), a diff review (one P1, one P2) and a re-review (one P2), all fixed;
the last fix was not re-reviewed again. RUNTIME-001 (#1688) is still in Todo although decided (allow) on 2026-09-15.

### MODELEDITOR-011 (same session): the layout designer

The card asked to reuse XAF Blazor's layout editor from the Model Editor. **The plan's first premise was wrong** and
Codex's review caught it with three P1s, each verified in the 26.1 source and then measured: a DetailView needs **no
business object** (`CreateDetailView` passes null on purpose), `ToggleCustomizationMode` and
`LayoutEditorConfirmationController.LayoutEditorInstance` are public, and the editor's helper types are public (I had read
internal *properties* as internal *types*). So the feature is the real thing rather than the "open the view" fallback:
"Customize layout" on a DetailView node or its Layout node opens that view in a popup **built with no record**, read-only,
with `CustomizationFormEnabled` set, and the form's own context menu starts XAF's layout editor over the builder's layout.
Two facts had to be measured: the view **must be root** (`DisableNestedLayoutEditorController` switches customization off
for nested views, and the context menu then has no Customize Layout), and the designer must be read-only or a root
DetailView offers Save and New, from which a user could create an empty record (Codex). Not offered in the shared editor:
the layout editor saves through the user's own differences, so a shared customization would land in the administrator's
model (Codex P1). Not done: starting customization for the user (no public moment to call it, support request item 16);
a columns designer for a ListView (the WinForms one is internal; a running list has its column chooser). Reset Layout is
Reset node. 1 unit test (290 in total), gate exit 0 with five assertions, screenshots e2e-34 and e2e-35.
Plan: `docs/plans/2026-09-19-modeleditor-011-customize-in-the-view.md`.

### MODELEDITOR-015 (same session): Drop my copy

The leftover of a merge whose save of the user's own record is refused in silence (a newer stored `Version`, or a denied
aspect write; `ModelDifferenceDbStore.cs` 181, 209). For values both records then hold the same thing and a second Merge
settles it after a reload. For **a node the user added** they were stuck: Merge refuses it ("shadows a node the model has
of its own"), Reset node leaves an empty node of their own behind, and Delete writes a tombstone that hides the model's
node. `ModelEditing.DropFromLayer` (`Undo()` + the public `SetIsNewNode(false)` on the writable layer's own node) leaves
the node out of the stored XML altogether, so the model's own node shows again; the button is "Drop my copy", offered by
`ModelEditSession.CanDropCopy` exactly where that applies, and it pends until Save like a node reset. The Save after it
checks the stored record, as a merge's does (Codex). Gate: a column is added and saved, `Version` is bumped in SQL so the
merge's user-side save is refused, both records then hold the column, Drop my copy and Save clear the user's copy and the
shared column stays in the grid; the step clears both records afterwards. 5 unit tests (289 in total), gate exit 0. Codex's diff
review: three P2s fixed (a lookup edit and a Clone slipped past a pending drop; the gate step's cleanup now runs in a
`finally`). Plan: `docs/plans/2026-09-19-modeleditor-015-drop-my-copy.md`.

### MODELEDITOR-014 (same session): values on a node the shared differences hold too

The value-level half of the bug MODELEDITOR-009 found. Measured in four configurations (`docs/api-notes.md`): only when
the shared layer holds the very node are `IsValueModified` false and `ClearValue` without effect on the merged node, so a
value the user set there was not bold, had no Reset, and a pending Reset or an empty text saved nothing. A node gives no
reliable route to its model, so the session holds it (`ModelEditSession.Model`, set by `ModelEditorPropertyEditor`; it
replaces 009's `ResetNode(node, model)` parameter) and `ModelEditing.Writable(model, node)` gives the layer's own node for
`Values`, `Reset`, `SetText` and `StoredValueWrites`. Codex's plan review was clean but for one P2, reproduced red first: the
replay cleared with `ClearValue`, which drops every language of a value; it resets through `ModelEditing.Reset` now. Gate:
after the merges, Admin's own caption on Order_ListView offers Reset and the saved Reset takes it out of Admin's record.
Codex's diff review: one P3 (the application root taken for missing from the layer), fixed test first. 6 unit tests (283
in total), gate exit 0. Plan: `docs/plans/2026-09-19-modeleditor-014-value-level-layer-node.md`. MODELEDITOR-015 (#1756) is the merge leftover
(user-side save refused after the shared save), carded on the owner's word.

**Codex on this machine:** its Windows sandbox setup fails on a 283-character path in the Codex desktop app's runtime cache
(`AppData\Local\OpenAI\Codex\runtimes\cua_node\...`, `~/.codex/.sandbox/sandbox.<date>.log`); the npm CLI's helper
(0.155.1) cannot open it and a run then reports "setup refresh had errors" before reading anything. Intermittent: a
fallback to the desktop app's helper usually gets through. Retry; `npm i -g @openai/codex@latest` is the likely fix, untested.

## Session 2026-09-15: release 0.3.0 and MODELEDITOR-008

**Docs follow-up (2026-09-15, after the session):** README's "Latest changes" is one line per session plus links (the
rule is in CLAUDE.md); the Model Editor is named as the second answer to the ticket that will probably move to its own
repository once packaged; screenshots 14-17 (translate, shared model, shared as user, validation) copied from the gate's
e2e-28/30/31/27. The gate scrolls to the PropertyName row before e2e-27; screenshot 17 was retaken from the gate run of
2026-09-19.

PKG-003 (1b9d5d2): `System.Security.Cryptography.Xml` 10.0.12 pinned in Blazor, ModelEditor and the sample module; the
DevExpress Blazor package pulled in 9.0.0 with eight NU1903 advisories. Release 0.3.0 (fc76eb5): Core, Module, Blazor and,
for the first time, Appearance on GitHub Packages; the Model Editor stays unpackaged until MODELEDITOR-012. RUNTIME-001
decided by the owner: allow (the editor may change builder-owned views; MODELEDITOR-012 offers the read-only policy as an
opt-in). `extras.jpg` removed (6eb0bc9). The owner updates the board for the Review cards.

**MODELEDITOR-008 (languages):** the key finding, verified in the 26.1 source and recorded in `docs/api-notes.md`: XAF
Blazor's warmed-up model takes its aspect from the thread's UI culture, and the application's `CurrentAspectProvider`
setter changes the process-wide default culture, so the WinForms Localization window's provider scope would leak across
circuits. The editor scopes `CultureInfo.CurrentUICulture` and `SetCurrentAspect` on the thread around each synchronous
read or write (`ModelEditing.Aspect`), which serves both aspect modes; `ModelEditSession.Aspect` keys pending edits per
aspect and the write closures carry their aspect for the replay. The UI: a language combo (default first, then the
model's languages), Add (a predefined culture, registered in its canonical spelling; the Codex review's one finding, P2,
fixed with a test but not red-checked, one line) and Translate, the WinForms Localization window as a table over the
selected node with an untranslated filter. Skipped: CSV import and export, Bing translation, "mark as translated" (the
card called them optional; add when someone translates a whole model at once). The sample lists `nl-NL` as a second
language; the gate translates Order_ListView's caption, checks the nl-NL aspect row, switches the browser culture through
the request-culture cookie and sees the Dutch caption, then resets it. Two gate races found and fixed in the gate: the
combo list's items render after it opens, and switching the language re-renders the value rows (the table now carries
`data-aspect`). 10 unit tests, 254 in total; gate exit 0; support request item 11 added.

**MODELEDITOR-010 (shared differences, Reload, close prompt):** the facts, verified in the 26.1 source and recorded in
`docs/api-notes.md`: with warm-up the administrator layer is read once into the shared model every circuit builds on, a
circuit never raises `CreateCustomModelDifferenceStore`, and XAF's own Administrative UI needs a restart too. So the host
names its shared store (`XafModelEditorModule.SharedDifferences = new(typeof(ModelDifference), "Blazor")`, one line in the
sample's Blazor module) and the module does two things with it: it adds the store as an extra layer below the user layer
on the user-store event, so every circuit reads the current shared differences at logon (the "refresh": a shared edit
shows to everyone at their next page load, no restart), and "Edit Shared Model" (Tools; active when the user may write
the shared record, the same permission the store's own save checks) opens the editor on a second model built with
`IApplicationModelManagerProvider.GetModelManager()` whose writable layer is the shared store's (`SharedModelSession`),
saved with `SaveDifference`. That second model lives in a value-manager storage of its own, the way XAF builds its shared
application, because the shared unchangeable layer resolves its master per storage and a second model in the circuit's
storage would take the circuit model's place; the component renders inside the scope (`IsolatedRender`) and every handler
runs inside it. Found on the way: a layer given nodes before it joins the model (as `LoadUserDifferences` does for the user
layer) makes the warmed-up unchangeable layer throw "Cannot reset an unchangeable node"; the layer holds only the store's
differences now. Reload discards pending edits and added nodes (`ModelEditSession.Discard`); closing with pending edits is
refused once with an XAF warning toast, the second close discards. "Refresh after Save" stays the page reload the card
allowed. Three more things the gate taught: the extra shared layer must load through a nonsecured object space, since a
role with only the template's own-record permission gets no shared record back from a secured query and the store then
tries to create one and fails the logon ("Cannot load user settings from the database"); a popup's Cancel and close
button go through `BlazorWindow.Close`, which raises its own cancellable `Closing` and never the view's `QueryCanClose`,
so the prompt lives in a controller on the popup's frame (`ModelEditorWindowController`); and the sample's Default role
now reads the sample's data (set on an existing role too), or User could not open Order_ListView at all. The gate's own
helpers changed with it: the account button is found by `data-action-name`, closing the editor goes through
`CloseModelEditor` (a close with edits is refused once), and the start-up cleanup joins user ids with `TRY_CONVERT`
because the shared record's UserId is empty. Codex round 1, three P2s: a host that also registers the database store on
`CreateCustomModelDifferenceStore` bakes the startup shared values into the warmed-up model, so a shared reset would show
again until a restart, which no per-circuit layer can undo: documented as a host constraint (leave the template's
subscription commented out, Model.xafml is the baseline); `CanEdit` asked a secured query whether the shared record exists,
so a role that may not read it was offered a create in its place: existence is now asked without security; and edits an
Apply wrote to the model before a save threw counted as saved: `HasPendingEdits` counts them and Reload then reloads the
page, since they cannot be taken back in the model (test written with the fix, not red-checked). Codex round 2, three
P2s, all failure paths after a save: a discarded edit already in the user layer would still be stored by the deferred save
the reload triggers, so the session marks it and the user-store handler answers with no store (nothing of that circuit's
user model is saved); a role that may write the record but not its aspect rows would lose a shared save silently, so
`CanEdit` checks the aspect permissions too and `Save` compares the stored rows with the layer afterwards and throws
(`StoredHolds`, unit tested), which also covers a newer stored version; and an applied deletion was not counted as
unsaved (it is a write entry now). Codex round 3, two P2s about a second administrator: the store replaces every row and
never bumps `Version` on save, so two open shared editors overwrote each other in silence: the session snapshots the
stored rows when it opens and refuses the save when they changed (`RowsChanged`); and a save the version guard refused
passed the check when its only change emptied an aspect: the check runs after the cleanup and expects an emptied aspect's
row gone or blank (`StoredHolds`), both unit tested. That test exposed a MODELEDITOR-008 bug: XAF's `ClearValue` drops a
localizable value in every language of the layer, so a reset in nl-NL also dropped the default-language caption; the
reset now writes the other languages' stored values back (support request item 13, test first). Codex round 4, two P2s:
the row check and the save were two steps, so two editors could both pass the check; a verified save now raises the
record's `Version` as the Administrative UI does, and the store's own guard refuses the other editor's later save (its
check after saving reports it; the gate asserts the bump); and a retry after a failed cleanup read its own committed rows
as someone else's, so the snapshot is refreshed right after the store commit. Codex round 5, one P2: the window between
a save and its version bump still let two saves interleave (the record's EF types carry `OptimisticLockIgnore`), so
check, save, cleanup and bump run under one process-wide lock (`SharedModelSession.Persist`); a host on several servers
needs a database lock there instead, noted in the code. That last fix was not re-reviewed: the owner asked for commit, push and a restart after the gate. Not done: a stricter
separate permission (the record's write permission is the natural one; say if you want a role flag). The gate:
Admin saves a shared caption, sees it after the reload, User sees it at the next logon, Reload and the close prompt are
exercised, a shared reset takes it out of the record. 8 unit tests (262 in total); support request items 12 and 13.

## Board loop 2026-09-13

Owner's instruction: publish to the local feed, work the open cards with a Codex review after each fix
(fix, re-review), then the known limitations (cards first, then implementing them). Every card went test
first, red-checked, build, unit tests, E2E gate, Codex working-tree review, commit with exact files.

| Card | Commit | What changed |
|---|---|---|
| FREEZE-001 | 0eb1349 | Gate proves an administrator's `FreezeColumnIndices` keeps a later column hidden (application-level diff store fixture). A freeze in a user's own differences has no effect in XAF Blazor. |
| DIFF-001 | 9323f72 | A stored difference aimed at a stock layout path the builder replaced is ignored (unusable node) and deleted from the database user store at that user's next save (Log Off, reload). Converting a customised view discards its customisations. |
| JSON-001 | b2bca44 | `LayoutSpecs` JSON document per type, "Export Layout To JSON" and "Download Layout JSON", `LayoutRegistry.RegisterJson<T>` (each half read on its own). |
| NEST-001 | 87824e1 | Columns may follow references: `Column(x => x.Customer.City)`; exporter and printer handle them. |
| MODEL-001 | 1ed98ac | The updaters and the exporter are unit tested against an Application Model built in-process with `DesignerModelFactory` (`ApplicationModelFixture`). Test types must be top-level public `[DomainComponent]` classes. |
| SORT-001 | fbc0f33 | `Column(..., sortIndex:)` sets sort priority independently of column order; exported only when it differs. Codex found a column grouped in the Blazor grid exported `sortIndex: -1` (the grid keeps its SortOrder, SortIndex -1); the exporter now ranks priority the way DxGrid sorts, grouped columns first. Grouping itself is not exported. |
| EXPORT-001 | 6df25b9 | The updater stamps columns the spec hides; the exporter leaves out only generated leftovers (unstamped, `GeneratedIndex` -1), so never-mentioned columns are no longer printed as `.Hide`. Codex: a later-layer-added hidden column must stay (fixed); both bool markers are lost with XAF's model cache on, **deferred to CACHE-001 by the owner** (card body updated). |
| release | a246ad3 | 0.2.0 packed and pushed to `C:\Projects\local-nuget` (Core, Module, Blazor); gate exit 0. |
| CACHE-001 | 9204526 | Docs only: XAF's model cache is WinForms-only (only `WinApplication` overrides `GetModulesVersionInfoFilePath`), so a Blazor host always runs the updaters and the markers issue does not arise there. README and api-notes corrected, WinForms caveats recorded. |
| VIEW-001 | c55bb12 | Nested ListViews (`{DeclaringType}_{Collection}_ListView`) take the element type's columns spec, without the owner back-reference (owner's choice). Sample `OrderLine.Layout.cs`, E2E 1 checks the Lines tab. |
| VIEW-001 | cdb6afa | Views declared in code: `LayoutRegistry.AddDetailView<T>`/`AddListView<T>`, added to the generated layer by `DeclaredViewsUpdater` and marked; XLB005 for blank, taken or conflicting ids. Views existing only in XAFML stay XAF's (their generators never run). Four Codex rounds; the last finding, a repeated startup check not repeating XLB001-003 (default views too), is **RECHECK-001 (1681), deferred by the owner**. |
| E2E4-001 | 813a5a3 | E2E 4 drags Order Date in XAF's Blazor layout editor (pointer drag, saved within the session) and hides Customer with the grid header's Hide This Column; no XAFML write, no restart. Passed gate runs 2 and 3; run 1 failed at the first login (LOGIN-001). |
| BAND-001 | 4a63431 | `.Band(id, b => ..., caption:)`; flat additive spec (owner's choice): `ColumnSpec.Band` + `ListColumnsSpec.Bands`. Updater enables `BandsLayout`, adds bands, sets `OwnerBand`; export follows the grid's display order (per-band indexes, XAF's comparer), drops lookup bands and flattens nested bands with notes. Three Codex rounds, all findings fixed. |
| LOGIN-001 | 08f1f0e | The gate's Login presses Tab after filling the user name (XAF's text editor posts on lost focus, `DxTextBoxAdapter.cs` 82) and retries once with a log line if it stays on LoginPage. Two gate runs passed with no retry. |
| HIER-001 | 55ba749 | `LayoutBuilder<Derived>.Extend<Base>()`, `Extend(spec)`, `InGroup(id, ...)`; the same `Extend` for columns (owner's choice). Sample `ServiceOrder.Layout.cs`; E2E 3 checks SRV-001's groups. |
| RECHECK-001 | bad4952 | A repeated startup check repeats XLB001-003: the updaters' checks are shared as `CheckAgainstView`, each updater marks the node it applied, and the check re-runs them on any view not marked applied (XAF marks a node generated even when its updater threw). Codex: an applied view is not re-checked against the merged model, where a later layer may have removed an editor on purpose. |
| MODELEDITOR-001 | d88b30b | Spike, verdict on the card: a reduced runtime Model Editor for XAF Blazor is feasible on public API. New add-on `XafLayoutBuilder.ModelEditor` (not packaged): "Edit Model" (Tools) opens a tree plus value grid; edits stay pending until Save, which writes the user's differences and calls `SaveModelChanges`; gated by `ModelOperationPermissionRequest`, so the sample's Administrators role now sets `CanEditModel`. Found in the gate: 26.1's warmed-up model caches values and `ClearValue` does not update that cache, so unsaved edits cannot be rolled back (two attempts failed) and a saved Reset shows the old value until the next page load. Three Codex rounds, two findings fixed. |
| MODELEDITOR-002 | 5bf9061 | Warmed-up (collapsed, cached) model built in-process like XAF Blazor's (`WarmedUpModelTests`; needs `BlazorModelMultipleMasterStore`, a cleared shared values cache per warm-up). Save reloads the page: `ClearValue` leaves the value cache stale and no public call refreshes it. The gate found a second DevExpress defect: `ModelDifferenceDbStore` keeps an aspect row whose XML became empty, so a reset localized caption came back; `StoredAspectCleanup` blanks such rows with public API, keeping the store's version guard, only for aspects this save emptied, retried after a failed save while still empty. Five Codex rounds, four findings fixed. |
| MODELEDITOR-003 | 849e0a3 | Tree in the WinForms order (DevExpress's `ModelNodeComparerBase`), captions from `[DisplayProperty]`, modified nodes bold, expand buttons only for node types with children, a bounded breadth-first search; values grouped by category with required/localizable cues, read-only messages and an HTML-encoded description panel. Cosmetics batched to MODELEDITOR-012. Two Codex rounds, one finding fixed. |
| MODELEDITOR-004 | d573de4 | Node operations: add (creatable types as WinForms offers them; a band under a band goes into the bands layout, owned by that band), clone (wherever `CanAddNode` allows), delete, Up/Down (within the owner band) and Reset node. Deletes, moves and node resets pend until Save; added nodes are live with their values written at once, and Save checks required values across every added or cloned subtree. The gate found two framework behaviours: XAF's deferred user-model save (circuit close, the same user's next logon) stores whatever the running model holds, and it first lets the old circuit's views write their state, so the Order grid hid a saved added column (`Index -1`). The controller handles both in `CreateCustomUserModelDifferenceStore`, right before every save: unsaved added nodes are removed, saved edits replayed. Combinations the running model cannot resolve are refused with "save first". Nine Codex rounds, 19 findings fixed, the last round clean. |
| MODELEDITOR-005 | e36049f | Drop-downs for reference and type values built as the WinForms editor builds them ([DataSourceProperty] path, [DataSourceCriteria] via `CriteriaWrapper`, views by class inheritance), field and language suggestions, Go to, Source, Back/Forward, View in Model. The gate sets Order_ListView's DetailView to the compact form through the lookup. DevExpress defect found: a reference loaded from differences lives under its `{Name}_ID` helper value, which `ClearValue` misses; Reset clears it too (support request item 10). Six Codex rounds, every finding fixed with a red-proven test: a lookup edit is the only edit until Save, either order, also on added nodes; the empty choice of an optional reference stores none (`ModelNode.cs` 3115-3126) instead of a reset; a refused move renumbers nothing; a refused edit re-renders its control (value rows keyed by a refusal count). Round 6 clean. |
| MODELEDITOR-006 | ec94400 | Special editors, recognised by the `[Editor]` type name the WinForms Model Editor reads, with no WinForms reference. Criteria values open in `DxFilterBuilder`, the component XAF Blazor's own `CriteriaPropertyEditor` uses, over the `[CriteriaOptions]` type's fields (the public `DxFilterBuilderHelper.GetMembers`, nested by XAF's rule); expressions and multiline strings are text areas, since DevExpress Blazor has no expression editor; ImageName suggests the image names every `ImageSource` offers, with a preview. Masks need nothing: `EditMask` and `EditMaskType` are plain values. Three Codex rounds, every finding fixed with a red-proven test: Apply refuses while the builder's text is invalid (the builder keeps its last valid criteria), EF Core references get nested fields (persistent, not domain components), and the builder is recreated per opening so a draft never carries over to another value. Round 3 clean. The Codex broker was stopped after every review (`~/.claude/scripts/stop-codex-broker.mjs`). |
| MODELEDITOR-007 | f8c1f0d | Validation as the WinForms `ModelValidator` does it (47-93): required and key values checked against pending edits on node change, add and Save; Save lists the missing values per node and warns once about unusable stored differences (`CalculateUnusableModel`). Review P1 fixed: a required reset (or empty required reference) on a node a user created in an earlier session, found through the persisted `IsNewNode`, counts as missing, so a custom DetailView no longer loses its `ClassName`. Six warmed-model tests, four proven red first; gate exit 0; final review clean. |
| MODELEDITOR-013 | 1764257 | 2026-09-14, owner's ask after comparing the Blazor editor with Visual Studio's: tree nodes show the VS Model Editor's icon (first `[ImageName]` on the node's interfaces, else `ModelEditor_Default`) through `IImageUrlService`. XAF Blazor serves monochrome themed variants, so the icons are greyer than in VS. An unknown image name gives an empty URL, now treated as no image (also fixes the image editor's broken preview). |
| GROUP-001 | 5203919 | 2026-09-14, owner: keep it simple, the builder sets how the view opens, then normal XAF. `Column(..., groupIndex:)` and `.GroupPanel()`; a grouped column is written as DxGrid stores it (`GroupIndex`, `SortIndex -1`) and takes no `sortIndex`; export, printer, JSON and `Extend` carry both. Sample `Order_Grouped_ListView`, gate step read from the running sample's DOM. `GroupInterval` left out. |

| APPEAR-001 | 6ea85a3 | 2026-09-14, owner: worth building, in a separate add-on, through its own `ISupportAppearanceRules` method, an id clash with an `[Appearance]` rule a startup error, attribute rules left out of the export. New `XafLayoutBuilder.Appearance` (requires `ConditionalAppearanceModule`): `AppearanceBuilder<T>`, `AppearanceRegistry`, an updater on `AppearanceRulesModelNodesGenerator` that checks XLB006 and XLB008 before it adds anything and keeps spec order as `Index`, a startup check (XLB007 against the builder's layout specs, not the merged model) and the export through the Module's `LayoutCodePrinter.AppearanceExport` hook. Sample Order: bold DarkRed Globex order numbers, DarkBlue Header caption, both read from the running sample before the gate step. |
| MODELEDITOR-003 (review) | 9635c2f | 2026-09-14, owner rejected 003: the grey native buttons did not match XAF. Every native control is a DevExpress Blazor component now (DxButton in primary, outline and text styles; DxSearchBox, DxTextBox, DxMemo; DxComboBox for choices and for suggested values with free text), no "Model" caption (`IsCaptionVisible` override, nothing written to the model). A live check found a value table wider than the panel on column nodes (a long node path; now a fixed layout that wraps) and View in Model opening with focus in the last value editor, scrolled to the bottom (the start node is now selected after the first render); the node header is sticky. The gate picks from the combo box list, which renders in a body-level popup. Gate exit 0, Codex review clean. |

MODELEDITOR-013 and GROUP-001: tests proven red first, 219 unit tests, gate exit 0 after each, one Codex review of
3dbc2a3..5203919 with no findings (so no re-review), broker stopped. Pushed in 71981ae.

APPEAR-001: 26 unit tests proven red first, 244 in total, gate exit 0. The gate found two things first: Playwright 1.49
returns an empty Dictionary from `EvaluateAsync` (see Gotchas), and the appearance check reading Order's broken layout under
`--break-layout` reported that layout error itself, ending the startup before XLB001. Four Codex rounds, seven findings, each
fixed test first: criteria parsed before the updater mutates; XLB007 against layout specs; export skips non-member view items,
inert rules, rules with no targets, and models without Conditional Appearance; the startup memory keyed on LayoutRegistry too.
Round 4 clean, broker stopped after every round. Not pushed. `PackageVersion` stays 0.2.0: the next feed push adds the
`XafLayoutBuilder.Appearance` package and bumps it.

**Versioning (09caaaa):** `PackageVersion` is the version (0.1.0 on the feed), `CHANGELOG.md` holds one
line per change under `Unreleased` until the next feed push, README's "Latest changes" lists the latest
session. The rules are in CLAUDE.md.

**Pushed 2026-09-13:** everything up to and including this handoff commit (after f8c1f0d, MODELEDITOR-007).
211 unit tests pass.

**Next (2026-09-13):** MODELEDITOR-003 to -007 are committed and in Review, waiting for the owner's Confirm Done
(MODELEDITOR-007 was moved there from Doing afterwards, its conclusion citing f8c1f0d). MODELEDITOR-008 (#1700,
localization) is next and unclaimed in Todo; its scope is `docs/model-editor-scope.md` "Localization" (language combo
through `CurrentAspectProvider.CurrentAspect`, `AddAspect`, the localizable values grid). Open question there first:
whether switching the aspect in XAF Blazor is per circuit or changes the process-wide provider. The cards continue
through MODELEDITOR-012 (#1704), same loop: test first, gate, Codex review, stop the broker, commit with exact files.
A gate step that needs a DevExpress component's DOM (MODELEDITOR-006's filter builder) was read from the running sample
first rather than guessed. `docs/devexpress-support-request.md` (thirteen items, still a draft for the owner to send)
is tracked and now public (`extras.jpg`, the RUNTIME-001 screenshot, was removed on 2026-09-15).

**MODELEDITOR-007 review fix (2026-09-13, user delegated implementation):** the first review reproduced a P1: resetting
`ModelClass` on a custom DetailView saved in an earlier session passed validation, removed `ClassName` from its differences,
and made the view disappear on reload. `MissingRequired` now treats required resets and empty required-reference choices
on or below a user-created node as missing, using the persisted `IsNewNode` flag independently of the current session's
added list. An explicit value repairs the edit. This retains the existing conservative rule for newly added nodes:
calculator fallbacks on custom subtrees are not assumed; generated-node and optional-value resets retain their behavior.
Six warmed-model regression/control cases were added; all four refusal cases were proven red before the fix, then the
complete suite passed (211 tests). The solution builds with existing warnings, and the full E2E gate passed (exit 0),
including a refused required reset on a saved custom column followed by a fresh circuit that still has its `PropertyName`.
The error screenshot was inspected; the sample host stopped and freed :5100. Final independent review found no correctness
issues. Logs: `artifacts/modeleditor-007-e2e.log`; screenshot: the E2E output's
`screenshots/e2e-27-model-editor-required-reset.png`. Plan: `docs/plans/2026-09-13-modeleditor-007-required-resets.md`.
All changes are included in this commit. The initial review reproducer's `Review.exe` popup came from dereferencing the vanished
view; the corrected reproducer reported its absence and exited normally.

**Model Editor all the way (owner, 2026-09-13: "the whole nine yards", plus which DevExpress source changes would help,
possibly as a support call).** Scope: `docs/model-editor-scope.md` (what the WinForms Model Editor does). Cards:
MODELEDITOR-003 (#1695, tree and property grid parity, research notes on the card) through MODELEDITOR-012 (#1704,
packaging and the RUNTIME-001 hook); DXSUPPORT-001 (#1693): `docs/devexpress-support-request.md` is drafted and
included in this commit (ten items so far, ClearValue cache and the empty-aspect store row the most important; MODELEDITOR-004
added the deferred save that stores unsaved state and the old views that overwrite saved edits); it is the
owner's to send. RUNTIME-001 default taken meanwhile: the editor may change builder-owned views in a user's own
differences, as XAF's layout editor can. RUNTIME-001 (1688): the facts are on the card (no
runtime Model Editor in XAF Blazor 26.1; the documented one is WinForms-only); allow or restrict stays the
owner's call (decided 2026-09-15: allow). Its screenshot `extras.jpg` was tracked for
RUNTIME-001 and removed 2026-09-15. Not autonomous: SEC-001, REL-001, the BPG LAYOUT cards.

Decided by the owner 2026-09-14 (was an open question from TEST-001): with `FailFastOnLayoutErrors` on, a
non-layout exception from a spec factory keeps ending the startup check at once instead of joining its aggregated
report. It is a bug in spec code, not a layout error, so it surfaces with its own type and stack trace.

The two "no test"/"not established" items further down are resolved: TEST-001 (49382a1) and DIFF-001
(9323f72).

**Environment, 2026-09-13:** each Codex plugin review leaves an MCP server set running under the repo's
broker (auto-memory `gate-and-codex-sequential`). The mcpRoslyn session's broker reached 181 processes
(8.5 GB), one Codex review here was killed for low memory, and the owner reboots after mcpRoslyn's bug-fix
session. Run the gate and a Codex review one after the other, never together, and after each review stop the broker with
`node ~/.claude/scripts/stop-codex-broker.mjs` from the repo root: the plugin keeps it, and every helper a review
started, until the Claude session ends.

## BPG references XafLayoutBuilder (decided 2026-09-13)

XafLayoutBuilder stays the proof of concept for the fluent technique. BPG (the XAF app generator,
C:\Projects\BPG, skeleton C:\Projects\BPGDemo, generated app e.g. C:\Projects\driver) will
**reference** it rather than re-implement it: one copy of the technique, because WLNCentral's vendored
copy drifted and its fixes had to come back by hand. BPG also becomes a source of realistic layout
cases for this repo.

Cards, with board dependencies in this order:

- This board: **PKG-001** (#1655) publish Core, Module and Blazor as NuGet packages with DevExpress
  pinned to 26.1.4 (the repo uses `26.1.*`; BPGDemo pins 26.1.4). The feed is an open owner decision:
  private GitHub Packages recommended, nuget.org only after the "Xaf" naming ticket (SEC-001).
  **CASE-001** (#1656) the intake route for cases found in BPG-generated apps.
- bpg board: **LAYOUT-001** (#1657) skeleton references the packages → **LAYOUT-002** (#1658)
  generator emits `{Entity}.Layout.cs` through Core, replacing `{Entity}Views.cs` (which sets
  `IModelColumn.Index` directly) → **LAYOUT-003** (#1659) structured layout in the spec replacing
  `detailViewLayoutHint` and **LAYOUT-004** (#1660) pipeline gate with fail-fast on →
  **LAYOUT-005** (#1661, Backlog) running-app layout back into the spec.
- BPG still file-syncs TODO.md: a session in the BPG repo must cite the LAYOUT cards there. Nothing
  in BPG, BPGDemo or Driver was changed from this repo.

## Final Codex review follow-up (2026-09-12)

A final Codex adversarial review of the whole findings round (cc42981..ed6637a) returned
"needs-attention" with three findings. Each became a card and went through the same loop: test
first, build, unit tests, E2E gate, Codex working-tree review, commit. All three are in Review.

| Card | Commit | What changed |
|---|---|---|
| RESOLVE-002 | 4f1353f | The resolver caches a type's detail and columns specs separately, and the startup check resolves each view's spec inside that view's own attempt, so a broken DetailView factory no longer hides or costs the same type's ListView and lookup. |
| REG-001 | fe7d9db | **Owner's option (a).** `LayoutRegistry.Register` only stores; a new `Register<T>(Func, Func)` overload takes factories. Validation and the member check run at resolution, inside the updaters and the startup check, so `FailFastOnLayoutErrors` governs a broken registration. The `--break-layout` fixture registers Order with a detail factory whose `Build()` throws plus XLB003 columns, reported together with fail-fast on and logged with it off. |
| GATE-001 | fc85459 | The degraded-mode gate step now carries canaries only a partially applied spec can produce: a "Broken layout" group caption on Customer and a "Broken number" column caption on Order. Proven by running the gate against a simulated APPLY-001 regression one updater at a time: red on each canary, while the older assertions passed. |

Still open after this round:

- **No test covers a spec factory that throws a non-layout exception** (an `InvalidOperationException`,
  say) with fail-fast off. REG-001's fixture throws a `LayoutSpecException`, which takes the other branch
  of the startup check's catch.
- **Not established:** whether XAF ignores or renders a stored difference whose node path the builder no
  longer generates.

## Findings from the WLNCentral integration, fixed (2026-09-12)

`docs/findings-from-wlncentral-integration.md` (cc42981) recorded eight defects found while vendoring the
POC into WLNCentral. Each became a card on the board, was fixed test first, and passed build, unit tests,
the E2E gate and a Codex working-tree review before its commit. All are in Review, waiting for the owner's
Confirm Done. Nothing has been pushed.

| Card | Commit | What changed |
|---|---|---|
| RESOLVE-001 | 7ec9aa3 | Spec factories invoked with `BindingFlags.DoNotWrapExceptions`, so their `LayoutSpecException` reaches callers unwrapped. Tests now reference the Module (`InternalsVisibleTo`). |
| SPEC-001 | ddd1d5b | Structural rules moved into `LayoutSpecChecks.Validate` for detail and column specs, called by both `Build()`s, `LayoutRegistry.Register` and the resolver, so hand-built, `with`-reshaped and JSON specs are checked too. |
| APPLY-001 | c1f921d | Both updaters check everything before they change the model. XLB001/XLB002 live in the pure `LayoutSpecChecks.CheckAgainstView`; XAF marks a node generated even when an updater throws, so the old order left half-applied layouts. |
| CHECK-001 | 79211e9 | The startup check attempts every view and reports all failures in one exception. `--break-layout` now breaks two views (XLB001 + XLB003). |
| DIAG-001 | f2c5047 | XLB001 names `[Browsable(false)]`, `[HideInUI]` and the owner reference; `[VisibleInDetailView(false)]` never removes the view item. |
| CHECK-002 | b133c4b | `XafLayoutBuilderModule.FailFastOnLayoutErrors`, **default off (owner's decision)**: a broken layout is logged to `eXpressAppFramework.log` and the view keeps XAF's own layout; any exception degrades. The sample turns it on in appsettings.Development.json; a new gate step runs the broken fixture with it off. |
| DOCS-001 | 9c9f785 | README and SKILL.md: converting a customised view does not carry its differences over (they target stock node paths); a `FreezeLayout` copy does. |
| DOCS-002 | 90dcdcf | README and SKILL.md: keep the module in its own assembly; `ModuleBase` scans its own assembly for updaters and model resources. |
| DOCS-003 | fece878 | This handoff no longer says the export has no copy button. |

Left open from this round:

- **No test covers a spec factory that throws a non-layout exception during the startup check**, the
  CHECK-002 degraded path Codex flagged and that was fixed. It would need a sample fixture type whose
  factory throws.
- **Not established:** whether XAF ignores or renders a stored difference whose node path the builder no
  longer generates. DOCS-001 claims only that it is not carried over.
- **Backlog on the board, not autonomous work:** SEC-001 (public-repo second look, owner decision),
  REL-001 (xafskills and XafMergerTool, other repositories), and the phase 2 candidates card (CARD-1640).

## Where the plan stands

| Session | Status |
|---|---|
| 1. Solution skeleton, sample module, Blazor host, E2E harness logs in | **done 2026-09-11** |
| 2. Core: builder, spec records, validation, unit tests | **done 2026-09-11** |
| 3. `DetailViewLayoutUpdater` + E2E 1 | **done 2026-09-11** |
| 4. `ListViewColumnsUpdater` incl. lookup + E2E 2–3 | **done 2026-09-11** |
| 5. Registry, interface discovery, startup diagnostics | **done 2026-09-11** |
| 6. Exporter, printer, popup + E2E 4–6 | **done 2026-09-11** |
| 7. SKILL.md, README, docs, screenshots | **done 2026-09-11** |

## XAFLogicExplainer against the sample module (2026-09-12)

Ran `xaflogic extract` against a scratchpad copy of `XafLayoutBuilder.Sample.Module`, to see what a
syntax-only XAF documentation tool makes of a layout that lives in C# instead of XAFML. The copy was
deliberate: `extract` writes `.xaflogic-output` beside the project and has no output flag. The tool
itself is at `C:/Projects/XAFLogicExplainer`.

It reported EF Core, seven entities, no controllers, one XAFML file, and **one customised view**,
which is `ApplicationUser_ListView` from the XAF template. Neither `Order` nor `Customer` appears in
its Model Editor section at all. For every sample view its Screens section prints "generated by XAF,
exists in no file", `Order_DetailView` included, whose layout is fully specified in `Order.Layout.cs`
down to the tab captions and the relative sizes.

That is the evidence for the post. A tool treating XAFML as the source of truth for layout goes blind
the moment the layout moves into C#, and it goes blind silently rather than with an error. The same
move is what makes the layout legible to a language model, which needs no XAFML parser and no
DevExpress licence to read `Order.Layout.cs`.

Two defects are worth proposing upstream, neither of them specific to this project:

- **The base type of a partial class is misread.** Both sample entities come back with
  `ISupportViewLayoutCustomization` as their base type. The real base is `BaseObject`, declared in
  `Customer.cs:9` and `Order.cs:13`. The cause is at `EntityAnalyzer.cs:1105`, which picks the
  primary part with `group.Find(part => part.BaseTypes.Count > 0)` on the assumption that only one
  part declares a base list. When a second partial declares nothing but an interface, the winner is
  whichever part the file enumeration listed first, and `Customer.Layout.cs` sorts ahead of
  `Customer.cs` because uppercase L precedes lowercase c. The repair at line 1125 cannot fire,
  because it only replaces a base type of `object` or empty. Any XAF codebase pairing a hand-written
  `Foo.cs : BaseObject` with a generated `Foo.Generated.cs : IXafEntityObject` hits this, silently,
  with the outcome depending on file names. The fixture shape already exists there as `Shipment.cs`
  plus `Shipment.Generated.cs` in the legacy solution fixture.
- **"exists in no file" over-claims.** `MarkdownDocumentationGenerator.cs:587` renders that phrase in
  both languages when all it establishes is that no XAFML node defines the view. Honest wording is
  that no Model Editor customisation was found. One string, and it stops the over-claim for every
  code-first layout scheme rather than only this one.

Not worth proposing: teaching the extractor to read fluent layout builders. That is bespoke support
for a scheme with one user, and its CONTRIBUTING asks for the reduced pattern rather than special
cases.

If this is ever picked up, `origin` there is `peopleworks/XAFLogicExplainer`, a third-party upstream,
with the `MBrekhof` fork as `fork`. So it is a branch on the fork and a pull request upstream, with
no assistant attribution in the commits or the pull request body. It belongs in a session rooted in
that repository, which carries its own instructions and build gate. Nothing was changed there; the
run was read-only.

## Codex review of the review points (2026-09-12)

Codex found five issues in that batch; all five are fixed and the gate is green through E2E 9.

- **`async void` action handlers.** XAF runs an Execute handler synchronously and considers the
  action done when it returns, so a denied clipboard, a failed module import or a dead circuit
  escaped XAF's error handling. Both add-on actions now share
  `LayoutCodeActionController`: one task that never throws, a busy flag so a second click cannot
  start a second run, `JSDisconnectedException` and cancellation swallowed deliberately, anything
  else reported through `ShowMessage` (itself guarded, since reporting needs the circuit too).
- **Catch-all id collisions.** `Build()` only compared the `Unplaced` group id with other group
  ids, so a root-level *item* with the same name passed validation and then failed inside XAF with
  a duplicate sibling id. It now checks every root node id. Two tests cover it, including the case
  that stays legal (a member of the same name nested inside a group).
- **The startup memory was too coarse.** Keyed only by application type, it suppressed the check
  for a later application whose registered specs had changed. The key now includes a registry
  version that `LayoutRegistry` bumps on every change, the run happens under a lock so "once" holds
  under concurrent starts, and `LayoutStartupCheck.Reset()` exists for tests.
- **The export dropped `.Unplaced(...)`.** Exporting a class that opted in printed its catch-all
  group as ordinary items, so adopting that file silently restored the strict rule. The applier now
  stamps the group it generates and the exporter turns it back into the policy call, leaving its
  members out of the hidden list. E2E 5a asserts Customer's export equals `Customer.Layout.cs`.
- **The pre-run cleanup broke a fresh machine.** It queried the sample database before the app had
  ever created it. It now treats "no catalog" and "no such table" as first run and carries on,
  while still surfacing real connection and permission faults.

## Review points (2026-09-12)

Four points from the owner's read of the finished repository, all applied:

- **The copy button, and the download.** `XafLayoutBuilder.Blazor` is a new optional add-on: one
  module and two controllers. Copy uses `navigator.clipboard.writeText` through XAF's
  `IXafJSRuntime` with no JavaScript file; Download ships one small JS module in the add-on's
  `wwwroot`, because a server-side action cannot start a browser download and Chrome blocks
  top-level `data:` navigation. The gate downloads the file and compares it with the popup text.
  The Module stays platform neutral. The button could not go inside the export popup after all:
  XAF Blazor's popup for a non-persistent object renders only its own OK and Cancel, so the action
  sits next to the export in the Tools tab. Both paths share `LayoutCodePrinter.ForView`, and the
  gate asserts the clipboard holds exactly what the popup shows.
- **Startup check once per process.** A static set of application types that already passed, so
  the forced generation no longer repeats for every Blazor circuit. Only a completed run counts.
- **XLB002 opt-in.** `.Unplaced(UnplacedMembers.AppendToGroup("Other"))` collects whatever a layout
  does not mention into one captioned group at the end of the form. Strict stays the default and
  the docs say why. The sample's `Customer` uses it, and the gate asserts City lands there.
- **GeneratedIndex comment.** The updater now names the E2E assertion that catches a DevExpress
  rename, so whoever hits it knows where to look.

Two harness fixes fell out of this: the gate clears Admin's left-over user model before starting
(an aborted run used to poison the next round trip), and the clipboard comparison ignores line
endings and the timestamped comment.

## Session 7b result (Codex final review follow-up, 2026-09-12)

Codex confirmed all four earlier findings closed, and raised eleven new ones. Seven were real
defects in the new exporter and startup check; all seven are fixed:

- **The export omitted the namespace.** The printed partial class declared a different type from
  the business class, so pasting it did not compile. `CSharpLayoutPrinter.PrintClass` now takes the
  namespace and emits a file-scoped `namespace`; the controller passes `type.Namespace`.
- **The printer could emit invalid C#.** Captions are now escaped for newlines, tabs and control
  characters, a member whose name is a C# keyword gets the `@` prefix, and an empty group or tab
  set prints `_ => { }` instead of `g => g`, which is an expression and does not convert to
  `Action<GroupBuilder<T>>`.
- **Export could turn a group caption off.** A caption equal to XAF's computed default was dropped,
  but the applier only shows a caption for a captioned, collapsible or tab group, so a plain group
  lost its header on the way back. The exporter now prints such a caption unless the group is
  collapsible or a tab.
- **Export silently dropped a customised root group.** The sole root group is only unwrapped when it
  is the stock plain `Main`; anything else is exported as an ordinary group.
- **The action exported the default views, not the one in front of the user.** It now exports the
  view it runs on and fills the other half from the defaults, and the printed comment names all
  three view ids.
- **Model node ids were printed as member names.** Both halves now read `PropertyName`, and a member
  bound to a nested path such as `Customer.Name` is skipped with a comment instead of printed as
  code that would not compile or would throw.
- **The startup check followed configurable default views.** It now resolves the same fixed
  `{Type}_...` ids the updaters handle, and a missing lookup view with a lookup spec is XLB004
  rather than silently skipped.

Two weak assertions in the gate were tightened, which is how the namespace bug would have been
caught: the round trip now also asserts the namespace, the class header and the view-ids comment,
code is compared line by line instead of with all whitespace removed (squashing also ignored
differences inside string literals), and E2E 5 asserts OrderDate inside the Details block rather
than anywhere after it. Four printer unit tests were added, 36 in total.

Two findings were answered with documentation rather than code, deliberately:

- **A hidden column loses its sort order.** Keeping it would mean either a new builder argument or
  leaving the stock display-member sort in place, which is what the applier clears on purpose. The
  README and the skill now say so.
- **A host without a security system shows the action to every user.** Such an application has no
  roles to ask, and the debugger or `EnableExport` condition still gates it. Documented in the
  controller, the README and the skill.

Codex also confirmed clean: the popup's ObjectSpace ownership, the `EnableExport` static for a
single-host process, `NodeCount` as the forcing mechanism, index ordering, the `TabFor` heuristic
and invariant number formatting.

## Session 7 result

- `README.md` rewritten: what it is, the section 4 example, how to run, how to adopt it, the
  diagnostics table, screenshots, and a limitations section that lists every gap honestly
  (scope decisions, export verbosity, engineering caveats).
- `docs/how-it-works.md`: the design for XAF developers. Layer table, both updaters, discovery,
  startup check, exporter and printer, the user layer in XAF Blazor, testing, and a decisions log
  that says which choices came from the owner and which from the Codex reviews.
- `skills/xaf-layout-builder/SKILL.md` finalised: setup, full surface, build-time rules,
  diagnostics, the "when you change a business class" checklist, and the export. Two agent traps
  are called out: the `{Type}.Layout.cs` partial must import only `XafLayoutBuilder.Core`
  (`FlowDirection` and `ColumnSortOrder` also live in DevExpress namespaces), and a property added
  to a class with a layout must be placed or hidden.
- `docs/screenshots/` holds seven pictures from a real gate run, referenced by the README. The
  `.gitignore` rule `**/screenshots/` was removed; it would have hidden them (the E2E's own
  screenshots are under `bin/`, already ignored).
- `CLAUDE.md` updated to the finished repository.
- **New in the gate, E2E 5a:** exporting the untouched layout reproduces `Order.Layout.cs` modulo
  whitespace, and every column the source hides is hidden in the export. This is the start
  document's section 6 round-trip property, which section 8 wanted as a unit test; the exporter
  needs a live Application Model, so it is asserted here instead.
- **Bug found by that check:** column captions were exported through `HasValue`, which misses
  localizable values (the same trap already fixed for group captions). A column caption was
  silently dropped. Fixed by comparing with the member caption XAF falls back to, and covered by a
  new sample spec: `Customer.Layout.cs` has `.Column(x => x.Name, caption: "Customer name")`, and
  E2E 5a asserts both the rendered header and the round trip.

## Open points

- **Public on GitHub:** https://github.com/MBrekhof/XafLayoutBuilder, owner account `MBrekhof`,
  MIT licensed. The commit messages were rewritten before the first push to drop the assistant
  attribution trailers and session links, so that history differs from any older local clone.
  Worth a second look now that it is public: the sample carries the XAF template's demo
  `UrlSigningKey` in `appsettings.json` and seeds `Admin` with an empty password in Debug builds,
  and the repository name contains "Xaf", which is the subject of an open DevExpress ticket about
  naming and publishing terms for a sibling repository.
- **Codex has now reviewed every session.** The final review of 2026-09-12 confirmed the session 4b
  fixes and raised eleven items on sessions 5 to 7; see "Session 7b result" for what was changed and
  what was answered with documentation.
- **Release step (start document section 11):** copy `skills/xaf-layout-builder/SKILL.md` into
  `xafskills`, and consider the `XafMergerTool` "export as builder C#" option that references
  `XafLayoutBuilder.Core`.
- **Phase 2 candidates**, unchanged from the start document plus what the sessions added:
  hierarchy composition (`Extend<TBase>()`), ListView bands, nested member paths, localised
  captions through message keys, a `spec.json` loader so a generator can ship layouts as data; and from
  here: an in-process XAF Application Model in the unit tests, so the updaters and the exporter can
  be tested without the E2E; driving the Blazor layout editor's drag and drop in E2E 4; exercising
  `FreezeColumnIndices`, which is currently reasoned from source only.
- **Known gaps kept as limitations** (all in the README): copying and downloading are separate
  actions in the optional `XafLayoutBuilder.Blazor` add-on rather than buttons inside the export
  popup (XAF Blazor renders only OK and Cancel there), only the default views are handled, and only XAF 26.1.4 Blazor with EF Core and
  LocalDB was tested.
- **XAFLogicExplainer reported nothing of the builder layouts**, and two upstream defects
  turned up while checking why; see the 2026-09-12 section above for the cause, the file and
  line of each, and what a pull request would have to respect. Nothing in that repository was
  changed.
- **Task state is on ContextBoard** (project XafLayoutBuilder, id 32), board-only: no TODO.md. The
  open points above are mirrored there as SEC-001, REL-001 and the phase 2 candidates card.

## Session 6 result

- `CSharpLayoutPrinter` (Core): `PrintDetail`, `PrintColumns`, `PrintClass`. The section 4 example
  is a fixed point: builder -> spec -> print reproduces its own source byte for byte (tests).
- `LayoutExporter` (Module): merged model -> spec for the DetailView (root "Main" unwrapped, skipped
  non-editor items reported) and for ListView + lookup. Only explicitly stored values are exported
  (`HasValue`), except captions, which are localizable and are compared with XAF's default rule
  instead (see api-notes; the column half of that was fixed in session 7).
- `ExportLayoutController` (Module): "Export Layout To Code" in the Tools category on any object
  view; active for administrators (`ISecurityUserWithRoles` + `IPermissionPolicyRole.IsAdministrative`,
  hence the new `DevExpress.Persistent.Base` reference) and only with a debugger or
  `XafLayoutBuilderModule.EnableExport`. The sample host sets it from
  `XafLayoutBuilder:EnableExport` in appsettings.Development.json. The popup is a DetailView of the
  non-persistent `LayoutCode` (one unlimited string). **No copy button**: that needs Blazor JS
  interop, which the platform-neutral Module cannot host; select-all/copy in the memo does the job.
- `LayoutBuilder<T>.Item(...)` at root level added so exported layouts with root items compile.
- E2E 4-6 pass. **Deviation from section 8:** E2E 4 does not drive the Blazor layout editor (drag
  and drop only); it writes the user-layer XAFML XAF's editor would persist, with the host restarted
  around the write because XAF Blazor's deferred user-model save otherwise overwrites the row. E2E 5
  exports and asserts OrderDate under Details; E2E 6 deletes the rows, restarts, and asserts the
  builder layout is back.
- Exported columns list every unshown column as `.Hide(...)` except the key. Hidden and
  unmentioned are the same thing in the model; documented in SKILL.md.

## Session 5 result

- Registry and interface discovery were already in place since session 3; this session added
  the missing piece: `LayoutStartupCheck.Run` (hooked to `XafApplication.SetupComplete` in
  `XafLayoutBuilderModule.Setup`) enumerates `Model.BOModel`, and for every type with a spec
  touches `DefaultDetailView.Layout`, `DefaultListView.Columns` and, with a lookup spec,
  `DefaultLookupListView.Columns`. Touching `NodeCount` makes XAF generate the nodes, which runs
  the updaters, which throw XLB001-003. XLB004 if a spec'd type has no default view.
- **In XAF Blazor this is a real process-level startup failure.** The template host builds the
  application (and its model) while the host starts, so a broken layout throws from
  `OnSetupComplete` as an unhandled exception and the process exits before listening. Verified by
  hand and by the gate.
- Fixture: `Customer.InternalCode` (`[Browsable(false)]`) and `BrokenLayouts.Register()` in the
  sample module, wired to the host's `--break-layout` argument (a command-line switch, not an
  environment variable). The gate's last step starts the host with it and asserts: process exits
  non-zero, nothing serves on :5100, output contains `XLB001 Customer_DetailView ... 'InternalCode'`.

## Session 4b result (Codex review follow-up, 2026-09-11)

- Column index now goes through the generator's own mechanism (`GeneratedIndex` value + cleared
  `Index`), so `IModelListView.FreezeColumnIndices` set by an admin keeps later-added listed
  columns hidden, exactly as for stock columns. api-notes revised accordingly.
- Hidden members without a stock column (typical in the lookup view) now get a column with index
  -1, so the chooser can offer them.
- Spec immutability closed for real: list properties freeze in their `init` accessors (covers the
  constructor, JSON and `with { }`), and `Frozen()` always copies, so a caller's
  `ReadOnlyCollection` over a mutable list is not aliased. Two tests added (28 total).
- E2E 1 asserts the tabbed group holds exactly Lines, Attachments in that order. E2E 2 now fails
  when the Column Chooser menu item is missing instead of logging and moving on.
- api-notes corrected: the lookup generator tests `IsVisibleInLookupListView` (not
  `VisibleInListView`) and falls back to the full column set when nothing was generated.
- `skills/xaf-layout-builder/SKILL.md` drafted with the current surface.

## Session 4 result

- `ListViewColumnsUpdater` (registered after the detail updater): applies the spec to
  `{Type}_ListView`, and to `{Type}_LookupListView` when the spec has `.Lookup(...)`. Listed
  columns get their order, `Width`, `Caption`, `SortOrder`/`SortIndex`; every other stock column
  (hidden or just unmentioned) is not shown and its default sort cleared. Unlike the DetailView
  there is no XLB002 equivalent: an unmentioned member is still reachable through the column
  chooser, nothing vanishes.
- **Found by the fail-fast on the first run:** XAF's lookup ListView only generates columns for
  the display property and members visible in lookups, so `Customer` had no column in
  `Order_LookupListView`. The updater now adds a missing column the way the stock generator does
  (`AddNode<IModelColumn>` + `PropertyName`); XLB003 remains for collections and unknown members.
- Sample: `ServiceOrder.OriginalOrder` (reference to `Order`) added so E2E 3 has a lookup editor
  that targets `Order_LookupListView`; the aggregated `OrderLine.Order` back-reference is hidden
  by XAF in the nested detail, so it could not serve. Seeded for SRV-001 on a fresh database only.
- E2E 2 passes: headers Number, Customer, Order Date; rows ORD-003, ORD-001, SRV-001, ORD-002
  (OrderDate descending); header context menu → Column Chooser lists Sync Token (and ID, Notes).
- E2E 3 passes: SRV-001 detail → Original Order editor → edit mode → dropdown shows a grid whose
  header row is exactly Number, Customer.
- The session's original Index decision (set `IModelColumn.Index` directly) was **superseded by
  session 4b** after the Codex review; see there and `docs/api-notes.md`.

## Session 3b result (Codex review follow-up, 2026-09-11)

- XLB002 strictness **confirmed by the owner**: unplaced-and-unhidden members fail at startup.
- Fixed from the review: a group and an item with the same id under one parent now fail at
  `Build()` (XAF sibling-uniqueness; parent/child reuse as in `TabFor` stays legal); spec lists
  are frozen copies (`ReadOnlyCollection`), so a registered spec cannot be mutated through a cast,
  and deserialised specs are frozen too; `LayoutRegistry.Register<T>` throws when the spec names
  a member `T` lacks; tests for group `RelativeSize`/`Image`, nested `Tabs`, `Tab(id, ...)`,
  column captions, `Members()`; E2E 1 now also asserts no SyncToken element exists and that the
  three top-level nodes are Header, Details, Tabs by DOM inspection.
- Carried to session 5 and done there: XAF generates view nodes lazily, so XLB001/XLB002 fired on
  first open of the DetailView rather than at application start.

## Session 3 result

- Section 7 verified against dxdocs + installed 26.1 source; everything recorded in
  `docs/api-notes.md` (generator names, updater signature, layout interfaces, columns model,
  model-cache caveat, column Index handling for session 4).
- `XafLayoutBuilder.Module`: `DetailViewLayoutUpdater` (registered in `AddGeneratorUpdaters`),
  `LayoutRegistry.Register<T>(detail, columns)`, internal `LayoutSpecResolver` (registry first,
  then `ISupportViewLayoutCustomization` via the interface map, cached per type).
- Sample `Order` implements `ISupportViewLayoutCustomization` in `Order.Layout.cs` with the
  section 4 layout verbatim.
- E2E 1 passes: SyncToken absent from the form, groups in builder order, Notes inside a
  collapsible group (header has the toggle button), Header group captioned but not collapsible.

### Decisions taken in session 3

- **XLB002, strict by default:** a visible member that is neither placed nor hidden makes the
  updater throw at startup, naming the members. Confirmed by the owner in session 3b.
- **Derived classes keep XAF's default layout.** `ServiceOrder` inherits `Order`'s static
  interface implementation, but the resolver only applies a spec whose `TypeName` matches the
  exact type. Hierarchy composition is phase 2 per the start document.
- **`Collapsible()` forces the caption on** (Blazor renders the toggle in the header). A group
  without an explicit caption and with one item shows that item's caption as header (XAF default).
- Unit-level coverage of the applier is nil: `ModelNode` cannot be built outside an XAF
  application, so the E2E is the only test of the updaters (and, since session 6, the exporter).

## Session 2 result

- `XafLayoutBuilder.Core` (still zero DevExpress references): `LayoutSpec.cs` (records, enums,
  `LayoutSpecException`, `ISupportViewLayoutCustomization`), `LayoutBuilder<T>` with
  `GroupBuilder<T>` / `TabsBuilder<T>`, `ListViewColumnsBuilder<T>`, `LayoutSpecJson`.
- Build-time rules from section 4 all throw `LayoutSpecException`: item placed twice, item placed
  and hidden, group id reused (checked across nesting and tabs), non-simple member lambda
  (rejected at call time, not at Build). Column equivalents: listed twice, listed and hidden,
  `Lookup()` inside `Lookup()`.
- 16 xUnit tests: the section 4 example for both builders, every rule, JSON round trip with
  `$type` discriminators (`group` / `tabs` / `item`) and enums as strings.
- Methods beyond section 4 (nested `Group`/`Tabs`, `RelativeSize`, `Image`, `Tab(id, ...)`,
  `Column(..., caption:)`) are documented in the skill and tested since session 3b.
- Codex review of session 1 found one gate weakness: the E2E accepted any process serving
  :5100. Fixed: the harness now refuses to start if :5100 already answers, and gives up as soon
  as its own host process exits.

## Session 1 result

- Solution from the `dx.xaf` 26.1 template (Blazor, EF Core, SQL Server, password auth, no
  extra modules), retargeted to net10.0 / EF Core 10.0.11 like XafReportScheduler.
- Sample entities: `Customer`, `Order` with `Number, Customer, OrderDate, Notes, SyncToken,
  Lines, Attachments` (the exact members section 4 of the start document uses),
  `OrderLine`, `OrderAttachment`, `ServiceOrder : Order`. Seeded: 2 customers, ORD-001..003,
  SRV-001, one line each.
- E2E gate (exit 0): build, start on :5100, log in as Admin, Order ListView shows ORD-001 and
  SRV-001, ORD-001 DetailView binds with the default XAF layout.
- Unit tests: one placeholder test so `dotnet test` is green; session 2 replaced it.

## Gotchas found along the way

- .NET 10 SDK creates `.slnx`, not `.sln`; the E2E `FindRepoRoot` looks for `*.slnx`.
- `.dxbl-grid-data-row` (the grid row class XafReportScheduler's harness used) does not match
  in 26.1. Wait on seeded text instead.
- After navigating to `Order_DetailView`, `NetworkIdle` fires while the ListView is still
  rendered. Wait for an `input` whose value is the seeded key before reading the DOM.
- The template's `DatabaseVersionMismatch` handler only auto-updates with a debugger attached;
  changed to `#if EASYTEST || DEBUG` so the headless E2E run updates the schema.
- Grid header cells carry the filter button's accessibility text; strip "No filter applied" before
  comparing captions.
- The login form occasionally rejects the first fill ("The user name must not be empty") when the
  Blazor circuit is still connecting; the harness verifies the bound value before submitting and
  the failure has not recurred since.
- LocalDB can hand back a dead named pipe on the first query after the gate kills the host ("The
  pipe has been ended"). The harness turns connection pooling off and retries a failed query once.
- .NET's command-line configuration reads `--key value`, so a bare switch such as `--break-layout`
  swallows the next argument as its value. Put configuration overrides
  (`--XafLayoutBuilder:FailFastOnLayoutErrors=false`) before it.
- XAF traces to `eXpressAppFramework.log` beside the host executable, a file that grows across runs;
  a check that reads it must search only what its own run appended.
- mcpRoslyn does not pick up a `.csproj` change made during a session. After the Tests project gained
  a ProjectReference to the Module, `find_references` missed the test-project callers until
  `reload_workspace` was run (Tests went from 1 to 2 project references and from 11 to 14 documents).
  Reported to the mcpRoslyn maintainers. Run `reload_workspace` after any project-file change.
- Playwright 1.49 for .NET returns an empty `Dictionary<string, string>` from `EvaluateAsync` for a JS object (probed
  with a scratch console app on 2026-09-14, after APPEAR-001's first gate run died on a missing key); return `string[]`
  pairs instead, as the rest of the gate does.
- Everything else XAF-specific is in `docs/api-notes.md` with file and line references.
