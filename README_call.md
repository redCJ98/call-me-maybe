*This project has been created as part of the 42 curriculum by cjuan-bl.*

# call me maybe — Introduction to function calling in LLMs

## Description

**call me maybe** is a function calling tool that translates natural language
prompts into structured, machine-executable function calls using a small
language model (`Qwen/Qwen3-0.6B`).

Given a prompt such as `"What is the sum of 40 and 2?"`, the program does **not**
answer `42`. Instead it outputs the function to call and its typed arguments:

```json
{
  "prompt": "What is the sum of 40 and 2?",
  "name": "fn_add_numbers",
  "parameters": {"a": 40.0, "b": 2.0}
}
```

Small models are unreliable at producing valid JSON when simply prompted
(around 30% success). This project reaches 100% valid, schema-compliant JSON
through **constrained decoding**: the model's output is guided token by token so
that it can only produce structurally and semantically valid text.

### Goals

- Choose the right function for a prompt **using the LLM** (no heuristics).
- Extract the arguments with the correct types (`number`, `string`, `boolean`, ...).
- Guarantee 100% parseable output that matches `functions_definition.json`.
- Process all prompts in under 5 minutes on standard hardware.

### Project structure

```sh
.
├── src/                  # Implementation
├── llm_sdk/              # Provided wrapper around the LLM
├── data/
│   └── input/            # functions_definition.json, function_calling_tests.json
├── pyproject.toml
├── uv.lock
├── Makefile
└── README.md
```

## Instructions

### Requirements

- Python 3.10 or later
- [uv](https://docs.astral.sh/uv/)

### Installation

```bash
make install     # or: uv sync
```

### Execution

```bash
make run
# or, with explicit paths:
uv run python -m src \
    --functions_definition data/input/functions_definition.json \
    --input data/input/function_calling_tests.json \
    --output data/output/function_calls.json
```

By default, input files are read from `data/input/` and the result is written
to `data/output/function_calls.json`.

### Makefile rules

| Rule          | Description                                 |
|---------------|---------------------------------------------|
| `install`     | Install project dependencies                |
| `run`         | Run the main script                         |
| `debug`       | Run the main script with `pdb`              |
| `clean`       | Remove cache and other temporary files      |
| `lint`        | `flake8` and `mypy` with the required flags |
| `lint-strict` | `flake8 .` and `mypy . --strict` (optional) |

## Algorithm explanation

### Background: how an LLM generates text

1. The prompt is **tokenized** into subword units and converted into **input IDs**.
2. The model processes the IDs and returns **logits**: one score per token in
   the vocabulary, for the next position.
3. A token is selected (usually the highest score) and appended to the input.
4. Steps 1–3 repeat token by token until the output is complete.

### Constrained decoding

Constrained decoding intervenes between steps 2 and 3. At every step:

1. Get the logits from the model (`get_logits_from_input_ids`).
2. Using the vocabulary file (`get_path_to_vocab_file`), determine which tokens
   keep the output both **valid JSON** and **valid for the schema**.
3. Set the logits of every other token to `-inf`.
4. Select the best token among the remaining ones.

Because invalid tokens can never be chosen, the output is always parseable.

### Our approach

> **TODO:** adapt this section to what you actually implemented. Below is the
> general structure; describe your own state machine / data structures.

1. **Vocabulary loading.** The vocabulary JSON is loaded once to build a mapping
   `token_id <-> token string`, which lets us know which text each token would add.
2. **Function selection.** The generation is constrained so that the `name` field
   can only be one of the function names in `functions_definition.json`. At each
   step only tokens that extend a valid prefix of some function name are allowed.
   The LLM decides which one is chosen, based on the prompt and the function
   descriptions.
3. **Argument generation.** Once the function is known, its `parameters` schema
   drives the generation. For each argument, the allowed tokens depend on its type:
   - `number`: digits, an optional leading `-`, a single `.`, optionally exponent.
   - `string`: any token that does not break the string (proper handling of
     quotes and escapes), plus the closing quote.
   - `boolean`: only `true` / `false`.
4. **Structure enforcement.** Fixed parts of the JSON (keys, braces, colons,
   commas) are forced or tightly constrained, so the model only "decides" the
   values.
5. **Output assembly.** For every prompt, an object with exactly the keys
   `prompt`, `name` and `parameters` is validated with `pydantic` and written to
   the output file.

## Design decisions

> **TODO:** fill in with your real decisions. Suggestions of points to cover:

- Why a state machine / incremental validator was chosen to track the JSON state.
- How the vocabulary is pre-processed (e.g. cached mapping, handling of the
  byte-level BPE space symbol `Ġ`).
- How the prompt given to the LLM is built (function list, instructions, examples).
- Use of `pydantic` for validating inputs, schemas and outputs.
- Error handling strategy (missing/invalid JSON files, empty prompts, unknown types).
- Trade-offs between speed and robustness (caching, avoiding recomputation, ...).

## Performance analysis

> **TODO:** replace with real measurements from your own runs.

- **Accuracy:** correct function selection and argument extraction on N test
  prompts → `XX%` (target: 90%+).
- **Reliability:** JSON validity → `100%` (guaranteed by constrained decoding).
- **Speed:** total time for all prompts on `<your hardware>` → `XX s` (target: < 5 min).

## Challenges faced

> **TODO:** document your real difficulties. Common ones in this project:

- Tokens that span several characters (e.g. a token containing both a digit and
  a quote), making "is this token valid?" non-trivial.
- Generating numbers without ending up in invalid forms (`--1`, `1.2.3`, `.`).
- Strings with special characters, quotes and escapes.
- Ambiguous prompts where several functions could apply.
- Keeping the generation fast enough (avoiding scanning the whole vocabulary
  naively at every step).

## Testing strategy

> **TODO:** describe the tests you actually wrote and ran.

- Unit tests (`pytest`) for the validation logic and the vocabulary mapping.
- End-to-end runs with the provided input files and with custom ones.
- Edge cases: empty strings, very large/small numbers, special characters,
  ambiguous prompts, functions with several parameters, missing or malformed
  input files.
- Automatic validation of the output file against the function definitions
  (keys, types, no extra fields).
- `flake8` and `mypy` checks through `make lint`.

## Example usage

```bash
uv run python -m src
```

Input (`data/input/function_calling_tests.json`):

```json
[
  {"prompt": "What is the sum of 2 and 3?"},
  {"prompt": "Reverse the string 'hello'"}
]
```

Output (`data/output/function_calls.json`):

```json
[
  {
    "prompt": "What is the sum of 2 and 3?",
    "name": "fn_add_numbers",
    "parameters": {"a": 2.0, "b": 3.0}
  },
  {
    "prompt": "Reverse the string 'hello'",
    "name": "fn_reverse_string",
    "parameters": {"s": "hello"}
  }
]
```

## Resources

### References

- Qwen3 model card: <https://huggingface.co/Qwen/Qwen3-0.6B>
- Byte-Pair Encoding (BPE) tokenization: <https://huggingface.co/learn/llm-course/chapter6/5>
- JSON specification (RFC 8259): <https://www.rfc-editor.org/rfc/rfc8259>
- JSON Schema: <https://json-schema.org/understanding-json-schema>
- Pydantic documentation: <https://docs.pydantic.dev/>
- uv documentation: <https://docs.astral.sh/uv/>
- PEP 257 (docstrings), PEP 484 (type hints)
- Article: "Efficient Guided Generation for Large Language Models" (Willard & Louf, 2023)
  — background on constrained decoding

### Use of AI

> **TODO:** be honest and specific. Say which tasks AI helped with and which
> parts of the project. Example of the expected level of detail:
>
> - AI was used to understand the concept of constrained decoding and to
>   review the README structure.
> - AI was used to brainstorm edge cases for testing.
> - All code was written, reviewed and fully understood by the authors.
