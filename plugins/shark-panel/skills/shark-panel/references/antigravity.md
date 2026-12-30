# Running the sharks in Google Antigravity

Use this file only after the founder has said yes to the four helper agents, as described in section 1 of `SKILL.md`. Running the skill is not that yes. Without it, start no sub-agent and play the four sharks yourself.

## Start the sharks (Round 1)
1. Call `define_subagent` once, with the name `shark` and the system prompt "You are one of four sharks on a panel that helps a founder rehearse a pitch. Follow the task you are sent." Leave the write, sub-agent and MCP tools off, so that a shark cannot change files, run commands or start agents. If you defined it earlier in this conversation, use it again.
2. Call `invoke_subagent` for all four sharks in the same turn, with the type `shark` and the roles `Finance shark`, `Market shark`, `Product shark` and `Founder shark`. Leave the model and the workspace unset, so that all four think with the same model.
3. Note which conversation ID belongs to which shark. You need the IDs for the next rounds.

If you have no `define_subagent`, use the built-in type `research`. Do not use `self`, which can change files and start agents. Do not use a swarm: its shared board lets the sharks read each other's views.

Put everything the shark needs in the prompt: the text from section 2, with full file paths and the full brief. Make two changes to that text, because in Antigravity a shark's answer reaches you only when the shark sends it:
- Instead of "or message other agents", write "or message any agent except me, the coordinator".
- After the "Your task now" line, add: "Send me your complete answer for this round in one `send_message`. Do not shorten it, and do not save it as a file."

## Wait for all four
The sharks work in the background, and you are resumed each time one of them reports. Count the answers, not the notices: "has gone idle" means only that a shark has stopped. While an answer is missing, tell the founder in one short line that the sharks are still working, and end your turn without calling more tools. Do not start the next step with fewer than four answers, and never write a missing one yourself.

If a shark has gone idle and its complete answer is in neither its message nor the idle notice, ask that shark for it with `send_message`.

## Continue with the same sharks (Rounds 2 and 3)
Send the next round to each shark's conversation ID with `send_message`. This wakes an idle shark, which still remembers the earlier rounds. End each message with the same request to send the complete answer in one `send_message`. Then wait for all four again. When you return a card for correction, send it to its shark the same way.

If the founder changes their mind about the agents, stop the four sharks with `manage_subagents`, giving only their conversation IDs.
