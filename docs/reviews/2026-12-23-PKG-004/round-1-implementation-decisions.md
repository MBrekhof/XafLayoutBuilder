# PKG-004, round 1 (implementation): decisions

- **Reviewer:** in-session Anthropic subagent (session model, Claude Opus 5.6), fresh context. A first run on Mistral Vibe
  failed after 0.2 minutes: monthly quota used up until 2027-01-01.
- **Cost:** 6.1 minutes, 37 tool calls, 274,464 tokens in total (input/output split and price not given by the tool).
- **Counts:** B/S/A 0/4/1. No earlier rounds.

| Finding | Decision | Reasoning | Where |
|---|---|---|---|
| 1. Packages name commit 278e6c0 | TAKEN | Seen in the nuspec's `repository` element. | Packed again from the release commit |
| 2. Gate red, api-notes said unchanged | TAKEN | Run 1 exit 1, run 2 exit 0 with 102 assertions. DxGrid's menu confirmed in the 26.2 source. | `Program.cs`, `docs/api-notes.md` |
| 3. Sibling repositories' versions | TAKEN, except `CLAUDE.md:28` | That sentence is left for Martin; it is true again once XafModelEditor takes DX-003. | `Directory.Build.props`, `SESSION_HANDOFF.md` |
| 4. Cryptography.Xml pin | TAKEN | Pin removed; restore still resolves 10.0.16 and no project has a vulnerable package. | Blazor and Sample.Module csproj |
| 5. 26.1 applications lack EXPORT-002 | TAKEN | Now said in the changelog; the DX-001 range is marked superseded. | `CHANGELOG.md` |

**Fixed after the last review:** the pin removal and the wording above. The build, 160 unit tests and the gate ran again
on that tree.
