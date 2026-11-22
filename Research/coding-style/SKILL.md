---
name: coding-style
description: Use when Codex writes, edits, or reviews Mosey's research code, especially one-off scientific Python scripts, computational condensed-matter analysis scripts, NumPy/ASE trajectory processing, plotting/data extraction scripts, or small reusable helpers. Guides agents to prioritize readable and physically faithful research code over business-style defensive engineering.
---

# Coding Style

Use this skill for research code, not production services. The priority is readable, physically faithful code that Mosey can quickly inspect and modify.

## Context Priority

Follow the user's current explicit requirements first, then relevant project code and nearby cases, then this skill's defaults. Inspect local conventions and data flow before editing; do not blindly copy confusing or physically unclear patterns. For figures, retain the fixed defaults in `$plot` unless the user explicitly requests a change.

## Core Philosophy

- Prefer clarity and compactness over generality. Minimize the files, duplicated information, and dependencies the user must understand and maintain. Split files when doing so provides a concrete readability, reuse, or execution benefit.
- Treat most scripts as local research artifacts with known inputs.
- Avoid excessive validation, defensive branching, framework-like abstractions, and reusable-package ceremony unless the user asks for a package.
- When the user gives concrete local paths, output names, imports, or API contracts, preserve that simple contract. Do not replace it with `Path(__file__).resolve()` plumbing, compatibility import fallbacks, cwd-independent wrappers, or guessed alternate APIs unless the user asks for that engineering layer.
- Keep the main flow visible from top to bottom.
- Use helper functions only when they remove real repetition or isolate a physically meaningful operation.
- Keep validation-environment fixes out of saved scripts. Do not add environment-variable mutations, cache-directory setup, warning filters, backend switches, fallback path searches, or similar harness code just to silence warnings or make the current sandbox cleaner. If needed, put those settings only in the validation command or report them as environment warnings.

## Physical Correctness

Running without errors is not the same as producing the intended result. Be conservative around choices that change physical meaning:

- frame selection
- units and conversion factors
- sign conventions
- coordinate systems and component selection
- normalization, averaging, smoothing, fitting, and masking
- minimum-image convention and periodic wrapping
- neighbor ordering and chemical-site assumptions

If a choice is unclear, ask the user instead of guessing. If the choice is made in code, make it visible with a short variable name, comment, or saved metadata.

## Output Defaults

- Save simple scalar or small table-like results to `.txt`.
- Save complex results to `.npz` with clear key/value names.
- Do not use CSV by default. Use it only if the user explicitly asks or the downstream tool requires it.
- Prefer clear data output over only printing results.
- Save plots only when the task naturally asks for a figure or when a quick visual check is useful.
- Keep units, selected-frame provenance, and major assumptions in existing output headers or supported metadata fields. Generation and collection scripts should read that metadata directly instead of emitting a separate record for every case.
- Derive metadata such as frame indices from existing identifiers only when the correspondence is explicit, stable, and verified. If filtering or reordering breaks that correspondence, preserve the mapping in the data or a shared manifest. Verify structure-label pairing when joining sources.

## Script Structure

For one-off scripts, prefer a direct structure:

```python
# Short header: purpose, physical formula, notes

# Hard-coded variables

# Load data

# Compute derived quantities

# Save output
```

Place easily edited values near the top: paths, selected frames, selected columns, atom/site selections, units, conversion constants, component names, fitting ranges, and output filenames.

For scientific analysis scripts, start with a short header comment or docstring
that states: (1) the script's core purpose, (2) the relevant physical formulae,
and (3) other interpretation notes such as filters, boundary conditions, units,
normalization, or assumptions. Keep it concise and physically useful.

For known-input one-off scripts, the first version should usually be close to a
30-line readable main flow. Prefer hard-coded local paths and explicit physical
assumptions over command-line interfaces and reusable-tool structure.

If a user-provided API or import appears wrong in the current environment, report
the mismatch or ask before substituting a different module path. Do not silently
add `try/except ImportError` fallbacks in one-off research scripts.

Do not add `argparse`, CLI options, frame-window controls, block/chunk controls,
memmap/out-of-core machinery, or complex defensive validation unless the user
explicitly asks for them or the script cannot run correctly without them.

If input files are large or memory/IO may be expensive, mention that in the
conversation first. Do not silently encode a resource-management strategy into
the script unless requested or necessary for correctness.

Before finalizing a one-off script, remove unnecessary scaffolding according to the rules above.

For multiple related scripts in the same conversation, put shared helpers in `conf.py` and import them from side scripts. Do this only when it reduces duplicated logic.

## Naming

- Prefer clear filenames over imitation of package naming styles.
- Prefer concise filenames over long descriptive sentences.
- Use names that reveal the result or operation, for example `calc_displacement.py`, `plot_polarization.py`, or `avg_structure.py`.

## Python Style

- Prefer NumPy arrays for numerical work.
- Use ASE idioms when working with atomic structures or trajectories.
- Use `tqdm` for loops that may take noticeable time; skip progress bars for tiny loops.
- Use simple `assert` statements or warnings for known scientific invariants when they protect interpretation.
- Use comments for shapes and physical assumptions, not for obvious Python syntax.
- Keep docstrings short in scripts; make units and returned shapes explicit for helpers.

## References

Read [references/research-code-style.md](references/research-code-style.md) for clarification cases, output examples, and additional idioms when relevant.
