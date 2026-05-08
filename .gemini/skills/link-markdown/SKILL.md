---
name: link-markdown
description: 
  Expertise in linking markdown files. Use when the user asks to link markdown
  files.
---

This skill automates the cross-linking of markdown files. It ensures that technical notes are bi-directionally linked and have a "Related Documents" section as per the project's documentation standards defined in `AGENTS.md`.

# Constraints
- **Target Directory**: Only operate on markdown files (`.md`) located in the `topics/` directory.
- **Link Format**: Use wikilink format: `[[topic-slug]]` (where `topic-slug` is the filename without the `.md` extension).
- **Structure**: Always ensure a `# Related Documents` section exists before the `# Related Topics` section (or at the end of the file).
- **No Duplicates**: Do not add a link if it already exists in the file (either inline or in the "Related Documents" section).
- **Consistency**: Maintain the header hierarchy and styling of the existing document.

# Procedure

## 1. Context Gathering
- List all files in the `topics/` directory to build a map of available topics.
- Note the filename of the current file being processed (the "Source").

## 2. Semantic Analysis
- Scan the content of the Source file for mentions of other topics.
- Mentions can be:
    - Exact matches of a filename (e.g., "what-is-deep-learning").
    - Title matches (e.g., "What is Deep Learning").
    - Strong technical keywords associated with a topic (e.g., if a topic is about "Tensors", look for the word "Tensor").

## 3. Inline Linking
- If a mention is found in the body text (excluding headers and the "Related Documents" section), convert the first occurrence of that term into a wikilink `[[topic-slug]]`.
- Be careful not to link generic words that might lead to irrelevant topics. Prioritize technical terms.

## 4. Updating "Related Documents"
- Ensure a `# Related Documents` section exists.
- For every other file in `topics/` that is semantically relevant but not linked inline:
    - Add it as a bullet point: `- [[topic-slug]]`.
- Ensure the links are sorted or logically ordered (e.g., following the learning roadmap stages if applicable).

## 5. Bi-directional Check
- For every link added from Topic A to Topic B, verify if Topic B also links back to Topic A.
- If not, the skill should ideally be applied to Topic B as well to ensure bi-directionality.

## 6. Final Review
- Verify all `[[link]]` targets correspond to actual files in `topics/`.
- Ensure the "Related Topics" section (tags) is preserved and follows the `# Related Documents` section.
