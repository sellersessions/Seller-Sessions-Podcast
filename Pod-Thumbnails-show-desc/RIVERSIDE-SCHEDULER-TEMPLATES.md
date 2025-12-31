# Riverside Scheduler Templates - Optimized for Social Syndication

**Created:** Thursday, 09 October 2025
**Purpose:** Template-based show descriptions for Riverside scheduling + LinkedIn/Facebook/YouTube syndication
**Character Limit:** 300-350 characters (optimal for all platforms)
**Format:** Hook + Panellists + CTA
**Language:** UK English

---

## Template Structure

```
[SHOW_NAME]: [VALUE_PROP_SENTENCE]

Featuring:
[PANELIST_1] - [CREDENTIAL]
[PANELIST_2] - [CREDENTIAL]
[PANELIST_3] - [CREDENTIAL] (if applicable)

Tuesday 4pm UK | Live on LinkedIn, Facebook & YouTube
```

**Why This Format:**
- **LinkedIn:** Shows first 140 chars, "see more" for rest (template = 300-350 total)
- **Facebook:** Shows first 477 chars, template fits entirely in preview
- **YouTube:** First 2-3 lines visible, template provides complete context
- **Scannable:** Bullet format for panelists, clear CTA at end

---

## Show Schedule (Tuesday Rotation)

| Week of Month | Show Name | Airs On |
|---------------|-----------|---------|
| 1st Tuesday | The Broad Match Show | 1st Tuesday 4pm UK |
| 2nd Tuesday | Conversion Monthly | 2nd Tuesday 4pm UK |
| 3rd Tuesday | The Blueprint | 3rd Tuesday 4pm UK |
| 4th Tuesday | Go With The Flow | 4th Tuesday 4pm UK |
| 5th Tuesday | TBD (decide nearer the time) | 5th Tuesday 4pm UK |

---

## Template 1: The Broad Match Show (1st Tuesday)

### Session Name Format:
```
The Broad Match Show - [Month] [Day], 2025
```

### Session Description:
```
The Broad Match Show: Unfiltered Amazon strategies without restrictions or sacred cows. Real talk about what's actually working in the trenches.

Featuring:
Danny McMillan - Founder, Seller Sessions
Adam "Heist" Runquist - 8-Figure FBA Brand Builder

Tuesday 4pm UK | Live on LinkedIn, Facebook & YouTube

Last few tickets → Seller Sessions AI Workshop, Dec 01, 2025: https://sellersessions.com/sp/ai-workshop/
```

**Character Count:** 383 characters
**Word Count:** 43 words

---

## Template 2: Conversion Monthly (2nd Tuesday)

### Session Name Format:
```
Conversion Monthly - [Month] [Day], 2025
```

### Session Description:
```
Conversion Monthly: Live listing optimization with measurable results. Watch us transform real Amazon listings—images, A+ content, titles, bullets—and achieve 20-40% conversion improvements in real-time.

Featuring:
Sim Mahon - 8-Figure Amazon Seller
Dorian Gorski - CEO, Keplo.com
Matt Kostan - Founder, ProductPinion

Tuesday 4pm UK | Live on LinkedIn, Facebook & YouTube

Last few tickets → Seller Sessions AI Workshop, Dec 01, 2025: https://sellersessions.com/sp/ai-workshop/
```

**Character Count:** 462 characters
**Word Count:** 49 words

**Scope Note:** Expanded from "main image transformations" to full "listing optimization" covering images, A+ content, titles, bullets, and all conversion elements.

---

## Template 3: The Blueprint (3rd Tuesday)

### Session Name Format:
```
The Blueprint - [Month] [Day], 2025
```

### Session Description:
```
The Blueprint: Decoding Amazon patents, AI systems, and the engineering behind search rankings. Forensic-level analysis translated into actionable seller strategies.

Featuring:
Danny McMillan - Co-Founder, Databrill
Andrew Bell - AI & Ranking Specialist
Oana Padurariu - Growth Leader, $30M Brand

Tuesday 4pm UK | Live on LinkedIn, Facebook & YouTube

Last few tickets → Seller Sessions AI Workshop, Dec 01, 2025: https://sellersessions.com/sp/ai-workshop/
```

**Character Count:** 442 characters
**Word Count:** 46 words

---

## Template 4: Go With The Flow (4th Tuesday)

### Session Name Format:
```
Go With The Flow - [Month] [Day], 2025
```

### Session Description:
```
Go With The Flow: Building automations live on-screen using N8N, Make.com, and agentic AI. Watch us create real-time solutions for Amazon sellers, debugging included.

Featuring:
Danny McMillan - Founder, Seller Sessions
Ritu Java - CEO, PPC Ninja & Make.com Expert

Tuesday 4pm UK | Live on LinkedIn, Facebook & YouTube

Last few tickets → Seller Sessions AI Workshop, Dec 01, 2025: https://sellersessions.com/sp/ai-workshop/
```

**Character Count:** 432 characters
**Word Count:** 45 words

---

## Automation Logic

### Calculate Which Tuesday of Month:
```python
import datetime

def get_tuesday_of_month(date):
    """Returns which Tuesday of the month (1st, 2nd, 3rd, 4th, 5th)"""
    day = date.day
    tuesday_number = (day - 1) // 7 + 1
    return tuesday_number

# Example: October 14, 2025
date = datetime.date(2025, 10, 14)
tuesday_number = get_tuesday_of_month(date)  # Returns 2 (2nd Tuesday)

# Map to show
shows = {
    1: "The Broad Match Show",
    2: "Conversion Monthly",
    3: "The Blueprint",
    4: "Go With The Flow"
}

show_name = shows[tuesday_number]  # "Conversion Monthly"
```

### Agent Workflow:
1. **Input:** Target date (e.g., "October 14, 2025")
2. **Calculate:** Which Tuesday of month (1st/2nd/3rd/4th)
3. **Select:** Template based on Tuesday number
4. **Generate:**
   - Session Name: `{SHOW_NAME} - {Month} {Day}, 2025`
   - Session Description: Use template (already optimized)
5. **Fill Riverside Form:**
   - Session name field
   - Date picker
   - Time (always 16:00 UK)
   - Description field
   - Guest emails (from panelist list)
   - Enable livestream destinations

---

## Guest Email Lists (Per Show)

### The Broad Match Show:
- Adam Runquist: adam@heistlabs.io

### Conversion Monthly:
- Sim Mahon: sim@idealdirect.co.uk
- Dorian Gorski: dorian@keplo.com
- Matt Kostan: matt@productpinion.com

### The Blueprint:
- Andrew Bell: andrewjosephbell1@gmail.com
- Oana Padurariu: oana.padurariu@stardust.services

### Go With The Flow:
- Ritu Java: ritu@ppc-ninja.com

---

## Next Steps for Automation

1. ✅ Templates created (this file)
2. ⏳ Add guest email addresses to templates
3. ⏳ Test Conversion Monthly template (Oct 14, 2025 walkthrough)
4. ⏳ Create Playwright automation script for Riverside form filling
5. ⏳ Integrate with Claude Code agent for scheduling automation

---

**Last Updated:** Thursday, 09 October 2025
**Status:** Ready for testing with Conversion Monthly (Oct 14, 2025)
