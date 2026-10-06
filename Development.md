# Development

This page explains how to extend the framework without changing its core flow. Command usage is documented in [Commands](Commands).

## Architecture

A message follows this path:

1. The channel receives it and normalizes its format.
2. The command router handles messages starting with `/`.
3. A normal message is assembled with the persona, lore, history, and memories.
4. Perception text is appended after the current user input.
5. The model may call tools or delegate work to a sub-agent.
6. The reply is split to fit the channel limits.

`createApp()` in `src/app.js` wires these modules together. Add a module and register it there; do not place feature logic directly in the transport channel.

## Add a command

A command has a `name`, a `description`, and a `run` function. `run` receives parsed arguments and the service container.

```javascript
export function registerDemoCommands(router) {
  router.register({
    name: 'demo',
    description: 'Example command',
    run: async ({ args, services }) => {
      const [sub] = args || []
      if (sub !== 'ping') return services.reply('Usage: /demo ping')
      return services.reply('pong')
    }
  })
}
```

Call `registerDemoCommands(router)` from `createApp()`. Validate arguments and return the usage text when they are incomplete; do not fail silently.

## Add perception

Perception is for facts that change between turns but should not require the model to decide to query them, such as time or weather. Return plain text; the perception manager adds the common wrapper.

```javascript
export function createDemoSense() {
  return {
    id: 'demo',
    name: 'Example',
    kind: 'input',
    enabled: () => true,
    available: () => ({ ok: true }),
    perceive: async () => 'Example: a fact the model can use for this turn'
  }
}
```

Register the object in `src/perception/index.js`. If configuration or the data source is unavailable, `available()` must return a clear reason. Never invent a fallback fact.

Perception is appended after the user input. Do not place turn-specific text in the system prompt, because that defeats prefix caching.

## Add a tool

A tool is called by the model during a turn. Its description states the purpose and parameters, and its function returns text the model can continue from.

```javascript
export const demoTool = {
  name: 'demo_lookup',
  description: 'Look up an example value',
  parameters: {
    type: 'object',
    properties: { key: { type: 'string' } },
    required: ['key']
  },
  run: async ({ key }) => 'Result: ' + key
}
```

Add it to the registry in `src/tools/index.js`. File, network, and subprocess tools must restrict paths, destinations, and timeouts. Never execute an arbitrary command supplied by the model.

## Configuration

User configuration lives in the runtime `data/` directory, separate from the source tree. For a new setting:

- Provide a safe initial value in the defaults.
- Update only the relevant fields.
- Store secrets only in runtime data, not in logs or command replies.

## Tests

`src/cli/selftest.js` contains the behavioral regression tests:

```bash
node src/cli/selftest.js
```

A new command, perception source, or tool needs tests for the normal result, invalid arguments, and dependency failure. Tests must not contact a real network; replace external requests with a test double.
