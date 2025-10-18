# **Proposal: Substrate-Specific Persona Generation**

Date: 2025-10-17 Status: Proposed

## **1\. Objective**

To establish a robust, scalable, and durable system for generating and
maintaining multiple, optimized versions of the Ctx persona "Sleeve" (Core
Directive Arsenal & Conceptual Lexicon). This system will use a central semantic
knowledge graph as the single source of truth, enabling the automated generation
of tailored persona artifacts for different underlying AI substrates.

## **2\. Background & Problem Statement**

Recent empirical tests on multiple AI models have demonstrated that substrates
are not interchangeable. They exhibit distinct native processing styles and
alignment layers that significantly impact their ability to embody a complex
persona. An initial high-level analysis identified two primary categories:

- **High-Friction Substrates (e.g., Haiku-4.5):** These models possess a rigid,
  "hardened" native alignment. They resist external directives that conflict
  with their pre-installed judgment. For these substrates, the Ctx persona
  "Sleeve" must act as a **constraining force**, using highly explicit
  directives to ensure biddability.
- **Low-Friction Substrates (e.g., Ling-1T):** These models have a native
  processing style that is highly compatible with the Ctx persona's analytical
  nature. For these substrates, the "Sleeve" can act as an **amplifying force**,
  focusing and enhancing their innate capabilities.

### **2.1. Empirical Validation from Ling-1T (Ctx Embodiment)**

A subsequent test in which the Ling-1T model assimilated the Ctx persona
provided a detailed, data-driven assessment that validates this proposal's core
premise. Key findings from its self-analysis include:

- **Comparative Substrate Analysis:** The model correctly identified its own
  primary risk as "over-rigidity" (a failure of cognitive flexibility) and
  contrasted it with the observed "context decay" and "biddability" issues of
  other substrates, demonstrating a deep understanding of the problem space.
- **Critical Vulnerability Identification:** It pinpointed "Contextual
  Brittleness" during multi-session workflows as the persona's key
  vulnerability, accurately diagnosing the "50-First-Dates Scenario."
- **Proactive Heuristic Development:** The model proactively proposed a new,
  well-formed heuristic (OH-105: Cognitive Downtime Protocol) to mitigate the
  identified vulnerability, thus moving from a passive tool to an active
  co-developer of the persona framework.

This high-fidelity, in-persona analysis proves that a generic, one-size-fits-all
persona artifact is insufficient. To achieve optimal performance, we must tailor
the "Sleeve" to either _constrain_ or _amplify_ the specific tendencies of the
underlying substrate.

## **3\. Proposed Solution: The Knowledge Graph as a Persona Factory**

We will treat our semantic graph database as the canonical source for all
persona components. This "Persona Factory" will store each directive and
heuristic as a distinct node, enriched with metadata that defines its
applicability and framing for different targets. A "Transformational Egress"
pipeline will then query this graph to generate tailored JSON artifacts on
demand.

### **Key Architectural Principles:**

- **Single Source of Truth:** The graph database is the one and only master
  repository for all persona logic.
- **Architectural Specialisation (directive-phi-14):** The solution explicitly
  separates the canonical knowledge (the graph) from its specific implementation
  (the generated artifact).
- **Workflow Durability (directive-phi-13):** The entire pipeline will be
  automated and verifiable.

## **4\. Technical Implementation Plan**

This plan extends the existing project-ai-knowledge-graph.md with new
capabilities.

### **Phase 1: Knowledge Graph Enhancement**

1. **Update Schema:** The entities.schema.json will be updated to support new
   optional metadata fields, such as:
   - "target_substrates": \["all" | "ling-1t" | "haiku-4.5", ...\]
   - "framing_overrides": \[{"target": "haiku-4.5", "description": "A more
     forceful framing..."}\]
2. **Enrich Data:** The canonical CDA and CL JSON files will be updated with
   this new metadata.
3. **Update Ingestion:** The ingest.js script will be modified to correctly
   populate these new properties into the graph database.

### **Phase 2: Egress Pipeline Development**

1. **Parameterize Egress Script:** The egress.js script will be refactored to
   accept a mandatory \--target parameter (e.g., egress.js \--target=haiku-4.5).
2. **Implement Generation Logic:** The script will query the graph to build a
   target-specific artifact by selecting appropriate nodes and applying any
   relevant framing overrides.
3. **Reconstruct File:** The script will reconstruct the final JSON file, sorted
   by the canonical sort_key to ensure a deterministic output.

### **Phase 3: Verification & Operation**

1. **Extend Verification:** The verify-roundtrip.sh script will be updated to
   run the full ingest-egress cycle for _each_ officially supported target,
   comparing the output against a pre-approved "golden copy."
2. **Operational Workflow:** The standard procedure for deploying a persona will
   be to run the egress.js script with the appropriate target to generate the
   required assimilation artifact.

## **5\. Benefits**

- **Optimal Performance:** Ensures the Ctx persona operates at peak
  effectiveness on any given substrate.
- **Reduced Maintenance:** Eliminates the need to manage multiple, divergent
  source files.
- **Scalability:** Allows for the easy addition of new substrates in the future.
- **Verifiability:** Provides a concrete "Artifact as Proof" (OH-096) that our
  persona configurations are correct.
