# Upload-Post.com Integration Plan
**Seller Sessions Podcast Automation**

**Created:** Friday, 11 October 2025 at 18:30 BST
**Status:** Planning Phase - New Automation Strategy
**Purpose:** Replace n8n/browser automation with Upload-Post API for social media posting

---

## 🎯 Strategic Shift: Why Upload-Post?

### Previous Approaches Attempted:
1. **n8n API-based workflow** (JSON workflow ready, needs API credentials setup)
2. **Browser automation** (human-in-loop, simpler but needs extensive coding)

### New Approach: Upload-Post API
- **Simpler:** Single API for all platforms
- **Faster:** No browser automation overhead
- **Reliable:** Handles all platform API complexities
- **Cost-effective:** 10 free uploads/month, paid plans available

---

## 📊 Upload-Post Capabilities

### Supported Platforms (6 Total)

<table width="100%">
<tr>
<td width="33%" valign="top">

**Video Platforms:**

- **TikTok** - Videos, titles, privacy settings
- **YouTube** - Videos, thumbnails, descriptions, tags
- **Instagram** - Reels, Stories, feed sharing
- **Facebook** - Videos, Reels, Stories, Page posting

</td>
<td width="33%" valign="top">

**Text & Photo Platforms:**

- **LinkedIn** - Articles, posts, images, organization pages
- **X (Twitter)** - Tweets, threads, media, polls
- **Threads** - Video posts
- **Pinterest** - Video pins, boards

</td>
<td width="33%" valign="top">

**Key Features:**

- Platform-specific titles
- Scheduled posting (ISO-8601)
- Async uploads (background processing)
- Custom thumbnails (YouTube)
- Thread creation (X/Twitter)
- Analytics tracking

</td>
</tr>
</table>

---

## 🔧 Upload-Post Technical Details

### API Basics

**Base URL:** `https://api.upload-post.com/api`

**Authentication:**
```bash
Authorization: Apikey your-api-key-here
```

**Rate Limits:**
- Free tier: 10 uploads/month
- Paid plans: Higher limits

### Video Upload Endpoint

**Endpoint:** `POST /api/upload`

**Required Parameters:**
- `user` (string) - User identifier
- `platform[]` (array) - Platforms to upload to
- `video` (file or URL) - Video file or URL
- `title` (string) - Default title for video

**Optional Parameters:**
- `description` (string) - Used for LinkedIn, Facebook, YouTube
- `scheduled_date` (ISO-8601) - Schedule for future posting
- `async_upload` (boolean) - Background processing
- Platform-specific titles: `tiktok_title`, `instagram_title`, `youtube_title`, etc.

### Platform-Specific Parameters

**TikTok:**
- `privacy_level`: "PUBLIC_TO_EVERYONE", "MUTUAL_FOLLOW_FRIENDS", etc.
- `disable_duet`, `disable_comment`, `disable_stitch` (boolean)
- `post_mode`: "DIRECT_POST" or "MEDIA_UPLOAD"
- `cover_timestamp` (milliseconds)

**Instagram:**
- `media_type`: "REELS" or "STORIES"
- `share_to_feed` (boolean)
- `collaborators` (comma-separated usernames)
- `cover_url` (custom cover URL)

**LinkedIn:**
- `visibility`: "CONNECTIONS", "PUBLIC", "LOGGED_IN", "CONTAINER"
- `target_linkedin_page_id` (for organization posting)

**YouTube:**
- `tags` (array)
- `categoryId` (string)
- `privacyStatus`: "public", "unlisted", "private"
- `thumbnail` (file) or `thumbnail_url` (URL)
- `madeForKids` (boolean)

**Facebook:**
- `facebook_page_id` (required for Page posting)
- `facebook_media_type`: "REELS" or "STORIES"
- `video_state`: "DRAFT", "PUBLISHED", "SCHEDULED"

**X (Twitter):**
- `x_long_text_as_post` (boolean) - Single post vs thread
- `tagged_user_ids` (array)
- `reply_settings`: "following", "mentionedUsers", "everyone"

---

## 🔄 Seller Sessions Integration Strategy

### Current Workflow (from REALISTIC-WORKFLOW-VISUAL-GUIDE.md)

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {
  'primaryColor': 'transparent',
  'primaryTextColor': '#ffffff',
  'primaryBorderColor': '#ffffff',
  'lineColor': '#ffffff',
  'secondaryColor': 'transparent',
  'tertiaryColor': 'transparent',
  'background': '#000000',
  'mainBkg': 'transparent',
  'secondBkg': 'transparent',
  'tertiaryBkg': 'transparent',
  'fontSize': '14px'
}}}%%

flowchart LR
    A["🎙️ Live<br/>Show<br/>Tuesday 4pm"] --> B["🤖 Riverside<br/>AI Gen<br/>36+ Pieces"]
    B --> C["👤 Human<br/>Review<br/>Select 2-4"]
    C --> D["🎨 Builder<br/>v2<br/>Design"]
    D --> E["📤 Upload<br/>Post API<br/>Multi-Platform"]
    E --> F["✅ Posted<br/>5 Platforms<br/>Done"]

    classDef default fill:transparent,stroke:#ffffff,stroke-width:2px,color:#ffffff,padding:15px

    class A,B,C,D,E,F default
```

### Integration Points

<table width="100%">
<tr>
<td width="50%" valign="top">

**Step 1: Content Selection**
- Human reviews 36+ Riverside AI pieces
- Selects 2-4 best pieces daily
- Output: Video URLs from Riverside

**Step 2: Design Creation**
- Builder v2 creates graphics
- Platform-specific formats generated
- Output: Image files + captions

</td>
<td width="50%" valign="top">

**Step 3: Upload-Post Integration**
- Claude Code prepares API calls
- Uploads videos with captions
- Uploads graphics as needed
- Schedules posts for optimal times
- Output: Posted content across platforms

**Step 4: Tracking**
- Notion database tracks posts
- Archive posted content
- Analytics from Upload-Post API

</td>
</tr>
</table>

---

## 📝 Implementation Plan

### Week 1: Setup & Testing

**Day 1-2: Account Setup**
- [ ] Create Upload-Post account
- [ ] Connect social media accounts (LinkedIn, Facebook, Instagram, TikTok, X)
- [ ] Generate API key
- [ ] Document account details in secure location

**Day 3-4: Test API Integration**
- [ ] Write Python script for single upload
- [ ] Test video upload to TikTok
- [ ] Test video upload to Instagram Reels
- [ ] Test video upload to LinkedIn
- [ ] Verify scheduled posting works

**Day 5: Multi-Platform Testing**
- [ ] Test uploading same video to multiple platforms
- [ ] Test platform-specific titles
- [ ] Test async upload with status checking
- [ ] Document any platform quirks

---

### Week 2: Workflow Integration

**Python Script Development:**

```python
import requests

class UploadPostClient:
    def __init__(self, api_key):
        self.api_key = api_key
        self.base_url = "https://api.upload-post.com/api"

    def upload_video(self, user, platforms, video_url, title,
                    descriptions=None, scheduled_date=None):
        """
        Upload video to multiple platforms

        Args:
            user: User identifier
            platforms: List of platforms ['tiktok', 'instagram', 'linkedin']
            video_url: URL to video file
            title: Default title
            descriptions: Dict of platform-specific descriptions
            scheduled_date: ISO-8601 date for scheduling
        """

        headers = {
            'Authorization': f'Apikey {self.api_key}'
        }

        data = {
            'user': user,
            'video': video_url,
            'title': title,
            'async_upload': True
        }

        # Add platforms
        for platform in platforms:
            data[f'platform[]'] = platform

        # Add platform-specific titles
        if descriptions:
            for platform, desc in descriptions.items():
                data[f'{platform}_title'] = desc

        # Add scheduling if provided
        if scheduled_date:
            data['scheduled_date'] = scheduled_date

        response = requests.post(
            f'{self.base_url}/upload',
            headers=headers,
            data=data
        )

        return response.json()

    def check_upload_status(self, request_id):
        """Check status of async upload"""
        headers = {
            'Authorization': f'Apikey {self.api_key}'
        }

        response = requests.get(
            f'{self.base_url}/uploadposts/status',
            headers=headers,
            params={'request_id': request_id}
        )

        return response.json()
```

---

### Week 3: Full Automation Pipeline

**Workflow Steps:**

1. **Riverside Content Selection**
   - Human reviews AI-generated content
   - Copies video URLs to clipboard

2. **Claude Code Orchestration**
   - Reads video URLs from input
   - Generates platform-specific captions
   - Calls Upload-Post API
   - Schedules for optimal times (from old n8n workflow times)

3. **Tracking & Archiving**
   - Updates Notion database
   - Logs upload status
   - Tracks analytics

---

## 🎯 Optimal Posting Times (from n8n workflow)

| Platform | Days | Times (UK) | Reasoning |
|----------|------|------------|-----------|
| **LinkedIn** | Tue-Thu | 8-10am, 5-6pm | Professional hours |
| **Facebook** | Wed-Fri | 11am-1pm, 7-9pm | Leisure browsing |
| **Instagram** | Mon-Fri | 11am-1pm, 5-7pm | Visual engagement |
| **TikTok** | Tue-Thu | 6-10am, 7-11pm | Entertainment windows |
| **X (Twitter)** | Daily | 8-10am, 12-2pm | News cycles |

---

## 💰 Cost Analysis

### Upload-Post Pricing
- **Free:** 10 uploads/month
- **Paid Plans:** Check upload-post.com/pricing

### Estimated Usage
- 1 episode/week = 4 episodes/month
- 2-4 pieces selected daily = 8-16 posts/week = 32-64 posts/month
- Platforms: 5 (LinkedIn, Facebook, Instagram, TikTok, X)

**If posting to all 5 platforms:**
- 32 posts × 5 platforms = 160 uploads/month (minimum)
- 64 posts × 5 platforms = 320 uploads/month (maximum)

**Strategy:** Start with 2-3 platforms, expand based on engagement

---

## 🚧 Migration from n8n Workflow

### What to Keep from n8n
- ✅ Optimal posting times logic
- ✅ Platform-specific content formatting
- ✅ Scheduling intelligence

### What to Replace
- ❌ API credential management (Upload-Post handles)
- ❌ Platform-specific API calls (Upload-Post abstracts)
- ❌ OAuth flows (Upload-Post dashboard handles)

### Migration Steps
1. Extract optimal posting times from n8n JSON
2. Convert to Upload-Post scheduled_date format
3. Test Upload-Post with same content
4. Gradually phase out n8n workflow

---

## 📋 Next Actions

**Immediate (Today):**
- [ ] Share account credentials with Claude Code (secure method)
- [ ] Test first API call with test video
- [ ] Confirm platforms are connected

**This Week:**
- [ ] Build Python integration script
- [ ] Test multi-platform upload
- [ ] Document platform-specific requirements

**Next Week:**
- [ ] Integrate with Riverside content selection
- [ ] Connect to Builder v2 graphics
- [ ] Set up Notion tracking database

---

## 📚 Resources

**Documentation:**
- Upload-Post Docs: https://docs.upload-post.com/
- API Reference: https://docs.upload-post.com/api/reference
- Upload Video Endpoint: https://docs.upload-post.com/api/upload-video
- SDK Examples: https://docs.upload-post.com/sdk-examples

**Project Files:**
- n8n Workflow: [social-media-scheduler-workflow.json](../workflows/json/social-media-scheduler-workflow.json)
- Visual Workflow Guide: [REALISTIC-WORKFLOW-VISUAL-GUIDE.md](../REALISTIC-WORKFLOW-VISUAL-GUIDE.md)
- Notion Foundation Plan: [/NOTION-FOUNDATION-PLAN.md](../../../NOTION-FOUNDATION-PLAN.md)

---

**Status:** Ready for implementation - awaiting account credentials and first test
**Last Updated:** Friday, 11 October 2025 at 18:30 BST
