# OSWorld Samples

A curated collection of 23 OSWorld task samples designed for training and evaluating AI agents on desktop GUI automation tasks.

## Overview

This repository contains high-quality task samples from the OSWorld benchmark, focusing on realistic desktop automation scenarios across multiple applications including LibreOffice Suite, Chrome, VS Code, Terminal, and Thunderbird.

## Repository Structure

Each task sample is organized in its own directory with the following structure:

```
TaskName_XXX/
├── task_specification.json    # Complete task definition with evaluation logic
└── Task_Evaluation_Report.md  # Detailed performance analysis and training insights
```

## Task Categories

### Terminal & Development (7 tasks)
- **Terminal_Multi_App_Workflow_001**: Complex project setup with Git, VS Code, Chrome, and Thunderbird
- **Terminal_Formatting_002**: Terminal-based text formatting
- **Terminal_Configuration_004**: System configuration tasks
- **Terminal_Backup_Script_011**: Backup script creation and execution
- **Terminal_Table_Insertion_021**: Data table manipulation
- **VS_Code_Formatting_005**: VS Code editor formatting tasks

### LibreOffice Calc (8 tasks)
- **LibreOffice_Calc_Data_Analysis_003**: Cell styling with AutoFilter
- **LibreOffice_Calc_Marketing_Analysis_006**: Marketing data analysis
- **LibreOffice_Calc_Document_Formatting_007**: Document formatting operations
- **LibreOffice_Calc_Formatting_008**: Advanced formatting techniques
- **LibreOffice_Calc_Multi_App_Workflow_010**: Multi-application workflows
- **LibreOffice_Calc_Formatting_015**: Additional formatting challenges
- **LibreOffice_Calc_Data_Analysis_017**: Complex data analysis
- **LibreOffice_Calc_Formatting_019**: Style and format operations

### LibreOffice Writer (5 tasks)
- **LibreOffice_Writer_Chart_Creation_009**: Chart creation and embedding
- **LibreOffice_Writer_Formatting_013**: Document formatting
- **LibreOffice_Writer_Document_Formatting_016**: Advanced document styling
- **LibreOffice_Writer_Formatting_020**: Text formatting operations
- **LibreOffice_Writer_Formatting_022**: Complex formatting scenarios

### Chrome Configuration (3 tasks)
- **Chrome_Configuration_014**: Browser configuration tasks
- **Chrome_Configuration_018**: Settings and preferences
- **Chrome_Configuration_023**: Advanced browser automation

### LibreOffice Impress (1 task)
- **LibreOffice_Impress_Multi_App_Workflow_012**: Presentation creation workflows

## Task Specification Format

Each `task_specification.json` contains:

- **snapshot**: Base VM snapshot identifier
- **instruction**: Natural language task description
- **config**: Environment setup commands (downloads, installs, launches)
- **related_apps**: List of applications used
- **evaluator**: Automated evaluation logic
  - **postconfig**: Cleanup and evaluator setup steps
  - **func**: Evaluation function type
  - **result**: Evaluator execution command
  - **expected**: Success criteria
- **knowledge_points**: Key skills tested
- **coverage**: Detailed capability description
- **task_id**: Unique identifier
- **environment**: OS and screen resolution

## Evaluation Reports

Each `Task_Evaluation_Report.md` provides:

1. **Executive Summary**: Quick performance metrics
2. **Task Specification**: Detailed task requirements
3. **Model Evaluation Results**: Pass@k metrics and failure patterns
4. **Reference Solution**: Human baseline performance
5. **Training Data Structure**: SFT format details
6. **Evaluator Specification**: Automated grading logic
7. **Quick Reference**: Capabilities tested and complexity assessment

## Training Use Cases

### Supervised Fine-Tuning (SFT)
- Reference trajectories show optimal action sequences
- Screenshots paired with actions and intents
- Efficient keyboard shortcuts and navigation patterns

### Reinforcement Learning from Human Feedback (RLHF)
- Automated evaluators provide reward signals
- Pass@k metrics identify challenging tasks
- Failure pattern analysis guides improvement

### Evaluation & Benchmarking
- Standardized tasks for model comparison
- Reproducible evaluation setup
- Multiple complexity levels

## Key Capabilities Tested

| Capability | Description |
|------------|-------------|
| **Multi-App Coordination** | Orchestrating workflows across terminal, IDE, browser, and email |
| **File System Operations** | Creating directories, copying files, managing paths |
| **Git Operations** | Cloning repositories, managing branches |
| **IDE Configuration** | Installing extensions, creating config files |
| **Spreadsheet Automation** | Cell styling, filtering, formulas, charts |
| **Document Formatting** | Text styling, headers, layouts |
| **Browser Automation** | Navigation, bookmarking, configuration |
| **Email Composition** | Drafting emails with specific content |

## Complexity Levels

- **Low Complexity**: Single-app, < 15 steps (e.g., Terminal_Formatting_002)
- **Medium Complexity**: Multi-step within one app, 15-25 steps
- **High Complexity**: Multi-app coordination, 25-40 steps (e.g., Terminal_Multi_App_Workflow_001)

## Evaluation Metrics

All tasks include automated evaluators that verify:
- ✅ File existence and locations
- ✅ Content accuracy (exact match, regex patterns, include/exclude rules)
- ✅ Styling and formatting correctness
- ✅ Application state (bookmarks, extensions, configurations)
- ✅ Multi-step workflow completion

## Model Performance

Current evaluation baseline (Claude Sonnet 4.5):
- Evaluated on all 23 tasks with 8 runs each (Pass@8)
- Performance varies by complexity:
  - Simple single-app tasks: Higher pass rates
  - Complex multi-app workflows: Lower pass rates
  - Detailed metrics in individual task reports

## Assets & Resources

All required input files (spreadsheets, documents, configuration files) are hosted on HuggingFace:
- **Dataset**: `Cognyzer/OsWorld`
- **Format**: Task-specific subdirectories with input files and evaluators
- **Download**: Automatic via task configuration setup

## Getting Started

### Running a Task

1. Set up an Ubuntu Linux VM (1920×1080 resolution recommended)
2. Parse the `task_specification.json` for a task
3. Execute the `config` steps to prepare the environment
4. Execute the task instruction
5. Run the `evaluator.postconfig` steps
6. Execute the evaluator command and check against expected output

### Example: Running Task 001

```bash
# Setup environment
cd Terminal_Multi_App_Workflow_001
python3 setup_environment.py task_specification.json

# Agent executes task based on instruction
# ... agent actions ...

# Run evaluator
python3 /tmp/evaluator_script_fresh.py
```

## Training Pipeline

1. **Task Selection**: Choose appropriate difficulty level
2. **Environment Setup**: Execute config steps from task_specification.json
3. **Trajectory Collection**: Record screenshot-action-intent tuples
4. **Evaluation**: Automated grading via evaluator
5. **Fine-tuning**: Use successful trajectories for SFT
6. **RLHF**: Use evaluator scores as reward signals

## Future Directions

This initial release focuses on demonstrating the diversity and depth of OSWorld tasks. Future updates will include:

- 📄 Consolidated process documentation
- 📊 Comparative performance analysis across models
- 🎯 Training best practices and optimization techniques
- 🔧 Additional evaluation tooling
- 📈 Expanded task coverage

## Citation

If you use these samples in your research, please cite:

```bibtex
@misc{osworld-samples-cognyzer,
  title={OSWorld Task Samples: High-Quality Desktop Automation Benchmarks},
  author={Cognyzer},
  year={2026},
  publisher={GitHub},
  url={https://github.com/cognyzer/osworld-samples}
}
```

## Related Resources

- [OSWorld Official Repository](https://github.com/xlang-ai/OSWorld)
- [OSWorld Paper](https://arxiv.org/abs/2404.07972)
- [Cognyzer HuggingFace Datasets](https://huggingface.co/datasets/Cognyzer/OsWorld)

## License

This collection is provided for research and educational purposes. Individual task samples may be subject to the OSWorld project's original license terms.

---

**Organization**: [Cognyzer](https://github.com/cognyzer)  
**Contact**: For questions or collaboration opportunities, please open an issue on this repository.

