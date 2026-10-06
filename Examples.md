# Examples

The full command list and feature status are in [Commands](Commands). These examples follow a first-time setup.

## Connect a model

```
/provider
/key set sk-your-key
/model
/model use 1
/ping
```

- `/provider` shows the configured model providers and which one is active.
- `/key set` stores an API key for the active provider. The key remains in runtime data and is not echoed in full by later status commands.
- `/model` lists the chat models available from the active provider.
- `/model use 1` selects the first model in that list. A model name may be used instead of a number.
- `/ping` sends a connectivity check to confirm that the selected model can be called.

## Create a character and session

Send a character-card JSON file in chat, then import it:

```
/import confirm
/char
/char use 1
/user Alex
/session new daily
/rp
```

- `/import confirm` merges the received JSON into the existing data without deleting current characters or memories.
- `/char` lists every character card and its number.
- `/char use 1` makes the first card the active character.
- `/user Alex` sets the global form of address used for the user.
- `/session new daily` creates a session named “daily”.
- `/rp` shows the active character, lore, form of address, and prompts on one screen.

Use `/import replace` only when data in the current user scope should actually be overwritten.

## Memory

```
/mem add The user is usually free after 7 p.m. on weekdays
/mem search free
/mem global 1
```

- `/mem add` writes one memory immediately, without waiting for automatic extraction.
- `/mem search` checks that the memory can be retrieved by keyword.
- `/mem global 1` promotes the first memory in the current list to global scope, making it visible to other sessions.

Memories created in normal chat belong to the current session. Promote one to global before other sessions can see it.

## Time and weather

```
/perc tz Asia/Shanghai
/perc city home 31.23,121.47
/perc city office 22.54,114.06
/perc preview
```

- `/perc tz` selects the IANA timezone used by time perception.
- `/perc city` adds a labeled place. The numbers are latitude followed by longitude, and the label is shown beside that place’s weather.
- The second `/perc city` adds another place. Distant places are queried and displayed separately.
- `/perc preview` shows the exact time and weather text that will be injected on the next turn.

Places use latitude and longitude. Coordinates are swapped automatically only when one order is impossible. Do not rely on automatic place-name lookup.

## Tools and delegation

```
/tools on
/tools web provider searxng
/tools web url https://search.example.com
/agent on
/agent run Find the current Node.js LTS version and answer with the version only
```

- `/tools on` allows the model to call registered tools during conversation.
- `/tools web provider` selects the type of web-search service.
- `/tools web url` sets the address of a self-hosted search service. For a hosted service, set its credential separately with `/tools web key`.
- `/agent on` allows longer tasks to be delegated to a sub-agent.
- `/agent run` submits one task immediately. This instruction asks for the version number only, so the reply does not include the search process.

If delegation needs its own model key, set it with `/agent key <key>`.

## Proactive messages

```
/proactive gap 30-120
/proactive silence 30
/proactive cap 3
/proactive quiet 23-9
/proactive on
```

- `/proactive gap` sets the random interval between checks, here from 30 to 120 minutes.
- `/proactive silence` prevents a proactive message when the conversation was active during the last 30 minutes.
- `/proactive cap` limits proactive sending to 3 times per day.
- `/proactive quiet` keeps the scheduler silent from 23:00 until 09:00.
- `/proactive on` enables scheduling after all of those limits have been saved.

This checks randomly every 30–120 minutes, waits at least 30 silent minutes, sends at most 3 times per day, and stays quiet from 23:00 to 09:00.

## Experimental: speech

```
/asr
/asr test
/asr mode chat
```

- `/asr` shows whether recognition is enabled, along with its mode, model, and decoder status.
- `/asr test` checks that decoding and the recognition service are reachable.
- `/asr mode chat` sends recognized text into the normal conversation as a user message.

The default `probe` mode only returns the transcript. Switch to `chat` after the result is reliable; only then does the transcript enter the normal conversation.
