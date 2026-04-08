## ADDED Requirements

### Requirement: Candidate fixes are validated before delivery
The system SHALL execute applicable repository validation commands for an issue task before any branch is pushed or any pull request is created.

#### Scenario: Validation succeeds
- **WHEN** an issue task has code changes and all selected validation commands exit successfully
- **THEN** the system marks the issue task as eligible for delivery

#### Scenario: Validation fails
- **WHEN** any selected validation command exits with an error
- **THEN** the system marks the issue task as not deliverable and records the failed validation result

### Requirement: Delivery only occurs for verified fixes with code changes
The system SHALL create a delivery artifact only when an issue task contains code changes, has a recorded fix summary, and has passed validation.

#### Scenario: Pull request delivery is allowed
- **WHEN** an issue task has non-empty code changes, a recorded fix summary, and successful validation results
- **THEN** the system proceeds to push a branch and create a pull request for that issue

#### Scenario: Empty or unverified fixes are blocked
- **WHEN** an issue task has no code changes or has not passed validation
- **THEN** the system does not push a branch and does not create a pull request

### Requirement: Pull requests include traceable repair context
The system SHALL include the issue link, repair summary, and validation outcome in the generated pull request content.

#### Scenario: Pull request content is generated
- **WHEN** the system creates a pull request for a delivered issue task
- **THEN** the pull request body includes the source issue reference, a summary of the applied fix, and the validation results
