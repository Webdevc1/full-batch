# Full Batch

Run the queue for a language model on one GPU, then compare yourself with real scheduling rules. Made to go with ServeLLM.

**To run it:** double-click `Full-Batch.html`. Nothing to install.

## How it is built
Everything is in the one HTML file.

- `turn()` is one engine step: read new prompts, write one token for everybody, throw someone out if memory is full.
- `rule()` turns the four sliders into a scheduler. `RULES` holds the standard ones.
- `average()` runs a rule on 60 different rushes.

The speeds are made up. The trade-offs are real. It does not measure your GPU.
