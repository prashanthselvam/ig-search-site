# Chrome Web Store Listing Content

Use this file as a reference when filling out the Chrome Web Store Developer Dashboard.

---

## Short Description (manifest, 132 chars max)

```
Search posts on any Instagram profile by caption text.
```

This is already in your manifest.json `description` field.

---

## Detailed Description (store listing)

```
IG Search lets you search through posts on any Instagram profile by caption text — so you can finally find that recipe, quote, or recommendation without scrolling through hundreds of posts.

HOW IT WORKS
1. Visit any Instagram profile
2. Click the IG Search icon in the top-right corner
3. Click "Load Posts" — posts load straight from Instagram, about 1,500 a minute, and are saved to your browser
4. Type any keyword to instantly find matching posts

KEY FEATURES
- Search by caption text across any profile
- Save and search multiple profiles, even ones with thousands of posts
- Search across all your saved profiles at once
- Posts and Tagged tabs supported
- Pinned posts stay at the top, just like on Instagram
- Expand the panel for a larger view
- Works in both dark and light mode

PRIVACY FIRST
Your saved posts stay on your device and are never sent to any server. No accounts, no sign-ups. Anonymous usage stats are off unless you turn them on, and never include the profiles you visit, your searches, or post content. You can clear your data at any time from within the extension.

SUPPORT
We would love to hear from you! You can reach us at support@ig-search.com
```

---

## Category

```
Productivity
```

---

## Single Purpose Statement (privacy tab)

```
Enables keyword search across posts on Instagram profiles by capturing and storing post data locally in the browser.
```

---

## Permission Justifications (privacy tab)

### storage
```
Used to save post data (captions, thumbnails, timestamps) locally on the user's device via chrome.storage.local so that posts can be searched without re-loading. Saved posts are never transmitted. It also keeps the user's choice about optional anonymous usage stats.
```

### unlimitedStorage
```
Saved posts are kept on the user's device so they can be searched instantly. Chrome's default 10 MB limit holds only about 5,000 posts, so loading a larger profile failed to save. This permission lets large profiles fit. Nothing is transmitted.
```

### Host permission: https://*.instagram.com/*
```
Required to inject the search panel UI and content script into Instagram pages. The permission is scoped narrowly to only instagram.com domains to enable the extension's core search functionality.
```

### MAIN world content script
```
A content script runs in the MAIN world at document_start to read Instagram's own fetch/XHR API responses, and, when the user clicks Load Posts, to request the profile's posts from Instagram the same way Instagram's page does. This is necessary because Instagram loads post data via JavaScript API calls that are not accessible from the isolated content script world. The post data (captions, thumbnails, timestamps) is stored only on the user's device and never sent anywhere else.
```

---

## Data Use Certification Checkboxes

When filling out the "Privacy practices" tab, here's how to answer (updated for v1.1.0, which adds opt-in anonymous usage stats):

**Does your extension collect or use any user data?**
→ Yes

**What data types does it collect?**
→ "Website content": post captions and thumbnails from instagram.com, stored only on the user's device
→ "User activity": opt-in anonymous usage stats (which features are used, load results, search word counts; never search text, profiles or post content)
→ "Location": the browser's time zone setting (for example America/New_York), only for users who opt in. Location lookup from the IP address is turned off, and the IP address isn't stored

**How is this data used?**
→ Website content: the extension's search feature
→ User activity and Location: maintaining and improving the extension (analytics), only with the user's opt-in

**Is the data transferred to third parties?**
→ Usage stats go to PostHog (analytics service provider), only for users who opt in. Saved posts never leave the device.

**Is the data sold to third parties?**
→ No

**Certifications:** tick all three (not sold, not used for unrelated purposes, not used for creditworthiness or lending).

---

## Privacy Policy URL

Point this to wherever you host the landing page:
```
https://ig-search.com/privacy.html
```

---

## Screenshots Checklist

You need to take these yourself (1280x800 px, JPEG or PNG):

1. **The search panel open on a profile page** — showing search results with highlighted terms
2. **The "Load Posts" flow** — panel open with progress bar visible during loading
3. **All Profiles view** — showing multiple saved profile cards
4. **Cross-profile search** — global search results showing posts from different profiles
5. **The help modal** — showing the "How to use" overlay

Tip: Use Chrome DevTools device toolbar to get an exact 1280x800 viewport, then take a full-page screenshot.

---

## Small Promotional Tile (440x280 px)

Create a simple graphic with:
- "IG Search" text
- A search icon or magnifying glass
- Tagline: "Search Instagram posts by caption"
- Use the brand purple (#5b51d8) as background
