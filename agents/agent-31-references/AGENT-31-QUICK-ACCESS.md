# Agent 31 - Social Media Design Agent
**Quick Access Reference**

## 📍 Location

**Full Path:**
```
/Users/dannymcmillan/Documents/Claude-code-projects/Sub-Agents/Agent-31-Social-Media-Design
```

**Quick Access Command:**
```bash
cd "/Users/dannymcmillan/Documents/Claude-code-projects/Sub-Agents/Agent-31-Social-Media-Design"
```

## 🎨 Capabilities

Agent 31 specializes in multi-platform social media graphic design:

- **AI Content Generation** - Create platform-specific copy
- **Design Creation** - Build graphics for all platforms
- **Multi-Format Export** - Export in optimal formats
- **Platform Optimization** - Sized for each platform

## 🌐 Supported Platforms

- LinkedIn (1200x627, 1200x1200)
- Facebook (1200x630)
- Instagram (1080x1080, 1080x1920)
- Twitter/X (1200x675)
- YouTube (1280x720)
- TikTok (1080x1920)

## 🔗 Integration with Seller Sessions

### Workflow Position
Agent 31 operates in **Tier 2** of the automation strategy:
- Tier 1: Text posts (Agent 26 only)
- **Tier 2: Graphics + Text (Agent 26 + Agent 31)**
- Tier 3: Riverside automation (Python scripts)

### Usage Flow
1. **Agent 26** generates caption copy
2. **Agent 31** creates platform-specific design
3. Design exported to `/content/processed/[platform]/`
4. Human-relay posts via browser automation

## 📋 Design Builder Access

**URL:** `teams.sellersessions.com/social-media-design-builder`

**Steps:**
1. Login with saved session
2. Select platform
3. Generate AI content or paste from Agent 26
4. Customize design
5. Export to processed folder

## 💾 Output Location

Designs should be saved to:
```
/Users/dannymcmillan/Documents/Claude-code-projects/Seller Sessions Podcast /content/processed/[platform]/
```

**Naming convention:**
```
platform-YYYY-MM-DD-description.ext
```

Example: `linkedin-2025-10-04-hook-clip-1.jpg`

## 🔄 Current Status

**Steps Complete:**
- ✅ Step 1: AI content generation
- ✅ Step 2: Browser control for design creation

**Steps Missing:**
- ❌ Step 3: Automated file storage
- ❌ Step 4: Post descriptions & scheduling

## 📖 Related Documentation

- [Main Project README](../../README.md)
- [Content Distribution Roadmap](../../docs/roadmaps/CONTENT-DISTRIBUTION-ROADMAP.md)
- [Visual System Guide](../../docs/visual-guides/CONTENT-DISTRIBUTION-SYSTEM-VISUAL-GUIDE.md)

---

**Last Updated:** October 4, 2025
**For Full Agent Details:** Visit the agent's directory in Sub-Agents
