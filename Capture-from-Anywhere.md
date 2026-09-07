The `/capture` endpoint accepts plain HTTP POST requests — no MCP required. This lets you get ideas in from anywhere: a browser, your phone, a script, a cron job.

On a team brain, configure each device with the token belonging to the person
using it. Captures without an explicit `workspace` follow that person's capture
default; add `"workspace":"personal"` or `"workspace":"company"` to a JSON
request when you need to override the default once.

---

## Browser extension

The [second-brain-browser-extension](https://github.com/rahilp/second-brain-browser-extension) is the fastest way to capture from a browser. One click saves the current page; highlight text first to capture your selection alongside the source. It is not on the Chrome Web Store yet (a listing is coming), so for now it installs from the repository.

It is built with [WXT](https://wxt.dev) and supports Chrome, Brave and Edge (Manifest V3) and Firefox 102+ (Manifest V2).

### Install (Chrome, Brave, Edge)

1. Clone the repository and build it once (requires [Node.js](https://nodejs.org) 20+):

   ```bash
   git clone https://github.com/rahilp/second-brain-browser-extension.git
   cd second-brain-browser-extension
   pnpm install          # or: npm install
   pnpm build            # → .output/chrome-mv3
   ```

2. Go to `chrome://extensions` (Edge: `edge://extensions`), enable **Developer mode**, click **Load unpacked**, and select the `.output/chrome-mv3` folder
3. On first install, the extension opens a setup page. Enter your Worker URL and auth token, then click **Connect**. It verifies the connection against `/count` before saving your settings; update them later from the gear icon in the popup.

### Install (Firefox)

1. Build with `pnpm build:firefox` (output: `.output/firefox-mv2`)
2. Go to `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on...**, and select `.output/firefox-mv2/manifest.json`

Temporary add-ons are removed when Firefox restarts. For a permanent install, run `pnpm zip:firefox` and either sign the zip via [addons.mozilla.org](https://addons.mozilla.org/developers/) or install it as-is in Firefox Developer Edition / ESR (with `xpinstall.signatures.required` set to `false` in `about:config`).

### Usage

- **Capture a page**: click the extension icon, optionally add a note, then click **Capture**
- **Capture a highlight**: select text on the page first; the popup shows a "Highlighted" badge and includes your selection in the saved content
- **Quick capture**: `Alt+Shift+S` saves the current page instantly without opening the popup; `Alt+Shift+B` opens it. Both shortcuts can be changed at `chrome://extensions/shortcuts` (Firefox: `about:addons` → gear icon → **Manage Extension Shortcuts**)
- The extension calls `/capture` with `source: "extension"` and any `#hashtags` you include in the note are auto-extracted as tags. A hashtag that is only digits (for example `#4821`, a ticket or PR reference) stays in the text instead, since it is a reference rather than a topic

### Permissions

`activeTab` (read the current tab's title and URL), `scripting` (read your selection, show the toast notification), `storage` (save your Worker URL and token locally), and `host_permissions: <all_urls>` (your Worker can be on any domain). The extension never reads a full page, your history or your other tabs, and it sends nothing anywhere except your own Worker.

---

## CLI

Install the CLI once and capture from any terminal session.

```bash
npm install -g second-brain-cf-cli
```

On first run, `brain` will prompt for your Worker URL and token.

```bash
# Store something
brain remember "switched to pnpm for all new projects"

# Recall by meaning
brain recall "package manager decisions"

# Browse recent entries
brain list

# On a team brain, choose the layer (see the Team Setup guide)
brain remember "shared with the team" --workspace company

# Append to an existing entry
brain append <id> "follow-up detail here"
```

Full command reference: [CLI repo](https://github.com/rahilp/second-brain-cli)

---

## Browser bookmarklet

Create a bookmark and paste this as the URL. Replace `YOUR_WORKER_URL` and `YOUR_TOKEN` first.

```javascript
javascript:(function(){
  const WORKER='https://YOUR_WORKER_URL/capture';
  const TOKEN='YOUR_TOKEN';
  const text=window.getSelection().toString().trim();
  const content=text?`${text}\n\n${document.title}\n${location.href}`:`${document.title}\n${location.href}`;
  fetch(WORKER,{method:'POST',headers:{'Authorization':`Bearer ${TOKEN}`,'Content-Type':'application/json'},body:JSON.stringify({content,source:'browser',tags:['reading']})})
    .then(r=>r.json())
    .then(()=>{
      const b=document.createElement('div');
      b.textContent='✓ Saved to brain';
      Object.assign(b.style,{position:'fixed',top:'20px',right:'20px',zIndex:'99999',background:'#1a1a1a',color:'#fff',padding:'10px 16px',borderRadius:'8px',fontSize:'14px'});
      document.body.appendChild(b);
      setTimeout(()=>b.remove(),2000)
    })
    .catch(()=>alert('Capture failed — check your token and Worker URL'));
})();
```

Click with nothing selected to save the page title and URL. Highlight text first to save your selection alongside the source.

The full commented source is in
[`integrations/bookmarklet.js`](https://github.com/rahilp/second-brain-cloudflare/blob/main/integrations/bookmarklet.js).

---

## iOS Shortcuts

Three shortcut templates are available in
[`integrations/ios-shortcuts/`](https://github.com/rahilp/second-brain-cloudflare/tree/main/integrations/ios-shortcuts).

### Install

1. Download a template from the links below
2. Open it in the Shortcuts app and tap **Add Shortcut**
3. Edit the shortcut and replace `YOUR_WORKER_URL` and `YOUR_TOKEN` with your values

### Brain Dump (voice)

Hands-free voice capture. Say "Hey Siri, Brain Dump" and it starts recording. When you pause, your dictation is sent to the Worker automatically.

[Download Brain Dump template](https://github.com/rahilp/second-brain-cloudflare/blob/main/integrations/ios-shortcuts/Brain%20Dump%20Template.shortcut)

**Steps to build manually:**
1. New Shortcut → Dictate Text (stop: after pause)
2. Get Contents of URL → POST to `/capture`
   - Header: `Authorization: Bearer YOUR_TOKEN`
   - Body (JSON): `content` = Dictated Text, `source` = `voice`
3. Show Notification → "Saved ✓"

### Text Brain Dump

Type what's on your mind. Good for when you can't speak out loud.

[Download Text Brain Dump template](https://github.com/rahilp/second-brain-cloudflare/blob/main/integrations/ios-shortcuts/Text%20Brain%20Dump%20%28Template%29.shortcut)

**Steps to build manually:**
1. New Shortcut → Ask for Input (prompt: "What's on your mind?", type: Text)
2. Get Contents of URL → same POST config, `source` = `phone`
3. Show Notification → "Saved ✓"

### Save to Brain (share sheet)

Save any link or article directly from Safari or any app via the share sheet.

[Download Save to Brain template](https://github.com/rahilp/second-brain-cloudflare/blob/main/integrations/ios-shortcuts/Save%20To%20Brain%20Template.shortcut)

**Steps to build manually:**
1. New Shortcut → enable Show in Share Sheet (accepts: URLs, Articles, Text)
2. Get Name of Shortcut Input
3. Get URLs from Shortcut Input
4. Text action combining name + URL
5. Get Contents of URL → same POST config, `source` = `browser`, `tags` = `["reading"]`
6. Show Notification → "Saved ✓"

---

## Back tap (bonus)

Go to Settings → Accessibility → Touch → Back Tap → Double Tap → select **Brain Dump**. Two taps on the back of your phone starts voice capture instantly.

---

## Notion

Want whole Notion pages in your brain rather than one-off notes? The **[Notion Integration](Notion-Integration)** mirrors any page you share with it into memory and keeps it synced as you edit it in Notion.

---

## Email and calendar capture

Unlike the push-based methods above, email and calendar are *pull* integrations, connected from **Settings → Integrations** in your dashboard (admin-only on a team brain, same as Notion). Both sync hourly on the same integration cron as Notion, or on demand via **Sync now**.

### Email (Gmail, iCloud Mail)

Connects your inbox over IMAP with an app password, not OAuth. Setup:

- **Gmail**: create an app password (Google Account → Security → 2-Step Verification → App passwords; requires 2-Step Verification and IMAP enabled), then enter your Gmail address and that password.
- **iCloud Mail**: generate an app-specific password at appleid.apple.com → Sign-In and Security, then enter your iCloud email and that password.

It's read-only and append-only: qualifying messages are captured once, deduped by `Message-ID`, and kept. There's no delete or update sweep, since email doesn't get canceled the way a calendar event does. Bulk and automated senders (mailing lists, no-reply senders, marketing campaigns) are filtered out by their headers before anything is stored. The first sync looks back 7 days; later syncs re-scan a 2-day overlap window. Message bodies are capped at 4,000 characters and messages larger than 1MB are skipped.

### Calendar (Google, Outlook, iCloud)

Connects each provider's **secret iCal subscription URL**, not CalDAV, not OAuth:

- **Google Calendar**: Settings → your calendar → Integrate calendar → copy the "Secret address in iCal format".
- **Outlook Calendar**: Settings → Calendar → Shared calendars → Publish a calendar, then copy the ICS link (work/school accounts may have publishing disabled).
- **iCloud Calendar**: right-click the calendar → Share Calendar → enable Public Calendar → copy the webcal link.

Upcoming events (the next 30 days) are live-mirrored, so a cancellation deletes the memory. Past events freeze into a historical log kept for up to 180 days, except past instances of a recurring event (like a daily standup), which age out immediately instead of accumulating.
