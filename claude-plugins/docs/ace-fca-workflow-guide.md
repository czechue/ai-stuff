# ACE-FCA Workflow Guide for Feature Development

A step-by-step guide for implementing new features using the Advanced Context Engineering for Coding Agents (ACE-FCA) methodology with humanlayer plugins.

## Overview

This guide follows the ACE-FCA methodology from [humanlayer/advanced-context-engineering-for-coding-agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md), which emphasizes:

- **Frequent Intentional Compaction**: Keep context window at 40-60%
- **Human-AI Collaboration**: Humans focus on high-leverage review points
- **Research → Planning → Implementation**: Never skip the first two phases
- **Quality over Speed**: "A bad line of code is... a bad line of code. But a bad line of a plan could lead to hundreds of bad lines of code."

## Example: Adding Omnisearch to Dashboard

This guide uses adding an omnisearch feature to a dashboard as the example, but the workflow applies to any feature development.

---

## Workflow Steps

### 0. PRE-SETUP (One-time per project)

Navigate to your target project and create the required directory structure:

```bash
cd /path/to/your-project
mkdir -p thoughts/shared/{plans,research,prs}
```

The humanlayer commands expect this structure for storing research, plans, and PR descriptions.

---

### 1. RESEARCH PHASE (Deep codebase analysis)

**Command:**
```bash
/research_codebase
```

**Example prompt:**
> "How is the dashboard structured? What UI patterns exist for navigation and search? What data sources could omnisearch query?"

**What happens:**
- Claude spawns 6 specialized agents in parallel to analyze the codebase
- Agents return findings with `file:line` references
- Comprehensive research document generated in `thoughts/shared/research/YYYY-MM-DD-description.md`

**Your action:**
- 📍 **READ the research report thoroughly**
- Understand the architecture before moving to planning
- This prevents planning on incorrect assumptions

---

### 2. PLANNING PHASE (Detailed implementation plan)

**Command:**
```bash
/create_plan
```

**What happens:**
- Claude asks clarifying questions about your feature:
  - What should omnisearch query? (pages, settings, data?)
  - What keyboard shortcuts? (⌘K, Ctrl+K?)
  - What should the UI look like? (modal, dropdown, sidebar?)
  - Fuzzy search or exact match?
- Claude generates detailed plan in `thoughts/shared/plans/YYYY-MM-DD-feature-name.md`
- Plan includes:
  - Implementation phases with specific file changes
  - Automated verification steps (tests, linting, builds)
  - Manual verification steps (UI testing, edge cases)
  - Success criteria

**Your action:**
- 🔥 **CRITICAL: Review and refine the plan carefully**
- This is the highest-leverage review point in the entire workflow
- Fix unclear steps, add missing details, challenge assumptions
- Remember: "A bad line of a plan could lead to hundreds of bad lines of code"

---

### 3. IMPLEMENTATION PHASE (Execute phase-by-phase)

**Command:**
```bash
/implement_plan thoughts/shared/plans/2025-10-27-omnisearch.md
```

**What happens:**
- Claude executes the plan phase-by-phase:
  - Phase 1: UI component
  - Phase 2: Search logic
  - Phase 3: Integration
  - Phase 4: Testing
  - etc.
- After each phase completes:
  - Automated verification runs (if specified)
  - Plan file updated with progress (✅ completed phases)
  - Checkpoint for human verification

**Your action:**
- Verify each phase works before proceeding
- Test the functionality incrementally
- Provide feedback if something doesn't work as expected

---

### 4. VERIFICATION PHASE (Validate against success criteria)

**Command:**
```bash
/validate_plan thoughts/shared/plans/2025-10-27-omnisearch.md
```

**What happens:**
- Claude runs automated verification steps:
  - Tests pass
  - Linting clean
  - Build succeeds
- Claude identifies manual verification requirements

**Your action:**
- Perform manual verification:
  - Test UI/UX thoroughly
  - Check edge cases
  - Verify performance
  - Test across different scenarios

---

### 5. FINALIZATION PHASE (Commits + PR)

**Create commits:**
```bash
/commit
```
- Analyzes changes and creates logical, atomic commits
- Groups related changes appropriately
- No Claude attribution (clean commit history)

**Generate PR description:**
```bash
/describe_pr
```
- Analyzes all commits in the branch
- Generates comprehensive PR description
- Includes summary, test plan, and verification steps
- Updates the PR automatically

---

## Key ACE-FCA Principles

### 1. Context Window Management (40-60%)
- Not too much context (wastes tokens, slows down)
- Not too little context (misses important details)
- Intentional compaction through research → plan → implementation flow

### 2. Human Review is Highest Leverage
- **Planning review** is the most critical checkpoint
- Catching mistakes in planning prevents 100x more mistakes in code
- Don't be passive - actively challenge and refine plans

### 3. Phase-by-Phase Execution
- Small, verifiable steps
- Frequent checkpoints
- Easy to course-correct
- Maintains context efficiency

### 4. Research Before Planning, Planning Before Implementation
- Never skip research - assumptions are expensive
- Never skip planning - unplanned code creates technical debt
- Time spent in early phases saves exponential time in later phases

### 5. Human-AI Collaboration
- AI excels at: research, pattern matching, generating code
- Humans excel at: judgment, priorities, UX decisions, edge cases
- Together: structured, intentional engineering practice

---

## Quick Reference

### Complete workflow for any feature:

```bash
# 1. Research
/research_codebase
# Prompt: Ask specific questions about architecture, patterns, and constraints

# 2. Plan (after reading research)
/create_plan
# Review the generated plan carefully!

# 3. Implement (after approving plan)
/implement_plan thoughts/shared/plans/YYYY-MM-DD-feature-name.md
# Verify each phase as it completes

# 4. Validate
/validate_plan thoughts/shared/plans/YYYY-MM-DD-feature-name.md
# Complete manual testing

# 5. Finalize
/commit
/describe_pr
```

---

## Tips for Success

1. **Be specific in research prompts** - "How does authentication work?" is better than "Tell me about the codebase"

2. **Take time with plan review** - This 10-minute investment prevents hours of rework

3. **Don't rush implementation** - Verify each phase before moving forward

4. **Keep plans updated** - If you discover new requirements during implementation, update the plan

5. **Use agents directly for specific questions** - The Task tool can invoke specialized agents (codebase-locator, codebase-analyzer, etc.) for targeted research

6. **Maintain the thoughts/ directory** - It becomes your project's institutional knowledge

---

## Troubleshooting

**"I don't have thoughts/ directory"**
- Create it: `mkdir -p thoughts/shared/{plans,research,prs}`
- Commit it to your repository

**"The plan seems incomplete"**
- That's what planning review is for! Add missing details before implementation

**"Implementation deviated from plan"**
- Update the plan to reflect reality
- Use `/iterate_plan` if significant replanning needed

**"I want to research specific files"**
- Use specialized agents directly via Task tool
- Or use `/research_codebase` with very specific prompts

---

## Related Documentation

- [ACE-FCA Methodology](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md)
- [humanlayer Plugin Documentation](./humanlayer.md)
- [Claude Code Plugins](https://docs.claude.com/en/docs/claude-code/plugins)
