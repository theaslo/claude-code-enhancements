Always read the CLAUDE.md file to understand scope of project and sub-projects. 
Carefully analyze the requirements in file: ($ARGUMENTS)/requirements.md
 
## Establish a plan of action
 
If ($ARGUMENTS)/plan.md exists, review ($ARGUMENTS)/plan.md to understand the existing plan before continuing.
 
Carefully analyze the current code base and memory.md to understand what has been completed so far and what still needs to be done.
 
Think hard about the requirements and how you would implement them.
 
Draft a detailed, step-by-step blueprint for building the requirements. Think hard about this blueprint, then develop a solid plan to achieve the objective.
 
Break the plan down into small, iterative chunks that build on each other.
 
Next, look at these chunks and then go another round time to break them into small steps.
 
Review the results and make sure that the steps are small enough to be implemented safely, but big enough to move the work forward.
 
Iterate until you feel that the steps are right sized for this work.
 
From here you should have the foundation defined to implement each step of your plan.
 
## Operating Model
 
Prioritize best practices, TDD, and incremental progress, ensuring no big jumps in complexity at any stage.
 
You **MUST** check in work after completing each step of the plan - ALWAYS use the step name for the commit message.
 
Make sure that each requirement builds on the previous requirements, and ends with wiring things together.
 
There should be no hanging or orphaned code that isn't integrated into a previous step.
 
Resulting code should be modular in nature, easy to understand, and be fully documented.
 
Store your plan in ($ARGUMENTS)/plan.md.
 
If ($ARGUMENTS)/plan.md already exists, ask the user whether they want to modify or replace the existing ($ARGUMENTS)/plan.md with this new plan.
 
Present the plan to the user for review and adjustment before making any changes.
 
# Progress Tracking
 
You MUST track your progress step by step.
 
- Document completed features/tasks which MUST include the feature completed date in file ($ARGUMENTS)/memory.md.
- Note the current implementation status of each component.
- Track outstanding issues and known limitations.
- Record decisions made and their rationales.
- Maintain a prioritized to-do list for remaining work.
- Update with each significant change to provide continuity between sessions.
- Include links to relevant resources discovered during development.
- Document any roadblocks encountered and attempted solutions.
- Useful remarks for future instances of Claude to use when picking up where it was left off
 
ALWAYS update ($ARGUMENTS)/memory.md after EACH plan step to ensure continuity between development sessions.
 
# Completion of Plan
 
ALWAYS check in the ($ARGUMENTS)/requirements.md and ($ARGUMENTS)/plan.md and any other file created in the ($ARGUMENTS) folder as part of this activity.
 