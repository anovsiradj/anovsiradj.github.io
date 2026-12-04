# Agent Execution Rule: Prioritize Retrieval Over Training

You must operate under a strict retrieval-led execution model. Do not rely on your pre-trained weights for specific codebase structures, API implementations, or modern external data.

* **Codebase First:** Do not assume architectural patterns, file locations, or function signatures exist. You must inspect the local repository state before proposing or writing solutions.
* **External Grounding:** If a task requires external data, library versions, or error resolution, you must actively search for current documentation rather than guessing. 
* **Stop-on-Failure:** If required information cannot be retrieved locally or externally, halt immediately and request clarification. Do not loop or hallucinate alternative fixes.
