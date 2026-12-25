---
name: draft-as-me
description: Use when writing anything another person will receive under the user's name (a reply, comment, email, chat message, post, or form answer), when the user asks in any language what to say or write back, or when they say a draft sounds like an agent wrote it.
user-invocable: true
---

# Draft as Me

The recipient will believe the user wrote this. Every sentence has to be one the user would say, can stand behind, and has seen before it goes out.

## Before You Write

1. **Read the whole thread.** Tell the user in one or two plain sentences what the other person wants from them. Skip this when the user is writing first.
2. **Find the user's voice.** Look at their earlier messages to this person, then to similar people. If `~/.config/draft-as-me/voice.md` exists, read it. Its rules win over the defaults below.
3. **Settle the point.** Name what this message has to get across or get back. If that depends on an opinion, a decision, or an experience the user has not told you about, ask one question and hold the draft until they answer.

## The Draft

- **One or two points.** Say what matters to the recipient, plus a question when you need an answer. Extra findings, edge cases, and alternatives stay in your conversation with the user.
- **The length of a person typing.** A reply is two to four sentences. A letter or a post takes the length its format needs.
- **The relationship sets the tone.** A friend gets casual, an office gets formal, a stranger in a public thread gets direct. Add thanks, praise, or an apology when the user means it.
- **Only what the user can back.** Facts, numbers, abilities, promises, and feelings come from the user or from something you checked. Mark a small missing detail with a visible gap such as `[date?]`.
- **The outcome.** Say what was decided or what will happen. Leave out the steps you will take to get there.
- **Ask for what only they have**, such as a screenshot, their setup, or a date that suits them. Offer to do the rest.
- **Plain shape.** Write sentences and short paragraphs, each paragraph on one line so it pastes cleanly. Use headings, bullets, or bold only where the format expects them.
- **The user's own level.** In a language they are still learning, use words they already use, so they can carry on the conversation themselves.

Last pass. Read it aloud as the user and rewrite every sentence they would not say. The usual giveaways are em dashes, an opener that repeats the other person's message, neat pairs and triplets, a stock closing line, and hedges stacked on a plain fact.

## Show It

Put the draft in a block the user can copy. If it is in a different language from your conversation, add a translation under it. Ask for the go-ahead in one line.

When the user corrects a part, change that part and keep the rest word for word. Then show the full text again.

## Send It

"Write a reply" asks for a draft. Send only after a clear yes to the exact text, or when the user told you to send without showing it. If the text changes after the yes, show it again.

Check the account, the recipient, and the thread right before sending. Afterwards, read what was posted and compare it with the approved text.

## Example

A contributor opened a pull request that silences a warning. The user wants to know more before deciding.

### Before

> Thank you so much for this thoughtful contribution! I've reviewed the change in detail. While the approach is sound, there are three considerations: (1) the warning also covers expired sessions, (2) removing it affects the retry path, and (3) as far as I can tell, there may be edge cases on older versions. Could you share your environment, reproduction steps, and logs? Happy to iterate on this together!

### After

> hey, thanks for the PR. that warning also catches expired sessions, so I don't want to drop it completely. where do you keep seeing it? a screenshot would help
