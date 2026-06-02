# Agent for Meeting Prep

A Microsoft Copilot Studio agent that turns a client meeting AI transcript and agenda into structured advisor meeting notes, a downloadable Word document, and a client-friendly email summary.

Built for wealth advisors (CFP/CFA/CPA context, Canadian financial/tax defaults), the agent captures exhaustive detail across the standard meeting agenda: General Updates, Financials, Cash Flow Planning, Investment Review, Insurance, Estate & Wills, Other Items, and Action Items.

## Features

- Generates exhaustive, fully-detailed client meeting notes from an uploaded transcript + agenda
- Produces a downloadable Word document via Power Automate flow (`Create text with GPT`)
- Generates a client-friendly email summary (no sensitive figures)
- Surfaces in Microsoft Teams and Microsoft 365 Copilot
- Uses generative AI orchestration with integrated authentication

## Project Structure

```
Agent for Meeting Prep/
├── agent.mcs.yml              # Agent instructions, model, conversation starters
├── settings.mcs.yml           # Channels, AI settings, publish config
├── connectionreferences.mcs.yml  # Connector references (SharePoint, Word, Dataverse, M365)
├── actions/                   # Action definitions invoked by the agent
├── agents/                    # Sub-agent topics
├── settings/                  # Feedback settings
├── topics/                    # Conversation topics (Greeting, Fallback, Search, etc.)
└── workflows/                 # Power Automate flow definitions
```

## Prerequisites

- Microsoft Copilot Studio license
- Microsoft Power Platform CLI (`pac`) — [install guide](https://learn.microsoft.com/power-platform/developer/cli/introduction)
- A target Power Platform environment with Dataverse enabled
- Connections for: SharePoint Online, Word Online (Business), Dataverse, Microsoft 365 Copilot Chat MCP, Microsoft 365 Memory MCP

## Quick Setup

1. Clone the repo
2. Authenticate to your environment:
   ```powershell
   pac auth create --environment <your-env-url>
   ```
3. Import the agent as a solution into Copilot Studio:
   ```powershell
   pac solution pack --zipfile AgentForMeetingPrep.zip --folder "Agent for Meeting Prep" --processCanvasApps false
   pac solution import --path AgentForMeetingPrep.zip --publish-changes
   ```
4. In Copilot Studio, open the agent and configure the connection references listed in [connectionreferences.mcs.yml](Agent%20for%20Meeting%20Prep/connectionreferences.mcs.yml)
5. Publish the agent and enable the Teams / Microsoft 365 Copilot channels

## Usage

1. Open the agent in Microsoft Teams or Microsoft 365 Copilot
2. Use the **Meeting Notes** conversation starter
3. Attach the client meeting AI transcript and the meeting agenda
4. The agent will:
   - Generate structured meeting notes (ClientNames, AdvisorNames, Date & Location, then agenda sections)
   - Invoke the `Create text with GPT` flow to produce a downloadable Word document link
   - Produce a "Client-Friendly Meeting Summary for Email"

## Configuration Notes

- Model: Experimental (Opus 4.7) — configured in [agent.mcs.yml](Agent%20for%20Meeting%20Prep/agent.mcs.yml)
- Authentication: Integrated (single sign-on)
- Language: English (1033); Canadian financial/tax context by default
- Code interpreter: enabled; web browsing: disabled

## Customization

- Edit instructions or conversation starters in [agent.mcs.yml](Agent%20for%20Meeting%20Prep/agent.mcs.yml)
- Adjust channels and AI behavior in [settings.mcs.yml](Agent%20for%20Meeting%20Prep/settings.mcs.yml)
- Modify or add topics under [topics/](Agent%20for%20Meeting%20Prep/topics)
- Update the document-generation flow under [workflows/](Agent%20for%20Meeting%20Prep/workflows)
