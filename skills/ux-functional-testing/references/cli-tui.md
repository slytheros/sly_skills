# CLI and TUI interfaces

## Establish the consumer contract

MUST identify supported shells/OSes, command grammar, input sources, configuration precedence, and external effects.
MUST distinguish human and scripted consumers.
SHOULD reuse native subprocess, PTY, and project test facilities.
SHOULD apply [CLI Guidelines](https://clig.dev/) as conventions.
MUST preserve explicit product contracts when conventions differ.
MUST label convention-based concerns accordingly.

### Walk a CLI workflow

SHOULD start with a task in the user's words and follow it through the installed CLI when available.
Use the product contract for expected behaviour and shell conventions as prompts for usability inspection.

For each primary CLI task, SHOULD record what the intended user already knows and try the simplest documented invocation.
Even when the invocation succeeds, SHOULD examine every required value and choice, including names or modes introduced by the CLI.
Check whether each input expresses the user's goal, resolves real ambiguity, or could be safely inferred from information already supplied.
Check whether option names describe what the user supplies and whether the help shows the common invocation.
For proposed defaults, check ambiguity, collisions, and consequential effects. Keep explicit choices or overrides where they matter.
See the [worked usability finding](usability-inspection.md#worked-cli-finding) for an example.

Use a disposable project for this example with the fictional `docpack` CLI.
The task is to create a handbook bundle and verify that it matches the current source files.

1. **Discovery.** Start with the task and the executable name. Follow `docpack --help` and subcommand help to find how to build and check a bundle. Record any command, option, or term you had to guess or look up elsewhere.
2. **Handoff.** Build a bundle and pass the reported artifact path to the check command. Verify that the output makes clear which project and bundle were used, what each command established, and what action is available next.
3. **Recovery.** Edit a source file and check the old bundle. If the contract requires freshness, verify that the diagnostic identifies the mismatch and explains how to recover. Follow that guidance, check the replacement bundle, and verify that recovery preserved the edited source files.
4. **Scripted use.** Repeat the build and check in a fresh fixture without a TTY and with stdin closed. Where structured output is supported, parse stdout with an intended consumer. Verify that both commands terminate as documented and that exit status, reported outcome, and resulting files agree.

SHOULD record whether the advertised recovery worked and where the evaluator needed outside knowledge.
MUST require participant evidence for claims about what users understand or can complete.
SHOULD use [workflow enforcement](workflow-enforcement.md) for detailed checks of prerequisites and artifact selection.

## Select and execute cases

| Area | Required checks when relevant |
|---|---|
| Discovery | Test help, subcommand help, no arguments, unknown commands/options, examples, and typo recovery. Verify documented recovery works. |
| Parsing | Test missing/repeated/conflicting options, option terminators, hyphen-prefixed values, empty strings, spaces, Unicode, and boundaries. |
| Results | Capture exit status, stdout, stderr, and resulting state separately. Verify machine output and actionable diagnostics. |
| Composition | Test pipes, redirects, empty input, early-closing consumers, and machine-readable modes. Check for corrupting prompts, colours, progress, or logs. |
| Interaction | Test TTY/non-TTY modes, EOF, defaults, invalid answers, confirmation, and cancellation. Check for inaccessible prompts and hangs. |
| Configuration | Test defaults, file/env/flag overrides, malformed configuration, explicit empty values, and working-directory changes. Verify documented precedence with conflicting values. |
| Filesystem | Test missing/readonly paths, existing outputs, overwrite refusal, unusual names, partial writes, and retries. Verify that rejection preserves protected content. Check permitted rejection effects against the contract. |
| Lifecycle | Test interruption, timeout, repetition, partial completion, and recovery. Inspect child processes, remote outcomes, and partial artifacts. |
| TUI | Test keyboard navigation, focus, shortcuts, back/escape, scrolling, resize, narrow terminals, and long text. Verify redraw and terminal restoration. |

SHOULD pass arguments as an argv array unless shell behaviour is under test.
MUST use disposable data and configuration.
MAY pass isolated directories through supported application overrides.
MUST NOT repurpose shell HOME or other system variables for test bookkeeping.
MUST bound command duration and retained output.
MUST inspect remaining processes after a timeout.
MUST reconcile uncertain state-changing outcomes before retrying.

SHOULD use a PTY for prompt and TUI checks.
MUST NOT claim interactive rendering or terminal restoration from pipe-only tests.
SHOULD test progress during actual work.
MUST label help-only checks as discovery coverage.

### Exercise preview and resume

SHOULD identify the state that a documented no-write preview promises to preserve.
SHOULD capture the relevant state before the preview.
SHOULD run the preview.
SHOULD verify the promised invariants after the preview.
SHOULD interrupt a resumable operation at a documented checkpoint in an isolated environment.
SHOULD reopen the interface.
SHOULD verify the offered next action against the persisted checkpoint.
SHOULD resume if the documented continuation permits it.
SHOULD verify the final state against the contract.
SHOULD verify that previously completed effects are preserved without duplication where required.

## Retain evidence

MUST record executable/build, relevant OS/shell, working directory, argv, inputs, configuration, TTY status, exit status/signal, and separated streams.
SHOULD retain before/after artifact evidence.
MUST remove credentials from arguments and environment records.
MAY use hashes or minimal diffs for sensitive files.
MUST provide safe reproduction commands with correct shell quoting.

## Limit claims

MUST evaluate exit codes and output against the intended consumer.
MUST check whether error output accompanies an incorrect success exit.
MUST NOT require friendly prose from a machine-readable mode.
MUST NOT infer screen-reader usability, redraw, or terminal restoration from incomplete transcripts.
MUST identify unavailable PTY and OS coverage.
