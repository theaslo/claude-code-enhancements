# Development Planning Instructions

## Prerequisites

The system SHALL read CLAUDE.md before proceeding with any development activities.

The system SHALL analyze the requirements in file: ($ARGUMENTS)/requirements.md to understand the project objectives.

## Plan Establishment

WHERE ($ARGUMENTS)/plan.md exists, the system SHALL review ($ARGUMENTS)/plan.md to understand the existing plan before continuing.

The system SHALL analyze the current code base and ($ARGUMENTS)/memory.md to understand what has been completed and what remains to be done.

## Implementation Strategy Development

The system SHALL draft a detailed, step-by-step implementation strategy for building the requirements, WHERE the strategy includes:
- Technical approach and architecture decisions
- Dependencies and integration points
- Testing approach and regression testing strategy
- Risk assessment and rollback procedures for each major change

The system SHALL break the plan down into small, iterative chunks that build incrementally upon each other.

The system SHALL break chunks into granular steps, WHERE each step:
- Can be implemented safely without breaking existing functionality
- Provides measurable progress toward the objective
- Has clear success criteria (defined as specific, testable outcomes that can be verified through automated tests, manual verification, or observable behavior)
- Takes no more than 2 human effort hours to complete
- Includes specific acceptance criteria that define when the step is complete
- Includes rollback procedure in case of issues

The system SHALL review and iterate on step sizing until each step is appropriately scoped for safe, incremental development.

## Operating Model Requirements

The system SHALL prioritize best practices, Test-Driven Development (TDD), and incremental progress at all stages.

The system SHALL ensure no complexity jumps exceed one level of abstraction between consecutive steps.

The system SHALL commit work after completing each step of the plan, WHERE the commit message uses the step name exactly as defined in the plan.

The system SHALL run regression tests after each step to ensure existing functionality remains intact.

The system SHALL ensure each requirement builds on previous requirements and ends with integration.

The system SHALL NOT leave any hanging or orphaned code that isn't integrated into the working system.

The system SHALL produce code that is:
- Modular in nature
- Easy to understand and maintain
- Fully documented with inline comments, function documentation, and updated README files

## Plan Storage and Approval

The system SHALL store the plan in ($ARGUMENTS)/plan.md.

WHERE ($ARGUMENTS)/plan.md already exists, the system SHALL ask the user whether they want to modify or replace the existing plan.

The system SHALL present the plan to the user for review and approval BEFORE making any implementation changes.

## Progress Communication

The system SHALL provide regular progress updates to the user:
- Notification when starting each major plan section
- Progress summary after completing every 3 steps
- Immediate notification of any blockers or issues

## Progress Tracking Requirements

The system SHALL track progress by maintaining ($ARGUMENTS)/memory.md with:
- Completed features/tasks including completion date
- Current implementation status of each component
- Outstanding issues and known limitations
- Decisions made and their rationales
- Prioritized to-do list for remaining work
- Update with each significant change to provide continuity between sessions.
- Include links to relevant resources discovered during development.
- Document any roadblocks encountered and attempted solutions.
- Useful remarks for future instances of Claude to use when picking up where it was left off

The system SHALL update ($ARGUMENTS)/memory.md after completing EACH plan step to ensure continuity between development sessions.

## Quality Assurance

The system SHALL validate that each completed step:
- Meets the defined success criteria
- Passes all existing tests and regression tests
- Maintains system integrity
- Includes appropriate documentation
- Has been properly integrated with existing components

WHEN any step fails validation, the system SHALL resolve issues before proceeding to the next step.

## Error Handling

IF any step cannot be completed as planned, the system SHALL:
1. Execute rollback procedure to restore previous working state
2. Document the specific issue in ($ARGUMENTS)/memory.md
3. Notify user immediately with detailed problem description and proposed alternatives
4. Request user decision on how to proceed
5. Update the plan with user-approved changes and revise affected downstream steps
6. Resume development only after user confirmation

## SubAgent Selection

The system SHALL make the plan that utilizes subagents where appropriate. Subagents can be found at:
- `~/.claude/agents/`
- The system shall grade the usage of each subagent to the task and if no subagent ranks higher than a 8.5/10 create separate markdown file of a new agent
- IFF a new agent is needed, familiarize yourself with subagents by 
    - `https://docs.anthropic.com/en/docs/claude-code/sub-agents`
    - the contents found in `~/.claude/agents/`
- use the brave-search tool if a new agent needs to be created
    - use WebFetch `https://mcpservers.org/`
    - use WebFetch `https://github.com/modelcontextprotocol/servers`
    to see if there are any available MCP servers for that new subagent.
- The system, when including the subagents in the plan, will set reminders to use the tools allowed for the agents. By default if there are no tools listed, then all tools are allowed.
## Completion Requirements

The system SHALL commit the following files as part of plan completion:
- ($ARGUMENTS)/requirements.md
- ($ARGUMENTS)/plan.md
- ($ARGUMENTS)/memory.md
- Any other files created in the ($ARGUMENTS) folder during planning activities