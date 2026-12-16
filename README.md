# Milo by Poetic

**Learn it for real. Remember it for good.**

Turn Claude into a structured personal tutor connected to your Milo study workspace. Instead of passive explanations you forget tomorrow, Milo walks you through one clear worked example, gives you one practice problem at a time, and only moves forward once you solve two fresh problems in a row without hints — then turns the exact concepts you practiced into spaced-repetition flashcards.

## What you can do

- **See where you are** — Each lesson opens with a skill tree drawn in chat. Claude marks your current step, draws graphs when they help, and updates the tree as you go. Ask to use a specific Milo deck's tree if you want to follow it instead.
- **Guided practice that sticks** — Master one skill at a time with worked examples, step-by-step feedback, and automatic reteaching when a step trips you up.
- **Turn any lesson into flashcards** — Preview clean, standalone flashcards matched to your deck's style, check for duplicates, and save only what you approve.
- **Stay ahead of your review queue** — Check what is due today, search across your Milo decks, and spot cards you keep missing so you know what to revisit next.

## Try asking Claude

- "Use my Linear Algebra deck's skill tree in Milo to teach me augmented matrices, checking any prerequisites I need first."
- "Use Milo to help me practice Bayes' theorem from scratch — one worked example, then one problem at a time."
- "Turn the key ideas from this lesson into three flashcards for my Linear Algebra deck linked to the right skill. Show me both sides before saving."
- "What is due in Milo today, and which cards in my Database Systems deck should I revisit?"

## Getting started

Start with `/milo-by-poetic:tutor Teach me augmented matrices`. Practice works without a Milo account.

For workspace actions, connect **Milo** under **Connectors** and sign in with the Google account you use for [Milo](https://milo.poetic.sh). In Claude Code, run `/mcp` to authenticate. The shared endpoint ends in `/mcp/chatgpt` and connects directly to Poetic, not to OpenAI.

## Privacy and permissions

The tutor skill keeps grading and streaks in Claude, without sending attempts to Milo or changing your review schedule. Claude can make mistakes. Requesting a skill tree sends the topic and deck name to Milo.

Milo receives tool inputs for requested actions, including search queries and draft cards for previews. This connection can read your decks, cards, skill trees, and study progress, and can add, edit, or delete flashcards and create new personal decks. You can revoke access anytime in Milo under **Settings > Manage access**.

[Support](https://milo.poetic.sh/chatgpt/support) | [Privacy](https://milo.poetic.sh/chatgpt/privacy) | [Terms](https://milo.poetic.sh/chatgpt/terms) | hi@poetic.sh
