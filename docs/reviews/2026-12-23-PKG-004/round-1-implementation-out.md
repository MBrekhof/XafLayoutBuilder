# PKG-004, round 1 (implementation): the reviewer's report, abridged

No DevExpress 26.2.3 change was found that breaks or silently alters the four packages. No builds or tests were run by
the reviewer. The tree changed during the review (`Program.cs`, `docs/api-notes.md`); the live tree was reviewed.

## Findings

1. **SHOULD-FIX, VERIFIED: the packed 0.4.0 packages name the wrong source commit.** They were packed from the
   uncommitted tree, so each nuspec names 278e6c0, the DevExpress 26.1.6 source. The feed refuses the same version twice.
   Fix: commit, pack again, check the nuspec's commit, then push.
2. **SHOULD-FIX, VERIFIED: the gate failed on 26.2.3 while api-notes said it passed unchanged.** Run 1 timed out on "Hide
   This Column" (`Program.cs:414`). 26.1 used XAF's own column menu (`GridColumnContextMenuAdapterBase.cs:137`); 26.2 uses
   DxGrid's built-in one (`DxGridListEditor.cs:257-258`), "Hide Column". Test only. Fixed in the tree during the review;
   the rerun had not finished. Fix: wait for exit 0; say that the menu was replaced, not one text.
3. **SHOULD-FIX, VERIFIED: false statements about sibling repositories' versions.** `CLAUDE.md:28`,
   `Directory.Build.props:4` (BPGDemo), `SESSION_HANDOFF.md:17`, and 157 unit tests where it is 160 now.
4. **SHOULD-FIX (minor), VERIFIED: the reason for the Cryptography.Xml pin is wrong on 26.2.3.** `DevExpress.ExpressApp`
   26.2.3 requires 10.0.16 itself. Fix: remove the pin or correct the comment.
5. **ACCEPTED-RISK, VERIFIED: applications on 26.1 do not get EXPORT-002**, which first ships in 0.4.0. The DX-001 line
   names a range no released package has.

## DevExpress behaviour the packages rely on, 26.1 against 26.2

Unchanged: the `GeneratedIndex` constant and `Get_Index`; the generator run (still marked done if an updater throws) and
updaters running after generation; the layout generator and `Main`; the lookup and nested-view values; the appearance
rules generator; `IXafJSRuntime`.

Changed, no break found: the value cache is keyed by a name id (`Core/ModelValueNameCache.cs`); `ClearValue` refreshes
the cached value; appearance criteria can be compiled and rules are indexed by target.

## Assumptions without a test

- Compiled appearance criteria give the same result as interpreted ones (DevExpress behaviour).
- The packed packages restore and run in a separate 26.2.3 application.
- Later 26.2 patches keep the internal `GeneratedIndex` name; the gate would catch it at the next version move.

BLOCKING: 0, SHOULD-FIX: 4, ACCEPTED-RISK: 1
