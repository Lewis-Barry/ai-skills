---
name: "menu-design"
description: "Design or review SaaS, app and web menus, navigation structure, home screens, collections and settings. Use when planning, critiquing or specifying UI screens, role-based navigation, interaction feedback, keyboard focus and accessibility."
---
 
# UI Menu and Navigation Design
 
Apply these rules when designing, specifying or reviewing interface screens in apps, web products, dashboards, TV and kiosk interfaces. Adapted from Wandr, "Game Menu Design: Main Menus, Inventory and Screens" (https://www.wandr.studio/blog/game-menu-design). Most guidance comes from practitioner experience; treat figures as rules of thumb.
 
## Five principles

- **Purpose** — What task earns this option a place here?
- **Clarity** — Can someone predict where it leads or what it changes?
- **Agency** — Can people see the effect of a choice and recover from a mistake?
- **Continuity** — Can they leave, come back and pick up where they left off?
- **Mastery** — What gets quicker as they learn the product?

## How to use
 
1. Identify the screen type: home/entry screen, collection or list view, settings, or other. Note whether you are editing an existing screen or designing a new one.
2. Trace a common task from the user's starting point. Apply the five principles, the guidance for that screen and the relevant checklist items. For changes to a familiar interface, also apply Editing existing screens.
3. For reviews, lead with what most interferes with the task. Give a concrete fix for each problem. Flag anything the evidence leaves open, such as keyboard behavior in a static mockup.
4. For specs, include focus order, edge behavior and default focus. Walk through the main task and describe what the user can tell after each action.

## Organising SaaS navigation

- Group destinations by the work people do. Someone chasing a late payment should find “Overdue” under “Invoices” without knowing which team handles collections.
- Use nouns for places (“Invoices”) and verbs for actions (“Send reminder”). Put destinations shared across tasks in the main navigation, views within a section in tabs, and actions beside the records they affect.
- Make scope visible. Show the active workspace and current section. Distinguish personal preferences from workspace settings. Before a bulk action, say whether it affects the 25 selected rows or all 430 matching records.
- Check each route against the user's role, plan and current selection. Omit irrelevant admin tools. If someone needs an unavailable action, explain the restriction where they encounter it and offer a real next step, such as requesting access from a workspace owner.
- Keep shared destinations in a stable order. Give recent items and user-chosen pins their own space so usage patterns never reshuffle the main menu.
- Give newcomers a visible route to frequent tasks. Help experienced users skip steps with saved views, search or a command palette. Show available shortcuts alongside the commands they trigger.

## Responding to choices

Borrow Gabe Newell's working definition of fun from game design. How well does the world recognize and respond to what the player does? In a menu, part of the pleasure is trying something, seeing the effect and deciding what to do next.

- Give each option a job. Name what the user can learn, change or do by choosing it. If a real-world metaphor adds a step, explain what that step helps the user accomplish or cut it.
- Acknowledge input immediately. A checkmark beside the selected option can do the whole job. If the result takes time, show what's pending and confirm success only when it happens. On failure, keep the user's work and offer a way to recover.
- Let choices carry forward. Ask what should be different the next time the user opens this menu. Reflect real progress in the actions now available.

For example, when someone marks an invoice as paid, show which invoice is updating. On success, remove it from Overdue, update the count and outstanding balance, and move focus to the next invoice or the empty view. Offer Undo if the payment record can safely be reversed. If saving fails, keep the invoice in place and offer Retry.
 
## Home and entry screens
 
Purpose: throughput. Get a returning user back to their work with minimum friction.
 
- The most common returning action (resume, open recent, continue where you left off) sits first, focused or most prominent by default, one click or keypress away.
- Make progress specific. After someone finishes lesson 3, change “Resume lesson 3” to “Start lesson 4”. After the last lesson, offer “Review course”.
- Every added element (promos, announcements, news feeds, upsells, videos) costs engaged users. Add each one deliberately, with a named owner for the tradeoff.
- Default to a simple vertical list or clear primary navigation: handles any text length, localizes cleanly, works with keyboard and assistive tech, matches expectations.
- Novel layouts (radial menus, spatial or 3D navigation, heavy animated scenes): only when the set of options is small, fixed and core to the product concept. Aesthetics alone is not a reason. Expect added load time and higher cost each time an option is added.
 
## Collection and list views
 
Applies to file browsers, product catalogs, asset libraries, records, inboxes, item lists. Support five tasks: see what's there, find an item, compare items, understand an item, act on it.
 
- Plan for variable name lengths, item counts from 6 to 600+, and multiple attributes per item (price, size, status, date, owner).
- Layout: a grid or list for scanning plus a detail panel for reading.
- When users compare against a current choice (current plan, selected product, existing configuration), show the difference (e.g. "+£6/month", "+2 GB") alongside raw values.
- Sort and filter are reachable by keyboard and every supported input. Once the collection spans more than one screen, filtering is a primary action.
- When a filter changes, show the active choice and update the result count. Even zero matches should teach the user something. Show which filters are active and let them remove one without starting over.
- On return from a detail page, restore the filters, sort order, scroll position and focus. Keep this state specific to the workspace. Clear selections when switching workspaces so a bulk action can never carry over.
- Use consistent tile or row geometry. Variable-size tiles hurt scanning and make layouts reflow unpredictably.
 
## Navigation depth
 
| Usage frequency | Target depth |
|---|---|
| Frequent | 1 level |
| Every few sessions | 2 levels |
| Set-and-forget (mostly settings) | 3 levels |
 
- Depth costs more when users cannot see the whole tree at once: keyboard-only, screen reader, TV remote, small mobile screens.
- Use progressive disclosure: decide what can stay hidden for now, then organize what remains. Onboarding is where this matters most.
 
## Input and focus navigation
 
Specify in the design file, before engineering:
 
- **Focus order**: where focus goes on Tab / Shift+Tab and arrow keys from every interactive element, especially in mixed layouts (lists, panels, tabs, modals).
- **Edge behavior**: at list edges focus stops, wraps, or moves to the next region. Pick one rule and apply it on every screen.
- **Default focus**: the focused element when a screen or dialog opens. Highest-value setting: it decides whether the most common action takes zero extra steps.
- Distinguish focus from selection. When users browse options, keep the current choice identifiable. Expose focus, selection and important status changes to assistive tech without moving focus to a status message.
- Every screen is fully usable with each supported input: mouse, touch, keyboard, remote, assistive tech. Audit settings panels and admin screens first; they are often mouse-only.
 
## Settings and accessibility

Make safe choices easy to try. Let users cycle through caption sizes over a sample scene and see each change as they go. If the screen has Apply and Cancel, show which size is a preview and restore the original on Cancel.
 
Baseline:
- Customizable keyboard shortcuts where shortcuts exist
- Text size and zoom support
- Caption and transcript options for audio and video (size, background)
- Colour is never the only carrier of meaning; check colour-blind palettes and contrast
- Adjustable motion and sensitivity (reduced motion, scroll/pointer speed where relevant)
 
Then:
- Check against WCAG at the target conformance level (usually AA).
- Accessibility features serve everyone: bright sunlight, quiet environments, small screens, personal preference.
- App stores and procurement processes increasingly ask for accessibility information, so this work is visible to buyers.
 
## Visual identity
 
- Keep hierarchy and navigation conventional.
- Express brand personality through motion, sound where appropriate, typography, illustration and framing.
- Try pinning five items in a row. If the first item slides into the pinned group, can you pin the next four without waiting or losing your place? With motion reduced and sound off, the pin and its accessible label should still tell you what changed.
- The entry screen is the user's first and most repeated view of the product's identity; first impressions form in about two seconds. Products in different categories should feel distinct.
 
## Editing existing screens
 
When the ask is a change to a screen that already exists, the existing design is the spec. Users have learned its patterns, and a new element that looks or behaves differently reads as a bug or a bolt-on.
 
**Match the existing theme and style.** Before adding anything, inventory what the screen and its siblings already use: components (buttons, menus, tabs, cards, toggles), spacing scale, type styles, colours, icon set, corner radius, elevation, copy tone and interaction patterns (how actions open, confirm and dismiss). Build the new element from that vocabulary. Introduce a new component or style only when nothing existing can do the job, and say why.
 
**Decide whether a new element is warranted.** Scale the change to the ask:
- Small ask (one extra option, one extra action): extend something that already exists, such as an item in an existing menu, an option in an existing dropdown, a column in an existing table or a field in an existing form.
- Larger ask (a new capability, a group of related actions, a new destination): it earns its own element, placed with care. Choose where it lives by usage frequency (see Navigation depth), by how it relates to neighbouring controls, and by how it will grow as more options arrive.
 
**Pick the control that fits the action.** A quick text link is the easiest thing to add and often the weakest choice. Match the control to what the user is doing:
- Primary or frequent action on this screen: a button in the screen's existing button style and position.
- Several related actions: a menu, submenu or split button grouped with similar actions.
- Navigation to a sibling area: an entry in the existing navigation (tab, sidebar item, breadcrumb level).
- Secondary or rare action: the overflow or more menu, or the settings area.
- A text link: inline references within body text, or navigation the screen already expresses as links.
 
**Check the placement.** The new element sits with related controls, keeps the existing focus order and default focus logical, follows the screen's edge behaviour, and leaves the most common action as prominent as it was.
 
## Preventing accretion
 
- Feature launches, campaigns, partnerships and experiments keep adding entries, and removal usually has no owner.
- Schedule periodic subtraction reviews where removal is the default and every element must justify its place.
- Onboarding example (Buildbox): moving non-essential elements later in the sequence, with nothing deleted, prioritized a first meaningful success and was reported to raise first-success completion by 41%.
 
## Review checklist

- [ ] A first-time user can find the main task by its label without knowing a shortcut
- [ ] The active workspace, destination and scope of each action are clear
- [ ] Available actions fit the user's role, plan and selection, with useful explanations for restrictions
- [ ] Frequent users can skip repeated steps while shared destinations stay in place
- [ ] Completing a task updates affected views, counts and totals consistently
- [ ] Most common action has default focus or top prominence and takes zero or one step
- [ ] Each option serves a user goal and gives immediate feedback, including when the result is delayed or the action fails
- [ ] Returning users can tell what changed and pick up where they left off
- [ ] Repeated actions keep pace with input and remain clear with reduced motion and sound off
- [ ] Entry screen: resume/continue first; every promo or feed element has an owner and a reason
- [ ] Layout choice (list / novel / animated) justified
- [ ] Collection views cover see, find, compare, understand, act
- [ ] Collection views handle long names, 600+ items, multiple attributes; show differences vs current choice where relevant
- [ ] Sort/filter reachable by keyboard and every supported input
- [ ] Depth fits task frequency and keeps related choices together
- [ ] Focus order, edge behavior and default focus specified for every screen and dialog
- [ ] Every screen usable with every supported input method
- [ ] Accessibility baseline present; WCAG target level checked
- [ ] Personality lives in motion, type, illustration and framing; navigation stays conventional
- [ ] Edits to existing screens reuse the screen's components, spacing, type, colour and interaction patterns
- [ ] Each new element is scaled to the ask (extend an existing control for small asks) and uses the control type that fits the action
- [ ] Subtraction review scheduled
 
## Not covered
 
In-context overlays (pause-style interruptions, modals mid-task), persistent status bars or HUD-style overlays, and usability testing methods. Say so when asked, and apply the depth, focus and accessibility rules above.
