# OMGG Chronicle - Architecture

OMGG Chronicle is designed as a **modular, network-agnostic game event system**. Its architecture allows you to:

- Track game events in a central manager (`ChronicleManager`)  
- Broadcast events to clients via any networking solution (`IChronicleBroadcaster`)  
- Execute custom logic when a player interacts with events (`IChronicleActionResolver`)  

Chronicle separates **event data**, **event distribution**, and **event handling**, enabling flexibility for local and multiplayer use cases.

---

## Core Components

### 1. ChronicleEntry

Represents a single game event.

| Field | Description |
|-------|-------------|
| `Id` | Unique identifier (assigned by the manager if not provided) |
| `TimestampUtc` | UTC timestamp in ticks |
| `EventType` | Implements `IEventType`, allowing custom event typing |
| `Priority` | `ChroniclePriority` (Low, Normal, High) for sorting/filtering |
| `IconKey` | Key to load a sprite from the Resources folder |
| `TitleKey` | Localization key for the title |
| `MessageKey` | Localization key for the description |
| `DescriptionArgs` | Optional arguments for localization |
| `ActionKey` | Optional key representing an action to execute |
| `ActionArgs` | Optional arguments for the action |
| `PayloadJson` | Optional extra data in JSON format |

> Can be extended, because it's a partial class.

---

### 2. ChronicleManager

Central manager that stores, adds, and removes events.

**Responsibilities:**

- Maintain the **history** of events.
- Trigger **Unity events** (`OnChronicleAdded`, `OnChronicleRemoved`) for listeners.
- Broadcast events using a registered `IChronicleBroadcaster`.

**Key methods:**

```csharp
public void SetBroadcaster(IChronicleBroadcaster caster)
public void AddEvent(ChronicleEntry entry)
public void RemoveEvent(string id)
public IReadOnlyList<ChronicleEntry> GetHistory()
```

**Flow when adding an event:**
1. Assign a unique `Id` and UTC timestamp.
2. Add the entry to `_History`.
3. Invoke `OnChronicleAdded`.
4. Broadcast via `_Broadcaster` (if set).

---

### 3. IChronicleBroadcaster

Interface to broadcast events.
- Allows Chronicle to remain **network-agnostic**.
- Can be implemented for local testing, Unity Fusion, or any networking solution.

```csharp
public interface IChronicleBroadcaster {
    void BroadcastChronicle(ChronicleEntry entry);
    void BroadcastChronicleRemoval(string id);
}
```

### 4. IChronicleActionResolver

Interface to **resolve actions** when a player interacts with an event.
- Execute specific logic (e.g., focus a map, open a popup, play a sound).
- Decouples **event data** from **event handling**.

```csharp
public interface IChronicleActionResolver {
    void ExecuteAction(ChronicleEntry entry);
}
```

---

### 5. IEventType

Marker interface for **custom event types**.
- Lets developers define structured types for game events.
- Examples: `CityFounded`, `UnitKilled`, `QuestCompleted`.
- Optional but recommended for strongly-typed event handling.

```csharp
public interface IEventType {}
```

---

### 6. ChroniclePriority

Enum for event priority:

```csharp
[Serializable]
public enum ChroniclePriority {
    Low,
    Normal,
    High
}
```

- Used for **filtering**, **sorting**, or UI display logic.

---

## Diagram of Flow

```
      +--------------------+
      |   Game Logic / UI  |
      +--------------------+
               |
               v
      +--------------------+
      |  ChronicleManager  |
      +--------------------+
      | Stores _History    |
      | Triggers Events    |
      +--------------------+
               |
               v
+---------------------------+          +---------------------------+
| IChronicleBroadcaster     |          | IChronicleActionResolver  |
| BroadcastChronicle        |          | ExecuteAction(entry)     |
| BroadcastChronicleRemoval |          +---------------------------+
+---------------------------+
               |
               v
          Client / Local UI
```

---

## Extending Chronicle

1.  **Custom Events:** Implement `IEventType` for new game events.
2.  **Custom Broadcaster:** Implement `IChronicleBroadcaster` for your network solution.
3.  **Custom Actions:** Implement `IChronicleActionResolver` to define how events trigger gameplay behavior.
4.  **UI Integration:** Display `ChronicleEntry` objects using your preferred UI system (like the demo’s `ChronicleDemoEntryUI`).

---

This structure ensures Chronicle is **flexible**, **scalable**, and **network-independent**.
