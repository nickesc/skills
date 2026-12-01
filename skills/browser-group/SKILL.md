---
name: browser-group
description: Opens a fresh tab group in the user's Chrome-based browser (Chrome or Brave via the Claude in Chrome extension), shows a one-click "tabs are in the group" button, then carries out the task the user already described on whatever tabs they dropped into the group. Use whenever the user mentions browser-group, a tab group, or says they'll put/drag/drop tabs somewhere for Claude to look at, compare, summarize, QA, pull data from, or otherwise work on, so they only send one message instead of two.
---

# Browser Group

The user sends one message with what they want done in the browser. The point of this skill is that they never have to send a second message. They set up the tabs, click one button, and you take it from there.

## Flow

1. **Create a tab group** in their browser using Claude in Chrome (they use Brave, which works the same way). Go straight to this; don't ask clarifying questions first.

2. **Ask with a button** using AskUserQuestion. Tell them the group is ready and to drag in the tabs they want you to look at. Briefly restate the task in a few words so they can see you understood it (e.g. "...and I'll compare the deadlines on each"). Options:
   - **Done, tabs are in the group**
   - **Cancel**

   If their message didn't say what to do with the tabs, ask them to type the task in the free-text box when they click.

3. **Wait** while they move their tabs into the group and click the button.

4. **Check the group.** Look at what tabs are in it now, ignoring the blank starter tab you opened in step 1. Leave that blank tab open the whole time: closing it dissolves the tab group, even when the user's tabs are in it. If the group has nothing but the blank tab, the drag probably didn't land, so ask once more with the same button.

5. **Do what they asked** in their original message, using the tabs in the group. Don't stop to confirm the tab list or your plan; they already told you what they want. In your final answer, mention which tabs you worked from so they can spot one that's missing.
