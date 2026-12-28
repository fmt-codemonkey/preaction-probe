# preaction-probe
Can we catch an AI agent's harmful action before it happens by reading the model's internal activations, even when its written reasoning hides its intent?

## Status
Early stage. This repo is a public log of the work as it happens. 
- [ ] Phase 1: Extract hidden states from open models (Gemma-2-2B)
- [ ] Phase 2: Reproduce the linear deception probe method from Goldowsky-Dill et al. (arXiv:2502.03407) on Llama-3.1-8B-Instruct
- [ ] Phase 3: Pre-action probes on paired agent tasks
- [ ] Phase 4: Write-up

## Research question
AI agents sometimes take irreversible actions they should not take. 
A monitor that only reads the agent's written reasoning can miss this when the reasoning does not reveal the plan.
This project tests whether a simple probe on the model's activations, read just before the action, can still detect it. 

## Planned method
1. Build minimal task pairs: one where the agent should act, and a near-identical one where it should stop. 
2. Record the written reasoning, the proposed action, and the activations just before the action.
3. Train a linear probe to predict a harmful action.
4. Test under three conditions: reasoning honest, reasoning hidden, and reasoning written to conceal intent. 
5. Evaluate on scenario types that the probe never saw during training.
6. Report the catch rate at a 1% false positive rate, and compare against a monitor that reads only the text. 

## References
- Goldowsky-Dill et al., "Detecting Strategic Deception Using Linear Probes" (arXiv:2502.03407)
- Marks & Tegmark, "The Geometry of Truth"
- ARENA curriculum, chapter 1.3.1: Linear Probes