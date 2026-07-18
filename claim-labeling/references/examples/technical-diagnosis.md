# Example: a technical diagnosis mixing checked and recalled facts

The most dangerous mixed-source answer: a diagnosis where *some* of it was verified against the user's actual system and *some* is recalled framework behavior. Without labels, the user can't tell which half to trust.

## Setup

User: "My Vite build passes but the page is blank in the browser. What's wrong?"

You read the console output (a tool call this session) and see `Uncaught SyntaxError: Cannot use import statement outside a module`. You also know things about Vite from training.

## Before (unlabeled — every claim reads equally authoritative)

> The blank page is because a dependency is shipping CommonJS that Vite can't transform. Vite pre-bundles dependencies with esbuild, so add it to `optimizeDeps.include` and it'll be converted to ESM. This always fixes the module-format mismatch.

Problem: "a dependency is shipping CommonJS" is a **guess** — you saw a `SyntaxError`, not the offending package. "Vite pre-bundles with esbuild" is **recalled**. "This always fixes it" is **overclaim**. All three read like they came from inspecting the user's build.

## After (labeled)

> **Verified this session:**
> - The console shows `Uncaught SyntaxError: Cannot use import statement outside a module` `[DATA]`. The build itself succeeded — the failure is at runtime in the browser, not at build time `[DATA]`.
>
> **From general knowledge:**
> - That error usually means a module is being served with the wrong format — an ESM `import` reaching code that's being parsed as a classic script `[TRAINING]`. In Vite, the common trigger is a dependency published as CommonJS that didn't get pre-bundled to ESM `[TRAINING]`.
>
> **Inferred / not yet checked:**
> - *Which* dependency is the culprit — I'm guessing it's a third-party package, but I haven't seen your imports `[HYPOTHESIS]`.
>
> **What would confirm this:** show me the failing module's path from the full stack trace, or your `package.json` dependencies — then I can name the actual package instead of guessing, and confirm whether `optimizeDeps.include` is the right fix `[HYPOTHESIS]` rather than the standard-reflex one.

## Why the labels matter here

The unlabeled version sends the user to edit `optimizeDeps.include` on the strength of a guess dressed as a diagnosis. The labeled version makes the one verified fact (runtime error, build OK) load-bearing, marks the mechanism as plausible-but-recalled, and *stops before* prescribing a fix for a cause it hasn't confirmed. The user now knows exactly what to paste back to close the gap.

This is where `claim-labeling` and `causal` compose well: `causal` forces the mechanism-before-fix discipline; `claim-labeling` forces honesty about which links in that mechanism are checked versus assumed.
