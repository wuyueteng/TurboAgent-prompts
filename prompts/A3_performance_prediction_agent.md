# A.3 Performance Prediction Agent

The performance prediction agent employs a Vision Transformer (ViT)-based surrogate model (TeM) to predict aerodynamic performance metrics from 21-dimensional blade geometry parameters.

This agent operates primarily through deterministic tool invocation (model inference) rather than LLM-based reasoning; consequently, it does not require a dedicated system prompt. The agent's workflow proceeds as follows:

1. Receive the 21-dimensional parameter vector for each selected scheme.
2. Invoke the TeM surrogate model to predict mass flow rate, isentropic efficiency, and total pressure ratio.
3. Format and return the prediction results.

Scheme selection and version resolution are handled by shared utility prompts (omitted for brevity).
