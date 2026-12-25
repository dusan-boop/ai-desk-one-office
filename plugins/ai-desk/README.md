# AI Desk One Office: start a project

A free Claude plugin with one skill. It walks you from a first thought to a plan, the way AI Desk One Office does
it: one main project card, five plain questions, a plan in parts, brainstorms and tasks that move both ways, and a
history of every change.

It runs in your own Claude. Nothing is sent to us. When you are done it shows you a link, in case you want the
project kept on a desk, with a team and its history.

## Install

In Claude Code:

```
claude plugin marketplace add dusan-boop/ai-desk-one-office
claude plugin install ai-desk-one-office@ai-desk-one-office
```

Then start a session and say what you want to make, or run `/ai-desk-one-office:start-a-project`.

## Try it from a local copy

```
claude plugin validate ./ai-desk-plugin
claude --plugin-dir ./ai-desk-plugin/plugins/ai-desk
```

## What it asks

Why, What, For whom, With whom, How we know. Then How (the plan, 3 to 7 cards) and Which way (the route for each
card). You decide every answer. It only proposes.

Made by Dusan Ristic. https://dusanristic.com

License: MIT (this method skill only; the AI Desk itself is not covered).
