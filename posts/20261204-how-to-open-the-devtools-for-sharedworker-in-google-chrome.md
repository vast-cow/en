---
title: "How to open SharedWorker DevTools in Google Chrome"
description: "Open the SharedWorker DevTools from chrome://inspect/#workers, and you can debug using the Console, Sources, and Memory panels."
pubDatetime: 2026-12-04T11:57:00+09:00
---
# How to Open DevTools for SharedWorker in Google Chrome

In Google Chrome, you can open DevTools dedicated to SharedWorker to debug it.

## How to Open

1. Open a web page that uses SharedWorker.
2. In another tab in Chrome, enter the following URL in the address bar.

   `chrome://inspect/#workers`

3. Find the target Worker in the "Shared workers" list.
4. Click `inspect`.

DevTools opens independently from the normal page.

## Main Features Available

- **Console**: Check console.log() output, execute JavaScript
- **Sources**: View source code, set breakpoints, step through execution
- **Memory**: Investigate memory usage and memory leaks

## How to Open DevTools for Each Worker Type

| Worker Type | How to Open |
|---|---|
| DedicatedWorker | DevTools → Sources → Threads |
| SharedWorker | chrome://inspect/#workers |
| ServiceWorker | DevTools → Application → Service Workers |

## Notes

- If SharedWorker is not running, it will not appear in the list.
- Since SharedWorker is shared across multiple tabs, debug it independently from the normal page.
- While DevTools is open, it may affect the lifecycle of SharedWorker.
- The available panels and operations may vary depending on the Chrome version.
