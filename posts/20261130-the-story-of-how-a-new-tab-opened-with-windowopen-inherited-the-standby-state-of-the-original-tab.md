---
title: "The tale of how a new tab opened with `window.open()` inherited the standby state of the original tab"
description: "When a new tab is opened with `window.open()`, the `sessionStorage` of the original tab at the time of opening is copied to the new tab, so the standby state is also inherited."
pubDatetime: 2026-11-30T15:16:00+09:00
---
On a tab that was in standby, I wanted to open another copy of the same page, so I ran this bookmarklet.

```javascript
javascript:window.open(location.href);
```

But the new tab was also in standby from the start. This app saves the standby state in `sessionStorage`. Since `sessionStorage` should be independent per tab, why does the new tab also end up in standby?

## Even if it's independent per tab, the initial value is copied

When you open a same-origin page with `window.open()`, the new tab usually has a `window.opener` pointing back to the opener. In this case, the new tab's `sessionStorage` is copied from the opener tab's contents at the time the tab was opened.

This app reads `sessionStorage` at startup and restores the saved standby state. Since the new tab also has that value, the standby screen for the same thread is displayed.

The copy happens only once at the start. After that, the storage area is independent per tab. So even if you exit standby in the new tab, the original tab remains in standby.

## Add `noopener` to the bookmarklet

I want to keep the original tab in standby and open the same URL in a normal screen. So I rewrote the bookmarklet like this.

```javascript
javascript:void(window.open(location.href, null, 'noopener'))
```

What takes effect here is the third argument, `'noopener'`. The new tab has no reference to the opener, and the original tab's `sessionStorage` is not copied either. The leading `void` is added to make the bookmarklet's evaluation result `undefined`.

When I actually tried it on a standby tab, the original tab stayed in standby while the new tab opened the same URL in a normal screen. All I changed was one line in the bookmarklet—no changes to the app were needed.
