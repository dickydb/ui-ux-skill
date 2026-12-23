---
name: spotlight
description: Make the Figma viewport follow each new screen as it is being built, so the user can watch and monitor progress (a "Spotlight me" style follow mode). Use when creating, cloning or generating screens or frames in Figma, when another skill (ux-happy-flow, ui-ux-audit, vampire) builds screens, or when the user says "spotlight", "follow the new screen", "let me watch" or "show me what you're building".
---

# Spotlight: the viewport follows new screens

This moves the user's own viewport. It does not press Figma's **Spotlight me** button, which the Plugin API cannot trigger. If other people should follow along, ask the user to click Spotlight me once before the build starts.

## Requirement

Run through the Figma Console MCP (`figma_execute`, Desktop Bridge plugin), which executes inside the user's own Figma. The official Figma MCP (`use_figma`) does not move the user's viewport: if it is the only option, keep building and tell the user that follow mode is off.

## Rule: one screen per call, focus first, fill after

For every new screen:

1. Call 1: create (or clone) the screen frame, give it its name, size and position, then spotlight it.
2. Call 2 onward: fill in the content.
3. Only then start the next screen.

Do not create several screens in one call: the camera would only jump to the end result.

## Snippet

Put this at the end of the call that creates the frame (`screen` is the new node):

```js
let page = screen;
while (page.type !== 'PAGE') page = page.parent;
if (figma.currentPage.id !== page.id) await figma.setCurrentPageAsync(page);
page.selection = [screen];
figma.viewport.scrollAndZoomIntoView([screen]);
```

For a flow note card, comparison card or other non-screen node, spotlight it only if the user needs to review it.

## When the build is finished

Zoom out once to show everything that was created, then clear the selection:

```js
const nodes = (await Promise.all(NEW_IDS.map(id => figma.getNodeByIdAsync(id)))).filter(Boolean);
figma.viewport.scrollAndZoomIntoView(nodes);
figma.currentPage.selection = [];
```

All `nodes` must be on the current page.

## Turning it off

If the user says they are working elsewhere in the file, or asks to stop following, skip the snippet for the rest of the session.
