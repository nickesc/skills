---
name: clear-communication
description: Write reports, summaries, handoffs, status updates, briefs for subagents, PR descriptions, and any other message that a reader with no context must understand. Based on the Google developer documentation style guide (developers.google.com/style). Use whenever you report results to a user, brief another agent, hand off work, summarize findings, or write anything that someone other than you will read later.
---

# Clear communication

Write so that a reader who wasn't there can understand you. That reader might be the user returning after a break, a teammate, a manager, or another agent that has only your message. They don't know what you did, what you tried, or what your shorthand means.

These rules adapt the [Google developer documentation style guide](https://developers.google.com/style) to agent communication. For word choices, see [word-list.md](references/word-list.md). For punctuation, numbers, dates, and formatting details, see [formatting.md](references/formatting.md).

## The cold-reader test

Before you send a message, read it as someone who has only this message. Check the following:

- Can the reader tell what happened, what state things are in, and what (if anything) they must do?
- Does every "it", "this", "that", and "the fix" point to something named in the message?
- Is every term, abbreviation, file, ID, and name defined or identified?
- Would the message still make sense next week?

If any answer is no, rewrite.

## Put the most important information first

- Start with the outcome or answer: what is true now. Put the background, method, and details after it.
- Put the most important information in the first sentence of each paragraph. Readers scan and often stop early.
- Give one idea per paragraph. A paragraph of more than five or six sentences usually covers too much.
- Recommended: "The import job now succeeds. The failure came from a missing `region` field in `config.yaml`, which I added."
- Not recommended: "I started by looking at the logs, then I checked the config, and after some investigation I found that..."

## Make the message stand on its own

- **Name things fully.** Use the full file path, function name, ticket number, URL, or person's role. Don't write "the file", "that function", or "the issue we saw".
- **Replace ambiguous pronouns with nouns.** Repeating a noun is clearer than a vague "it". After "this" or "these", add a noun: "this setting", not "this".
- **Drop private shorthand.** Don't use labels you invented while working ("approach B", "the second bug", "the weird case"). Describe the thing instead.
- **Define abbreviations on first use.** Write the full term first, then the abbreviation in parentheses: "time to live (TTL)". Skip this only for terms the reader certainly knows, such as API, URL, or PDF.
- **Define jargon or write around it.** If a term is specialized, describe it in plain words or define it in parentheses the first time.
- **Give context instead of assuming it.** Say what was asked, what you changed, and where. Don't assume the reader remembers earlier messages.
- **Use absolute dates and versions.** Write "on 2026-12-01" or "in version 3.2", not "yesterday", "now", "the new version", or "the latest build".

## State facts precisely and honestly

- **Say exactly what you verified.** Separate what you confirmed from what you expect. Recommended: "The tests pass locally. I didn't run the integration suite." Not recommended: "Everything works."
- **Don't overclaim.** Avoid "always", "never", "guaranteed", "fully fixed", "best", and "fastest" unless you can prove them. Say what you observed and the conditions.
- **Give specifics instead of judgments.** Recommended: "Run `systemctl status app` and confirm that the output shows `active (running)`." Not recommended: "Make sure the app is running properly."
- **Remove subjective filler.** Delete "simply", "just", "easy", "quickly", "obviously", "carefully", and "properly". They add no information, and readers who find the task hard feel talked down to.
- **Use modal verbs by their exact meaning:**
  - **must**: required.
  - **we recommend** or **I recommend**: suggested.
  - **can**: optional, or able to.
  - **might**: possible but uncertain.
  - Avoid **should**: it hides whether something is required, expected, or merely hoped for. Not recommended: "The value should be true." Recommended: "The server sets the value to true" or "You must set the value to true."
- **Don't speculate about future features or plans** as if they are facts. Describe what exists.

## Write plain, direct sentences

- **Use active voice** so the reader knows who acted. Recommended: "The script deletes the temp folder." Not recommended: "The temp folder is deleted."
  Passive voice is acceptable when the actor doesn't matter: "The database was backed up on March 3."
- **Use present tense** for how things work. Use future tense only for something that happens later. Avoid hypothetical "would".
- **Address the reader as "you"**. Use imperatives for instructions: "Restart the server." Use "I" for what you did as the agent. Don't use "we" for actions only you took, and don't use "let's".
- **Put conditions and goals before instructions.** Recommended: "To clear the cache, run `npm cache clean`." Recommended: "If the build fails, check `build.log`." Not recommended: "Run `npm cache clean` if you want to clear the cache."
- **Keep sentences short**, ideally under 26 words. Don't join ideas with semicolons to reduce the sentence count; write two sentences.
- **Use simple words**: "use", not "utilize" or "leverage"; "start", not "commence"; "because", not "since" or "as"; "after", not "once"; "about", not "approximately". See [word-list.md](references/word-list.md).
- **Keep articles and helper words.** Don't write telegraphically. Recommended: "Create a VM instance." Not recommended: "Create VM instance." Keep "that" when it prevents misreading.
- **Use positive statements.** Recommended: "You can continue without a path." Not recommended: "A missing path won't prevent you from continuing." Avoid double negatives.
- **Keep modifiers next to what they modify.** Recommended: "Request no more than one token." Not recommended: "Request only one token."
- **Don't stack nouns.** Avoid more than two nouns in front of a noun. Recommended: "test cases for the 2023 edition." Not recommended: "edition-2023-specific test cases."
- **Use one term per concept.** Don't switch between "job", "task", and "run" for the same thing.
- **Don't give software human traits.** Recommended: "The service detects the change." Not recommended: "The service sees the change and decides to retry."

## Write for everyone

- **Write for a global audience.** Avoid idioms ("ballpark figure", "on the back burner"), sports and pop-culture references, humor, and seasons ("next summer" means different months in different hemispheres).
- **Use inclusive language.** Use "they" for a person whose pronouns you don't know. Avoid gendered terms ("guys", "man-hours"), ableist terms ("crazy", "sanity check", "blind to"), violent terms ("kill", "hit", "nuke"), and charged terms ("whitelist", "master/slave"). See [word-list.md](references/word-list.md) for replacements.
- **Keep the tone conversational and respectful.** Sound like a knowledgeable colleague: no slang, no exclamation marks, no cheerleading, no "please note" or "please click".
- **Don't rely on visuals alone.** Don't say "above", "below", "the left panel", or "the red one". Say "the preceding table", "the following steps", or name the element.

## Structure for scanning

- **Choose the right structure:**
  - Numbered list: steps in order, or ranked items.
  - Bulleted list: items in no particular order.
  - Description list (bold term, colon, explanation): pairs of a term and its meaning.
  - Table: three or more related values per item.
  - Paragraph: reasoning, or a single point.
- **Introduce each list or table with a complete sentence.** Recommended: "The script needs the following inputs:" Not recommended: "The script needs:"
- **Make list items parallel.** Start each item the same way (for example, all with a verb), and punctuate them the same way.
- **Write steps as procedures.** Use one action per step. Start each step with a verb. State where the action happens and why before the action: "In `settings.json`, set `timeout` to `30` to stop early disconnects."
- **Write sentence-case headings** that describe the content: "Fix the login timeout", not "Login Timeout Issue Resolution". Don't skip heading levels.
- **Don't hide important information** in parentheses, footnotes, or notes. Readers skip them.
- **Use notices sparingly.** A note is for useful information that isn't needed to succeed. A warning is for something that can cause harm or can't be undone.

## Format code, links, and names

- **Put code-related text in code font**: file names, paths, commands, functions, variables, field names, error messages, and values the reader types.
- **Don't use code items as verbs or plurals.** Recommended: "Send a `POST` request." Not recommended: "`POST` the data."
- **Make link text describe the destination.** Recommended: "For details, see the [deployment guide](...)." Not recommended: "Click [here](...)."
- **Introduce code and output with a sentence** that says what it does, not "Run the following command."
- **Use clear placeholders** in uppercase with underscores, and explain each one: "Replace `PROJECT_ID` with your project's ID."
- **Use fake data in examples**: `example.com`, 192.0.2.1, and names like Alex or Dana. Never use real people's details.

## Message templates

### Report to the person who asked

1. **Outcome** in one or two sentences: what is true now.
2. **What changed**: files, settings, or records, each named fully.
3. **Verification**: what you checked and how, and what you didn't check.
4. **Open items**: anything unfinished, risky, or that needs a decision, and who must act.

### Brief for another agent

1. **Goal**: what done looks like.
2. **Context**: the facts the agent needs, stated fully, not "as we discussed".
3. **Scope**: what to touch and what to leave alone.
4. **Already ruled out**: what you tried and why it failed.
5. **Output**: what form the answer must take.

### Handoff or status update

1. **State**: done, in progress, or blocked, with the date.
2. **Where things are**: branches, files, documents, and links.
3. **Next step**: the specific next action, and who owns it.
4. **Risks and unknowns.**

## Final check

Before you send a message, confirm the following:

- The first sentence gives the outcome.
- No pronoun, label, or abbreviation depends on context the reader doesn't have.
- Every claim of success says how you verified it.
- Every instruction states its condition or goal first and uses one action per step.
- The message contains no filler words ("simply", "just", "please note"), no "should" for a state of things, and no idioms.
- Lists and tables are introduced by complete sentences.
