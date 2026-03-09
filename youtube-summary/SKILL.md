---
name: youtube-summary
description: Summarize YouTube videos using Gemini browser automation (FREE). Use when user shares a YouTube URL and asks to summarize, or says "Summary นี้", "สรุปวิดีโอ", "Summarize this YouTube", "สรุป YouTube". Produces extremely detailed summaries suitable for FB content creation.
---

<objective>
Summarize YouTube videos using Google Gemini browser automation (FREE, no API costs). Produce ULTRA-DETAILED summaries — ask Gemini TWICE: first for overview, then for deep expansion. Final output must be detailed enough to create multiple FB posts from.
</objective>

<essential_principles>

## ⚠️ CRITICAL: Browser Only — NO API!
- **ALWAYS use browser automation** on gemini.google.com
- **NEVER use paid API calls** — this is FREE
- Browser profile: `profile="default"` (change to your browser profile name)

## Trigger Detection
Activate on:
- YouTube URL + "summary", "สรุป", "summarize"
- "Summary นี้", "สรุปวิดีโอ", "Summarize this YouTube"
- Any YouTube link with request for summary/analysis

## Output Quality (CEO REQUIREMENT)
- **รายละเอียดเยอะมาก** — NOT brief bullet points
- **TWO-PASS approach** — First pass = overview, Second pass = deep expansion (+100% detail)
- **เขียนเผื่อทำ FB content** — must have enough detail to write MULTIPLE FB posts
- **อธิบายศัพท์เทคนิค** สำหรับ non-programmer readers ทุกจุด
- Include: key points, examples, quotes, data, actionable insights, personal stories, analogies
- Thai language summary (unless user asks for English)

## Non-Programmer Friendly (MANDATORY)
Every technical term MUST have a plain-language explanation in parentheses. Examples:
- PR (Pull Request — เหมือนส่งรายงานให้หัวหน้าตรวจแล้วอนุมัติ)
- Commit (การบันทึกการเปลี่ยนแปลงโค้ด เหมือนกด Save เวอร์ชันใหม่)
- Scaffolding (นั่งร้าน — กฎละเอียดยิบที่พยายามควบคุม AI ทุกขั้นตอน)
- Tokens (เครดิตที่ใช้คุยกับ AI แต่ละครั้ง)
Use analogies: "เหมือนกับ...", "เปรียบเทียบง่ายๆ คือ..."

</essential_principles>

<process>

## Step 1: Extract YouTube URL
Parse the YouTube URL from user message. Accept formats:
- `https://www.youtube.com/watch?v=XXXXX`
- `https://youtu.be/XXXXX`
- `https://m.youtube.com/watch?v=XXXXX`

## Step 2: Navigate to Gemini
```
browser(action="navigate", targetUrl="https://gemini.google.com/app", profile="default")
```
Wait 3 seconds. Take snapshot to confirm loaded.

## Step 3: Start New Chat
Click "New chat" to ensure clean conversation.

## Step 3.5: Select Pro Mode (IMPORTANT!)
Before sending any prompt, ensure Gemini is set to **Pro** mode for best quality:
```javascript
// Click the model selector and choose Pro
const modelBtn = document.querySelector('button[aria-label*="model"], [class*="model-selector"]');
if(modelBtn) modelBtn.click();
// Then select Pro from dropdown
const proOption = [...document.querySelectorAll('[role="option"], [role="menuitem"]')].find(el => el.textContent.includes('Pro'));
if(proOption) proOption.click();
```
Alternatively, check the bottom-right of the prompt bar — if it already says "Pro", skip this step.
Click "New chat" to ensure clean conversation.

## Step 4: FIRST PASS — Overview Summary

### 4a. Insert prompt using execCommand (NOT ClipboardEvent!)
```javascript
const tb = document.querySelector('.ql-editor.textarea');
tb.focus();
tb.click();
document.execCommand('insertText', false, promptText);
```

**First prompt:**
```
Please watch this YouTube video and provide an EXTREMELY DETAILED summary in Thai language.

Video: <URL>

Requirements:
1. สรุปประเด็นหลักทั้งหมดอย่างละเอียด
2. ยกตัวอย่างและ quotes สำคัญจากวิดีโอ
3. ข้อมูลเชิงตัวเลข/สถิติ
4. Actionable insights ที่นำไปใช้ได้จริง
5. บริบทและเหตุผลเบื้องหลังแต่ละประเด็น
6. สรุปให้ละเอียดพอที่จะนำไปเขียน Facebook post ได้เลย

Please be thorough and detailed. This summary will be used to create social media content.
```

### 4b. Click Send
```javascript
const btn = document.querySelector('button[aria-label="Send message"]');
btn.click();
```

### 4c. Wait for response (30-90 seconds)
Poll with snapshots every 15-20 seconds. Look for action buttons (Copy, Listen) to confirm done.

### 4d. Extract first response
```javascript
const responses = document.querySelectorAll('model-response');
const last = responses[responses.length - 1];
return last.innerText.substring(0, 15000);
```

## Step 5: SECOND PASS — Deep Expansion (+100% detail)

**Second prompt (in same conversation):**
```
The previous summary was good but I need MUCH MORE DETAILS — at least double the length. Please expand on EVERY point with:

1. More specific examples mentioned
2. The full context/story behind each point
3. Any analogies or metaphors used
4. Numbers, percentages, timeframes mentioned
5. Predictions for the future
6. Internal workings and decision-making insights
7. Hiring/team culture insights
8. Any tools, workflows, or specific techniques mentioned
9. What was said about competitors or the industry
10. Personal anecdotes or stories shared

Do NOT repeat the same summary — go DEEPER into each topic. Cover parts of the video you may have skipped. Write in Thai. Be extremely thorough.
```

### 5a. Insert and send (same method as Step 4)
### 5b. Wait for response (45-120 seconds — longer because deeper analysis)
### 5c. Extract second response

## Step 6: Merge & Format

Combine both responses into one comprehensive summary file:
- Use first pass as the main structure
- Weave in second pass details under each section
- Add non-programmer explanations for ALL technical terms
- Format with clear headers and sections

## Step 7: Save & Upload

### Save to file
`drafts/youtube-summary-<topic>.md`

### (Optional) Upload to Google Drive
If you have `rclone` and `pandoc` installed, you can auto-upload:
```bash
pandoc drafts/youtube-summary-<topic>.md -o /tmp/youtube-summary-<topic>.docx
rclone copy /tmp/youtube-summary-<topic>.docx "gdrive:YourFolder/Research/" --drive-import-formats docx
```
> Skip this step if you don't use rclone. The local file in `drafts/` is your primary output.

### Deliver to chat
Send summary directly in chat.

</process>

<output_format>

## Summary Output Structure (Thai)

```
# 📺 สรุปวิดีโอ: <ชื่อวิดีโอ>
🔗 Source: <YouTube URL>
📅 Date: <today>
🎙️ <Channel> · <views>

## 🎯 ใจความสำคัญ (Executive Summary)
<สรุปภาพรวม 2-3 ย่อหน้า>

## 📌 ประเด็นหลัก

### 1. <หัวข้อ>
- <รายละเอียดเจาะลึก พร้อมคำอธิบายศัพท์ ตัวอย่าง stories>

### 2. <หัวข้อ>
(... ครบทุกประเด็น — ควรมี 8-12 sections)

## 💡 Actionable Insights
- <แยกตามกลุ่มเป้าหมาย: นักพัฒนา / เจ้าของธุรกิจ / ผู้เริ่มต้น>

## 📊 ข้อมูล/สถิติสำคัญ
- <ตัวเลข data points ทั้งหมด>

## 🔑 Key Quotes
- "<quotes>" → (คำแปลไทย)

## 🇹🇭 สรุปภาพรวม
<สรุป 3-4 ข้อ ภาษาง่ายๆ>
```

</output_format>

<troubleshooting>

| Issue | Fix |
|-------|-----|
| Not logged in to Gemini | Navigate to accounts.google.com, login first |
| "Can't process video" | Try shorter prompt or ask for URL transcript |
| Response cut off (>15000 chars) | Extract in chunks with substring offset |
| Textbox not found | Take fresh snapshot, try `.ql-editor.textarea` or `[contenteditable="true"]` |
| Chrome unresponsive | Restart your browser process (never pkill) |
| Response in English despite Thai prompt | Add "ตอบเป็นภาษาไทย" at start |

</troubleshooting>

<lessons_learned>

## ⚠️ Gemini Textbox — Use insertText, NOT ClipboardEvent!
- `ClipboardEvent('paste')` returns "pasted" but text is EMPTY in Gemini's Quill editor
- **CORRECT method:** `document.execCommand('insertText', false, text)` — works perfectly
- Selector: `.ql-editor.textarea` or `[contenteditable="true"]`
- After inserting text, click Send: `button[aria-label="Send message"]`

## Two-Pass is MANDATORY
- Single pass = surface-level summary (not enough for FB content)
- Two passes = deep, comprehensive, rich with stories and examples
- CEO explicitly requested +100% detail level

## Non-Programmer Language is MANDATORY
- Audience includes non-programmers
- Every technical term needs parenthetical explanation
- Use analogies and real-world comparisons

## Response Extraction
- Use `model-response` or `message-content` selectors
- Fallback: find longest div with innerText > 500 chars
- Gemini responses include timestamps [MM:SS] — preserve these!

</lessons_learned>

<success_criteria>
- YouTube video successfully analyzed by Gemini (TWO passes)
- Summary is ULTRA-DETAILED (8-12 sections minimum)
- ALL technical terms explained for non-programmers
- Includes: key points, examples, quotes, data, actionable insights, stories, analogies
- Summary in Thai (unless requested otherwise)
- Saved to drafts/ (and optionally uploaded to Google Drive if rclone is available)
- Delivered to chat in full
- No API costs — FREE browser automation only
</success_criteria>
