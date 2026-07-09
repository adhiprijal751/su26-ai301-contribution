# Contribution [1]: [Create visual diagrams for documentation]

**Contribution Number:** [1] 
**Student:** Adhip Rijal 
**Issue:** https://github.com/Digital-Life-Repository-Standard/DLRS/issues/5  
**Status:** Phase III Complete

---

## Why I Chose This Issue
---
This issue interests me because it combines technical understanding with clear communication. As someone studying computer science and mathematics, I enjoy breaking down complex systems into forms that are easier for others to understand. The DLRS architecture involves concepts such as data flow, consent management, privacy boundaries, and repository organization, and creating visual diagrams for these areas would allow me to contribute meaningful documentation that benefits both new and existing contributors. I also appreciate that the issue has clearly defined deliverables and a direct impact on project accessibility and maintainability. 
This work aligns well with my current skills while also giving me an opportunity to learn more about system design documentation and privacy-focused architectures. I have experience reading codebases and technical documentation, and I am interested in improving my ability to communicate technical concepts through diagrams and visual representations. Through this project, I hope to gain a deeper understanding of the DLRS architecture, learn best practices for creating maintainable Mermaid diagrams, and improve my ability to document complex software systems in a way that is accessible to a broad audience of contributors.

---

## Understanding the Issue

### Problem Description

The DLRS project currently lacks a comprehensive set of visual diagrams that explain the repository structure, data flows, consent and withdrawal processes, and privacy architecture. While contributors can learn these concepts by reading documentation and source code, there are no centralized visual references that make the system easier to understand at a glance. This creates a higher barrier to entry for new contributors and makes it more difficult to communicate how different components of the project interact.

### Expected Behavior

The project should include a set of clear, maintainable diagrams that visually document key DLRS concepts and workflows. These diagrams should be stored in the docs/diagrams/ directory, preferably using Mermaid format, and linked from the appropriate documentation pages. Contributors should be able to quickly understand the repository organization, data processing lifecycle, consent management workflow, and privacy boundaries without needing to infer these relationships solely from code and text documentation.

### Current Behavior

The relevant architectural information is either distributed across documentation and source files or must be inferred from the repository structure. There are no standardized diagrams covering the required topics, making it more challenging for contributors to understand system design, data movement, and privacy protections.

### Affected Components

- docs/ documentation and contributor-facing materials
- Repository structure documentation (including directories such as humans/, schemas/, tools/, and key files like manifest.json and public_profile.json)
- Data flow documentation for Raw, Derived, Runtime, Index, and Audit layers
- Consent collection, withdrawal, and takedown process documentation
- Public registry and privacy boundary documentation
- README.md or other relevant documentation pages that should link to the new diagrams

---

## Reproduction Process

### Environment Setup

No special setup required beyond the base repo. Cloned DLRS, installed dependencies via pip install -r tools/requirements.txt, confirmed Python tools run correctly.

###Steps to Reproduce

1. Run ls docs/diagrams/ — directory does not exist
2. Run grep -r "mermaid" docs/ --include="*.md" -l — returns only docs/architecture.md
3. Run grep -n "diagram" README.md — returns no results
4. Open docs/architecture.md — contains exactly one high-level flowchart with no accompanying prose; no diagrams exist for repository structure, data layers, consent workflow, or privacy boundaries
5. Observed Result: One minimal diagram exists covering the top-level participant-to-audit flow only. No docs/diagrams/ directory. README does not link to any diagrams. All four diagram categories named in Issue #5 are entirely absent.
6. Expected Result: A docs/diagrams/ directory containing Mermaid diagrams for repository structure, data flow layers, consent/withdrawal process, and privacy boundaries, linked from relevant documentation.

### Reproduction Evidence

- **Commit showing reproduction:** There was no issue to reproduce as my issue is more so adding a feature so there is no changes to commit.
- **Screenshots/logs:** Existing diagrams:

```mermaid
flowchart LR
  A[Participant] --> B[humans/ record]
  B --> C[Schema Validation]
  C --> D[Human Review]
  D --> E[Registry]
  B --> F[Object Storage Pointers]
  F --> G[Build Pipeline]
  G --> H[Runtime]
  H --> I[Public Output Labeling]
  I --> J[Audit & Takedown]
```

- **My findings:** One minimal diagram exists covering the top-level participant-to-audit flow only. No docs/diagrams/ directory. README does not link to any diagrams. All four diagram categories named in Issue #5 are entirely absent.

---

## Solution Approach

### Analysis

Just the diagrams are entirely missing, need to understand the projecrt and build diagrams.

### Proposed Solution

Read throught the project understand its architectures and make some new file and put the diagram in.

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** No docs/diagrams/ directory exists. One minimal diagram exists in docs/architecture.md covering only the top-level flow. The four diagram categories in Issue #5 are entirely absent.

**Match:** The existing diagram in docs/architecture.md uses Mermaid flowchart LR syntax. That's the pattern to follow.

**Plan:** [Step-by-step implementation plan]
1. Create docs/diagrams/ directory
2. Create docs/diagrams/repository-structure.md — Mermaid diagram of the .life zip layout from LIFE_FILE_STANDARD.md §2 plus the repo directory structure
3. Create docs/diagrams/data-flow.md — two diagrams: the 5-step authoring pipeline (§5 of file standard) and the 5-stage runtime assembly pipeline (Part B §B.1)
4. Create docs/diagrams/consent-withdrawal.md — flowchart of consent evidence requirements and withdrawal polling lifecycle from COLLECTION_STANDARD.md §6 and LIFE_RUNTIME_STANDARD.md §2.5 + §4.3
5. Create docs/diagrams/privacy-boundaries.md — diagram of S0–S4 sensitivity levels and what storage tier each maps to (Git vs object storage)
6. Update docs/architecture.md to link to the new diagrams
7. Update README.md to link to docs/diagrams/

**Implement:** [Link to your branch/commits as you work]

**Review:**  Follow commit message conventions from CONTRIBUTING.md (Add:, Fix:, Docs: prefixes). One PR, documentation label.

**Evaluate:**  All four diagram files exist in docs/diagrams/. grep -r "mermaid" docs/ --include="*.md" -l returns all four new files plus architecture.md. Links from README and architecture.md resolve correctly.
---

## Testing Strategy

### Unit Tests
I didnt implement unit test this time as I was only adding visual representations, if i had to i would add tests like checking whether there is alt text text with diagrams and whether diagrams are consistent or not.


### Integration Tests
No integration tests required for this


### Manual Testing

I looked over the diagrams to see that they had consistent formatting and each came with alt text which was what i needed to make sure.

---

## Implementation Notes

### Week [3] Progress

Built four Mermaid diagrams covering all categories in Issue #5. Primary challenge was that source documentation was spread across three long spec files with no existing diagram references to build from. Diagram content was derived directly from LIFE_FILE_STANDARD.md §2 and §5, LIFE_RUNTIME_STANDARD.md Part B §B.1, COLLECTION_STANDARD.md §0 and §6, and the README sensitivity level definitions. Decided to use flowchart TD for hierarchical diagrams (repository structure, sensitivity levels) and flowchart LR for sequential pipelines (data flow, withdrawal lifecycle) to match the existing pattern in docs/architecture.md.
Code Changes:
Files modified:

docs/diagrams/repository-structure.md (new)
docs/diagrams/data-flow.md (new)
docs/diagrams/consent-withdrawal.md (new)
docs/diagrams/privacy-boundaries.md (new)
docs/architecture.md (added links to diagrams directory)
README.en.md (added Visual Diagrams entry in documentation section)

Key commits: 60386e9
Approach decisions: Used Mermaid format exclusively to match the one existing diagram in docs/architecture.md. Kept each diagram in its own file rather than combining them so individual diagrams can be linked from specific documentation pages independently.

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [[GitHub PR URL when submitted]](https://github.com/Digital-Life-Repository-Standard/DLRS/pull/129)

**PR Description:** Closes #5

Four Mermaid diagrams in a new docs/diagrams/ directory covering
repository structure, data flow, consent/withdrawal process, and
privacy boundaries. Updates docs/architecture.md and README.en.md
to link to the new diagrams.

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** **Merged**

---

## Learnings & Reflections

### Technical Skills Gained

Reading and navigating a large unfamiliar codebase to extract diagram content from spec documents. Understanding Mermaid flowchart syntax differences between TD and LR layouts. Learning how CI workflows are structured and which checks are blocking versus advisory.

### Challenges Overcome

docs/repo-directory-map.md was in Chinese and too thin to use as a source — had to read the actual spec files directly. README.md contains both Chinese and English in one file, which caused an initial edit to the wrong section that had to be reverted before committing.

### What I'd Do Differently Next Time

Check which README file is the English version before editing. Run grep to locate the exact line first rather than assuming file structure.
---

## Resources Used
- Used CLaude

