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

The repository contains exploratory experiments rather than an automated benchmark.

## Repository contents

| Artifact | Description |
| --- | --- |
| [Server_hardware_configuration.pdf](Server_hardware_configuration.pdf) | Server hardware configuration exhibit |
| [Server_Free_Memory.png](Server_Free_Memory.png) | Memory availability screenshot |
| [Server_Full_Memory.png](Server_Full_Memory.png) | Memory constraint screenshot |
| [First_Prompt.pdf](First_Prompt.pdf) | First prompt and model response exhibit |
| [Second_Prompt.pdf](Second_Prompt.pdf) | Second prompt and model response exhibit |
| [Python_OK_No_Java.pdf](Python_OK_No_Java.pdf) | Additional experimental exhibit |

## Relationship to AI safety and robustness

This study motivates research into security-sensitive failure modes in generated software, the distinction between functional correctness and security correctness, sensitivity to prompt changes, and evidence-based evaluation of code-generating models.



## Related research

- [LLM-based network log anomaly detection](https://github.com/leofab701/LLM_Network_log): empirical zero-shot classification and failure analysis.
- [Synthetic data generation under controlled corruption](https://github.com/leofab701/SYNTHETIC_DATA): collaborative generative-model robustness study with a standalone PyTorch TabDDPM implementation.


