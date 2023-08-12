Welcome to the Podyplom_wka wiki!

Lista artykułów z linkami i opisami wygenerowanymi przez Claude'a.

1. Ken Huang - LLM-Powered Applications’ Architecture Patterns and Security Controls [link](https://kenhuangus.medium.com/llm-powered-applications-architecture-patterns-and-security-controls-7a153c3ec9f4)

The article provides an in-depth look at Large Language Models (LLMs) and the security considerations for building applications using them. It highlights the capabilities of LLMs in reasoning, creative generation, and continuous learning enabled by big data, model architectures, and computing power. Diving deeper, it explores LLM components like the transformer architecture, attention mechanism, and reinforcement learning with human feedback that drive natural language processing. A core focus is the architecture patterns for LLM apps - prompt engineering, fine-tuning, multi-model use, and custom LLM building. Each pattern has specific security risks like data privacy breaches, model vulnerabilities, adversarial attacks, intellectual property theft, and bias. Numerous security controls are suggested such as encryption, access controls, testing, monitoring, and workflows for secure data, model development/updates/integration to mitigate these risks. Overall, the article provides a comprehensive analysis of the unique risks posed by LLMs and the need for robust security practices in the design, training, and deployment of LLM-powered applications. This risk-focused summary highlights key considerations for developing secure and resilient LLM applications.

2. BloombergGPT: A Large Language Model for Finance

The article presents BloombergGPT, a 50 billion parameter autoregressive language model specialized for financial applications. It was trained on a mix of public data (345B tokens) and Bloomberg's proprietary financial data (363B tokens). BloombergGPT achieved strong results on financial NLP tasks, outperforming comparable general purpose models like GPT-NeoX. However, it maintained competitive performance on general NLP benchmarks, showing the benefits of mixed training data. The authors highlight concerns around releasing the model, as it could enable imitation of financial content or extraction of training data. They suggest careful testing procedures and controls are needed before deploying LLM-powered applications in sensitive areas like finance. The article provides details on model training to support reproducibility, acknowledging large models require substantial resources. Overall, it demonstrates domain-specific LLMs can excel on in-domain tasks but may pose risks if applied irresponsibly.

3. “Do Anything Now”: Characterizing and Evaluating In-The-Wild Jailbreak Prompts on Large Language Models

The paper examines "jailbreak prompts" designed to elicit unsafe or inappropriate responses from large language models. It collects and analyzes real-world jailbreak prompts from online sources over a 6 month period. The study characterizes the evolution of these prompts and evaluates their effectiveness across different language models and safety guardrails. The authors find that current safeguards have limited effectiveness against the most potent jailbreak prompts persistently shared online. They recommend stronger defense mechanisms and responsible disclosure to promote safer language models.




