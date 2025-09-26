# OMGG Chronicle - Demo

<p align="center">
    <img alt="Demo GIF" src="https://github.com/omgg-dev/Chronicle/blob/dev/Assets/Demo.gif" />
</p>

---

## Purpose

The demo provides a **local, network-agnostic showcase** of the Chronicle system. It follows the same paradigms as a multiplayer implementation but runs entirely on the local machine. The demo allows you to see Chronicle in action, with events triggering UI updates, callbacks, and payload handling.

It illustrates the full flow from event creation to UI interaction, simulating what would happen in a networked game environment.

---

## Demo Architecture

The demo contains the following components:

| Component | Description |
|-----------|-------------|
| `ChronicleManager` | Central manager for adding, storing, and removing events (`ChronicleEntry`) |
| `LocalBroadcaster` | Simulates broadcasting events locally, like a network would |
| `ChronicleDemoUI` | Main UI panel with buttons to trigger demo events and a container to display entries |
| `ChronicleDemoEntryUI` | Prefab UI element representing a single event entry, with tooltip, icon, and click handling |
| `DemoPayloadCache` | Stores and provides extra JSON data for entries (simulating server payloads) |
| `DemoActionResolver` | Executes actions when a user interacts with a `ChronicleEntry` (e.g., focus map, open popup) |

---

## Triggering Events

The UI includes buttons for several demo events:

| Button | Event | Action |
|--------|-------|--------|
| Found New Egyptian City | `ChronicleEntry` representing a new city | FocusMap on coordinates with population info |
| Found New Babylonian City | `ChronicleEntry` representing a new city | FocusMap on coordinates with population info |
| Quest Completed | `ChronicleEntry` representing a quest completion | OpenPopup displaying a message |

---

## Event Flow

When a button is pressed, the following happens:

1. **AddEvent**: `ChronicleManager` creates a new `ChronicleEntry` and assigns a unique `ID` and timestamp.  
2. **Broadcast**: `LocalBroadcaster` fires `OnChronicleReceived`, simulating network propagation.  
3. **UI Instantiation**: `ChronicleDemoUI` instantiates a `ChronicleDemoEntryUI` prefab for the event.  
4. **Click Action**: Clicking the UI triggers `DemoActionResolver.ExecuteAction(entry)`.  
5. **Payload Handling**: `PayloadJson` is read if available, otherwise `DemoPayloadCache` simulates a server fetch.

Example:

```csharp
var entry = new ChronicleEntry() {
    TitleKey = "New City Found!",
    MessageKey = "You have discovered a new city on the map.",
    IconKey = "egyptian001",
    ActionKey = "FocusMap",
    ActionArgs = new string[] { "egyptian001" },
    PayloadJson = "{ \"coords\": \"X:10,Y:20\", \"population\": 15 }"
};

_ChronicleManager.AddEvent(entry);
```

---

## Extanding the Demo

To add new events:
1.  Create a new `ChronicleEntry`.
2.  Assign an `ActionKey` and optional `ActionArgs`.
3.  Register a payload in `DemoPayloadCache` if needed.
4.  Add a button in `ChronicleDemoUI` to trigger the event.
5.  Ensure `DemoActionResolver` implements the corresponding action logic.

---

## Notes

- The demo is **network-agnostic**, the same structure works for Fusion or any networking solution.
- UI interactions, payload fetching, and actions are all designed to reflect real-world multiplayer use.
- This demo is intended for **development and testing**, showing how Chronicle integrates in a game.