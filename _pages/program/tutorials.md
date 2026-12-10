---
title: Tutorials
layout: single
excerpt: "COLING 2027 Tutorials"
permalink: /program/tutorials/
sidebar:
  nav: "program"
toc: true
toc_sticky: true
sitemap: false
robots: noindex
---

## Sunday, May 9, 2027

### Tutorial 1: From Relevance to Utility: Retrieval–LLM Interaction in RAG and Agentic Search

**Organizers:** _Keping Bi, Minghao Tang, Jiafeng Guo_<br/>
**Time:** Morning<br/>
**Abstract:** Retrieval-augmented generation (RAG) and agentic search call for a shift from ranking documents by topical relevance to understanding how retrieved information helps large language models (LLMs) accomplish a task. Relevant passages may be redundant, conflicting, or poorly used, and evidence that benefits one model may offer little value to another. This tutorial examines retrieval–LLM interaction through the lens of utility: the contribution of retrieved information to generation, reasoning, verification, and action quality. We trace the progression from relevance and user-centric utility to LLM-centric utility, organized around five dimensions: task, model, context, evidence set, and evidence format. We explain how complementary evidence, knowledge conflicts, and the way information is incorporated into generation affect utility. We then survey methods for measuring and optimizing utility using human and LLM judgments, model feedback, and downstream outcomes. Coverage spans retriever learning, evidence selection and transformation, and adaptation of the LLM’s evidence use, with evaluation separating evidence usefulness, answer quality, evidential support, and computational cost. Extending this framework to agentic search, we examine query-, document-, and action-level utility: what to search for, which evidence to use, and when to inspect, verify, continue searching, or stop. We discuss trajectory supervision, reward design, and agent–retriever adaptation, alongside open challenges in model-specific utility, faithful evidence integration, and credit assignment over extended search trajectories. Through worked examples, participants will gain a framework for analyzing and improving retrieval–LLM systems. The tutorial is intended for NLP researchers, students, and practitioners with basic familiarity with neural NLP and LLMs.

### Tutorial 2: Memory-Augmented Large Language Models: From Long-Term Recall to Personalization and Agentic Learning

**Organizers:** _Kai Zhang, Xinyuan Zhang, Hongda Jiang, Hyokun Yun, Xiaozhong Liu, Xin Luna Dong_<br/>
**Time:** Morning<br/>
**Abstract:** As Large Language Models (LLMs) transition from stateless chat interfaces to persistent, lifelong personal assistants, memory has emerged as the critical bottleneck for maintaining coherence, learning user preferences, and enabling agentic self-evolution. This tutorial provides a comprehensive treatment of memory-augmented LLMs based on systematic analysis of ~2,700 recent papers (2022--2026). We organize the field around a unifying lifecycle: from how memory is organized and managed (linear, hierarchical, graph-based, parametric), to how it is retrieved for Recall-based Question Answering (reconstructing scattered facts from long histories), and how it enables selective Personalization and Recommendation (injecting appropriate user context without over-personalizing). We further cover Agentic Memory---experience replay, reflection, and cross-agent sharing---and conclude with evaluation frameworks, the Impossibility Triangle of memory, and open challenges in privacy and governance. Attendees will leave with a structured roadmap, evidence-backed deployment guidelines, and a clear map of open research opportunities.

### Tutorial 3: Sovereignty in NLP: The Longstanding Missions for Underrepresented NLP Research

**Organizers:** _Samuel Cahyawijaya, Peerat Limkonchotiwat, Alham Fikri Aji, Yunze Xiao, Lynnette Hui Xian Ng, Hitesh Laxmichand Patel, Amit Agarwal_<br/>
**Time:** Afternoon<br/>
**Abstract:** Underrepresented languages and cultures remain marginalized in global AI research, even as foundation models increasingly shape economies, public services, and governance. This tutorial reframes sovereign AI as a technical and social agenda for building NLP systems that support distinct linguistic and cultural contexts while remaining globally relevant. Using Southeast Asian NLP as a concrete case study, we synthesize progress in regional data hubs, culturally grounded evaluation, safety benchmarks, multimodal resources, and open foundation models. We then contrast this progress with the English-centric agentic AI frontier and outline a forward-looking research agenda for sovereignty-focused training, evaluation, and data creation.

### Tutorial 4: Large Language Models and Verifiable Reasoning

**Organizers:** _Xin Quan, André Freitas_<br/>
**Time:** Afternoon<br/>
**Abstract:** Large language models increasingly generate explicit reasoning artifacts in natural language and formal representations. The resulting artifacts expose LLM’s reasoning available for inspection. However, the inspection alone does not establish the validity of the reasoning they contain. A generated explanation can be fluent but unsupported, a chain of thought can improve an answer while failing to reflect the model’s actual decision process and a formally checked proof can verify a translated object whose relation to the original text remains uncertain. This tutorial provides a systematic introduction to verifiable reasoning with LLMs: reasoning settings in which natural-language evidence, assumptions, intermediate steps, explanations, proof structures, tool interactions, or formalisations are made explicit enough to be verified against stated criteria. We organise the field around tasks, resources, verification targets, modelling strategies, evaluation protocols, and erroneous cases, with special attention to the relation between formal validity, semantic preservation, faithfulness, material inference, multilinguality and domain-specific reasoning.

### Tutorial 5: Reading Between the Clauses: NLP for Legal Contract Understanding

**Organizers:** _Amrita Singh, Aditya Joshi_<br/>
**Time:** Afternoon<br/>
**Abstract:** Legal contracts govern critical relationships across commerce, employment, technology, and government. However, the volume, length, and complexity of contract documents, characterised by legal jargon, intricate clause structures, cross-references, and jurisdiction-specific interpretations, poses challenges for both legal professionals and computational systems. Despite advances in Legal NLP, research on legal contract understanding remains fragmented. This introductory tutorial addresses these gaps by providing an overview of key tasks, datasets, and methodological developments in Legal Contract Understanding (LCU), while discussing open challenges and emerging directions in the field. By connecting past advances to the present field, this tutorial aims to ignite collaboration among researchers and newcomers across NLP and law, while highlighting industry perspectives on the role of LCU in enabling AI-driven contract review and automated contract governance.

### Tutorial 6: Forced Alignment in the Era of Speech Foundation Models

**Organizers:** _Jiahong Yuan, Yiming Wang_<br/>
**Time:** Afternoon<br/>
**Abstract:** This tutorial provides a comprehensive introduction to forced alignment in the era of speech foundation models. It traces the development of forced alignment from classical HMM-based methods through CTC-based approaches and self-supervised speech representations to contemporary speech foundation models, focusing on three central questions: (1) Which representations and learning objectives yield precise temporal boundaries? (2) How can alignment remain robust when speech and transcripts do not perfectly match? and (3) How can forced alignment generalize across languages with minimal language-specific resources? Representative systems, including P2FA, Kaldi, MFA, WhisperX-style pipelines, and FlexAligner, will be used to illustrate broader methodological principles. The tutorial is intended for researchers and students working with spoken language data who seek to understand the foundations of forced alignment as well as the opportunities and limitations of speech foundation models.
