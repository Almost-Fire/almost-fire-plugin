# Almost Fire for ChatGPT and Claude

[![mcptry](https://mcptry.com/badge/com.almostfire/strength-training)](https://mcptry.com/servers/com.almostfire/strength-training)

Almost Fire makes strength-training plans and runs them with you. Ask for a plan and you get all 26 weeks from the engine the Almost Fire app uses: a split for the days you have, every session's exercises with sets, reps, rest and effort, a lighter week to finish each block, and gentler swaps for a shoulder, back or knee you want to protect. Print it, save it as a PDF or change it in the chat, and look up any exercise on the body map with its cues and swaps. None of that needs an account, and saving the plan to Almost Fire is free: the first time, it makes your account.

With your Almost Fire account you can run the plan from the chat: today's session with each set's target, logging sets, cardio and weigh-ins, logging a meal from a photo with its grams, calories and protein, and your progress graphs and Sunday review. Most changes come back with Undo.

It's for adults who want to get stronger in a gym or at home. Each plan carries stop rules for pain. It isn't medical advice, and it doesn't plan rehab, running or sport-specific training.

## Try it

- "Make me a 3-day strength plan for building muscle." Then "Save it to Almost Fire."
- "How do I do a Romanian deadlift?"
- "What's my session today?" (asks you to sign in to Almost Fire the first time)
- "Log 60 kg for 8 reps on bench."
- "Log my lunch from a photo."

## What's in this folder

| Path | What it is |
|---|---|
| `.claude-plugin/plugin.json`, `.mcp.json` | The plugin for Claude, and the connector it uses |
| ChatGPT | The ChatGPT version of this plugin is submitted to OpenAI separately; its manifest lives with the app 
| `skills/` | Five skills: `start-training`, `coach-like-stoke`, `train-today`, `log-food-from-a-photo`, `weekly-check-in` |

The skills are instructions only. The plugin runs nothing on your computer.

## What the tools can do

Most tools only read your own Almost Fire account. In plain words, here is every tool that does more, and only when you ask:

- **Send:** `read_meal_photo` sends the meal photo you share to Almost Fire's AI model providers (named in the privacy policy) to estimate the food, and uses your daily photo allowance. No tool sends messages or email.
- **Publish:** none. No tool posts or shares anything publicly.
- **Delete:** `delete_set` deletes one logged set and `delete_food_entry` deletes one food-log entry. `undo` and `undo_review_change` take back a change made in the chat, which can delete what it added.
- **Pay:** none. No tool takes or makes payments.
- **Change access:** `save_plan` asks you to sign in to Almost Fire, or make a free account, which lets ChatGPT or Claude use your account until you disconnect it. No tool changes who else can see your account.
- **Add or edit your own records:** `save_plan`, `log_set`, `edit_set`, `log_cardio`, `log_weight`, `log_foods`, `record_checkin`, `move_session`, `swap_exercise`, `update_session`, `set_training_days`. Most changes come back with Undo; a saved plan doesn't.

## Another AI model reads meal photos

When you use `read_meal_photo`, your photo is passed to another AI model that writes the food estimate you see: an OpenAI model (run by OpenAI), or for foods you have logged before sometimes Google's Gemini (run by Google). Almost Fire sends the photo to them and shows you their estimate to check before anything is logged. Every other tool answers from Almost Fire's own rules and your own records.

## What it connects to and sends

The plugin connects to one server, `https://strength.almostfire.com/api/mcp`, run by Almost Fire.

- Without an account, a plan request sends the answers you give (days a week, goal, equipment, anything to protect) and an exercise lookup sends the exercise's name. Almost Fire doesn't keep them.
- With your account, the connector reads and changes only your own Almost Fire account, after you sign in to Almost Fire and allow the app. What you ask for (your plan, sessions, sets, food, weigh-ins and progress, and the meal photos you send) goes to ChatGPT or Claude to answer you. Apple Health numbers never go.
- Meal photos you share are read by Almost Fire's AI model providers, the same way the Almost Fire app reads them.
- Disconnect Almost Fire in ChatGPT or Claude at any time.

Privacy policy: https://strength.almostfire.com/privacy. Terms: https://strength.almostfire.com/terms.

## Support

https://strength.almostfire.com/support, or email [hello@almostfire.com](mailto:hello@almostfire.com).
