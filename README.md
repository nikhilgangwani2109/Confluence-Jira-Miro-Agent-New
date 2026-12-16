# Confluence, Jira & Miro Agent

A Copilot Studio agent project for helping users work with Jira and turn
source files into polished Confluence pages or Miro board content.

The agent can work from PDFs, Word documents, PowerPoint files, Markdown,
SQL, code, CSVs, and images. It interviews the user about the destination and
outline before creating content. Confluence pages default to drafts; Miro
content is live when created. The agent can help with Jira issues, but is
instructed not to create or modify Jira issues or comments.

## Repository contents

- `settings.mcs.yml` — agent settings, instructions, channels, and starters.
- `behaviors/` — skills for page building, design, interviewing, layout, and
  Miro.
- `capabilities/tools/` — Atlassian and Miro tool definitions.
- `connectors/` — connector metadata and OAuth configuration.
- `infrastructure/connections/` — connection references for synchronization.

Local `.mcs/` files are excluded from Git. Do not commit credentials or
environment-specific secrets.

## Working with the agent

1. Clone this repository and open its folder in VS Code.
2. Use the Copilot Studio extension to sign in to the environment where the
   agent is managed.
3. Pull the latest cloud version before editing if the environment already
   has newer changes.
4. Ensure the Atlassian and Miro connections are configured and authorized
   in the target environment.
5. Validate and push the agent changes using the extension's sync workflow.
6. Review the resulting draft in Copilot Studio, then publish it when ready.

Pushing this repository to GitHub versions the source files; it does not
publish the agent to Copilot Studio. Publishing makes the agent available
through its configured channels and sharing settings.
