## ADDED Requirements

### Requirement: Repository source can be registered for processing
The system SHALL accept a GitHub repository source as the starting point of an automation run, resolve the repository identity, and prepare a local repository context for downstream issue processing.

#### Scenario: Repository source is accepted
- **WHEN** a user submits a valid GitHub repository URL
- **THEN** the system creates a repository task with the normalized owner, repository name, and source URL

#### Scenario: Repository source is rejected
- **WHEN** a user submits an invalid or unsupported repository source
- **THEN** the system rejects the request and records a failure reason without starting issue discovery

### Requirement: Open issues are discovered with normalized metadata
The system SHALL retrieve open issues for a registered repository and normalize each issue into a structured record that includes at least the issue number, title, body, labels, state, author, and canonical link.

#### Scenario: Open issues are discovered successfully
- **WHEN** the repository task begins issue discovery for a reachable repository
- **THEN** the system stores a normalized list of open issues for subsequent selection

#### Scenario: Repository has no open issues
- **WHEN** issue discovery completes and the repository has no open issues
- **THEN** the system marks the repository task as complete without creating issue tasks

### Requirement: Repository context is captured for downstream automation
The system SHALL capture repository-level context needed by later stages, including the default branch, repository local path, and any detected validation entrypoints available before issue fixing begins.

#### Scenario: Repository context is prepared
- **WHEN** a repository task is initialized successfully
- **THEN** the system records repository context that can be consumed by selection, execution, and validation stages

