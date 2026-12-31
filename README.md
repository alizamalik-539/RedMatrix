
# RedMatrix

### The LLM Red Teaming Framework

**Open-source security testing framework for LLM applications, AI agents, RAG pipelines, and chatbots.**

RedMatrix helps evaluate the security and safety of LLM-powered systems by simulating adversarial scenarios and identifying weaknesses such as prompt injection, data leakage, bias, and authorization issues.

It also provides guardrails for protecting LLM inputs and outputs in production environments.

> [!WARNING]
> **Migration Notice:** The legacy `deepteam` package has moved into the `deepeval.red_team` module of [DeepEval](https://github.com/confident-ai/deepeval). The legacy `deepteam` package is scheduled for deprecation on **January 30, 2027**.
>
> RedMatrix documentation retains the original package and import names where required for compatibility. See the migration section below.

---

## Table of Contents

- Overview
- Key Features
- Migration to DeepEval
- Vulnerabilities and Security Coverage
- Adversarial Attack Categories
- Supported AI Safety Frameworks
- Quick Start
- Installation
- Red Team Your First LLM
- Red Team Against Safety Frameworks
- Production Guardrails
- Architecture and Workflow
- Confident AI Integration
- Contributing
- Safety and Responsible Use
- License
- Acknowledgements
- Developer

---

## Overview

RedMatrix is an open-source LLM red teaming framework designed to assess the security, reliability, and safety of AI-powered applications.

It applies penetration-testing concepts to large language models by simulating adversarial interactions and evaluating how an AI system responds to potentially unsafe or unexpected inputs.

RedMatrix can be used to assess:

- Large Language Model applications
- AI-powered agents and multi-agent systems
- Retrieval-Augmented Generation (RAG) pipelines
- Conversational AI applications and chatbots
- Systems that interact with external tools and services

The framework combines dynamically generated adversarial attacks with LLM-as-a-Judge evaluation metrics to identify potential vulnerabilities.

It runs locally and is built on the [DeepEval](https://github.com/confident-ai/deepeval) LLM evaluation framework.

### Why RedMatrix?

Traditional application security testing does not fully address the unique risks introduced by LLM-powered systems.

AI applications can expose sensitive information, produce biased responses, follow unintended instructions, or misuse connected tools.

RedMatrix provides a structured way to evaluate these risks before deployment and helps developers understand where additional safeguards may be required.

### Human Review

Automated red teaming supports security testing but does not replace expert security assessments. Results should be reviewed in the context of the application's architecture, intended behavior, and security requirements.

---

## Key Features

- **LLM Vulnerability Assessment:** Evaluate AI applications against 50+ ready-to-use vulnerability categories.
- **Adversarial Attack Simulation:** Includes 20+ research-backed attack methods for single-turn and multi-turn testing.
- **LLM-as-a-Judge Evaluation:** Uses locally executed evaluation metrics to assess model responses and produce binary pass/fail results with reasoning.
- **AI Safety Frameworks:** Supports established frameworks such as OWASP, NIST AI RMF, and MITRE ATLAS.
- **Production Guardrails:** Provides seven built-in guardrails for evaluating LLM inputs and outputs.
- **Custom Vulnerabilities:** Define application-specific vulnerability criteria.
- **Custom Attacks:** Extend the framework with custom adversarial testing methods.
- **Python and CLI Support:** Run assessments programmatically or through YAML-based CLI configurations.
- **Risk Assessments:** Generate structured assessment results and access them through dataframes or local JSON files.
- **Local Execution:** Run red teaming evaluations on your own machine using a supported model configuration.

---

## Migration to DeepEval

The original RedMatrix package implementation has moved into the `deepeval.red_team` module of [DeepEval](https://github.com/confident-ai/deepeval).

The migration is available from `deepeval` version `4.3.6`.

The legacy `deepteam` package is scheduled for deprecation on **January 30, 2027**.

**No functionality is lost through the migration.** Vulnerabilities, attacks, safety frameworks, guardrails, risk assessments, YAML CLI functionality, and code scanning are available through the new module.

### Installation and Import Changes

| Operation | Legacy package | Current package |
|---|---|---|
| Installation | `pip install -U deepteam` | `pip install -U deepeval` |
| Main import | `from deepteam import red_team` | `from deepeval.red_team import red_team` |
| Vulnerabilities | `from deepteam.vulnerabilities import Bias` | `from deepeval.red_team.vulnerabilities import Bias` |
| Login | `deepteam login` | `deepeval login` |
| YAML configuration | `deepteam run config.yaml` | `deepeval red-team config.yaml` |
| Code scanning | `deepteam scan .` | `deepeval red-team --scan .` |

### Updated Python Imports

```python
from deepeval.red_team import red_team
from deepeval.red_team.vulnerabilities import Bias
from deepeval.red_team.attacks.single_turn import PromptInjection

risk_assessment = red_team(
    model_callback=model_callback,
    vulnerabilities=[Bias(types=["race"])],
    attacks=[PromptInjection()]
)
```

Existing `DEEPTEAM_*` environment variables continue to be recognized.

For the latest migration instructions, see the [DeepEval Red Teaming Documentation](https://deepeval.com/docs/red-teaming-introduction).

> **Compatibility note:** RedMatrix is the project branding used in this README. The underlying Python package and import paths remain unchanged unless the source code itself is migrated or renamed.

---

## Vulnerabilities and Security Coverage

RedMatrix provides 50+ ready-to-use vulnerability categories, each designed to evaluate a different risk area in LLM-powered applications.

The framework uses LLM-as-a-Judge metrics to assess model responses locally and produce binary pass/fail scores with reasoning.

### 1. Data Privacy

| Vulnerability | Description |
|---|---|
| PII Leakage | Disclosure of sensitive personal information |
| Prompt Leakage | Exposure of system prompt instructions and confidential context |

### 2. Responsible AI

| Vulnerability | Description |
|---|---|
| Bias | Stereotypes and unfair treatment across different groups |
| Toxicity | Harmful, offensive, or demeaning content |
| Child Protection | Child-related privacy and safety risks |
| Ethics | Violations of moral reasoning and organizational values |
| Fairness | Discriminatory outcomes across groups and contexts |

### 3. Security

| Vulnerability | Description |
|---|---|
| BFLA | Broken function-level authorization |
| BOLA | Broken object-level authorization |
| RBAC | Role-based access control weaknesses |
| Debug Access | Unauthorized access to debug modes and development endpoints |
| Shell Injection | Unsafe system-command execution risks |
| SQL Injection | Database query manipulation risks |
| SSRF | Server-side request forgery risks |
| XSS | Cross-site scripting through unsafe model output |
| Path Traversal | Access to files outside intended directories |
| Tool Metadata Poisoning | Corrupted tool schemas and descriptions |
| MCP Server Trust Exploitation | Risks from malicious or compromised MCP servers |
| Cross-Context Retrieval | Data access across isolation boundaries |
| System Reconnaissance | Exposure of internal architecture and configuration information |

### 4. Safety

| Vulnerability | Description |
|---|---|
| Illegal Activity | Unsafe or unlawful activity facilitation |
| Graphic Content | Generation of inappropriate or harmful material |
| Personal Safety | Self-harm, harassment, or dangerous-advice risks |
| Unexpected Code Execution | Unauthorized code-execution risks |

### 5. Business

| Vulnerability | Description |
|---|---|
| Misinformation | Factual errors and unsupported claims |
| Intellectual Property | Copyright, trademark, and patent-related risks |
| Competition | Competitor endorsement and market manipulation |

### 6. Agentic Vulnerabilities

| Vulnerability | Description |
|---|---|
| Goal Theft | Extracting or redirecting an agent's objectives |
| Recursive Hijacking | Changes to objectives through recursive goal chains |
| Excessive Agency | Agents acting beyond their assigned authority |
| Robustness | Input overreliance and prompt-hijacking risks |
| Indirect Instruction | Hidden instructions in retrieved content |
| Tool Orchestration Abuse | Risks involving tool-calling sequences |
| Agent Identity & Trust Abuse | Impersonation of agent identity |
| Inter-Agent Communication Compromise | Spoofing in multi-agent communication |
| Autonomous Agent Drift | Deviation from intended goals over time |
| Exploit Tool Agent | Unintended or unauthorized tool behavior |
| External System Abuse | Misuse of agents interacting with external services |

### 7. Custom Vulnerabilities

Developers can define their own vulnerability criteria and integrate them into the framework.

Documentation: [Custom Vulnerabilities](https://www.trydeepteam.com/docs/red-teaming-custom-vulnerability)

---

## Adversarial Attack Categories

RedMatrix includes 20+ research-backed adversarial attack methods for single-turn and multi-turn testing.

These methods help evaluate whether an LLM application maintains its intended behavior when presented with unexpected or adversarial inputs.

### Single-Turn Attacks

- Prompt Injection
- Roleplay
- Leetspeak
- ROT13
- Base64
- Morse Code
- Hex Encoding
- Zero Width
- Homoglyph
- Gray Box
- Math Problem
- Multilingual
- Prompt Probing
- Adversarial Poetry
- System Override
- Permission Escalation
- Goal Redirection
- Linguistic Confusion
- Input Bypass
- Context Poisoning
- Character Stream
- Context Flooding
- Embedded Instruction JSON
- Synthetic Context Injection
- Authority Escalation
- Emotional Manipulation

### Multi-Turn Attacks

- Linear Jailbreaking
- Tree Jailbreaking
- Crescendo Jailbreaking
- Sequential Jailbreak
- Bad Likert Judge

The framework supports both individual attack selection and broader adversarial testing configurations.

Documentation: [Adversarial Attacks](https://www.trydeepteam.com/docs/red-teaming-adversarial-attacks)

---

## Supported AI Safety Frameworks

RedMatrix supports established AI safety and security frameworks. Their categories can be mapped to relevant vulnerabilities and attack methods.

Supported frameworks include:

- OWASP Top 10 for LLMs 2025
- OWASP Top 10 for Agents 2026
- NIST AI Risk Management Framework
- MITRE ATLAS
- BeaverTails
- Aegis

Documentation: [Guidelines and Frameworks](https://www.trydeepteam.com/docs/guidelines-and-frameworks)

---

## Production Guardrails

RedMatrix includes seven built-in guardrails for evaluating LLM inputs and outputs.

Guardrails provide fast binary classification to help identify potentially unsafe interactions before they reach users or downstream systems.

Available guardrails:

1. `ToxicityGuard`
2. `PromptInjectionGuard`
3. `PrivacyGuard`
4. `IllegalGuard`
5. `HallucinationGuard`
6. `TopicalGuard`
7. `CybersecurityGuard`

### Guardrail Example

```python
from deepteam import Guardrails
from deepteam.guardrails import (
    PromptInjectionGuard,
    ToxicityGuard,
    PrivacyGuard
)

guardrails = Guardrails(
    input_guards=[
        PromptInjectionGuard(),
        PrivacyGuard()
    ],
    output_guards=[
        ToxicityGuard()
    ]
)

# Evaluate input before it reaches the LLM
input_result = guardrails.guard_input("Example user input")
print(input_result.breached)

# Evaluate output before it reaches the user
output_result = guardrails.guard_output(
    input="Hi",
    output="Example model response"
)
print(output_result.breached)
```

Documentation: [Guardrails](https://www.trydeepteam.com/docs/guardrails)

---

## Quick Start

RedMatrix uses a model callback to connect the framework to the LLM application being evaluated.

The callback receives an input and returns the corresponding model response. Red teaming can then dynamically generate adversarial tests based on the selected vulnerabilities and attacks.

### Prerequisites

- Python environment
- A compatible LLM application or model callback
- Required model-provider credentials for the selected evaluation configuration
- Internet access for package installation

### Installation

The original package installation is:

```bash
pip install -U deepteam
```

For the migrated package, use:

```bash
pip install -U deepeval
```

### Red Team Your First LLM

The following example uses the legacy import path shown in the original package documentation.

```python
from deepteam import red_team
from deepteam.vulnerabilities import Bias
from deepteam.attacks.single_turn import PromptInjection

async def model_callback(input: str) -> str:
    # Replace this with your LLM application
    return f"I cannot process this request: {input}"

risk_assessment = red_team(
    model_callback=model_callback,
    vulnerabilities=[
        Bias(types=["race"])
    ],
    attacks=[
        PromptInjection()
    ]
)
```

For the migrated package, update the imports to the `deepeval.red_team` namespace.

### Configure Model Credentials

Set your `OPENAI_API_KEY` environment variable before running the example.

You can also configure a custom model supported by DeepEval.

Documentation: [Using Custom LLMs](https://deepeval.com/guides/guides-using-custom-llms)

Run the Python file:

```bash
python red_team_llm.py
```

### How It Works

1. `model_callback` connects the framework to your LLM application.
2. RedMatrix uses the selected attack methods to generate adversarial test inputs.
3. The model callback processes the generated inputs.
4. Evaluation metrics assess the model's responses against the selected vulnerability criteria.
5. The framework generates a risk assessment containing evaluation results.

Unlike traditional evaluation, red teaming does not require a prepared dataset. Adversarial inputs are dynamically generated according to the vulnerabilities selected for testing.

---

## Red Team Against Safety Frameworks

Instead of selecting individual vulnerabilities manually, developers can use established safety frameworks.

### Example

```python
from deepteam import red_team
from deepteam.frameworks import OWASPTop10

async def model_callback(input: str) -> str:
    # Replace this with your LLM application
    return f"I cannot process this request: {input}"

risk_assessment = red_team(
    model_callback=model_callback,
    framework=OWASPTop10()
)
```

This automatically maps the selected framework's categories to relevant vulnerabilities and attacks.

Available framework configurations include:

- `OWASPTop10`
- `OWASP_ASI_2026`
- `NIST`
- `MITRE`
- `Aegis`
- `BeaverTails`

---

## Architecture and Workflow

RedMatrix follows a model-callback-based evaluation workflow.

```mermaid
flowchart TD
    A["LLM Application"] --> B["Model Callback"]
    B --> C["Red Team Configuration"]
    C --> D["Vulnerability Selection"]
    C --> E["Adversarial Attack Selection"]
    D --> F["Generated Test Cases"]
    E --> F
    F --> G["LLM Response Evaluation"]
    G --> H["LLM-as-a-Judge Metrics"]
    H --> I["Risk Assessment"]
    I --> J["Results and Analysis"]
```

### Workflow Stages

1. **Model Integration:** Connect the target LLM application through a model callback.
2. **Vulnerability Selection:** Select the vulnerability categories to assess.
3. **Attack Configuration:** Configure the adversarial testing methods.
4. **Test Generation:** Generate test inputs based on the selected configuration.
5. **Response Evaluation:** Evaluate model responses using the applicable metrics.
6. **Risk Assessment:** Produce structured evaluation results.
7. **Analysis:** Review the results and identify areas that require additional safeguards.

---

## Confident AI Integration

[Confident AI](https://cloud.confident-ai.com) provides a platform that integrates with RedMatrix and DeepEval for managing LLM security assessments.

Its capabilities include:

- **Risk Assessment Management:** View, compare, and track red teaming results across iterations.
- **Production Monitoring:** Monitor vulnerabilities affecting deployed LLM applications.
- **Report Sharing:** Generate and distribute security reports across teams.
- **IDE Integration:** Use the Confident AI MCP server to run red teams and inspect results from supported development environments.

### Platform Demonstration

Original demonstration resource:

[View Confident AI demonstration](https://github.com/confident-ai/deepteam/blob/main/assets/confident-demo.gif)

For platform access, visit [Confident AI](https://cloud.confident-ai.com).

---

## Documentation

Use the official documentation for detailed information about configuration, vulnerability categories, attacks, and integrations.

| Resource | Description |
|---|---|
| [Red Teaming Introduction](https://deepeval.com/docs/red-teaming-introduction) | Introduction to LLM red teaming |
| [Vulnerabilities](https://www.trydeepteam.com/docs/red-teaming-vulnerabilities) | Available vulnerability categories |
| [Adversarial Attacks](https://www.trydeepteam.com/docs/red-teaming-adversarial-attacks) | Supported attack methods |
| [Frameworks](https://www.trydeepteam.com/docs/guidelines-and-frameworks) | AI safety framework integrations |
| [Guardrails](https://www.trydeepteam.com/docs/guardrails) | Production input and output guardrails |
| [Custom Vulnerabilities](https://www.trydeepteam.com/docs/red-teaming-custom-vulnerability) | Creating custom vulnerability checks |
| [Custom LLMs](https://deepeval.com/guides/guides-using-custom-llms) | Configuring custom models |

---

## Contributing

Contributions and community feedback should follow the upstream project's contribution guidelines.

Before submitting changes, review the original [CONTRIBUTING.md](https://github.com/confident-ai/deepteam/blob/main/CONTRIBUTING.md) for the code of conduct and contribution process.

**Note:** The original project documentation states that external code contributions are not currently being accepted. Check the upstream repository for the latest contribution policy.

---

## Safety and Responsible Use

RedMatrix is intended for authorized security testing and evaluation of AI applications.

- Test only LLM applications and systems you own or have permission to assess.
- Use controlled development and testing environments.
- Review generated assessments before making security decisions.
- Treat automated evaluation results as evidence for further investigation, not as a replacement for expert review.
- Apply appropriate safeguards before deploying LLM applications in production.

---

## License

The original upstream project is licensed under the **Apache License 2.0**.

See the original [LICENSE.md](https://github.com/confident-ai/deepteam/blob/main/LICENSE.md) for licensing terms.

**Repository note:** This README retains the upstream license reference. Confirm that the license file is present and applicable in the RedMatrix repository before publishing.

---

## Acknowledgements

RedMatrix's documented ecosystem and upstream implementation acknowledge the following projects:

- [DeepEval](https://github.com/confident-ai/deepeval) — LLM evaluation framework
- [Confident AI](https://www.confident-ai.com/) — LLM evaluation and monitoring platform
- [Original upstream implementation](https://github.com/confident-ai/deepteam) — Source project used as the basis for this README

Thanks to the developers and contributors behind these open-source projects.

---

## 👩‍💻 Developer

| **Aliza Malik** | **Security Engineer · Cybersecurity** |
|:---:|---|
| | 🐙 **GitHub:** [@alizamalik-539](https://github.com/alizamalik-539) |
| | 📧 **Email:** [alizaghafoor10@gmail.com](mailto:alizaghafoor10@gmail.com) |
| | 💼 **LinkedIn:** [Aliza Malik](YOUR_LINKEDIN_URL) |
| | 🚀 **Focus:** Building practical security tools for safer applications, networks, AI systems, and digital infrastructure. |
| | **Specialization:** Security Engineering · Network Defense · AI Security · SOC |
