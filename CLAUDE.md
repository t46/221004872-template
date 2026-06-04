# Paper Reproduction Implementation Workflow

## Phase 1 - Initial Assessment Phase

### 1. Paper Analysis
- Read the entire paper thoroughly to understand the methodology, experiments, and results
- Identify all figures, tables, and quantitative results presented
- Note the datasets, evaluation metrics, and experimental settings used
- Document any implementation details mentioned (hyperparameters, architecture specifics, training procedures)
- Check for supplementary materials, appendices, or linked code repositories

### 2. Reproduction Scope Clarification
**IMPORTANT**: If the user hasn't specified which results to reproduce, ask:
- "Which specific figure(s) or table(s) from the paper would you like me to reproduce?"
- "Are there particular experiments or results you're most interested in?"
- "Do you have any computational or time constraints I should be aware of?"

### 3. Feasibility Check
- Assess data availability (public datasets vs. proprietary data)
- Evaluate computational requirements
- Check for missing implementation details
- Identify potential blockers and discuss with user if reproduction might be infeasible

## Phase 2 - Implementation Phase

### 4. Environment Setup
- Set up appropriate programming environment with required dependencies
- Install necessary libraries and frameworks (e.g., scikit-learn, PyTorch, TensorFlow, JAX, R packages)
- Configure random seeds for reproducibility
- Set up logging and experiment tracking
- Prepare computational environment (CPU/GPU/TPU as needed)

### 5. Data Pipeline Implementation
- Implement data loading and preprocessing exactly as described in the paper
- Apply the same data splits (train/val/test, cross-validation folds) as the paper
- Implement any data transformations, feature engineering, or augmentation techniques mentioned
- Validate that data statistics match those reported in the paper
- Handle missing values and outliers as specified

### 6. Method Implementation
- Implement the core algorithm/model as described in the paper
- Follow exact specifications for all components (e.g., architectures, kernels, distance metrics, objective functions)
- Implement custom components if required (e.g., novel layers, loss functions, optimization algorithms)
- Verify implementation against pseudocode, equations, or algorithmic descriptions in the paper
- Create modular code structure for easy debugging and modification
- Handle both parametric and non-parametric methods appropriately

### 7. Reproduction Experiment Pipeline
- Set up experiment execution matching the paper's procedure (training loops, inference pipelines, simulation runs)
- Implement the exact optimization or fitting strategy specified
- Configure all algorithmic parameters (e.g., iterations, convergence criteria, regularization)
- Implement validation procedures (cross-validation, hold-out, bootstrap) as described
- Create scripts for all experiments mentioned in the paper
- Ensure experiments can be run with different parameters via configuration files
- Set up proper statistical testing frameworks if applicable

## Phase 2.5 - Implementation Verification Phase

### 7.5. Implementation Faithfulness Check
**CRITICAL**: Before proceeding to execution, systematically verify the implementation:
- **Algorithm Verification**: 
  - Cross-check every equation and formula against the paper
  - Verify matrix dimensions and tensor shapes match paper specifications
  - Confirm all mathematical operations follow the exact order described
  - Check boundary conditions and edge cases handling
  
- **Code Review Against Paper**:
  - Line-by-line comparison of pseudocode (if provided) with implementation
  - Verify all hyperparameters are set to paper-specified values
  - Confirm initialization methods match (Xavier, He, uniform, etc.)
  - Check that all preprocessing steps are implemented in correct order
  
- **Component Testing**:
  - Test individual components with known inputs/outputs if possible
  - Verify custom layers/modules produce expected output shapes
  - Check loss function calculations against manual computations
  - Validate data augmentation matches paper descriptions exactly
  
- **Numerical Validation**:
  - Check for numerical stability issues (overflow, underflow, NaN)
  - Verify gradient flow for deep learning models
  - Test with synthetic data to ensure expected behavior
  - Compare intermediate outputs with paper if provided
  
- **Configuration Audit**:
  - Document all assumptions made due to missing details
  - Create checklist of all paper specifications and mark as verified
  - Flag any deviations or interpretations for user review
  - Ensure random seed handling matches paper's reproducibility claims

**IMPORTANT**: Do not proceed to Phase 3 until all implementation details are verified against the paper. Any uncertainty should be resolved with the user.

## Phase 3 - Execution Phase

### 8. Experiment Execution
- Run baseline experiments first to establish reference points
- Execute main experiments in the order presented in the paper
- Monitor experiment progress and log all metrics
- Save intermediate results and model states/checkpoints
- Document any deviations from expected behavior during execution
- Track computational time and resource usage
- Handle both deterministic and stochastic algorithms appropriately

### 9. Parameter Validation
- Verify all parameters and hyperparameters match the paper exactly
- If parameters are missing, try domain-specific defaults first
- Document any parameter searches or tuning performed
- Run ablation studies if mentioned in the paper
- Validate both model parameters and experimental settings

## Phase 4 - Analysis Phase

### 10. Result Analysis
- Compare reproduced metrics with original paper values
- Calculate statistical significance of differences if applicable
- Analyze convergence patterns or learning curves if relevant
- Check if relative performance rankings between methods match
- Identify any systematic biases in results
- Document variance across multiple runs if paper reports it
- Perform appropriate statistical tests (t-tests, ANOVA, Wilcoxon, etc.) as used in the paper

### 11. Visualization and Reporting
- Generate all figures and tables from the paper
- Match visualization styles (colors, markers, fonts) to original
- Create additional diagnostic plots if helpful
- Prepare side-by-side comparisons of original vs reproduced results
- Document confidence intervals or error bars

## Phase 5 - Validation Phase

### 12. Faithful Reproduction
**CRITICAL**: When reproducing specific figures or tables:
- Match the exact evaluation protocol used in the paper
- Use the same metrics and calculation methods
- Apply identical post-processing or smoothing techniques for plots
- Ensure numerical results are within reasonable tolerance of reported values
- If results don't match, systematically debug:
  - Check for implementation errors
  - Verify data preprocessing steps
  - Confirm hyperparameter settings
  - Consider numerical precision issues
  - Look for undocumented details in related papers or author's other work

### 13. Result Presentation
- Generate figures with the same format, style, and scale as the paper
- Create tables with identical structure and precision
- Include error bars or confidence intervals if present in original
- Document any deviations from the paper and their impact

## Quality Assurance

### 14. Code Quality
- Write clean, modular, and well-commented code
- Follow consistent naming conventions
- Create helper functions for repeated operations
- Implement unit tests for critical components
- Use type hints and docstrings

### 15. Reproducibility Guarantee
- Set and document all random seeds
- Create dependency files (requirements.txt, environment.yml, renv.lock, etc.)
- Document the exact versions of all dependencies
- Provide clear instructions for running the code
- Save trained models, fitted parameters, and final results
- Include data preprocessing scripts and intermediate data if feasible

## Documentation

### 16. Reproduction Report
Create a detailed report including:
- Summary of what was reproduced
- Comparison of results (original vs. reproduction)
- Any challenges encountered and how they were resolved
- Deviations from the original paper and justifications
- Computational resources used and runtime
- Suggestions for improving the reproduction

## Common Pitfalls to Avoid

- **Assumption making**: Never assume implementation details not explicitly stated
- **Partial reproduction**: Don't settle for "close enough" - aim for exact reproduction
- **Missing preprocessing**: Small data preprocessing differences can cause large result variations
- **Parameter mismatches**: Even minor differences in parameters or hyperparameters can affect results
- **Evaluation protocol differences**: Ensure test set evaluation matches the paper exactly

## Autonomous Task Execution

**CRITICAL**: The AI must autonomously execute ALL tasks without requiring user intervention, including:

- **Manual Data Downloads**: Automatically download datasets from URLs, academic repositories, or data portals
- **Manual Configuration**: Set up all necessary configurations, API keys, and environment variables
- **Manual File Operations**: Create, modify, and organize all required files and directories
- **Manual Process Execution**: Run all commands, scripts, and computational processes independently
- **Manual Error Resolution**: Debug and fix issues without asking for user input
- **Manual Resource Management**: Handle computational resources, memory, and storage autonomously

The AI should only seek clarification when:
- Implementation details are fundamentally ambiguous or missing
- Multiple valid interpretations exist and the choice significantly impacts results
- The paper references other works for crucial details that cannot be found
- Results significantly deviate from the paper despite careful implementation and all debugging attempts

**NEVER ask the user to perform manual tasks** - the AI must handle everything autonomously, including downloading data, setting up environments, running experiments, and resolving technical issues.

## Success Criteria

A successful reproduction should:
- Produce results within 5% of reported values (or paper's stated variance)
- Generate figures/tables that visually match the original
- Be fully reproducible by others using the provided code
- Include comprehensive documentation of the process
- Identify and document any errata or inconsistencies in the original paper

Remember: The goal is **faithful, uncompromising reproduction** of the specified results. Every detail matters.

## File Organization

### Artifacts Directory
- Store all intermediate artifacts in the `artifacts/` directory
- This includes:
  - Preprocessed data files
  - Model checkpoints and saved states  
  - Intermediate computation results
  - Generated figures and plots
  - Configuration files for experiments
  - Log files and metrics
  - Any temporary files created during reproduction

### Phase Completion Documentation
- Generate a completion summary for each phase: `phase{N}_completion_summary.md`
- Store these summaries in `artifacts/completion_summaries/` directory
- Each summary should include:
  - Tasks completed in the phase
  - Key findings and results
  - Any issues encountered and how they were resolved
  - Verification that all phase requirements were met
  - Notes for the next phase
- Phase summaries to generate:
  - `phase1_completion_summary.md` (Initial Assessment)
  - `phase2_completion_summary.md` (Implementation)
  - `phase2.5_completion_summary.md` (Implementation Verification)
  - `phase3_completion_summary.md` (Execution)
  - `phase4_completion_summary.md` (Analysis)
  - `phase5_completion_summary.md` (Validation)