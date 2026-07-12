# Threads design handoff

Issue: fluxerapp/fluxer-meta#5
Target: desktop, mobile, and admin design direction for Fluxer threads

## Why this packet exists

This packet turns the Threads bounty into an implementation-ready design handoff while staying inside the current Fluxer UI system. It deliberately avoids introducing a separate mockup style, because the previous closed design PR was asked to use the main Fluxer design and avoid unrepresented choices.

## Source alignment

The proposal maps directly to existing Fluxer app/admin patterns:

| Area | Existing Fluxer pattern to reuse | Thread addition |
| --- | --- | --- |
| Message hover actions | `MessageActionBar`, `MessageActionMenu` | Add a thread action between reply and forward. |
| Mobile message actions | `MessageActionBottomSheet`, `MenuBottomSheet` | Add the same thread action in the bottom sheet. |
| Channel header tools | `ChannelHeader`, `ChannelPinsButton`, search/member buttons | Add a thread list button in the header toolbar. |
| Channel list rows | `ChannelItem`, `ChannelItemCore`, channel hover/selected styles | Render joined threads as indented channel-like rows. |
| Mobile sheets | Existing bottom-sheet behavior for message/channel actions | Use sheets instead of desktop popouts on mobile. |
| Admin message browsing | `Message Tools` and drawer/table styles | Allow ThreadID lookup and browse mode using the same admin layout. |

No new color system, typography family, radius scale, or navigation model is proposed.

## Desktop UX

### Starting a thread from a message

Add a thread icon to the existing message hover toolbar:

1. Reply
2. Start new thread / Join thread
3. Forward
4. More

Behavior:

- If the message has no thread, the tooltip says `Start new thread`.
- If the message already starts a thread, the tooltip says `Join thread`.
- Right-click and overflow menus show the same action in the message interaction group.
- The action is hidden for system messages that do not support interactive actions.
- The action follows the same focus ring, tooltip, keyboard activation, and disabled-state behavior as current message actions.

### Thread creation dialog

Use a compact modal consistent with existing channel/group modals.

Fields:

- Thread name.
- Optional starter message preview.
- Expiry selector.
- Create button.

Expiry selector:

- Use two adjacent controls, not a single mixed input.
- Box 1: numeric value.
- Box 2: unit select with day-based units.
- Default: project-selected value.
- Validation: value must be positive; invalid input disables create and shows inline form error.

This directly addresses the prior review request for two boxes in the expiry selection window.

### Inside a thread

Treat a thread as a channel-like sub-space:

- Header shows the thread name.
- Secondary text shows the parent channel.
- The message list uses the existing channel message layout.
- The composer remains in the same location and behavior as channel chat.
- A parent-channel breadcrumb returns the user to the source channel.
- If the root message is available, show it as a compact pinned context card above the first thread message.

Avoid forum-like presentation. Threads are temporary focused chat spaces, not standalone hubs.

### Thread list button

Add a thread list button to the channel header between pinned messages and favorites.

Popover content:

- Thread name.
- Last message timestamp.
- Last message sender avatar/name.
- Last message preview.
- Status badge for open, closed, or archived.

Ordering:

- Sort by last message at popover open time.
- Do not reorder live while the popover is open.

Context menu actions:

- Join thread.
- Close thread.
- Open thread.
- Archive thread.
- Unarchive thread.
- Delete thread.

Only show actions allowed by the user's permissions.

### Joined thread rows

When the user has joined a thread, show it as a child row under the parent channel:

- Indent slightly under the parent channel.
- Use the same selected, hover, unread, muted, and overflow behavior as `ChannelItem`.
- Use a lightweight thread/channel icon, not a new visual language.
- Keep names ellipsized with tooltip behavior.

Closed threads remain joinable if visible. Archived threads should not appear as regular joined rows unless the user is viewing archived threads.

## Mobile UX

Mobile should mirror the desktop model but use bottom sheets and existing mobile navigation patterns.

### Starting or joining

In the message action bottom sheet:

1. Reply
2. Start new thread / Join thread
3. Forward
4. Remaining message actions

The action label matches the message state. The same permission checks apply.

### Creating a thread

Use a full-height or medium-height bottom sheet:

- Header: `Start thread`.
- Thread name input.
- Starter message preview.
- Expiry selector with two side-by-side controls: value and unit.
- Primary action fixed near the bottom.

Do not create a separate mobile-only design language.

### Thread list

The channel header thread button opens a bottom sheet:

- Search/filter at top only if there are many threads.
- Open threads first.
- Closed and archived threads grouped below.
- Each row follows the same density as existing mobile menu rows.

## Admin and safety UX

Instance-level safety requirements should be treated as mandatory.

### Message Tools

In the admin `Message Tools` section:

- Input accepts ChannelID or ThreadID.
- If the input is a thread, the primary browse action reads `Browse Thread`.
- If the input is a channel, it remains `Browse Channel`.

Result header for a thread:

`Channel Name / Thread Name / Thread started by USERNAME in Community`

Links:

- Community links to the community admin page.
- Channel links to the channel browse page.
- Thread links to the thread browse page.
- User links to the user admin page.

### Community page channel tree

In the admin community page:

- Parent channels can expand to reveal threads.
- Thread rows are half height compared with channel rows.
- Thread rows are slightly indented.
- Row text: `THREADNAME - THREADID`.
- Type label on the right: `Thread`.
- Categories appear as compact labels, not full boxes.
- Order matches the instance/channel ordering.

## Data and permission model

### Thread entity

Treat threads as channel-like records with parent linkage:

- Thread ID.
- Parent channel ID.
- Parent community ID when applicable.
- Name.
- Starter message ID optional.
- Creator user ID.
- Created at.
- Last message at.
- Status: open, closed, archived, deleted.
- Expiry configuration.

### Permissions

Community owners and users with edit/manage community capability can configure thread availability per role.

Rollout defaults:

- Existing communities: enable thread permission for roles that already manage community or manage channel.
- New communities: enable for `@everyone` by default unless the community changes it.

Users with manage channel permissions can:

- close thread;
- open thread;
- archive thread;
- unarchive thread;
- delete thread.

Regular users can:

- create threads when role permission allows it;
- join visible threads;
- view the channel thread list.

## Implementation checklist

### Desktop app

- Add thread action to message hover toolbar.
- Add thread action to message context menu.
- Add creation modal with two-part expiry selector.
- Add channel header thread-list button.
- Add thread list popout.
- Add joined-thread rows under parent channels.
- Add thread route and breadcrumb behavior.

### Mobile app

- Add thread action to message bottom sheet.
- Add creation bottom sheet with two-part expiry selector.
- Add thread list bottom sheet.
- Confirm no horizontal overflow at narrow viewport widths.

### Server/API

- Add thread-aware channel model fields.
- Add create/join/list/update status endpoints.
- Enforce parent channel permissions.
- Enforce manage-channel permissions for moderation actions.
- Preserve audit/event coverage for close, archive, unarchive, delete.

### Admin

- Accept ThreadID in Message Tools.
- Switch browse label based on input type.
- Add thread path in message browsing.
- Add expandable thread rows to community channel tree.

### Accessibility

- Provide tooltip and aria labels for thread actions.
- Keep keyboard activation consistent with existing message actions.
- Announce thread creation errors inline.
- Maintain focus after closing modal/sheet.
- Ensure thread rows expose selected/unread/muted state in accessible text.

## Acceptance criteria

- A user can start a thread from an existing message on desktop.
- A user can start a thread from an existing message on mobile.
- A user can join an existing thread from the same control.
- The expiry selector uses two visible boxes: number and unit.
- The channel header has a thread-list button between pinned messages and favorites.
- The thread list shows open, closed, and archived threads in a predictable order.
- Joined threads appear as indented children of the parent channel.
- Admin Message Tools can browse a ThreadID.
- Admin community view shows threads under their parent channel.
- Existing Fluxer colors, spacing, typography, hover states, focus rings, and sheet/popout patterns are reused.
- No design choice depends on a one-off mockup style that is not represented in the app.

## Review notes

This is intentionally a handoff document, not a standalone visual redesign. The next step after review should be either:

1. a production implementation PR in `fluxerapp/fluxer`, or
2. an updated visual design board that uses this handoff and the current Fluxer component patterns as constraints.
