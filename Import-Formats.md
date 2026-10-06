# Import formats

Send a JSON file in chat, then use `/import confirm` to merge it or `/import replace` to overwrite existing data. Unrecognized JSON is not written.

Settings, provider configuration, and full backups change global data and require a second confirmation.

## Character card

The importer accepts [Character Card V2](https://github.com/malfoyslastname/character-card-spec-v2). Fields belong inside `data`; a legacy one-level card may place them at the top level.

| Field | Purpose |
|---|---|
| `name` | Character name |
| `description` | Description |
| `personality` | Personality |
| `scenario` | Scenario |
| `first_mes` | Opening message |
| `mes_example` | Dialogue example |
| `system_prompt` | Character-specific system prompt |
| `creator_notes` | Creator notes |
| `character_book.entries` | Lore imported with the card |

```json
{
  "spec": "chara_card_v2",
  "spec_version": "2.0",
  "data": {
    "name": "Lin Xia",
    "description": "A bookstore clerk",
    "personality": "Brief and observant",
    "scenario": "An independent bookstore on a rainy day",
    "first_mes": "You are here. What are you looking for today?",
    "mes_example": "<START>\n{{user}}: Anything new?\n{{char}}: Yes. Start with this one.",
    "system_prompt": "Stay concise and do not expand unrelated plot.",
    "creator_notes": "Example character",
    "character_book": {
      "entries": [
        {
          "comment": "Bookstore location",
          "keys": ["bookstore", "address"],
          "content": "The bookstore is on a quiet street in the old district.",
          "enabled": true,
          "insertion_order": 10
        }
      ]
    }
  }
}
```

`keys` may be an array or a string separated by commas or newlines. An entry participates in keyword triggering when `enabled` is `true`.

## Lore and full roleplay snapshot

Use a snapshot to move characters, lore, and memories together:

```json
{
  "kind": "roleplay-snapshot",
  "app": "demo",
  "data": {
    "characters": [
      {
        "name": "Lin Xia",
        "description": "A bookstore clerk",
        "personality": "Brief",
        "scenario": "A rainy independent bookstore",
        "firstMes": "You are here.",
        "systemPrompt": "Stay concise."
      }
    ],
    "lorebook": [
      {
        "title": "Bookstore location",
        "keys": ["bookstore", "address"],
        "content": "The bookstore is in the old district.",
        "active": true,
        "priority": 10
      }
    ],
    "memories": [
      {
        "text": "The user usually visits the bookstore in the evening",
        "scene": "The user described their routine",
        "meaning": 0.8,
        "confidence": 0.7,
        "tags": ["routine"]
      }
    ]
  }
}
```

Character fields accept either camel case or underscores, such as `firstMes` and `first_mes`. Lore needs `content`; `title`, `keys`, `active`, and `priority` control identification and ordering.

A memory needs `text`. `scene` records its context, while `meaning` and `confidence` are numbers from 0 to 1. Missing score fields receive neutral defaults.

## Session history

Messages may be at the top level or inside `session.messages`:

```json
{
  "kind": "app-session",
  "session": { "name": "First visit" },
  "messages": [
    { "role": "user", "content": "Are you still open?", "at": "2026-10-06T11:30:00Z" },
    { "role": "assistant", "content": "Yes.", "reasoning": "Answer the opening status first." }
  ]
}
```

Only `user` and `assistant` messages are imported. `content` and `text` are both accepted for the body, and `at` and `time` are both accepted for the timestamp. Messages without a timestamp are imported, but their missing time is not replaced with the import time.

## Settings

```json
{
  "kind": "app-settings",
  "config": {
    "perception": {
      "enabled": true,
      "time": { "timeZone": "Asia/Shanghai" },
      "weather": {
        "enabled": true,
        "places": [
          { "label": "home", "latitude": 31.23, "longitude": 121.47 }
        ]
      }
    }
  }
}
```

The coordinates are only a format example, not a real configured place. Include only the configuration branches you want to change; objects are merged by structure.

## Model providers

```json
{
  "kind": "app-providers",
  "providers": {
    "example": {
      "baseUrl": "https://api.example.com/v1",
      "apiKey": "replace-with-your-key",
      "model": "example-chat"
    }
  }
}
```

Do not commit real keys or post them publicly. Use `/export providers full` only when a key export is intentional, and transfer that file through a trusted channel.

## Full backup

```json
{
  "kind": "app-backup",
  "settings": {},
  "providers": {},
  "roleplay": {},
  "sessions": []
}
```

A full backup contains settings, providers, roleplay data, and sessions. It changes global configuration and therefore also requires second confirmation.
