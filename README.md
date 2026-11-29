# Ontology_gated_verification
Project for first semester on RAG
## Experimental Evaluation

The proposed Ontology-Gated Verification (OGV) framework was evaluated on four benchmark datasets representing diverse factual verification challenges:

### Datasets

- **PubMedQA**: Biomedical question-answering dataset containing expert-annotated medical questions with supporting evidence and labels (yes/no/maybe).
- **KILT-NQ**: Open-domain factual question-answering benchmark derived from Natural Questions, requiring retrieval and verification of factual knowledge.
- **KILT-HotpotQA**: Multi-hop reasoning dataset where answers require combining evidence from multiple documents.
- **MultiTQ**: Temporal question-answering benchmark designed to evaluate time-sensitive and chronology-dependent factual claims.

### Evaluation Pipeline

The framework evaluates generated answers through four stages:

1. **Stage 1: Retrieval Sufficiency Assessment**
   - Semantic retrieval using dense embeddings.
   - Evidence ranking and threshold-based filtering.
   - Detection of insufficient evidence cases.

2. **Stage 2: Ontology-Gated Verification**
   - Atomic fact extraction from candidate answers.
   - Entity, relation, and concept grounding.
   - Semantic consistency checking against retrieved evidence.
   - Temporal constraint validation.

3. **Stage 3: Multi-Hop Knowledge Verification**
   - Knowledge graph construction from evidence.
   - Multi-hop reasoning over connected entities and relations.
   - Neural entailment analysis to assess factual support.

4. **Stage 4: Trust Aggregation and Calibration**
   - Aggregation of entailment, knowledge graph, temporal, and refusal signals.
   - Computation of a unified trust score.
   - Final verification decision: Supported, Contradicted, or Unknown.

### Metrics

The system is evaluated using:

- Verification Accuracy
- Precision, Recall, and F1-Score
- Entailment Confidence
- Knowledge Graph Consistency Score
- Temporal Consistency Score
- Trust Score Distribution
- Approval/Rejection Rate
- Multi-Hop Reasoning Success Rate

### Ablation Studies

Architectural ablation experiments assess the contribution of:

- Ontology-guided verification
- Temporal reasoning
- Knowledge graph verification
- Multi-hop reasoning
- Neural entailment assessment
- Trust aggregation components

These experiments quantify the impact of individual modules on overall verification performance and trust calibration.

### Key Objective

Unlike traditional RAG evaluation methods that focus primarily on answer correctness, OGV aims to estimate the trustworthiness of generated responses by explicitly validating factual claims, reasoning paths, temporal consistency, and evidential support before producing a final trust score.
