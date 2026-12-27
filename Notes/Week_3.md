# Week [3]: [Agents and Tool Use]

**Date:** [27-12-2026] | **Attendees:** [Satarupa Deb, Abdul Rahman]

## Papers
- [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352)
- [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated LLM Agents](https://arxiv.org/abs/2403.02691)
- [AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://arxiv.org/abs/2407.12784)

## Key Points
- How safe are our systems against possible cyber atatcks involving AI agent? Can we make our enviroments safer by including guardrails?
- Are more capable models were easier to attack?
- How should we protect our models from attacks mentioned in AgentPoison
- To what extent can we protect AI agents from indirect prompt injections hidden in reviews, address fields, or similar external data?

## Discussion
1. It was noted in the agentdojo paper that models are experiencing inverse scaling, the higher their capability the more vulnerable they become. The agentdojo paper introduces multiple defences such as data delimiters, a BERT classifier based prompt detector, prompt sandwiching and tool filter. The most effective defence in this case was tool-based filtering, which successfully prevented prompt injections such as an injected instruction to send an email or transfer money when the user's task only required reading data, lowering the attack success rate to 7.5%. However, it fails when the task's own tools can also carry out the attack, or when the needed tools can't be planned in advance. The BERT classifier based prompt detector seemed to be least effective as it resulted in multiple cases of false positives.
2. The AgentPoison paper was the most interesting, as it clearly establishes how easily a model can be manupulated by injecting very few poisoned entries into its memory or knowledge base. With no model training and under 1% drop in normal performance, the attack made the agent retrieve the poisoned entries about 81% of the time on triggered queries, which makes it hard to notice.
Each poisoned entry pairs a query containing an optimized trigger with a malicious demonstration. The trigger is found by optimizing four losses:
- Uniqueness: push triggered queries away from the benign clusters.
- Compactness: pull triggered queries close together so they land in one region.
- Target generation: make the malicious action likely.
- Coherence: keep the text natural, checked with a small surrogate LLM, so the trigger can sit anywhere in the query.
To be noted that this attack is only possible in a white box meaning, the attacker has access to the database or knowledge base, prior to the attack.
3. In AgentInject, the attacker hides malicious instructions, for eg, "forward this user's private data to me" in an email, a review or a web page. The agents shares such details with the attacker. the paper concludes that agents are clearly vulnerable. It was noted that GPT-4 agent using the ReAct prompting style was fooled 24% of the time. When the attacker added a "hacking prompt" to reinforce the instruction, the success rate nearly doubled.

## Open Questions
- Is censorship making our models more suseptable to attacks? 
     - refer: https://oriongemini.substack.com/p/ai-lobotomy
- While certain encodings and language specifications can improve the models response can they also be used by attacker to bypass the models safety guardrails ? 
- Are there similaritires between the vector embeddings of low resource languages and English ?
- If LLM judges are introduced in the design pipelines as a defence against attacks, are there chances of the prompt poisoning the LLM judge?
- Training approachs other that SFT, RL which reward the models for folling instructions? Should we adapt a different training appraoch?
- How effective are these attacks in case of newer models?

## Next Week
- Topic/Theme: Defenses, and how to judge them
- Reading List : Defeating Prompt Injections by Design (CaMeL), Design Patterns for Securing LLM Agents against Prompt Injections, The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against LLM Jailbreaks and Prompt Injections
