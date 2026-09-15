# Changelog

Every published version, newest first.  This file is on the publish
allow-list, so it travels with the package: it is the only thing a
consumer deciding whether to upgrade can read.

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
