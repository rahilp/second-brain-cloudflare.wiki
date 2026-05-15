# Capture from Anywhere

The `/capture` endpoint accepts plain HTTP POST requests — no MCP required. This lets you get ideas in from anywhere: a browser, your phone, a script, a cron job.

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

The full commented source is in [`bookmarklet.js`](../blob/main/bookmarklet.js).

---

## iOS Shortcuts

Three shortcut templates are available in the [`ios Shortcuts/`](../tree/main/ios%20Shortcuts) folder.

### Install

1. Download a template from the links below
2. Open it in the Shortcuts app and tap **Add Shortcut**
3. Edit the shortcut and replace `YOUR_WORKER_URL` and `YOUR_TOKEN` with your values

### Brain Dump (voice)

Hands-free voice capture. Say "Hey Siri, Brain Dump" and it starts recording. When you pause, your dictation is sent to the Worker automatically.

[Download Brain Dump template](../blob/main/ios%20Shortcuts/Brain%20Dump%20Template.shortcut)

**Steps to build manually:**
1. New Shortcut → Dictate Text (stop: after pause)
2. Get Contents of URL → POST to `/capture`
   - Header: `Authorization: Bearer YOUR_TOKEN`
   - Body (JSON): `content` = Dictated Text, `source` = `voice`
3. Show Notification → "Saved ✓"

### Text Brain Dump

Type what's on your mind. Good for when you can't speak out loud.

[Download Text Brain Dump template](../blob/main/ios%20Shortcuts/Text%20Brain%20Dump%20(Template).shortcut)

**Steps to build manually:**
1. New Shortcut → Ask for Input (prompt: "What's on your mind?", type: Text)
2. Get Contents of URL → same POST config, `source` = `phone`
3. Show Notification → "Saved ✓"

### Save to Brain (share sheet)

Save any link or article directly from Safari or any app via the share sheet.

[Download Save to Brain template](../blob/main/ios%20Shortcuts/Save%20To%20Brain%20Template.shortcut)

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
