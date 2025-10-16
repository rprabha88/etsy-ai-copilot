🧭 Etsy Digital Product Co-Pilot – PRD

(Claude + Cursor + GitHub Implementation)

1. Overview
Product Vision

The Etsy Digital Product Co-Pilot is a Claude-powered assistant built in Cursor to automate and accelerate the end-to-end workflow of running a digital Etsy shop.

It replaces manual steps with structured AI-driven actions — from product ideation → design direction → mock-up guidance → SEO-optimized listing → analytics insights.

Mission

To help digital creators (using Figma + Midjourney) launch Etsy listings faster, smarter, and more profitably — cutting time-to-market from hours to minutes.

2. Objectives & Success Metrics
Objective	Metric
Reduce product research & listing prep time	From ~3 hrs → under 20 mins
Increase listings launched per week	5 → 15 (3× increase)
Improve listing SEO & click-through	20% higher CTR on optimized titles
Streamline creative-to-listing flow	Seamless data handoff between design → mock-up → listing
3. User Flow

Ideate:
User asks Co-Pilot for trending product ideas based on season, niche, or keyword.

Design Brief:
AI generates a creative direction (palette, font, theme, content cues).

Design (manual in Figma / Midjourney):
User creates artwork externally, then uploads or references file.

Mock-Up Generator:
System produces mock-up suggestions and scene templates.

Listing Builder:
AI creates title, description, alt text, and tags — fully SEO optimized.

Export / Upload:
Output listing data as JSON/CSV or directly to Etsy via API.

Analytics Loop:
Co-Pilot ingests Etsy metrics and suggests next actions.

4. Architecture Overview
Layer	Stack / Integration	Purpose
Interface	Cursor + Claude chat panels	AI interaction and command chaining
Storage	GitHub repo (/data/listings.json, /data/analytics.json)	Stores generated listings & performance data
External APIs	Etsy API, Erank/InsightFactory (for keyword trends)	Market data ingestion
Design Tools	Figma, Midjourney	User-side asset creation
Mock-up Service (optional)	Cloudinary / local templates	Automated compositing & watermarking
Exports	Etsy CSV, Markdown summaries	Upload-ready output
5. Core Modules
5.1 Ideation Module

Goal: Identify trending, profitable digital product ideas for current season or user-specified theme.

Input Prompt Example:

Generate 5 trending digital product ideas for Etsy targeting {audience} for {season or occasion}.  
For each idea, return:  
- Product type  
- Target audience  
- Design direction (color/style/mood)  
- 5–7 keyword/tag suggestions  
- Risks or competition notes


Output Schema:

{
  "ideas": [
    {
      "title": "Christmas Countdown Adventure Book",
      "product_type": "Printable Activity Book",
      "audience": "Parents & Teachers (Kids 4–8)",
      "design_direction": {
        "style": "Whimsical, storybook",
        "colors": ["#1F3C2F", "#B8342F", "#FFF8E7", "#E5C37F"]
      },
      "keywords": ["christmas activity", "advent printable", "holiday fun"],
      "risks": "Avoid copyrighted characters"
    }
  ]
}

5.2 Design Brief Generator

Goal: Convert a product idea into a detailed design brief for use in Figma / Midjourney.

Prompt Example:

Based on this idea: "{product_title}", generate a design brief with:
- Color palette (hex codes)
- Typography recommendations
- Layout guidelines
- Midjourney prompt examples
- Optional copy ideas or page structure notes


Output Example:

{
  "palette": ["#1F3C2F", "#B8342F", "#FFF8E7", "#E5C37F"],
  "fonts": {"title": "Playfair Display", "body": "Nunito Sans"},
  "layout": "One activity per page, decorative header, 'Day X of 25' footer",
  "midjourney_prompts": [
    "hand-drawn cozy Christmas scene, watercolor texture",
    "vintage storybook style, warm tones, soft lighting"
  ]
}

5.3 Mock-Up Generator (Phase 2 Feature)

Goal: Automate creation of mock-ups from uploaded artwork using pre-set templates.

Functions:

Accept PNG/JPG upload path

Overlay onto background scenes (flat-lay, desk, printer)

Add watermark layer

Output to /mockups/{product_id}/

Template JSON Example:

{
  "mockup_scenes": [
    {"type": "flatlay_desk", "assets": ["desk_bg.jpg", "crayons.png", "pine.png"]},
    {"type": "printer_scene", "assets": ["printer_bg.jpg"]}
  ]
}

5.4 Listing Builder

Goal: Generate complete Etsy-ready listing content.

Prompt Template:

Generate an Etsy listing for {product_name}.  
Include:
- SEO-optimized title (140 chars max)
- Short & long descriptions
- 13 tags (≤ 20 chars each)
- Alt text for 5 images
- A/B testing suggestions


Output Schema:

{
  "title": "Christmas Countdown Adventure Book — 25 Printable Holiday Activities (PDF)",
  "short_description": "Countdown to Christmas with 25 pages of festive fun...",
  "long_description": "Discover a design-led printable Christmas Countdown...",
  "tags": [
    "christmas activity", "holiday printable", "advent calendar",
    "kids games", "teacher resource", "printable pdf"
  ],
  "alt_text": [
    "Printable Christmas activity book on desk with crayons",
    "Child coloring Christmas countdown page"
  ],
  "ab_tests": {
    "title_alt": "25 Days of Christmas Fun — Printable Advent Activity Book",
    "thumbnail_alt": "Lifestyle image with child playing"
  }
}

5.5 Export Module

Goal: Package output for Etsy import.

Generates /exports/{product_id}.csv with Etsy’s column structure

Or drafts listing via Etsy API (future enhancement)

5.6 Analytics Loop (Phase 3)

Goal: Pull Etsy analytics, interpret results, and recommend next steps.

Data Tracked:

Views, favorites, purchases, conversion rate

Tag performance

Image CTR

Example Prompt:

Based on this analytics data, summarize performance and recommend next actions for optimization:
{analytics_json}


Expected Output:

{
  "insights": [
    "High impressions but low CTR — revise thumbnail mock-up",
    "Tag 'holiday fun' performing 2× better than 'christmas pack'"
  ],
  "actions": ["A/B test title variants", "Create pink theme variant"]
}

6. Prompt Chain Example (Cursor Implementation)
# ideate.prompt
System: You are an Etsy digital product strategist.
User: Generate 5 trending product ideas for {season} targeting {audience}.
→ Output JSON

# design_brief.prompt
System: You are a design director for Etsy printables.
User: Generate a creative brief for this product idea: {idea_json}.
→ Output JSON

# listing.prompt
System: You are an Etsy SEO copywriter.
User: Create a full listing for this product using data: {design_brief_json}.
→ Output JSON

7. Folder Structure
/docs/
  PRD.md
/prompts/
  ideate.prompt
  design_brief.prompt
  listing.prompt
  analytics.prompt
/data/
  listings.json
  analytics.json
/mockups/
  {product_id}/
/exports/
  listings.csv

8. Future Extensions
Feature	Description
Pricing Optimizer	AI-suggested price testing based on competition & conversion
Cross-Platform Listings	Auto-adapt listings for Creative Market, Gumroad
Auto Image Generation	Midjourney / SDXL image creation inside Cursor
Team Mode	Share ideas and listings with collaborators
Localization	Multi-language title & tag suggestions
9. Example Output Snapshot

See /examples/christmas_countdown_listing.json (based on demo run earlier).

10. License & Notes

For internal use only (not for resale on Etsy).

AI outputs should always be reviewed for copyright and originality.

Use of external data sources (Etsy API, Erank) must comply with their terms of service.