# prompt-nv

A prompt is the text a language model is given before it answers. This
package makes one a value in novo-lang: templates with named holes, a
conversation of roled turns, few-shot example sets, a token budget with
three named truncation strategies, and the chat formats the model
publishers train against, as
[`transformers`' `apply_chat_template`](https://huggingface.co/docs/transformers/en/chat_templating)
renders them. It has no dependencies.
[llm-client-nv](https://novo-lang.org/packages/llm-client-nv) and
[ollama-nv](https://novo-lang.org/packages/ollama-nv) both send the
conversation this package declares.

**Status: NOT IMPLEMENTED — interface only.** Every function is declared
with its full signature, but every body is a `todo()` that panics when
called. The package is published so its design can be reviewed and
depended on before it is implemented. Version 0.1.0 will be the first
working release.

## What it is

A **message** is a piece of text and a **role** saying who said it: the
system, the user, the assistant, or a tool answering a call. A
**conversation** is a list of messages, with at most one system message and
it first.

A **template** is text with `{{name}}` holes in it and the role its
rendering becomes. A **binding** gives one hole a value. Substitution is
**single pass**: a value is placed and never looked at again.

A **few-shot** set is a list of worked examples, each an input and the
output that should follow it. Handed to an instruction-tuned model as
alternating user and assistant turns, examples are followed far more
reliably than the same examples written inside a system prompt.

A **chat format** is how a conversation becomes the one string an
instruction-tuned model reads. Each family marks the turns with the tokens
its training data used. Sending the same conversation under the wrong
markers still gets an answer, a worse one, with nothing to say why.

| Family | Markers | System turn | Tool turn |
| --- | --- | --- | --- |
| `PromptChatMl` | `<\|im_start\|>` … `<\|im_end\|>` | yes | yes |
| `PromptLlama3` | `<\|start_header_id\|>` … `<\|eot_id\|>` | yes | yes, named `ipython` |
| `PromptMistral` | `[INST]` … `[/INST]` | no; folded into the first user turn | no; refused |
| `PromptChatRaw` | none | — | — |

| Family | Beginning-of-sequence token | End-of-turn token |
| --- | --- | --- |
| `PromptChatMl` | none | `<\|im_end\|>` |
| `PromptLlama3` | `<\|begin_of_text\|>` | `<\|eot_id\|>` |
| `PromptMistral` | `<s>` | `</s>` |

A **budget** is how many tokens a conversation may occupy. A **token** is
whatever the model's own tokenizer counts, and different tokenizers count
the same sentence differently. Every budget call in this package therefore
takes the counting function as an argument, and the chat family too,
because the markers cost tokens as well.

**Truncation** is what happens when the conversation does not fit.

| Strategy | Keeps | Costs |
| --- | --- | --- |
| `PromptDropOldest` | the system message and the recent turns | the beginning of the conversation, completely and silently |
| `PromptSummarySlot` | the system message, one summary turn, and the recent turns | a model call per compaction; the only one under which a long conversation still remembers its opening |
| `PromptHeadTail` | the first and last turns the caller asks for | the middle |

Every function here is text arithmetic. Nothing opens a socket, reads a
file or consults a clock, and there is not one effect row in the package.

## Install

```
novo pkg add prompt-nv
```

## Example

```novo
use promptmpl
use promptmsg
use promptbudget
use promptchat

// Build one prompt, fit it to a budget, and render it as the single
// string a local model reads.
fn build(question: Str) -> Result<Str, PromptFault>
    // A template with one named hole. Substitution is single pass, so
    // a value that itself contains `{{name}}` stays text.
    let t = promptmpl.template(PromptUser, "answer this: {{question}}")
    let m = promptmpl.render_message(t, [promptmpl.binding("question", question)])!

    let c = promptmsg.with_system(promptmsg.convo([m]), "be brief")

    // Drop the oldest turns until the conversation fits. The system
    // message is never dropped. The counter is a parameter: here it is
    // the character estimate, and a real one is the model's tokenizer.
    let fitted = promptbudget.fit(PromptChatMl, c, 2048, PromptDropOldest,
                                  promptbudget.char_counter)!

    // The string the model reads. The last argument ends it with the
    // marker that opens an assistant turn.
    let s = promptchat.render_chat(PromptChatMl, fitted, true)!
    Ok(s)

fn main() [io]
    match build("why is the sky blue")
        Ok(s)  => println(s)
        Err(f) => println(f.message())
```

The compiler warns `W4001` on the `{{question}}` literal, because `{` and
`}` also open novo-lang's own interpolation hole. The warning is expected
here: those braces are this package's placeholder syntax and are meant to
reach the template as written.

Build and test with `novo pkg build` and `novo test`. Today `novo test`
fails on purpose: every test reaches a
`not implemented: prompt-nv.<module>.<fn>` panic. The tests are the
specification the implementation will have to satisfy.

## What the package contains

| Module | Contents |
| --- | --- |
| `promptmsg` | Roles, messages, the conversation, and the readers and checks over one. |
| `promptmpl` | Templates, bindings, the single-pass render, few-shot sets in two shapes, and brace escaping. |
| `promptbudget` | The three truncation strategies, the counts that include the chat markers, and the four ways to fit a conversation. |
| `promptchat` | The four chat families, the render, the sequence tokens, the Jinja bridge, and the bridge to `std.llm`. |
| `promptfault` | The eleven ways a prompt does not build, and whether each is the caller's authoring or simply too much text. |

## How to choose an entry point

**`promptmpl.render` answers a string and `render_message` answers a
message.** Take the second when the template's role is the role the result
should have, which is the usual case. `render_all` does a list of them
against one set of bindings.

**`promptmpl.few_shot` answers turns and `few_shot_block` answers one
string.** Take turns for an instruction-tuned model. Take the block for a
base model with no chat template: it separates the examples with a
delimiter and leaves the delimiter open at the end, so the model continues
the pattern. Choosing between them is choosing what kind of model is on the
other end.

**`promptbudget.fits` asks and `fit` acts.** `fit_with_summary` is the
summary strategy, which `fit` cannot reach because it needs a summary.
`fit_head_tail` takes the two counts. `dropped_by` answers which turns a
fit would drop without dropping them, which is how a summarising loop
works: ask, summarise those turns, then `fit_with_summary`.

**`promptchat.render_chat` is the whole conversation and `render_message`
is one turn.** The second is what the budget counts.

**`promptchat.family_of_template` reads a model's own template.** A GGUF
carries one under `tokenizer.chat_template`, and
[gguf-nv](https://novo-lang.org/packages/gguf-nv)'s
`ggufmeta.chat_template` hands over the text. This recognises the three
known families by their markers and answers nothing at all for anything
else. For that case, `jinja_variables` builds the four bindings llama.cpp
supplies and a template engine renders it.

## The rules a user needs

1. **Count the rendered message, not its text.** Every chat family wraps a
   turn in markers: ChatML spends about four tokens a turn and Llama 3
   about five. A budget over the bare text under-counts by that much per
   turn, always in the same direction, and surfaces as a request refused
   for length after the caller's arithmetic said it would fit.
   `promptbudget.message_tokens` renders first and counts that, and
   `convo_tokens` adds the family's opening and its generation prompt.
   `turn_overhead` is the per-turn number alone.
2. **The counter is yours.** The same sentence is a different number of
   tokens to each tokenizer, and a hosted model's tokenizer runs on the
   provider's server. Passing the counter is what makes a budget exact
   against whatever the caller will be billed by.
   `promptbudget.char_counter` is a character estimate for a caller with
   no tokenizer yet.
3. **Pass a named function as the counter, not a lambda.** A lambda that
   becomes a value is refused at the embedded tier, and a package whose
   callbacks are named works at every tier its consumers do.
4. **Truncation never drops the system message.** All three strategies work
   on `promptmsg.body_of`. A system message that does not fit on its own is
   `PromptDoesNotFit`, not a prompt with no instructions in it. A model
   that loses its instructions halfway through a conversation does not
   fail; it changes behaviour.
5. **Asking `fit` for the summary strategy is `PromptNoSummary`.** Writing
   a summary takes a model this package does not have, so
   `fit_with_summary` takes one. A caller that thought it was summarising
   and was quietly dropping turns would not find out from its output.
6. **Substitution is single pass.** A value containing `{{name}}` reaches
   the rendered prompt as those characters. A template engine that expanded
   recursively would substitute it. This is not protection against prompt
   injection, and nothing at this layer is: the model still reads the
   sentence. What it rules out is narrower: a value cannot change the
   structure of the prompt it is placed in.
7. **A placeholder name is letters, digits and underscores.** No dots, no
   pipes, no expressions. `promptmpl.is_variable_name` is the check. An
   expression in a placeholder is a template language, and
   [tera-nv](https://novo-lang.org/packages/tera-nv) is the package that is
   one.
8. **A template is not parsed when it is built.** `promptmpl.template`
   accepts anything and `render` refuses an unclosed placeholder, naming
   the offset. `promptmpl.check` is the earlier call for a caller
   assembling templates from configuration.
9. **`promptmpl.missing` lists every unbound variable at once.** A template
   with four unbound variables should not take four attempts to fill.
10. **`add_generation_prompt` is not cosmetic.** Set, the render ends with
    the marker that opens an assistant turn, so the model's next token
    begins its reply. Clear, it ends with the last turn closed, which is
    what a caller scoring a finished conversation wants. A model given a
    closed conversation will often open a new user turn and answer itself.
11. **Mistral has no system turn and no tool turn.** A system message is
    prepended to the first user turn, which is what Mistral's own template
    does. A tool message is `PromptRoleNotRenderable`, because there is
    nothing sensible to prepend it to. `promptchat.family_handles` answers
    before a render does.
12. **Check the sequence tokens against your tokenizer.** Adding a
    beginning-of-sequence token that the tokenizer also adds measurably
    degrades a model's first reply. `promptchat.bos_token` and `eos_token`
    are what a caller compares.
13. **A conversation has at most one system message and it is first.**
    `PromptSystemNotFirst` carries the position. A caller with two has
    appended where it meant to replace.
14. **A tool result must follow an assistant turn that called it.**
    `PromptOrphanToolResult` carries the position. A transcript with one
    and not the other renders into something no model was trained on.
15. **Faults split into two kinds.** `promptfault.is_authoring` is false
    only for `PromptDoesNotFit` and `PromptNothingLeft`, which are what a
    long conversation eventually produces however correctly it was built.
    A serving loop fails the request on an authoring fault and drops more
    on a fitting one.
16. **`family_of_template` answers nothing rather than guessing.** A
    template half-recognised and rendered with the wrong markers is worse
    than one declined.

## What is not included

- **A tokenizer.** The counter is a parameter.
  [tokenizers-nv](https://novo-lang.org/packages/tokenizers-nv) and
  `std.wordpiece` both fit the signature, as does a character estimate and
  a count from a provider's own endpoint.
- **A client.** Nothing here sends anything.
- **Jinja.** A model file's own chat template is written in it, and this
  package renders the three known families by concatenation instead.
  `family_of_template` and `jinja_variables` are the seam, and a caller
  that needs an arbitrary template adds tera-nv itself.
- **Images, audio and other non-text content.** `PromptMessage.text` is
  text. Content parts are a different shape with a different set of
  questions, and a type guessed at now would have to break when the answer
  arrived.
- **A conversation store.** A `PromptConvo` is a value the caller holds.
- **A microcontroller build.** No module is declared to build for a device
  with no heap allocator: every function here builds strings.

## Related packages

- [llm-client-nv](https://novo-lang.org/packages/llm-client-nv) sends a
  `PromptConvo` to the hosted chat APIs, and renders it into each dialect's
  own JSON shape.
- [ollama-nv](https://novo-lang.org/packages/ollama-nv) sends the same
  conversation to a local Ollama server. Both packages taking this type is
  what lets a program move a conversation between a local model and a
  hosted one without converting anything.
- [tokenizers-nv](https://novo-lang.org/packages/tokenizers-nv) is the
  counter most callers will pass.
- [gguf-nv](https://novo-lang.org/packages/gguf-nv) reads a model file's
  own chat template out of its metadata.
- [tera-nv](https://novo-lang.org/packages/tera-nv) renders the Jinja
  dialect that template is written in, for the models whose template this
  package does not recognise.
- `std.llm` in the standard library is handle-based: a client is opened, a
  session is given a system prompt as a string, and each turn is another
  string. It declares no message type, no role and no list of either, which
  is why `PromptMessage` here is a first declaration rather than a second
  one. `promptchat.to_llm_system` and `to_llm_turns` are the bridge, and
  `promptchat.llm_bridge_loses` says what does not cross: only the user
  turns do, because a session keeps its own history and has no
  representation for a tool turn.
- `std.wordpiece` in the standard library is a BERT WordPiece tokenizer,
  and its count fits the counter signature.

## Tests

```bash
novo test tests/promptmpl_tests.nv     # 6 tests: templates, bindings, few-shot sets
novo test tests/promptchat_tests.nv    # 7 tests: the four families and the budget
```

The chat formats are the model publishers' own templates, as
`apply_chat_template` renders them. The expected strings are written out in
the assertions, marker for marker.

`apply_chat_template` is the oracle and it arrives with the bodies: the
same conversations compared string for string, and `tiktoken` and
`tokenizers` counts compared with `convo_tokens` over a corpus of real
transcripts.

The tests compile today and fail at run, each on the
`not implemented: prompt-nv.<module>.<fn>` panic that is its body. That is
the expected state of an interface release. They turn green one at a time
as bodies land.

## Implementation status

| Item | Implemented |
| --- | --- |
| `promptmsg.role_name`, `.role_of_name` | no |
| `promptmsg.system_message`, `.user`, `.assistant`, `.tool_result` | no |
| `promptmsg.convo`, `.empty_convo`, `.push`, `.extend`, `.with_system` | no |
| `promptmsg.turn_count`, `.messages_of`, `.system_of`, `.body_of`, `.last_of`, `.with_role` | no |
| `promptmsg.check`, `.char_count` | no |
| `promptmpl.template`, `.binding`, `.is_variable_name`, `.variables`, `.check`, `.missing` | no |
| `promptmpl.render`, `.render_message`, `.render_all` | no |
| `promptmpl.example`, `.few_shot`, `.few_shot_block` | no |
| `promptmpl.escape_braces`, `.unescape_braces` | no |
| `promptbudget.strategy_name`, `.strategy_of_name`, `.char_counter` | no |
| `promptbudget.message_tokens`, `.convo_tokens`, `.turn_tokens`, `.turn_overhead`, `.headroom` | no |
| `promptbudget.fits`, `.fit`, `.fit_with_summary`, `.fit_head_tail`, `.dropped_by` | no |
| `promptchat.family_name`, `.family_of_name`, `.known_families`, `.family_handles` | no |
| `promptchat.bos_token`, `.eos_token`, `.generation_prefix` | no |
| `promptchat.render_message`, `.render_chat` | no |
| `promptchat.family_of_template`, `.jinja_messages`, `.jinja_variables` | no |
| `promptchat.to_llm_system`, `.to_llm_turns`, `.llm_bridge_loses` | no |
| `promptfault.is_authoring`, `PromptFault.message` | no |

## Licence

Apache-2.0. See `LICENSE`.

<!-- docs/writing-a-readme.md is the style guide for this page. -->
