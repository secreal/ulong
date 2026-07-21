---
title: "fix: Link Public Showcase from README"
type: fix
status: completed
date: 2026-07-22
---

# fix: Link Public Showcase from README

## Summary

Update the public showcase repository README so GitHub visitors can open the deployed ulong page directly instead of having to infer its GitHub Pages URL.

## Assumptions

*This plan was authored without synchronous user confirmation. The item below is an agent inference that fills a gap in the input and should remain easy to review.*

- The requested site is the repository owner's GitHub Pages deployment at `https://secreal.github.io/ulong/`.

## Requirements

- R1. `README.md` contains a clearly labeled, clickable link to `https://secreal.github.io/ulong/`.
- R2. The repository title remains intact and the README stays concise.

## Scope Boundaries

- Do not modify the generated showcase in `index.html`.
- Do not change GitHub Pages configuration or repository metadata.
- Do not add screenshots, badges, or unrelated profile content.

## Context & Research

### Relevant Code and Patterns

- `README.md` currently contains only the repository title.
- `index.html` is the deployed showcase artifact and remains unchanged.

## Key Technical Decisions

- Use a direct Markdown link with descriptive text so the destination is obvious and accessible from the repository landing page.

## Implementation Units

- U1. **Add the live showcase link**

**Goal:** Make the deployed showcase one click away from the public repository README.

**Requirements:** R1, R2

**Dependencies:** None

**Files:**
- Modify: `README.md`

**Approach:**
- Keep the existing title and add one short sentence containing the canonical HTTPS GitHub Pages URL.

**Patterns to follow:**
- Standard Markdown link syntax already rendered by GitHub.

**Test scenarios:**
- Test expectation: none -- this is a documentation-only change with no executable behavior.

**Verification:**
- GitHub-compatible Markdown exposes a clickable link whose target is exactly `https://secreal.github.io/ulong/`.
- `index.html` has no diff.

## Risks & Dependencies

| Risk | Mitigation |
|------|------------|
| The link points to the wrong deployment | Verify the existing `secreal/ulong` GitHub Pages URL before merge. |

## Sources & References

- Repository: `https://github.com/secreal/ulong`
- Live showcase: `https://secreal.github.io/ulong/`
