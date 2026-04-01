# Route Import Format for External Tools

Reference doc for developers building tools that export routes compatible with the [Tasks Tracker](https://github.com/osrs-reldo/tasks-tracker-plugin) RuneLite plugin.

## How Import Works

1. Your tool outputs a JSON string in the format described below
2. User copies that JSON to their clipboard
3. In the plugin panel, user clicks the `...` button on the route selector and chooses **Import Route from Clipboard**
4. Plugin deserializes the JSON and adds the route

---

## JSON Schema

```jsonc
{
  // --- Route (top level) ---
  "id": "unique-route-id",          // string, optional - lookup key. Generated if not provided.
  "name": "My Route",               // string, REQUIRED - display name
  "taskType": "LEAGUE_5",           // string, REQUIRED - see Task Types below
  "author": "YourToolName",         // string, optional
  "description": "Route details",   // string, optional

  // --- Completion status (WIP) ---
  "completed": [],                   // array, TBD - completion tracking. Format not yet finalized.

  // --- Sections ---
  "sections": [                     // array, REQUIRED - at least one section
    {
      "id": "unique-section-id",  // string, optional - generated if not provided
      "name": "Section Name",     // string, REQUIRED
      "description": "...",       // string, optional

      "items": [                  // array of RouteItem objects

        // Task item
        {
          "taskId": 2631,                                    // integer structId
          "note": "Free-form text",                          // string, optional
          "location": { "x": 3222, "y": 3218, "plane": 0 }  // optional, see Coordinates
        },

        // Custom item (bank stop, teleport, waypoint, etc.)
        {
          "customItem": {
            "id": "a1b2c3d4",       // string, REQUIRED - unique within route
            "label": "Bank",        // string, optional - display label
            "icon": 1453,           // integer or null, optional - sprite ID
            "description": "Bank at Lumbridge castle"  // string, optional - description text
          },
          "note": "...",            // optional
          "location": { "x": 3208, "y": 3220, "plane": 2 }  // optional
        }
      ]
    }
  ]
}
```

---

## Field Reference

### Route (top level)

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | string | no | Lookup key for the route. If omitted, the plugin generates one. Importing a route with the same `id` as an existing route **overwrites it silently**. |
| `name` | string | **yes** | Display name. Import fails if missing. If empty string, defaults to `"Imported Route"`. |
| `taskType` | string | **yes** | Current values: `"LEAGUE_5"`, `"COMBAT"`. `@NonNull` in the plugin -- import will reject routes without this field. Gets overwritten to the user's current task type on import, but a mismatch warning dialog is shown if it doesn't match. |
| `author` | string | no | Displayed in the plugin UI. |
| `description` | string | no | Displayed in the plugin UI. |
| `sections` | array | **yes** | Ordered list of route sections. Without this the route has no content. |
| `completed` | array | no | **WIP -- not finalized.** Tracks completion status for tasks and custom items in the route. The plugin supports this field but its format may change. External tools can include or omit it; don't depend on the current shape being stable. |

### Section

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | string | no | Section identifier. If omitted, the plugin generates one. |
| `name` | string | **yes** | Section header displayed in the route view. If missing, displays as "null" in the UI. |
| `description` | string | no | |
| `items` | array | **yes** | Ordered list of `RouteItem` objects. Without this the section is empty. |

### RouteItem

Each item is either a task reference or a custom item. Set exactly one of `taskId` or `customItem` -- an item without either is meaningless.

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `taskId` | integer | **yes**\* | The task's `structId` from the game cache. Set this **or** `customItem`, not both. |
| `customItem` | object | **yes**\* | A non-task waypoint/step. Set this **or** `taskId`, not both. |
| `note` | string | no | Free-form text shown with the item. |
| `location` | object | no | OSRS tile coordinates. See Coordinates section. The plugin doesn't generate location data, so if a route is imported without locations and later re-exported, that data is gone. |

\* Exactly one of `taskId` or `customItem` is required per item.

### CustomItem

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | string | **yes** | Must be unique within the route. Convention is an 8-character UUID prefix (e.g., `"a1b2c3d4"`), but any unique string works. Used for completion tracking -- without it, checking off custom items won't persist. |
| `label` | string | **yes** | Display label shown as the item's category/title. Falls back to `"Custom"` if empty. |
| `icon` | integer or null | no | RuneLite sprite archive ID. Known values: `1453` (bank icon), `1504` (teleport icon). Set to `null` or omit for text-only display. |
| `description` | string | no | Detail text shown below the label. |

### Location (WorldPoint)

The `location` field on a RouteItem is optional. If your tool doesn't have location data, just leave it out. The plugin doesn't generate locations on its own, so if a user imports a route without locations and later re-exports it back to your tool, that data will be gone.

If you include a `location` object, you should set all three fields. If any field is omitted, the plugin won't set the worldpoint at all, so a partial location object is the same as no location:

| Field | Type | Notes |
|-------|------|-------|
| `x` | integer | OSRS tile X coordinate |
| `y` | integer | OSRS tile Y coordinate |
| `plane` | integer | 0 = surface, 1-3 = upper floors/instances |

---

## Task Types

Current valid `taskType` values (from `task-types.json` in the [task-json-store](https://github.com/osrs-reldo/task-json-store)):

| Value | Name |
|-------|------|
| `"LEAGUE_5"` | League V: Raging Echoes |
| `"COMBAT"` | Combat Achievements |

---

## Examples

### Minimal

Smallest JSON that imports successfully:

```json
{
  "name": "Starter Route",
  "taskType": "LEAGUE_5",
  "sections": [
    {
      "name": "Tasks",
      "items": [
        { "taskId": 2631 },
        { "taskId": 2633 },
        { "taskId": 2634 }
      ]
    }
  ]
}
```

### Full

Multiple sections, tasks with notes and locations, custom items:

```json
{
  "name": "Early Game Starter",
  "taskType": "LEAGUE_5",
  "author": "MyWebTool",
  "description": "First 20 minutes after Tutorial Island",
  "sections": [
    {
      "name": "Lumbridge",
      "description": "Starting area tasks",
      "items": [
        {
          "taskId": 2633,
          "note": "Right outside Lumbridge gate",
          "location": { "x": 3232, "y": 3224, "plane": 0 }
        },
        {
          "taskId": 2631,
          "note": "Moss giants in sewers or Varrock",
          "location": { "x": 3222, "y": 3218, "plane": 0 }
        },
        {
          "customItem": {
            "id": "bank0001",
            "label": "Bank",
            "icon": 1453,
            "description": "Bank at Lumbridge castle top floor"
          },
          "location": { "x": 3208, "y": 3220, "plane": 2 }
        }
      ]
    },
    {
      "name": "Varrock",
      "items": [
        {
          "customItem": {
            "id": "tele0001",
            "label": "Teleport",
            "icon": 1504,
            "description": "Lumbridge Home Teleport to Varrock"
          }
        },
        {
          "taskId": 2634,
          "note": "Guards near Varrock Palace"
        },
        {
          "customItem": {
            "id": "note0001",
            "label": "Reminder",
            "icon": null,
            "description": "Pick up brass key from ground floor"
          }
        }
      ]
    }
  ]
}
```

---

## Where to Get Task IDs

The `taskId` field is the `structId` integer from the OSRS game cache.

### Data sources

**Task scraper** ([syrifgit/full-task-scraper](https://github.com/syrifgit/full-task-scraper)) - generates the full task dataset with structId, name, description, and metadata. The output file you want is:

```
generated/league-5-raging-echoes/LEAGUE_5.full.json
```

Each entry looks like:
```json
{
  "structId": 2631,
  "sortId": 0,
  "name": "Defeat a Moss Giant",
  "description": "Defeat a Moss Giant",
  "area": "Global",
  "category": "Combat",
  "skill": "All",
  "tier": 1,
  "tierName": "Easy"
}
```

Use `structId` as the `taskId` in your route JSON.

**Task JSON store** ([osrs-reldo/task-json-store](https://github.com/osrs-reldo/task-json-store)) - this is what the plugin fetches at runtime. `tasks/LEAGUE_5.min.json` has `structId` values but no task names, so it's less useful for building a UI but confirms which IDs are valid.

---

## Import Behavior

- **Clipboard-based** - the plugin reads from the system clipboard, not from a file or URL.
- **ID collision** - importing a route with the same `id` as an existing route overwrites it with no confirmation.
- **Missing task type** - `taskType` is required. Import will reject routes without it.
- **Task type mismatch** - if the route's `taskType` doesn't match the user's current task type tab, a warning dialog appears. The user can still import. The route's `taskType` gets overwritten to the current type regardless.
- **Invalid JSON** - shows an error dialog with the parse exception message.
- **Duplicate custom item IDs** - if two or more custom items share the same `id`, a warning dialog appears. User can import anyway (duplicate IDs are regenerated) or cancel.
- **Unknown fields** - silently ignored. Safe to include extra metadata your tool needs -- the plugin won't choke on it.
- **Active route** - the imported route automatically becomes the active route on the user's current tab.

---

## Coordinates

Locations use OSRS tile coordinates (the `WorldPoint` system from RuneLite), not pixel coordinates or web map lat/lng.

- `x` and `y` are integer tile positions on the game map
- `plane` is 0 for the surface world, 1-3 for upper floors or instanced areas
- All three fields should be set if `location` is present -- omitting any field means the location won't be used

### Converting from web map coordinates

If your tool uses a Leaflet/web map with lat/lng pin positions:

```
x = Math.floor(lng)
y = Math.floor(lat)
plane = 0
```

Note: this conversion is lossy. Sub-tile precision from user-placed map pins is rounded to the nearest tile.

---

## Validation Checklist

Before shipping your export feature:

- [ ] Top-level `name` is set to something meaningful
- [ ] `taskType` is set to a valid value (e.g., `"LEAGUE_5"`)
- [ ] `sections` is a non-empty array
- [ ] Each section has a `name` string
- [ ] Each item has exactly one of `taskId` (integer) or `customItem` (object)
- [ ] `taskId` values are `structId` integers from the game cache
- [ ] Every custom item has a unique `id` string
- [ ] `location` objects (if used) have integer `x`, `y`, and `plane`
- [ ] Output is valid JSON (no trailing commas, proper quoting)
- [ ] Tested: copy output to clipboard, import in plugin, verify tasks appear correctly
