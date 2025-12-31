# Educational Content Strategy for Amazon Sellers
## Real Learning from Two Weeks with Claude Code

**Created:** Thursday, 09 October 2025
**Approach:** Anti-hype, educational, value-focused
**Source:** Actual project work and real experiences

---

## Core Philosophy

**Not This:** "I made $4M in 30 days using AI"
**But This:** "Here's what I learned after 2 weeks of using Claude Code"

**Goal:** Help Amazon sellers overcome technology fears through honest education

---

## The Real Story

You've spent 2 weeks learning Claude Code. Here's what you discovered:
- Terminal isn't scary - you type "Claude" and have a conversation
- Most work is natural language, not coding
- Sub-agents are context files, not magic
- MCPs are just ways to connect Claude to tools
- Real projects have challenges and iterations

**This is your content foundation.**

---

## Content Ideas (Educational, Not Promotional)

### Theme 1: Terminal Demystification (15 ideas)

#### Idea 1: "All I Had to Type Was 'Claude'"
The terminal seemed scary. Then someone showed me: just type `Claude` and press enter. That's it. You're now having a conversation with AI that can help you code.

The fear was the unknown. The reality? Natural language.

**Educational Angle:** Show a screenshot of typing "Claude" in terminal. That's the entire barrier to entry.

#### Idea 2: "These Are the Only Commands I Use"
After 2 weeks with Claude Code:
- `npm install [package]` - Add a library
- `node scripts/test.js` - Test something
- `npm run dev` - Start a server
- `cat [file]` - Read a file
- `mkdir [folder]` - Make a folder

That's it. Claude explains what each does before running it.

**Educational Angle:** Real commands from real work. Nothing fancy.

#### Idea 3: "I Don't Memorize Commands Anymore"
Old way: Google "how to test Node.js script"
New way: Tell Claude "I need to test this script"

Claude knows the command. You know what you want to do.

**Educational Angle:** Shift from memorization to description.

#### Idea 4: "The Debug Script That Saved 3 Hours"
Scraper wasn't working. Instead of guessing, I asked Claude: "Can we test just the HTTP request part?"

Claude created `debug-fetch.js` - isolated the problem in 15 minutes.

**Educational Angle:** Show the actual debug script. Teach problem isolation.

#### Idea 5: "Error Messages in Plain English"
Got this error: `ECONNREFUSED 127.0.0.1:3000`

Pasted it to Claude: "Your dev server isn't running. Try `npm run dev` first."

**Educational Angle:** Errors aren't roadblocks with AI assistance.

#### Idea 6: "The Test Scripts Folder"
My `/scripts/` folder has:
- `test-scraper.js` - Test scraper logic
- `test-api.js` - Test API endpoint
- `debug-fetch.js` - Debug HTTP requests

Claude creates these on demand. Test pieces in isolation.

**Educational Angle:** Show actual folder structure. Teach modular testing.

#### Idea 7: "Terminal Is Just Texting Your Computer"
Instead of clicking buttons, you type what you want.
Claude knows the right words to type.
You describe what you need.

**Educational Angle:** Reframe terminal as communication, not coding.

#### Idea 8: "The Command I Was Afraid to Run"
`rm -rf` deletes everything. Scary.

So I ask Claude first: "Will this delete my project?"
Claude: "Yes, don't run that. Here's the safe version."

**Educational Angle:** AI as safety net for dangerous commands.

#### Idea 9: "Copy/Paste Is a Valid Strategy"
Claude gives me commands.
I copy them.
I paste them in terminal.
They work.

This is 80% of my "coding."

**Educational Angle:** Permission to not understand everything.

#### Idea 10: "The One Time I Needed Sudo"
Got "permission denied" error.
Claude: "You need sudo for that. Type your password when prompted."
Did it. Worked.

**Educational Angle:** Explain sudo without jargon.

#### Idea 11: "How I Actually Start Projects"
```bash
npm create next-app@latest my-project-name
cd my-project-name
npm install [packages I need]
npm run dev
```

Claude explains each step. I just copy/paste.

**Educational Angle:** Show real project initialization.

#### Idea 12: "The Scripts I Reuse"
Once Claude creates a test script, I keep it.
Next project? Copy it over.
Modify for new use case.

Commands are reusable.

**Educational Angle:** Build your own command library.

#### Idea 13: "When Terminal Actually Helps"
GUI apps freeze with large files.
Terminal handles 10,000 rows like nothing.

Not scary - just more powerful.

**Educational Angle:** When CLI beats GUI.

#### Idea 14: "The Difference Between Dev and Production"
`npm run dev` - For building and testing
`npm run build` - For deployment

Claude explains when to use which.

**Educational Angle:** Development workflow basics.

#### Idea 15: "I Broke Something and Fixed It in 2 Minutes"
Deleted wrong file.
Told Claude what happened.
Claude: "Your git repo has it. Run `git checkout HEAD -- [filename]`"

Recovered instantly.

**Educational Angle:** Git as time machine, explained simply.

---

### Theme 2: Natural Language Programming (15 ideas)

#### Idea 16: "The Conversation That Built a Web App"
Me: "I need a podcast player that pulls from Buzzsprout"
Claude: "Let's use Next.js. Here's why..."

20 minutes later: Full project structure with documentation.

**Educational Angle:** Show the actual conversation and what it produced.

#### Idea 17: "I Described the Problem, Not the Solution"
I didn't say "Create a Next.js app with Axios and Cheerio"
I said "I need to get podcast episodes from a website"

Claude suggested the tech stack with reasoning.

**Educational Angle:** Focus on problems, not implementations.

#### Idea 18: "The Debugger I Built by Asking"
Scraper returned empty array.
Me: "Can we add console.logs to see what's being parsed?"
Claude: Added logging to each step.
Found the issue immediately.

**Educational Angle:** Iterative problem-solving through conversation.

#### Idea 19: "How I Make Diagrams Without Drawing"
Me: "Show the flow: Browser → API → Scraper → Buzzsprout"
Claude: Creates Mermaid diagram.
Professional documentation, zero design skills.

**Educational Angle:** Text-to-diagram workflow.

#### Idea 20: "The API I Built Without Writing Code"
Me: "I need an API endpoint that returns episode data"
Claude: Created `/pages/api/episodes.js` with full implementation.

I reviewed it. Modified a few things. Done.

**Educational Angle:** Review and refine, not write from scratch.

#### Idea 21: "Adding Features Is Another Conversation"
Week 1: Basic scraper
Week 2: "Can we cache the results for 1 hour?"
Claude: Added caching logic with explanation.

**Educational Angle:** Iterative feature development.

#### Idea 22: "The Library I'd Never Heard Of"
Me: "How do I parse HTML?"
Claude: "Use Cheerio. Here's why it's good for this..."

Recommended tool + reasoning + example = learning.

**Educational Angle:** AI as technical advisor.

#### Idea 23: "Test First, Integrate Later"
Claude created standalone test scripts for each piece.
Once they worked individually, integrated them.

Modular development through conversation.

**Educational Angle:** Breaking down complex builds.

#### Idea 24: "The Documentation That Wrote Itself"
Claude: "Let me create project-documentation.md for this"
Included: Architecture diagram, file structure, challenges faced, commands used.

**Educational Angle:** Documentation as part of development.

#### Idea 25: "When I Don't Know the Right Question"
Me: "This isn't working but I don't know why"
Claude: "Let's check these 5 things..."

Diagnostic thinking automated.

**Educational Angle:** AI helps you ask better questions.

#### Idea 26: "The Refactoring Conversation"
Me: "This code works but feels messy"
Claude: "Let's separate concerns..." (shows cleaner version)

Code review on demand.

**Educational Angle:** Learning better patterns through refactoring.

#### Idea 27: "I Changed My Mind Mid-Build"
Started with API approach.
Realized scraping was better.
Claude: "No problem, here's how we pivot..."

Flexibility without starting over.

**Educational Angle:** Adapting approaches during development.

#### Idea 28: "The Explanation That Clicked"
Didn't understand async/await.
Claude: "Think of it like waiting in line at coffee shop..." (analogy)

Concept finally made sense.

**Educational Angle:** Technical concepts through analogies.

#### Idea 29: "How I Learn While Building"
Claude doesn't just give code - explains why.
"We use Axios because..." "Cheerio is better here because..."

Building and learning simultaneously.

**Educational Angle:** Active learning through projects.

#### Idea 30: "The 'What If' Game"
Me: "What if we need to handle 1000 episodes?"
Claude: "Here's how we'd optimize..."

Exploring possibilities before problems arise.

**Educational Angle:** Proactive architecture thinking.

---

### Theme 3: Sub-Agents Explained (12 ideas)

#### Idea 31: "What Are Sub-Agents? (They're Not What You Think)"
They're not separate AI models.
They're context files that prime Claude to act as a specialist.

Like putting on different hats: researcher hat, writer hat, coder hat.

**Educational Angle:** Demystify the concept with simple analogy.

#### Idea 32: "The Four Specialists I Built"
1. Research Analyst - Desk research and intelligence briefs
2. Content Writer - Blog posts and articles
3. Dev Assistant - Code reviews and architecture
4. Workshop Launcher - Tutorial creation

All just context files.

**Educational Angle:** Show what each actually does.

#### Idea 33: "The Launcher Script Is 10 Lines"
```bash
#!/bin/bash
AGENT_NAME=$1
cat "agents/${AGENT_NAME}/context.md"
echo "Ready to work as $AGENT_NAME"
```

That's the entire system.

**Educational Angle:** Show the actual code - it's simple.

#### Idea 34: "How Context Priming Actually Works"
The researcher context says:
"Conduct structured research. Include sources. Fact-check. No speculation."

Now Claude acts like a research analyst.

**Educational Angle:** Show actual context file example.

#### Idea 35: "Why I Archived the Sub-Agents System"
Built complex multi-agent setup.
Used it for a week.
Realized: simpler is often better.

The learning from building it still has value.

**Educational Angle:** It's okay to simplify after experimenting.

#### Idea 36: "The Workshop Launcher Agent"
Designed to create step-by-step tutorials.
Progressive difficulty.
Hands-on exercises.

Context definition ≠ coding. Just describing the role.

**Educational Angle:** Show how to design an agent role.

#### Idea 37: "One Agent, One Task"
Don't mix roles.
Research agent does research.
Writing agent does writing.

Focus = consistency.

**Educational Angle:** Specialization benefits.

#### Idea 38: "The Output Folder Strategy"
Each agent has its own output directory:
- `agents/researcher/outputs/research/`
- `agents/content-writer/outputs/content/`

Work stays organized automatically.

**Educational Angle:** Organization through structure.

#### Idea 39: "Switching Agents Mid-Project"
Start with research agent for market analysis.
Switch to content agent for writing.
Switch to dev agent for implementation.

Different phases, different specialists.

**Educational Angle:** Workflow design with agents.

#### Idea 40: "Creating Custom Agents"
1. Create directory: `agents/your-agent/`
2. Write `context.md` with role definition
3. Create `outputs/` folder
4. Done

No complex setup.

**Educational Angle:** How to create your own.

#### Idea 41: "The Archive Teaches Too"
Archived the sub-agents system on Jan 9.
Didn't delete - preserved for reference.
Clean workspace + learning history.

**Educational Angle:** Archiving as learning strategy.

#### Idea 42: "When Simpler Won"
Complex system vs simple approach.
For daily work, simple won.
For experimentation, complex taught more.

Both have value.

**Educational Angle:** Knowing when to simplify.

---

### Theme 4: MCPs Demystified (12 ideas)

#### Idea 43: "What's Actually in My Config File"
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem",
               "/Users/you/Documents"]
    }
  }
}
```

That's it. One MCP: filesystem.

**Educational Angle:** Show real, working config.

#### Idea 44: "MCPs Are Like Giving Claude Hands"
Filesystem MCP = Claude can touch files
GitHub MCP = Claude can touch repos
Notion MCP = Claude can touch your databases

Not magic - just structured connections.

**Educational Angle:** Simple analogy for complex concept.

#### Idea 45: "What Filesystem MCP Actually Does"
- Read files in specified directories
- Write files to those locations
- List directory contents
- Create/move/delete files

That's it. No more, no less.

**Educational Angle:** Specific capabilities explained.

#### Idea 46: "Why I Only Have One MCP"
Filesystem covers 90% of development needs.
Starting simple.
Can add others when needed.

**Educational Angle:** Progressive complexity.

#### Idea 47: "The Security Model"
MCP only accesses directories you specify.
In my config: Documents and Desktop.
Everything else? Off limits.

You control access.

**Educational Angle:** Security through explicit permissions.

#### Idea 48: "Other MCPs I Could Use (But Don't)"
- GitHub MCP - Repos and issues
- Notion MCP - Databases and pages
- Slack MCP - Messages and channels
- Google Drive MCP - Docs and sheets

Available but not needed yet.

**Educational Angle:** Ecosystem overview.

#### Idea 49: "How I Actually Use Filesystem MCP"
Me: "Create a new Next.js project structure"
Claude uses filesystem MCP to:
- Create directories
- Write package.json
- Generate component files
- Set up config files

I just describe what I want.

**Educational Angle:** Real usage example.

#### Idea 50: "The Archive System via MCP"
Jan 9: Workspace cluttered
Me: "Let's archive old projects"
Claude used filesystem MCP to create archive structure and move files.

Organized in minutes.

**Educational Angle:** Real problem solved with MCP.

#### Idea 51: "Where the Config File Lives"
macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
Windows: `%APPDATA%\Claude\claude_desktop_config.json`

Just a JSON file.

**Educational Angle:** Practical setup information.

#### Idea 52: "Installing Your First MCP"
1. Find the MCP you want (modelcontextprotocol.org)
2. Add to config file
3. Restart Claude Desktop
4. Done

Intimidating? Not really.

**Educational Angle:** Step-by-step setup guide.

#### Idea 53: "When MCPs Are Overkill"
Don't need GitHub MCP if you manually push code.
Don't need Notion MCP if you manually update databases.

Use what adds value, skip what doesn't.

**Educational Angle:** Pragmatic adoption advice.

#### Idea 54: "The MCP I Want Next"
GitHub MCP would be useful for:
- Creating repos from Claude
- Managing issues conversationally
- Automated PR creation

But filesystem MCP works for now.

**Educational Angle:** Progressive enhancement thinking.

---

### Theme 5: Real Project Learnings (15 ideas)

#### Idea 55: "The Podcast Player Project"
Started Jan 9.
Goal: Web player pulling from Buzzsprout.
Status 2 weeks later: Functional, needs polish.

This is real development.

**Educational Angle:** Honest project status.

#### Idea 56: "When There's No API"
Buzzsprout doesn't have a public API.
So we built a scraper.
Not ideal, but it works.

Sometimes you work with what's available.

**Educational Angle:** Pragmatic problem-solving.

#### Idea 57: "The Test Scripts That Saved Me"
Created standalone scripts:
- `test-scraper.js`
- `test-api.js`
- `debug-fetch.js`

Test in isolation = find bugs faster.

**Educational Angle:** Modular testing approach.

#### Idea 58: "My First Mermaid Diagram"
Needed architecture documentation.
Described the flow to Claude.
Got a professional diagram.

Now I use them everywhere.

**Educational Angle:** Discovering useful tools through AI.

#### Idea 59: "Vertical vs Horizontal Diagrams"
First diagram: Too tall (`graph TD`)
Second diagram: Perfect (`graph LR`)

Small formatting change, big readability improvement.

**Educational Angle:** Details matter in documentation.

#### Idea 60: "The Cheerio Library"
Never heard of it before this project.
Claude: "Use Cheerio for HTML parsing. Here's why..."

Learned a new tool while building.

**Educational Angle:** Learning through doing.

#### Idea 61: "Audio Player State Management"
Week 1: Basic player
Week 2: Still refining state management

Complex problems take time. That's normal.

**Educational Angle:** Realistic timeline expectations.

#### Idea 62: "Documentation While Building"
Created `project-documentation.md` as I built.
Helped organize thoughts.
Caught issues early.
Reference for later.

**Educational Angle:** Concurrent documentation practice.

#### Idea 63: "The Archive Decision"
Jan 9: Too many projects open.
Solution: Archive old experiments.
Result: Clean workspace, preserved learning.

**Educational Angle:** Workspace management strategy.

#### Idea 64: "Breaking Down the Build"
Didn't build everything at once:
1. Scraper alone
2. Test scraper
3. API endpoint
4. Test API
5. UI components
6. Integration

**Educational Angle:** Incremental development process.

#### Idea 65: "The Deploy Step I Haven't Done Yet"
Project works locally.
Next: Deploy to Vercel.
Haven't done it yet - still refining.

Deployment is a separate phase.

**Educational Angle:** Development stages explained.

#### Idea 66: "What 'In Progress' Really Means"
Code works.
Needs refinement.
Being tested.
Documentation evolving.

Most projects live here.

**Educational Angle:** Reality of software development.

#### Idea 67: "The Iteration Cycle"
Build → Test → Find issue → Fix → Test again
This is normal. This is development.

**Educational Angle:** Normalizing iteration.

#### Idea 68: "User-Agent Headers"
Scraper failed at first.
Needed to add User-Agent header.
Claude explained why.

Small technical details matter.

**Educational Angle:** Learning web scraping realities.

#### Idea 69: "The README I Actually Wrote"
Every project gets:
- What it does
- Why it exists
- How to run it
- Current status
- Next steps

Future me thanks past me.

**Educational Angle:** Practical documentation template.

---

### Theme 6: Business Applications for Amazon Sellers (15 ideas)

#### Idea 70: "Built a UI for Seller Central Data"
Terminal intimidates team members.
Built web interface for data access.
Now anyone can use it.

**Educational Angle:** Making tools accessible.

#### Idea 71: "Automated Report Generation"
Amazon's reports are ugly.
Built formatting automation.
Clean reports in seconds.

**Educational Angle:** Real business workflow improvement.

#### Idea 72: "The Inventory Alert System"
Stock levels → Claude monitors → Slack alerts
No more surprise stock-outs.

**Educational Angle:** Practical automation example.

#### Idea 73: "Competitor Price Monitoring"
Check 20 competitor prices daily?
Or automate it?

Automated.

**Educational Angle:** Time multiplier for repetitive tasks.

#### Idea 74: "Product Research Workflow"
Used to take 4 hours per product.
Now: Paste ASIN, get analysis.

Same quality, fraction of time.

**Educational Angle:** Research automation.

#### Idea 75: "The Listing Optimizer"
Amazon's taxonomy is complex.
Claude knows it all.
Paste product specs → Get optimized listing.

**Educational Angle:** Using AI's knowledge advantage.

#### Idea 76: "Email Campaign Templates"
Built library of email templates.
Fill in blanks → Send.

Consistency without repetition.

**Educational Angle:** Template system creation.

#### Idea 77: "The Deal Calendar"
Track promotions across channels.
Never overlap deals accidentally.

Organization prevents mistakes.

**Educational Angle:** Campaign management tool.

#### Idea 78: "Review Response Automation"
200 reviews to respond to?
AI drafts personalized responses.
You approve and send.

Speed without sounding robotic.

**Educational Angle:** Assisted workflow, not full automation.

#### Idea 79: "The Data Export Problem"
Amazon: Manual exports daily.
Solution: API integration.
Data flows automatically.

**Educational Angle:** Eliminating manual data work.

#### Idea 80: "Multi-Marketplace Management"
US, UK, Canada, Germany.
One interface for all.
Claude connects the dots.

**Educational Angle:** Scaling internationally.

#### Idea 81: "The Keyword Research Tool"
Claude + Amazon data = keyword insights.
Used to use expensive tools.
Now: Built our own.

**Educational Angle:** Custom tool development.

#### Idea 82: "A/B Testing Tracker"
Which title converts better?
Which image gets clicks?
Data-driven decisions.

**Educational Angle:** Scientific product optimization.

#### Idea 83: "The VA Handoff Process"
Built tools that team can use.
Documentation they can follow.
No coding required on their end.

**Educational Angle:** Building for team use.

#### Idea 84: "Business Memory System"
Every project documented.
Every tool explained.
Team knowledge preserved.

**Educational Angle:** Knowledge management.

---

## How to Actually Use This

### Week 1: Terminal + Natural Language (Ideas 1-30)
Monday-Wednesday: Terminal demystification posts
Thursday-Friday: Natural language programming posts

### Week 2: Sub-Agents + MCPs (Ideas 31-54)
Monday-Tuesday: Sub-agents explained
Wednesday-Friday: MCPs demystified

### Week 3: Real Projects (Ideas 55-69)
Share actual project experiences and learnings

### Week 4: Business Applications (Ideas 70-84)
Amazon seller-specific use cases

---

## Post Format (Anti-Hype Version)

```
[Observation or learning]

[What happened]

[What it means]

[Question to audience]
```

### Example:

The terminal seemed scary.

Then someone showed me: just type "Claude" and press enter.

Now I have conversations with AI that helps me code.

The fear was the unknown. The reality? Natural language.

What's your biggest tech fear?

---

## Engagement Strategy (Educational Focus)

### Do:
- Share real code snippets
- Show actual terminal commands
- Admit what you don't know
- Document the learning process
- Ask genuine questions

### Don't:
- Make up metrics
- Promise unrealistic results
- Use affiliate marketing language
- Oversimplify complex topics
- Skip the challenges

---

## Content Principles

1. **Honesty Over Hype** - "Still working on this" beats fake success
2. **Process Over Results** - Show how, not just what
3. **Questions Over Answers** - Engage, don't lecture
4. **Real Over Perfect** - Actual work beats polished marketing
5. **Education Over Promotion** - Help first, sell never

---

## Next Steps

1. **This Week**: Pick 5 favorite ideas and write posts
2. **Track**: What gets engagement? What questions come up?
3. **Adapt**: Let audience response guide next topics
4. **Document**: Your learning journey continues - share it

---

**Remember**: You're 2 weeks into Claude Code. Your beginner's perspective is valuable. People trust learning journeys more than expert claims.

Share what you're discovering as you discover it.

That's the content strategy.