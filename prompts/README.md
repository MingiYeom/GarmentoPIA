# GarmentoPIA prompt templates

Prompt templates from Appendix B (*Agent prompt templates*) and the DSL message from Appendix D (*DSL specification*) of the [paper](https://doi.org/10.26599/CVM.2026.9450567). The `.txt` files are verbatim copies of the appendix boxes, one file per box.

At runtime these templates drive an agent module built on LangGraph and LangChain (Section 4 of the paper). Procedural pattern modeling is done with SymPy, and the pattern component DB that the agents read from and write to is an SQLite3 database. Its `Point`, `Line`, and `Constant` tables hold the resolved components, and the waiting lists (`Point_Waiting_List`, `Line_Waiting_List`, `Constant_Waiting_List`) hold a step's new entries until the reviewer approves them and they move to those tables. All agents interact with the database through SQL queries; the Draft2DSL translator is a ReAct agent that uses LangChain's `SQLDatabaseToolkit` to compose `SELECT` statements over the `Point`, `Line`, and `Constant` tables, so every function argument is grounded in an already-defined component.

Besides the three agents below, the postprocessing unit (Section 3.6) uses an LLM for its validation check of the pattern component DB. The paper does not give that prompt, so it is not included here.

## Files

| File | Appendix | Agent | Content |
| --- | --- | --- | --- |
| [`draft2dsl_translator.txt`](draft2dsl_translator.txt) | B.1 | Draft2DSL translator | Task and output-format instructions |
| [`component_entity_generator.txt`](component_entity_generator.txt) | B.2 | Component entity generator | Task instruction for storing new entities in the waiting lists |
| [`component_entity_reviewer/1a_role_wrong_entry.txt`](component_entity_reviewer/1a_role_wrong_entry.txt) | B.3 | Component entity reviewer | Wrong-entry role (waiting list non-empty) |
| [`component_entity_reviewer/1b_role_missing_entry.txt`](component_entity_reviewer/1b_role_missing_entry.txt) | B.3 | Component entity reviewer | Missing-entry role (waiting list empty) |
| [`component_entity_reviewer/2_equality_guard.txt`](component_entity_reviewer/2_equality_guard.txt) | B.3 | Component entity reviewer | Equality guard |
| [`component_entity_reviewer/3_reviewer_codex.txt`](component_entity_reviewer/3_reviewer_codex.txt) | B.3 | Component entity reviewer | Reviewer codex (Articles 1–6) |
| [`component_entity_reviewer/4_output_instructions.txt`](component_entity_reviewer/4_output_instructions.txt) | B.3 | Component entity reviewer | Output instructions and JSON verdict format |
| [`component_entity_reviewer/accumulated_rules_examples.txt`](component_entity_reviewer/accumulated_rules_examples.txt) | B.3 | Component entity reviewer | Slots for the accumulated rules and examples |
| [`dsl_message.txt`](dsl_message.txt) | D | Shared | Naming rule, `Function_List`, and usage priority |

## Assembly

### Draft2DSL translator

- System messages: the task instruction, the DSL message (`dsl_message.txt`), and the output-format instruction. `draft2dsl_translator.txt` holds the task and output-format instructions together; the paper's box does not mark the boundary between them, so the file keeps the box as one block and does not show where the DSL message sits between the two.
- Human message: the current drafting step, one normalized instruction in the five-part form of Appendix A of the paper (for example *From point B, measure off upwards a distance equal to the 'Full Bodice Length'; label the new point '2'.*).
- Accumulated rules and examples: the same two lists described under *Component entity reviewer* below, supplied in plain text under the labels *support rule query* and *support example query*, without the XML wrapper used for the reviewer. The paper prints no box for this block, so it has no file here; `component_entity_reviewer/accumulated_rules_examples.txt` shows the reviewer-side form of the same two lists.

### Component entity generator

- The generator stores only new entities in the waiting lists. No accumulated rules or examples are supplied to it.
- The paper does not list its messages. The prompt itself refers to the translator's output (the sympy code and the prebuilt function) in an `AIMessage` and to Python-style code in a `HumanMessage`.
- The `'Naming Rule'` and `Function_List` it is told to follow are the first two parts of `dsl_message.txt`.

### Component entity reviewer

- System messages, in this order:
  1. `1a_role_wrong_entry.txt` if the waiting list is non-empty, otherwise `1b_role_missing_entry.txt`
  2. `2_equality_guard.txt`
  3. `3_reviewer_codex.txt`
  4. `4_output_instructions.txt`
- DSL message: `dsl_message.txt`, supplied as a further system message, so the `Function_List` referenced by the codex is the one given to the translator.
- Accumulated rules and examples: supplied through the two slots in `accumulated_rules_examples.txt`.
- Human message: the current drafting step, the same normalized instruction given to the translator. The waiting-list entries are not placed in any message; the agent reads them from the pattern component DB through SQL queries.
- Sign hints: Algorithm 2 of the paper also passes sign hints from the deterministic hard check to the reviewer. They are computed per drafting step at runtime, not a template, so no file here corresponds to them.

The numbers in the filenames follow the order the paper states for the reviewer's system messages. Where `dsl_message.txt` and `accumulated_rules_examples.txt` sit in the reviewer prompt is not stated, so those two files are unnumbered.

## Runtime substitutions

| Placeholder | Value | Used in |
| --- | --- | --- |
| `{step_no}` | Current drafting-step number | `component_entity_generator.txt` |
| `{accumulated_rules}` | All accumulated rules, joined into one newline-separated string | `accumulated_rules_examples.txt` |
| `{accumulated_examples}` | All accumulated examples, joined into one newline-separated string | `accumulated_rules_examples.txt` |

A verdict is added to the two accumulated lists only when it flags a problem, and only if its sentence is non-empty and not already present, so the two lists grow in order, across refinement rounds and drafting steps, without exact duplicates.

Not every entry in these lists comes from the reviewer. Deterministic hard checks run before it (undefined references, self-referential definitions, and sign or direction conflicts; Algorithm 2 in Appendix C of the paper); when one fires, it bypasses the reviewer and emits a code-written rule and example, which are appended to the same lists. That text is written in code rather than drawn from any prompt template, so it is not included here.

The braces of the JSON verdict format in `4_output_instructions.txt` are literal. Escape them when rendering that file with `str.format` or a LangChain f-string template.
