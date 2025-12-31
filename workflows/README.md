# Workflows

This folder contains automation workflow definitions, diagrams, and configurations.

## 📂 Folder Structure

### `/mermaid/`
Workflow diagrams in Mermaid format
- `riverside_workflow_mermaid.mermaid` - Riverside content extraction workflow diagram

### `/json/`
Workflow configurations in JSON format
- `social-media-scheduler-workflow.json` - Social media scheduling workflow configuration

## 🔄 Available Workflows

### 1. Riverside Content Extraction Workflow
**File:** `/mermaid/riverside_workflow_mermaid.mermaid`
**Purpose:** Visualize the Riverside.fm content download automation
**Outputs:** 36+ content pieces per episode
- Magic Episode (1 full recording)
- Magic Clips (11 short videos)
- Hooks (6 videos)
- Magic Segments (6 longer clips)
- Snapshots (12+ images)

### 2. Social Media Scheduler Workflow
**File:** `/json/social-media-scheduler-workflow.json`
**Purpose:** Configure multi-platform posting schedule
**Platforms:** LinkedIn, Facebook, Instagram, YouTube, etc.

## 💡 Usage Guide

### Viewing Mermaid Diagrams
1. Use a Mermaid viewer (e.g., VS Code Mermaid extension)
2. Or paste into [mermaid.live](https://mermaid.live)
3. GitHub also renders Mermaid in markdown files

### Using JSON Workflows
1. Import into automation tools
2. Reference in Python scripts
3. Use for configuration management

## 🛠️ Creating New Workflows

When adding new workflows:
- **Mermaid diagrams** → Save to `/mermaid/` with `.mermaid` extension
- **JSON configs** → Save to `/json/` with `.json` extension
- **Update this README** with workflow description

**Naming convention:**
- Use kebab-case: `workflow-name.mermaid`
- Include version if needed: `workflow-name-v2.json`
- Be descriptive: `riverside-download-automation.mermaid`

## 📋 Workflow Status

| Workflow | Status | Location |
|----------|--------|----------|
| Riverside Extraction | ✅ Complete | `/mermaid/riverside_workflow_mermaid.mermaid` |
| Social Media Scheduler | ✅ Complete | `/json/social-media-scheduler-workflow.json` |
| Design Builder | 🚧 In Progress | TBD |
| Multi-Platform Posting | 📋 Planned | TBD |

---

**Navigation:** [← Back to Main README](../README.md) | [View Visual Guide](../docs/visual-guides/CONTENT-DISTRIBUTION-SYSTEM-VISUAL-GUIDE.md)
