# Changelog

Every published version, newest first.  This file is on the publish
allow-list, so it travels with the package: it is the only thing a
consumer deciding whether to upgrade can read.

## 0.1.1 — 2026-11-29

### Changed

- The private `is_name_char` of `promptmpl` is `ascii.is_ident`, 11 lines.  No signature or answer of the package changed.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.0 — 2026-10-29

The **implementation**.  Every `todo()` body in the five modules is
written, both API suites are green, and a third suite pins the budget's
edges.  No signature, type or effect row changed: the interface release
is what the bodies were fitted to, and the two suites were not edited to
fit the bodies.

- **The counter is still the caller's**, and the arithmetic over it is
  now `convo_tokens` over the WHOLE render — one `render_chat` call
  plus the family's `bos_token` and `generation_prefix` — rather than a
  sum of the per-turn renders, because the raw family separates turns
  with a newline that a per-turn sum would miss.
- **Truncation is whole-turn and it says what it did.**  `dropped_by`
  answers the positions a `fit` would remove, numbered in the original
  conversation rather than in the body, and it makes the same `finish`
  judgement `fit` makes, so the two cannot disagree about whether a
  budget can be met at all.
- **`fit`'s `PromptHeadTail` tries the tail before the head.**  With a
  budget that fits one more turn, the turn it keeps is the newest one —
  the one being answered — and the opening comes back as the budget
  allows.  Tried the other way round it keeps the two oldest body turns
  and drops the newest, which is the one shape of truncation a model
  answers wrongly rather than briefly.  Both ends still grow one per
  round, so neither runs far ahead and the middle is what goes.
- **The template scanner is one function.**  `check`, `variables`,
  `missing` and `render` all read the text through `scan`, so they
  cannot disagree about what a placeholder is; substitution itself is
  single pass, as the interface said it would be.
- **`escape_braces` and `unescape_braces` are exact inverses** for
  every input, both braces doubled and both halved, including the
  `}}` and `{{` that a one-sided doubling would lose.
- **Llama 3's tool turn is spelled `ipython`** and ChatML's is `tool`,
  per family, because that is what their own published templates do;
  Mistral refuses a tool turn with `PromptRoleNotRenderable` rather
  than spelling it.
- Added `tests/promptnv_edge_tests.nv`: eighteen cases for the
  boundaries the two API suites leave open — a conversation exactly at
  its budget and one byte over it, an empty conversation under every
  entry point, a single turn larger than the whole budget, a
  truncation that would leave no turn at all, a head or a tail longer
  than the body, a negative head, a summary slot the summary does not
  fit behind, an unbound variable and an unclosed placeholder, an
  escaped brace pair, a non-ASCII character count, the JSON bridge's
  five escapes and its `\u00XX`, Mistral's per-message arithmetic,
  every name this package spells parsing back, the bridge naming both
  turns it cannot carry, and the authoring/fitting split for all
  eleven faults.

### Changed

- `tests/promptmpl_tests.nv` and `tests/promptchat_tests.nv`: eleven
  `… == false` comparisons rewritten to `not …` (six and five), which
  is `redundant-bool`'s own suggestion and cannot change a predicate.
  All eleven were in the interface release exactly as they were
  (`git show HEAD:tests/promptmpl_tests.nv | grep -c '== false'`
  answers 6 and `… promptchat_tests.nv …` answers 5), so this is the
  linter's rule meeting an old suite rather than a landing change.
- The two API suites' `RED ON PURPOSE` stamps are gone, and the two
  sentences that said the `apply_chat_template` run "arrives beside
  this file as a generated run when the bodies land" now name
  `apply_chat_template` as the reference the expected strings come
  from.  The run is a publisher's artifact and there is none beside
  them in this tree — see `### Known`.
- `README.md`: the `**Status: NOT IMPLEMENTED**` block and the
  implementation-status table are gone, with nothing in their place;
  the `PromptHeadTail` row no longer says the caller asks for both
  ends, because `fit` picks them and `fit_head_tail` is the call where
  the caller states them; and the test section lists the third suite.

### Known

- **`escape_braces` and the scanner disagree, and the scanner wins.**
  `escape_braces`'s doc says text with doubled braces survives
  rendering as itself, and no scanner can do that here: `{{"k": 1}}` is
  textually `{{`, a name that is not a name, and `}}` — the same shape
  as `{{user.name}}`, which this package must refuse — so an escaped
  brace pair inside a template is `PromptBadVariableName` rather than
  literal text.  The pair is kept as the symmetric pure text transform
  it is, and `test_the_brace_escape_round_trips_both_ways` pins the
  fault so that a fix to the escape path has to change that case.
- **`promptmsg.messages_of` answers a copy.**  A plain return type may
  not hand back a list the caller could write back into through
  (E2038), so the whole-turn list is `list.clone(c.messages)`: one
  copy per call.  The readers that walk a conversation without it —
  `turn_count`, `system_of`, `body_of`, `last_of`, `with_role` — are
  what a hot loop should use.
- **The reference runs the API suites describe are not beside them.**
  Both suites say their expected strings are what `transformers`'
  `apply_chat_template` produces over the publishers' own templates,
  and the budget suite's counter is deliberately not a tokenizer.
  Producing the comparison runs needs `transformers`, `tiktoken` and
  `tokenizers` installed; this landing has the suites green against
  their own worked-out expectations — the markers asserted as
  substrings, the budget arithmetic asserted against the counter the
  suite passes — and no generated run.  Nothing here was checked
  against a real tokenizer count.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**, before anyone implements it.  Every signature, every
type and every effect row is published; every body is `todo()`, and the
release is stamped `NOT IMPLEMENTED — interface only`.  Adding this
package works and calling it panics.

- Five modules and no dependencies.  `promptmsg` is the conversation,
  `promptmpl` the template, `promptbudget` the token budget,
  `promptchat` the chat formats and the two bridges, and
  `promptfault` the fault.
- **The token counter is a parameter**, `fn(Str) -> Int`, and a named
  function rather than a closure.  A `core` package cannot own a
  tokenizer and an API's runs on the API's server — so the budget is
  exact against whatever the caller will be billed by, and
  tokenizers-nv, the stdlib's `wordpiece`, a character estimate and a
  server-side count all fit one signature.
- **A message costs more than its text.**  Nothing here counts a bare
  string: `message_tokens` renders the message through the chat family
  first, because counting `message.text` alone under-counts by the
  markers, every turn, in the same direction — two hundred tokens of
  drift on a forty-turn conversation, and a request rejected for
  length after the caller's arithmetic said it would fit.
- **Truncation never drops the system message.**  Three named
  strategies rather than a `truncate` flag, each with what it costs
  written beside it; a system message that does not fit on its own is
  a fault, because a model that loses its instructions changes
  behaviour rather than failing.  `PromptSummarySlot` needs a summary
  and says so instead of falling back to dropping.
- **A value is never re-scanned for placeholders.**  Single-pass
  substitution, so a variable's value cannot change the structure of
  the prompt it is placed in.  Not prompt-injection protection —
  nothing at this layer is — but the narrower property is worth
  stating and worth a test that stops somebody "improving" it into a
  recursive expansion.
- **Few-shot examples go in as turns**, because an instruction-tuned
  model follows them far more reliably than the same examples in a
  system prompt.  `few_shot_block` is the base-model shape, as a
  separate function, because choosing between them is choosing what
  kind of model is on the other end.
- **Four chat families**: ChatML, Llama 3, Mistral instruct and raw.
  `family_handles` says what each one has a turn for before a render
  finds out; Mistral's system message is folded into the first user
  turn as its own template does, and a Mistral tool turn is refused
  rather than invented.  `add_generation_prompt` is documented as the
  behavioural flag it is.
- **Jinja is tera-nv's job and this package does not depend on it.**
  `family_of_template` recognises the three published templates by
  their markers, which covers the great majority of checkpoints
  without a template engine; `jinja_variables` builds llama.cpp's four
  bindings for a caller that needs an arbitrary one.
- **`std.llm` has no message type**, which is why `PromptMessage` is a
  first declaration and not a second.  The bridge is `to_llm_system`
  plus `to_llm_turns`, and `llm_bridge_loses` names what cannot cross:
  an assistant turn cannot be replayed into a session that keeps its
  own history, and a tool turn has no representation in the module at
  all.  The lane report asks for a message-list surface there.
- No `@tier(embedded)` claim, and the README says why.
- `tests/` holds thirteen API tests across two files, every one red.
  The chat markers are asserted as substrings of a render rather than
  as whole strings, because the whitespace differs by checkpoint and
  this package matches the family; `apply_chat_template` over the same
  conversations becomes a generated run beside them when the bodies
  land.
