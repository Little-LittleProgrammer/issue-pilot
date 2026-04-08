## ADDED Requirements

### Requirement: Candidate issues are evaluated against auto-fix rules
The system SHALL evaluate each discovered open issue against a defined set of auto-fix selection rules before creating an execution task.

#### Scenario: Issue qualifies for auto-fix
- **WHEN** an open issue satisfies the active selection rules
- **THEN** the system marks the issue as eligible and adds it to the candidate execution queue

#### Scenario: Issue does not qualify for auto-fix
- **WHEN** an open issue fails one or more active selection rules
- **THEN** the system marks the issue as ineligible and excludes it from execution

### Requirement: Selection decisions are traceable
The system SHALL record the selection outcome for every evaluated issue, including the final decision and the rule reasons that led to that outcome.

#### Scenario: Selection rationale is recorded
- **WHEN** the system finishes evaluating an issue
- **THEN** the system persists a structured decision record containing eligibility status and decision reasons

### Requirement: Unsupported or risky issues are blocked from execution
The system SHALL prevent issues from entering automatic execution when required repository context is missing, when validation cannot be prepared, or when issue metadata indicates the task is out of supported scope.

#### Scenario: Execution is blocked due to missing prerequisites
- **WHEN** an issue is otherwise a candidate but the repository lacks required execution prerequisites
- **THEN** the system does not create an execution task and records the blocking condition

