# Security Analysis of LLM-Generated APIs

**Understanding the Risks of AI-Generated Code**

Graduate academic project — University of Central Florida, 2025. Advanced Software Systems Security (CIS 6614).

## Research question

How reliably can a code-generation language model produce API implementations that satisfy functional and security requirements? What limitations emerge when prompts are revised or inference resources are constrained?

The project investigated CodeLlama-generated API code through exploratory experiments. Its focus was software security, coding practices and output consistency. It is relevant to trustworthy AI because functional-looking generated code is not necessarily secure or reliable.

## Experimental scope

- Explore API generation using CodeLlama.
- Examine generated responses to successive prompts.
- Investigate deployment and memory constraints in the inference environment.
- Consider security robustness, coding practices and consistency as evaluation objectives.

These are study objectives, not claims of statistically established effects. The repository preserves experimental exhibits rather than a complete automated benchmark.

## Repository contents

| Artifact | Description |
| --- | --- |
| [Server_hardware_configuration.pdf](Server_hardware_configuration.pdf) | Server hardware configuration exhibit |
| [Server_Free_Memory.png](Server_Free_Memory.png) | Memory availability screenshot |
| [Server_Full_Memory.png](Server_Full_Memory.png) | Memory constraint screenshot |
| [First_Prompt.pdf](First_Prompt.pdf) | First prompt and model response exhibit |
| [Second_Prompt.pdf](Second_Prompt.pdf) | Second prompt and model response exhibit |
| [Python_OK_No_Java.pdf](Python_OK_No_Java.pdf) | Additional experimental exhibit, retained under its original filename |

## Relationship to AI safety and robustness

This study motivates research into security-sensitive failure modes in generated software, the distinction between functional correctness and security correctness, sensitivity to prompt changes, and evidence-based evaluation of code-generating models. It does not establish formal safety guarantees or demonstrate adversarial robustness.

## Reproducibility and limitations

This repository is an archival collection of experimental documentation. It does not currently include standalone source code, a machine-readable prompt dataset, pinned model and dependency configurations, a runnable evaluation harness, or aggregated quantitative security metrics. The exhibits have not been independently re-evaluated for this documentation revision. No quantitative conclusions are asserted here.

Generated code should be reviewed and tested in an isolated environment before use. The project is not a production-ready API generator or security certification tool.

## Potential future extensions (not implemented)

1. Recover original prompt text, generated code and inference settings where available and appropriate to share.
2. Define a fixed set of benign API tasks with functional and security requirements.
3. Evaluate repeated generations using unit tests, static analysis and manual review, recording model versions and sampling parameters.
4. Publish machine-readable results with uncertainty estimates and documented limitations.

## Related research

- [LLM-based network log anomaly detection](https://github.com/leofab701/LLM_Network_log): empirical zero-shot classification and failure analysis.
- [Synthetic data generation under controlled corruption](https://github.com/leofab701/SYNTHETIC_DATA): collaborative generative-model robustness study with a standalone PyTorch TabDDPM implementation.

## Status

Academic exploratory research; not a peer-reviewed publication. No software license is specified. The README was expanded to clarify the scope and evidence available without introducing new experimental findings.
