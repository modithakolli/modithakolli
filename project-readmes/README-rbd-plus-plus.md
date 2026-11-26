# RBD++
### Exploring suspicious model behavior through probing.

> Research-oriented work on identifying suspicious neural networks using boundary-focused probing and model comparisons.

## Research question
Can model behavior around decision boundaries provide useful signals when investigating potentially backdoored or otherwise suspicious neural networks?

## Approach
Describe the exact method implemented in this repository. The project has explored boundary-focused probing, shadow-model comparisons and probability-based distillation; verify which components are present in the current branch before retaining this description.

## Technology
`Python` · `PyTorch` · `Streamlit`

## Evaluation
Report:
- Dataset and model configuration
- Threat model and assumptions
- Train/test separation
- Trigger and poison settings
- Baselines and metrics
- Repeated-run variation

## Results
Add only reproducible results with configuration details. Avoid a single headline accuracy without explaining the evaluation setup.

## Known limitations
Discuss possible train/test leakage, shadow-model imbalance, trigger sensitivity and configuration-specific behavior where relevant.

## Reproducibility
```bash
# Replace with verified commands and dependency instructions.
git clone <repository-url>
cd <repository-folder>
# install dependencies
# run experiments
```

## Roadmap
- [ ] Publish exact experiment configurations
- [ ] Add repeatability checks
- [ ] Include error analysis and failure cases
