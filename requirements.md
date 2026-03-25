# Bahn Trail — Requirements & Brainstorm

> Oregon Trail, but Deutsche Bahn. Self-contained HTML game.

---

## Core Concept

- Oregon Trail parody set on the Deutsche Bahn
- Travel from a German city to Berlin Hbf, surviving DB chaos
- Single self-contained HTML file (inline CSS + JS, no dependencies)
- Retro terminal aesthetic: Press Start 2P + VT323 fonts, scanlines, CRT feel, DB red (#EC0016)

---

## Resources

| Resource | Meaning |
|----------|---------|
| **Geduld** (Patience) | Mental health. Hits 0 → you download FlixBus. Game over. |
| **Akku** (Battery) | Phone battery. Hits 0 → no Navigator, lost. Game over. |
| **Geld** (Money) | Cash. Needed for food, rebooking, Sanifair. |
| **Hunger** | Fullness meter. Hits 0 → you collapse. Game over. |

---

## Character Classes

Classes should feel **mechanically distinct**, not just cosmetic. Each class modifies events via `classMods` (replace choices, add choices, override text).

### Business-Reisender 💼
- BahnCard 100, 1. Klasse
- **Stats**: Low patience (55), high battery (85), high money (150), ok hunger (75)
- **Perks**: DB Lounge access (big resource restore at transfers), 1. Klasse (some events less severe), lower traveler encounter chance (0.5)
- **Flaws**: Patience drains 1.4x faster, rage mode triggers under 30% patience (special event)
- **Unique events**: DB Lounge, Lounge geschlossen, Rage-Modus

### Student 🎒
- Deutschlandticket, resilient, broke
- **Stats**: High patience (100), low battery (65), very low money (20), low hunger (55)
- **Perks**: DT means RE is always an option (fallback on disruptions/missed connections), patience drain only 0.7x
- **Flaws**: Can't afford anything, money drain 1.5x, battery drain 1.2x
- **Unique events**: Deutschlandticket-Flex (switch to RE on delays), can't afford food choices

### Tourist 📸
- No German. Understands nothing.
- **Stats**: Ok patience (80), low battery (50), ok money (90), ok hunger (70)
- **Perks**: Ignorance sometimes protects (simplified event responses)
- **Flaws**: No German (all text in English for tourist, confusion at transfers adds +5 min delay, battery drain 1.4x from constant translating)
- **Unique events**:
  - Wrong ticket (Sparpreis bound to wrong train, pay Nachzahlung)
  - Wrong train (boards wrong platform, ends up going to Dresden)
  - Ticket machine (German UI resets, line behind you)
  - DB Info counter (long queue, actual delay/connection info shown)
  - Lost at transfer (signs incomprehensible, wander or ask)
  - All announcements incomprehensible — must ask neighbors or use phone
  - Should buy wrong tickets, be confused at transfers, stand in DB Info lines

### DB Mitarbeiter 🚂
- Freifahrt, insider knowledge, cursed
- **Stats**: Ok patience (70), high battery (90), low money (35), ok hunger (65)
- **Perks**: Freifahrt (no ticket costs), insider options on most events (knows shortcuts, unofficial RE connections, Personaleingang), +2 min transfer bonus
- **Flaws**: "Sie arbeiten hier!" — passengers constantly ask for help (patience drain), Kollegenscham when service is bad, Teamleiter calls on day off
- **Unique events**: Erkannt werden, Insider-Wissen, Kollegenscham, Teamleiter-Anruf

---

## Route System

Routes have **legs** (individual train rides) and **planned transfers** (station + buffer time).

| Route | Difficulty | Legs | Transfers |
|-------|-----------|------|-----------|
| Hamburg → Berlin | Easy | 1 (ICE, direct) | None |
| München → Berlin | Normal | 1 (ICE, direct, long) | None |
| Frankfurt → Berlin | Normal | 2 (ICE → ICE) | Kassel-Wh. (12 min) |
| Köln → Berlin | Normal | 2 (ICE → ICE) | Hannover (8 min) |
| Bamberg → Berlin | Normal | 2 (RE → ICE) | Nürnberg (15 min) |
| Freiburg → Berlin | Hard | 3 (ICE → ICE → ICE) | Mannheim (6 min!), Frankfurt (15 min) |

---

## Timing & Delay Model (V4)

### Core Principle: Delays Belong to Trains, Not to You

The old model had a single `G.delay` number that went up/down randomly. This doesn't reflect reality. In the real world:
- Each **train** has its own delay (may change during ride)
- **Your** delay is derived: how far behind your original plan you are
- **Transfers** are time-math: your actual arrival vs the connecting train's actual departure
- **Missed connections** mean rebooking to a real alternative with its own timing

### Clock-Based Model

```js
G.clock              // actual elapsed minutes since journey start
G.plannedArrival     // when you SHOULD arrive in Berlin per original plan
G.plan[]             // array of planned legs with scheduled times
G.currentTrain: {
  id: 'ICE 577',
  type: 'ICE',
  delay: 20,            // THIS train's current delay (changes during ride)
  scheduledDepart: 0,   // scheduled departure (min from journey start)
  scheduledArrive: 80,  // scheduled arrival at next transfer/destination
}
```

**Your personal delay** = `clock - plannedClock` — always derived, never stored directly.

### Train Delay Behavior During Ride
- **Increases**: Signalstörung (+10-20), red signal (+5), Personenschaden (+30), Weichenstörung (+15)
- **Decreases**: "Aufholen" — trains can recover time between stops. -3 to -8 min. Common IRL. Can be passive or a small positive event.
- **Per intermediate stop**: ±2-3 min noise (slight recovery or slight additional delay)
- Train delay is shown live: "ICE 577 | Verspätung: +20 Min | Ankunft Kassel ca. 14:32 (Plan: 14:12)"

### Transfer Resolution
At a transfer station:
```
yourArrival = currentTrain.scheduledArrive + currentTrain.delay
connectingTrain.delay = generated (0 to +20, or cancelled)
connectingDeparture = connectingTrain.scheduledDepart + connectingTrain.delay
margin = connectingDeparture - yourArrival
```

- **margin < 0** → Anschluss verpasst → rebook from alternatives
- **margin 0-3** → Sprint-Umstieg (skill check, may fail)
- **margin 3-8** → Tight transfer (may trigger event like Gleiswechsel)
- **margin > 8** → Comfortable transfer (time for bakery, lounge, events)

Tourist adds +5 min to their walking time (confusion).
Employee subtracts -2 min (knows shortcuts).

### Alternative Connections at Transfers
Each transfer station has **alternative connections** modeled:
```js
transfer: {
  station: 'Kassel-Wh.',
  connections: [
    { train: 'ICE 693', depart: 92, type: 'ICE', dest: 'Berlin Hbf', dur: 140 },  // planned
    { train: 'RE 3847', depart: 108, type: 'RE', dest: 'Berlin Hbf', dur: 210 },   // 16 min later, slow
    { train: 'ICE 697', depart: 152, type: 'ICE', dest: 'Berlin Hbf', dur: 140 },  // 60 min later, fast
  ]
}
```

When you miss your planned connection, the game shows alternatives (like DB Navigator):
- Each has its own generated delay and potential cancellation
- Student might prefer the RE (Deutschlandticket)
- Business traveler waits for next ICE (Lounge!)
- Tourist goes to DB Info counter to figure it out

### Train Cancellation
Every train has a **small chance (~8-12%) of complete cancellation**:
- At boarding: "Zug fällt aus" → forced to rebook from alternatives
- At a transfer: connecting train cancelled → rebook
- During ride: rare mid-route cancellation → stranded → SEV/alternatives

### Salamitaktik (Multi-Stage Boarding Event)
When waiting for a delayed train at a platform, the delay communicates in stages:
```
Beat 1: "+5 Min" → [Warten | Navigator checken]
Beat 2: "+15 Min" → [Weiter warten | Alternative suchen]
Beat 3: "+25 Min, Grund: Verzögerung im Betriebsablauf" → [Warten | Aufgeben]
Beat 4: Train arrives OR gets cancelled (weighted by how late it got)
```
This is a boarding-phase event, NOT an on-train event.

### No Rebooking During Normal Train Travel
Rebooking/alternative searching only happens:
- At boarding, if your train is cancelled or excessively delayed
- At transfers, if your connection is missed or cancelled
- When stranded after a disruption
- **NEVER** while sitting on a moving, functioning train

---

## Event System (V4)

### Situation Tags (replaces old "phase" tags)
Events are filtered by **specific situations**, not vague phases:

**Platform/Waiting:**
- `waiting_for_train` — on platform, train not here yet → Salamitaktik, cancelled, Wagenreihung
- `train_at_platform` — train arrived, boarding → wrong Wagen, crowded entry, wrong train

**On-train:**
- `moving` — train in motion → connectivity, travelers, food, announcements, comfort
- `stopped_at_station` — intermediate stop → Türstörung, delay update, people boarding
- `stopped_unplanned` — stopped between stations → Signalstörung, Oberleitung, police, Weiche

**Transfer:**
- `transfer_comfortable` — plenty of time → bakery, lounge, explore
- `transfer_tight` — time pressure → sprint, Gleiswechsel
- `transfer_missed` — missed connection → alternatives, DB Info, rebooking

**Stranded:**
- `stranded` — after a disruption, at some random station → SEV, wait, alternatives

### Event Narrative Structure
Every event MUST have visible `setup` text (the narrative scene) shown BEFORE choices:
```js
{
  id: 'signalstoerung',
  title: '🔧 SIGNALSTÖRUNG',
  situation: ['stopped_unplanned'],
  category: 'tech',
  setup: (G) => `${G.currentTrain.id} bremst. Steht. Zwischen ${prevStation()} und ${nextStation()}.
    Stille. Dann: "Signalstörung im Streckenabschnitt."
    Aktuelle Verspätung: +${G.currentTrain.delay} Min.`,
  choices: [{
    text: 'Abwarten',
    result: (G) => `+12 Minuten. Ankunft ${nextStation()} jetzt ${formatTime(...)}.`,
    effects: { trainDelay: +12, patience: -8 }
  }]
}
```

**CRITICAL**: V3 had a bug where `JSON.parse(JSON.stringify(ev))` destroyed all function-valued text fields, causing empty narrative text. V4 must NOT deep-clone events via JSON. Resolve text by calling functions, or use a different clone approach.

### Event Categories & Cooldowns
| Category | Cooldown (rounds) | Examples |
|----------|-------------------|----------|
| **infra** (infrastructure) | 2 | Signal, Oberleitung, Weiche, Türstörung |
| **comfort** | 2 | Klima, toilets, smells, seating |
| **social** | 1 | Travelers — Telefonschreier, Biergruppe, Kind |
| **sustenance** | 3 | Bistro, food, hunger |
| **digital** | 2 | WiFi, Funkloch, Navigator, battery |
| **bureaucratic** | 2 | Announcements, wrong tickets, information |
| **positive** | none | Always welcome, rare enough |
| **class** | none | Class-specific events |

### Dynamic Weighting
Event weights shift based on game state:
- Hunger < 30 → sustenance events 2x weight
- Battery < 20 → digital events 2x weight
- High delay (>40) → infra events lower weight, social/comfort higher (you're stuck, notice surroundings)
- Post-disruption → positive events 2x weight (recovery contrast)

### Probability Chains
Events can schedule follow-ups:
- Klimaanlage → (2 rounds, 50%) → WC Schlange
- Biergruppe → (3 rounds, 60%) → WC Geruch
- WIFIonICE/Funkloch → (1 round, 35%) → Navigator crash
- Bordbistro geschlossen → 2x hunger drain next rounds

### Multi-Stage Events
Some events play out over multiple beats (not single choice-result):
- **Salamitaktik**: 3-4 beats of escalating delay at platform
- **Disruption arc**: tension → vague announcement → "Alle aussteigen" → stranded
- **Tourist wrong train**: peaceful ride → something off → "Dresden!?" → panic

### Contextual Peaceful Rounds
When no event fires in a round, ambient text varies by state:
- Post-disruption: "Du sitzt im Ersatzzug. Langsam. Aber er fährt."
- On replacement: "Regionalbahn-Romantik. Felder draußen."
- High delay: "Ruhig, aber +X Min. Der Anschluss..."
- No delay: "Alles läuft. Verdächtig."
- Normal: "Der Zug fährt. Einfach so."

---

## State Machine (V4)

```
platform_wait → [salamitaktik?] → boarding → on_train (rounds) → [disruption?] → arrival
    ↓ cancel                                   ↓ cancel mid-route         ↓
  rebook                                    stranded → rebook          transfer
                                                                         ↓
                                                                    [missed?] → rebook
                                                                    [sprint?]
                                                                    [ok] → next leg
                                                                         ↓
                                                                    ... → Berlin (WIN)
```

Rebooking always goes through alternatives list, never abstract "+X delay".

---

## Visual Style

- Dark background (#0a0a14), panel background (#1a1a2e)
- DB Red (#EC0016) for accents, titles, alerts
- Scanline overlay (CSS ::after with repeating gradient)
- Blink animation for call-to-action
- Shake animation for low resources
- Fade-in transitions for narrative panels
- CRT monitor feel
- ASCII art train on title screen
- Route map with dots (visited/current/upcoming), transfer gaps marked with ↄ

---

## Score (on win)

- Base: legs × 200
- Delay penalty: delay × 2
- Bonuses: remaining patience × 3, battery, money, hunger
- Total = max(0, base - penalty + bonuses)

## Game Over (on loss)

- Patience → "FlixBus runtergeladen"
- Battery → "Kein Navigator. Verloren."
- Hunger → "Bordbistro hatte geschlossen."
- Tombstone ASCII art with cause of death and delay
