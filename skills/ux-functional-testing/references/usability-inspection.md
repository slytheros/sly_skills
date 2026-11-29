# Usability inspection

## Inspect a selected journey

1. Record the intended user, their goal in their own words, what they already know, the starting state, and the observable outcome they need.
2. Follow the journey through its documented entry point. Observe what the interface asks the user to know, supply, and decide. Capture first-use cues before reading implementation or test scripts that reveal the path.
3. Revisit consequential steps with the relevant prompts below. Include applicable waiting, failure, cancellation, and recovery states within the selected coverage. Capture the exact label, message, required input, or absent feedback and the resulting state.
4. Record findings with the [report reference](report.md). Where multiple evaluators are available for a higher-risk journey, have them inspect the same scope independently before consolidating findings.

Sources are [Nielsen's ten usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) and [NN/g's evaluation procedure](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/).

## Apply Nielsen's heuristics

| Heuristic | Inspection prompt |
|---|---|
| Visibility of system status | After an action, what tells the user whether work started, is still pending, completed, or failed? Can they identify the resulting state? |
| Match with the real world | Do labels and inputs use the user's terms and information? Which decisions require knowledge of internal names or mechanisms? |
| User control and freedom | Can the user back out, cancel, or undo where appropriate? What happens to their work after they do? |
| Consistency and standards | Do similar actions use consistent terms, syntax, and effects across the journey? Do they follow relevant platform conventions? |
| Error prevention | What prevents the wrong target, a duplicate submission, or an invalid choice? Does the interface surface consequential ambiguity before commitment? |
| Recognition over recall | At the point of action, are valid options and current selections visible or easy to retrieve? What must the user memorize or invent? |
| Flexibility and efficiency | Can a first-time user complete the common task with known inputs? Can a repeat user use an appropriate shortcut or give an explicit override? |
| Minimalist design | Which unrelated controls, fields, or output compete with the next action or the task result? |
| Error diagnosis and recovery | Does a failure identify what went wrong, what changed, and what to do next? Follow the correction and verify the recovered state. |
| Help and documentation | Can the user find a relevant example where they need it? Does it work from the documented starting state? |

For a browser export, exercise a failed attempt and inspect whether the interface explains if a file was created, keeps valid selections, and offers a usable retry. Follow the [browser accessibility guidance](browser.md#inspect-accessibility-and-usability) for keyboard, focus, and status announcements.

For a developer calling an API, start from the public examples and the identifiers the developer already has. Where a request is rejected, check whether the response identifies the input to fix and gives enough information for a valid retry. Verify side effects using the [API guidance](apis-libraries.md).

## Walk through first-time use

Use a cognitive walkthrough for first-time tasks and unfamiliar recovery. Identify the expected actions separately from what the intended user knows. At each step, ask:

1. Would the user know the next thing they need to accomplish?
2. Would they notice the action that lets them do it?
3. Would they connect that action with their goal?
4. After acting, would the feedback show progress or completion?

Record the interface evidence and the assumed knowledge behind each predicted difficulty. Use participant evidence for claims about observed user comprehension, preferences, or success rates. [Cognitive walkthrough practitioner's guide](https://www.colorado.edu/ics/sites/default/files/attached-files/93-07.pdf) · [NN/g usability testing guidance](https://www.nngroup.com/articles/usability-testing-101/)

## Worked CLI finding

**Task and starting knowledge.** A developer wants to build for Pi 4 and knows the port key `pi4`. The developer has no separate local name in mind.

**Observation.** Help shows `--bundled NAME=PORT` for a built-in port. In this example, initialization succeeds with `--bundled board=pi4`. In the documented form, the developer supplies a local alias such as `board` in addition to the port key.

**Finding and expected impact.** Low-severity heuristic concern about terminology and extra input. A first-time developer may need to look up “bundled” to connect it to their known port, and they need a separate alias to use the documented form. The alias remains an input on each use of that form. Confidence is high in the documented syntax and limited in the predicted first-use friction. [CLI workflow guidance](cli-tui.md#walk-a-cli-workflow)

**Proposed improvement and check.** If the port key uniquely identifies the target and a default alias can be derived safely, try `--sdk-port pi4` as the common form and `--sdk-port NAME=PORT` as an explicit naming form. Verify that both select the intended port and that an ambiguous or conflicting name requires a decision. For a developer who already has a local port directory, inspect whether `--custom` and its help identify the directory as the expected input.
