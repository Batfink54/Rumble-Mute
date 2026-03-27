
# 🔇 Rumble Chat Muter

A Chrome extension that lets you mute annoying users in Rumble live chat. Muted users' messages are hidden completely. Supports permanent mutes or timed mutes.

---

## Installation

1. **Download / unzip** this folder somewhere permanent on your computer (don't delete it after installing).

2. Open Chrome and go to: `chrome://extensions`

3. Enable **Developer mode** (toggle in the top-right corner).

4. Click **"Load unpacked"**.

5. Select this folder (`rumble-mute-extension`).

6. The extension icon (🔇) will appear in your Chrome toolbar.

---

## How to Use

### Muting someone
1. Go to any Rumble livestream with chat open.
2. **Click on a username** in the chat.
3. A popup appears with duration options:
   - **Permanent** (default) — stays muted until you manually unmute
   - **15 minutes / 30 minutes / 1 hour / 4 hours**
   - **Custom** — enter any number of minutes or hours
4. Click **🔇 Mute**. Their messages vanish instantly.

### Unmuting someone
**Option A:** Click their username in chat (if a message slipped through before mute applied) → click **Unmute**.

**Option B:** Click the extension icon in your toolbar → find them in the list → click **Unmute**.

### Managing all mutes
Click the 🔇 extension icon to open the management panel:
- See all muted users with time remaining
- Search through your mute list
- Unmute individuals
- **Clear All Mutes** to start fresh

---

## Notes & Troubleshooting

**Messages still showing after muting?**
Rumble loads chat dynamically. The extension watches for new messages via MutationObserver, so any messages that appeared *before* you muted will still be visible (only new ones are hidden). Reload the page to clear those.

**Extension stopped working after a Rumble update?**
Rumble may have changed their HTML structure. Open an issue or check the `SELECTORS` object in `content.js` — you may need to update the CSS selectors to match Rumble's new DOM.

**How to find current selectors:**
1. Open a Rumble stream with chat
2. Right-click a chat message → Inspect
3. Look for the class names on the message row and username elements
4. Update `SELECTORS.messageRow` and `SELECTORS.username` in `content.js`

**Mutes are stored locally** — they don't sync across devices or browsers. They persist through browser restarts.

---

## File Structure

```
rumble-mute-extension/
├── manifest.json      # Extension config
├── content.js         # Injected into Rumble pages (main logic)
├── content.css        # Styles for mute modal & toast
├── background.js      # Service worker (timed mute alarms)
├── popup.html         # Management panel UI
├── popup.js           # Management panel logic
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```
