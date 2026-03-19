# Project Decisions - Testnet Season 2 Documentation

## Document Structure Decisions

### Decision 1: Hierarchical Navigation
**Date**: 2026-03-19
**Context**: Need to organize documentation for both beginners and advanced users
**Decision**: Use 3-level hierarchy with sidebar organization:
- Level 1: Major sections (Getting Started, Setup, Participation, Rewards, Advanced, Support)
- Level 2: Topic groups (e.g., "Setup & Configuration" includes Prerequisites, Node Setup, Validator Setup)
- Level 3: Individual documents (e.g., "04-node-setup.md")

**Rationale**: Separates quick-start content from advanced topics while maintaining clear navigation. Users can find what they need without being overwhelmed.

**Alternatives Considered**:
- Flat structure with all docs in sidebar (rejected - too many items)
- Single long-page documentation (rejected - poor navigation)

---

### Decision 2: Content Prioritization
**Date**: 2026-03-19
**Context**: Need to determine what content to create first
**Decision**: Follow phased rollout approach:
1. Phase 1: Essential setup guides (pre-launch)
2. Phase 2: Participation and rewards (launch week)
3. Phase 3: Advanced topics (active participation)
4. Phase 4: Community resources (maturity)

**Rationale**: Enables immediate participation while building comprehensive coverage. Validators can join early, reducing time-to-value for users.

**Alternatives Considered**:
- Complete all documentation before launch (rejected - delays participation)
- Write documentation as needed (rejected - inconsistent coverage)

---

### Decision 3: Cross-Reference Strategy
**Date**: 2026-03-19
**Context**: Documentation will have interconnected topics
**Decision**: Implement bidirectional linking:
- Each document links to related sections
- FAQ section aggregates common issues with links to solutions
- External resources section with curated links

**Rationale**: Helps users navigate between related topics and find answers quickly. Reduces documentation silos.

**Alternatives Considered**:
- Linear reading order only (rejected - doesn't support different user needs)
- No cross-references (rejected - poor discoverability)

---

### Decision 4: Style and Tone
**Date**: 2026-03-19
**Context**: Documentation serves diverse audiences (beginners to experts)
**Decision**: Use clear, instructional tone with:
- Step-by-step numbered lists for procedures
- Active voice for instructions
- Warning boxes for critical information
- Consistent terminology (Gurufin for chain, not "Guru")

**Rationale**: Balances accessibility with technical accuracy. Consistent terminology reduces confusion.

**Alternatives Considered**:
- Casual/conversational tone (rejected - may lack professionalism)
- Highly technical jargon (rejected - excludes beginners)

---

### Decision 5: Versioning Approach
**Date**: 2026-03-19
**Context**: Testnet parameters may change during Season 2
**Decision**: Implement document versioning with:
- Version number on each major document
- "Last Updated" date on all pages
- Changelog in Home document
- Tag outdated content for review

**Rationale**: Users know if documentation is current. Makes it easy to identify stale content.

**Alternatives Considered**:
- No versioning (rejected - users can't verify currency)
- Separate docs for each version (rejected - maintenance burden)

---

## Content Gathering Decisions

### Decision 6: Primary Sources
**Date**: 2026-03-19
**Context**: Need authoritative information sources
**Decision**: Prioritize in this order:
1. Official Gurufin documentation (docs.gurufin.com)
2. Official GitHub repositories
3. Gurufin Portal (portal.gurufin.com)
4. Official social media and announcements
5. Community resources (secondary)

**Rationale**: Ensures accuracy and avoids spreading misinformation. Official sources are the single source of truth.

---

### Decision 7: Content Verification
**Date**: 2026-03-19
**Context**: Technical accuracy is critical
**Decision**: Implement three-layer verification:
1. Technical team review (accuracy)
2. Community beta testing (usability)
3. QA testing (follow guides from scratch)

**Rationale**: Multiple perspectives catch different types of errors. Beta testing with real users identifies clarity issues.

---

## Rollout Decisions

### Decision 8: Phased Approach
**Date**: 2026-03-19
**Context**: Cannot release all content at once
**Decision**: 4-phase rollout aligned with testnet stages:
1. Pre-Launch: Core setup guides
2. Launch Week: Participation and rewards
3. Active: Advanced topics
4. Maturity: Community resources

**Rationale**: Matches content availability to user needs at each stage. Prevents information overload.

**Alternatives Considered**:
- All-or-nothing launch (rejected - delays participation)
- Continuous streaming (rejected - inconsistent quality)

---

### Decision 9: Feedback Mechanism
**Date**: 2026-03-19
**Context**: Need to improve documentation based on user experience
**Decision**: Multi-channel feedback collection:
- Discord #documentation channel
- GitHub issues on docs repository
- Direct feedback from validators
- Support ticket analysis

**Rationale**: Different users prefer different feedback methods. Aggregating feedback provides comprehensive improvement data.

---

## Technical Decisions

### Decision 10: GitBook Platform
**Date**: 2026-03-19
**Context**: Need documentation hosting platform
**Decision**: Use GitBook for:
- Centralized documentation
- Version control
- Search functionality
- Mobile responsiveness
- Analytics

**Rationale**: GitBook provides all necessary features with good developer experience. Widely used in crypto space.

**Alternatives Considered**:
- GitHub Pages (rejected - less polished UX)
- Custom documentation site (rejected - unnecessary complexity)

---

## Open Decisions

### Decision 11: Translation Strategy
**Status**: Pending
**Context**: Gurufin has international community
**Open Questions**:
- Which languages to prioritize?
- Who will handle translations?
- When to translate (after English launch or parallel)?

### Decision 12: Video Content Scope
**Status**: Pending
**Context**: Video tutorials are highly effective
**Open Questions**:
- Which guides to video-ify first?
- Who will produce videos?
- What platforms to host on?

### Decision 13: Community Guide Program
**Status**: Pending
**Context**: Community members create valuable content
**Open Questions**:
- How to curate community guides?
- Incentives for contributors?
- Quality standards?

---

## Revision History

| Date | Decision | Author | Status |
|------|----------|--------|--------|
| 2026-03-19 | Document structure | Planning Team | Final |
| 2026-03-19 | Content prioritization | Planning Team | Final |
| 2026-03-19 | Cross-reference strategy | Planning Team | Final |
| 2026-03-19 | Style and tone | Planning Team | Final |
| 2026-03-19 | Versioning approach | Planning Team | Final |
| 2026-03-19 | Primary sources | Planning Team | Final |
| 2026-03-19 | Content verification | Planning Team | Final |
| 2026-03-19 | Phased rollout | Planning Team | Final |
| 2026-03-19 | Feedback mechanism | Planning Team | Final |
| 2026-03-19 | GitBook platform | Planning Team | Final |