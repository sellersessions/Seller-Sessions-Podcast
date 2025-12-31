# Agents

This folder contains agent-specific configurations and documentation for the Seller Sessions Podcast automation system.

## 🤖 Active Agents

### Agent 26 - marketing_comms_suite
**Purpose:** Content generation and copywriting
**Folder:** `/agent-26-marketing-comms/`
**Capabilities:**
- Generate LinkedIn text posts (Tier 1)
- Create post captions for graphics (Tier 2)
- Token usage: ~1K-2K per task

### Agent 30 - admin_coordinator
**Purpose:** Workflow coordination and orchestration
**Folder:** `/agent-30-admin-coordinator/`
**Capabilities:**
- Coordinate multi-agent workflows
- Manage task sequencing
- Track completion status

### Agent 31 - social_media_design_agent
**Purpose:** Multi-platform graphic design
**Location:** `/Users/dannymcmillan/Documents/Claude-code-projects/Sub-Agents/Agent-31-Social-Media-Design`
**Reference folder:** `/agent-31-references/`
**Capabilities:**
- Create platform-specific designs (LinkedIn, Facebook, Instagram, etc.)
- AI content generation for graphics
- Export designs in multiple formats

### Agent 5 - file_organizer (This Agent)
**Purpose:** Directory structure optimization
**Capabilities:**
- Organize project files and folders
- Create documentation structure
- Maintain clean project organization

### Content Distribution Orchestrator (Planned)
**Purpose:** End-to-end content distribution automation
**Status:** In development
**Will coordinate:** All agents for complete automation pipeline

## 📁 Folder Organization

```
agents/
├── agent-26-marketing-comms/    # Marketing content generation
├── agent-30-admin-coordinator/  # Workflow coordination
└── agent-31-references/         # Links and references to Agent 31
```

## 🔗 External Agent Locations

**Agent 31 (Social Media Design):**
- Full agent location: `/Users/dannymcmillan/Documents/Claude-code-projects/Sub-Agents/Agent-31-Social-Media-Design`
- Access via: Direct path reference (not moved to keep Sub-Agents organization intact)

## 💡 Usage Notes

- Each agent folder will contain:
  - Configuration files
  - Agent-specific documentation
  - Example outputs
  - Integration guides

- For Agent 31, use the reference folder to store:
  - Links to the main agent
  - Quick access commands
  - Integration notes specific to this project

---

**Navigation:** [← Back to Main README](../README.md) | [View All Sub-Agents](/Users/dannymcmillan/Documents/Claude-code-projects/Sub-Agents/)
