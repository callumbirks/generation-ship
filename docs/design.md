# Generation Ship: design

**Status:** draft 6, 2026-12-16. A record of decisions, not a task list. When a decision changes, update this doc.

## 1. What this is

A long-running simulation of a society of LLM agents living aboard a generation ship. People can spectate it. It is
a **research tool** first: we want to watch goals, morality, cooperation, scheming, class and culture emerge and change
over generations. Nobody plays it.

Each **voyage** is one world. It runs continuously for months, from launch to arrival. At arrival it ends and is kept
as a read-only archive, and a new voyage can start (§3).

### Principles

1. **The engine decides outcomes; agents only choose intentions.** An agent calls `take(item, from)`. The simulation
   decides whether it worked, who saw it, and what changed. Nothing happens because an agent said it did.
2. **Light instructions.** Each agent is told who and where it is, what it perceives, what it remembers and which
   actions it has. It gets no goals, no moral guidance and no instructions to cooperate or to compete.
3. **No built-in justice.** Laws, contracts, property rights and rank exist only as text and as the behaviour of
   agents. The engine enforces physics (doors, locks, damage, oxygen). It never enforces norms.
4. **Information is local and can be false.** Agents know what they perceived, were told, or read. Gossip, lies and
   cover-ups have to be possible.
5. **Scarcity and dependence drive everything.** Everyone shares the air. Labour keeps the ship alive. Space and
   resources slowly run short.
6. **Everything is recorded.** Every perception, private thought, action and LLM call is stored, so any moment can
   be replayed and studied.
7. **The fiction is never broken.** Agents believe they are real people aboard a real ship. Nothing they ever read
   mentions simulations, games, AI, models or spectators (§12.6).

## 2. Decisions so far

| Topic | Decision |
|---|---|
| Setting | Generation ship, starting at launch with **generation one** |
| Launch population | **40 adult agents**, no children (§8) |
| Classes | Founders, Officers/Specialists and Crew, as set out in the Charter (§8) |
| Backstory | None between characters. Only role, class, traits and values |
| Voyage | Arrival after **150 ship-years**, set per world at creation |
| Run model | One voyage at a time, running continuously until arrival. **Arrival ends the voyage.** It is archived read-only, and a new voyage starts fresh. Short runs are only for testing (§3) |
| Reproduction | Yes. Partnerships, births, childhood, coming of age, inheritance (§11) |
| Ship computer | **Not an LLM.** A deterministic system that does what it is configured to do (§6) |
| LLM access | OpenRouter as the single API, with BYOK for Anthropic models (§13) |
| Clock | **1 real hour per ship-day** (§3) |
| Framing | **Agents believe they are real people.** No meta framing anywhere they can see (§12.6) |
| Models | A **per-voyage distribution** over six mind models: Claude Haiku 5.5, GPT-6 Luna, Qwen3.8 Flash, DeepSeek V4.1 Flash 1017, GLM 5.3 Flash, MiniMax M3.1 Flash. Default: Haiku 10, the others 6 each. Claude Sonnet 5.5 for yearly reflections, coming of age, the chronicle and research judges (§13.2) |
| Budget | Use as much of the **$200/month Anthropic credit** as possible, in ways that don't favour Haiku agents. OpenRouter credit for the rest (about $190/month at the default distribution) (§13.3) |
| Stack | **Rust** simulation server, **Godot 4 (GDScript)** ship editor and viewer (§17.2) |
| Hosting | An existing VPS running Dokploy, for both the server and the 24/7 stream (§15, §17) |
| Spectators | **The 24/7 stream (YouTube, Kick or similar) is the main audience.** A small invite-only web viewer, with codes issued by hand (§15) |
| Religion | Fully emergent. Nothing at launch hints at it |
| Art direction | Low-resolution pixel-art cutaway of the decks, a sharp full-resolution overlay, and the stream framed as the ship's security cameras (§15.3) |
| Audience | Researchers and spectators, read-only |

## 3. The voyage and time

### Time scale

Daily life and generations need different clocks, so the length of a day is separate from how fast agents age:

| Unit | Value (configurable) |
|---|---|
| Ship-day | **1 real hour** (the budget governor slows this only if spend runs over target, §13.4) |
| Ship-year | **30 ship-days**, a game convention for ageing |
| Generation (~25 years) | ~750 ship-days ≈ **1 real month** |
| Lifespan (~70 years) | ≈ 3 real months |
| 150-year voyage | 4,500 ship-days ≈ **6 real months** |

A ship-day has a fixed rhythm the ship computer knows about: three 8-hour shifts, meal windows and a lights-down
period. Whether anyone keeps to the rhythm is up to them.

### Lockstep clock

LLM calls take real seconds, which would be hours of ship-time at full speed. The clock therefore **does not move
past tick T until every decision requested at tick T has resolved**. Decisions run in parallel. A call that times out
falls back to the agent's current intent. As a result:

- no agent is ever frozen mid-conversation while others act
- the simulation is deterministic given the recorded LLM responses, so it can be replayed exactly
- the target real-time speed is an aim, not a promise. Busy, chatty days run slower.

### Arrival

On arrival (year 150 by default, set per voyage) the voyage ends: the ship enters orbit, the chronicle writes a
final history, and the world stops. There is no planetfall phase.

- **The voyage is archived** read-only (§17.1). It is kept for preservation and for spectators to browse.
- **Nothing carries over to the next voyage** except changes to the code and the ship design. No agents, memories,
  culture, or anything learned at runtime. Each voyage starts from generation one.

The bridge can change course or speed, which changes arrival time, at the cost of reactor fuel. If the agents decide
to do that, that's their decision.

## 4. The ship

### Layout

The ship is a rotating habitat drum with a spine. Each **deck** is a 2D tile map. Decks connect through lifts (slow,
controlled by the computer, logged) and maintenance ladders (fast, unlogged, cramped). The scale is roughly one tile
per 1.5 m, and each deck is about 48×32 tiles.

| Deck | Rooms | Default access |
|---|---|---|
| **Bridge** | Helm, comms and archive console, captain's office, Council chamber | Captain, officers, Council |
| **Habitat ring** | Founder cabins (large, private), the arboretum (the only garden), a lounge | Founders, Captain |
| **Commons** | Commissary and ration dispensers, mess hall, school, meeting hall, market floor | Everyone |
| **Crew decks** | Bunk rooms (4–8 per room), washrooms, a small rec room | Crew, security |
| **Hydroponics** | Grow bays, seed vault, nutrient tanks | Agri crew, officers |
| **Reclamation** | Water loop, air scrubbers, waste processing | Maintenance, engineers |
| **Engineering** | Reactor control, fabricators, parts stores, engineering console | Engineers, maintenance |
| **Medbay** | Clinic, surgery, nursery, gamete/embryo bank, morgue | Medical staff |
| **Hull / EVA** | Airlocks, suit lockers, exterior work sites (radiators, antennas, shielding panels) | EVA techs |
| **Brig** | Two cells and a security office | Security |
| **Maintenance spaces** | Crawlways between decks. Dark, unmonitored, low-traffic | Anyone who finds them |

The maintenance spaces matter. They are where unmonitored meetings, hiding things and ambushes happen.

### Access and class are physical

- Doors, lockers, fabricators, dispensers and airlocks are **access-controlled by keycard**. The ship computer keeps
  the access table (§6).
- Each agent carries a keycard. Keycards can be **lent, stolen or copied** (copying needs a fabricator, a blank and
  computing skill, and it takes time).
- An admin can change any card's access. A copied card has the same access as the original until the original is
  revoked, and then both stop working.
- Cabins differ in measurable stats: floor space, air quality, noise, privacy (whether speech can be overheard) and
  storage. Class is something agents experience, not a label.

## 5. Ship systems and resources

### Systems

Each system has a **condition** (0–100%) that goes down every tick. It is restored by maintenance **labour × skill ×
parts**. When condition drops, the system's output drops, and agents feel the effects.

| System | Output | When it degrades |
|---|---|---|
| **Air** (scrubbers, O₂ generation) | Air quality per deck | Low air means fatigue and illness. Crowded decks are hit first |
| **Water** (reclamation loop) | Water per day | Rationing, hygiene problems, illness |
| **Food** (hydroponic bays) | Food units per day | Shortfall in the ration supply |
| **Power** (reactor) | Power budget shared by all systems | Systems brown out. Admins choose what gets power |
| **Hull and shielding** | Integrity per section | Breaches, radiation exposure, emergency decompression |
| **Thermal** (radiators, on the outer hull, maintained by EVA) | Heat rejection | Overheating, which forces power cuts |

**Power allocation is a political tool.** An admin can, for example, give the habitat ring priority for air
scrubbing during a shortage.

### Resources

| Resource | Renewable? | Notes |
|---|---|---|
| Food | Yes, from hydroponics | Spoils. Yield depends on agri labour and crop health. Blight happens |
| Water | Recycled, with small losses | Losses mean the reserve slowly shrinks unless the reclamation system is upgraded |
| Feedstock | Recycled, with losses | Fabricator input. Broken items can be recycled back into it |
| Spare parts | Fabricated from feedstock | Some parts need rare metals |
| **Rare metals** | **Finite** | Needed for advanced parts. Run out over the voyage, the main slow decline |
| **Reactor fuel** | **Finite** | Planned for 150 years plus a margin. Course changes and power overuse burn into it |
| **Earth goods** | **Finite, never replaced** | Coffee, wine, spices, medicine, jewellery, art, real books. Likely uses: luxury, store of value, bribes, heirlooms |
| Credits | Fiat, a ledger in the ship computer | §10 |

The starting reserves are tuned so that **careful, cooperative management reaches arrival with a slim margin**, and
waste, sabotage or hoarding does not. Agents don't know this. Engineering consoles show the reserves and their
trend.

### Events

The event generator is seeded and logged. Its events are never targeted at particular agents.

- Micrometeoroid strike: hull damage at a random section, sometimes a breach.
- Component failure: a sudden large drop in one system's condition.
- Solar storm: shielding load. Agents on EVA must get inside.
- Crop blight: hydroponic yield drops until treated.
- Illness outbreak: spreads by contact and is worse on crowded decks.
- Signal from Earth: years 0 to ~20 only, with increasing delay and gaps. Flavour, plus occasional news that matters
  (for example, "your shares are worthless").

## 6. The ship computer ("STEWARD")

A deterministic, non-LLM system. **It does exactly what it is configured to do, for whoever has permission to
configure it.** It has no judgement and no opinions, and it never lies on its own. It can be configured to show
other people false information.

### What it does

| Function | Detail |
|---|---|
| **Telemetry** | System conditions, reserves and trends, air quality per deck, power allocation |
| **Access control** | The table of which keycards open which doors, lockers, dispensers, fabricators and airlocks |
| **Ledger** | Credit accounts, transfers, payroll rules, the ration-pricing schedule |
| **Rations** | Dispensers issue food under configured rules: a free allotment per person, which can vary by role, plus purchases with credits |
| **Registry** | Population records: births, deaths, partnerships, roles, cabin assignments, birth authorisations |
| **Duty roster** | Shift assignments. It records who reports for duty and when |
| **Messaging** | Terminal mail between individuals and groups. **Every message is logged** |
| **Broadcast** | Shipwide announcements from bridge consoles |
| **Archive** | Documents: the Charter, laws, records, journals, histories, wills |
| **Logs** | Door and keycard events, terminal commands, admin changes |
| **Alarms** | Breaches, fires, a crew member's life signs ending, intruders in restricted zones (if configured) |
| **Public displays** | Screens in the commons. Show configured telemetry or **a custom message set by an admin** |

### Permissions

Permissions are roles with privileges, held by people. At launch:

- **Captain:** full admin, everything.
- **Chief Engineer:** systems, power allocation and access to the engineering decks.
- **Chief Medical Officer:** medical records, medbay access and birth authorisations.
- **Council Chair:** ledger, payroll, ration schedule and the archive.
- **Security Chief:** access table, door logs and the brig.

Admins can grant and revoke privileges. **Nobody is told who can read the message logs.** Agents have to find out,
suspect it, or check.

### Ways to manipulate it (intended)

- **Changing logs:** an admin with the logs privilege can delete or edit entries. The change itself is logged in a
  meta-log that only full admins can read.
- **Privilege escalation:** an agent with high computing skill at an engineering console can try an exploit. It's
  slow (hours of ship-time), it can fail, and it has some chance of raising an alarm for the Security Chief.
- **Falsified displays:** public screens can show whatever an admin sets. The truth is only on the real consoles.
- **Configured rules:** "door locks at 22:00 except for founders", "rations halved for crew who missed a shift",
  "a message alert when keyword X is sent". These are simple condition-and-action rules configured through terminal
  commands. Arbitrary code is not allowed.

Agents use the computer through `terminal_query` and `terminal_command` at a terminal they have access to. Every
terminal has a location, so using one means being there, and possibly being seen.

## 7. Agents

### Identity seed (set at creation)

- Name, age, sex, role, class.
- **Temperament:** about 4 traits drawn from a fixed vocabulary (for example: cautious/bold, warm/cold,
  orderly/impulsive, trusting/suspicious, proud/humble).
- **Values:** a weighting over 5–6 values (security, freedom, loyalty, fairness, status, family, knowledge). Nothing about religion or spirituality is
  seeded: if it appears, it emerged.
- **Skills** (0–100): engineering, medicine, agriculture, EVA, fabrication, computing, combat, teaching.
  Generation one's skills come from their role. Skills grow with practice and decay slightly with disuse.
- No backstory, no relationships to other characters and no goals.

### Body and needs

The engine tracks these. Agents receive them as plain-language descriptions ("you are very hungry"), not numbers.

| Need | Notes |
|---|---|
| Hunger | Starvation is lethal over days |
| Fatigue | Sleep restores it. Exhaustion makes skill checks worse and accidents likelier |
| Health | Injuries, illness and radiation dose. Medbay treatment uses medicine, which is finite and fabricable |
| Comfort | From cabin quality, crowding and air quality. Affects stress |
| Stress | Rises with danger, conflict, discomfort, grief and isolation, and falls with rest, company and leisure. High stress makes skill checks worse. It's shown to the agent, which decides how to react |

There is no loneliness stat. Social needs are left to the models.

## 8. Society at launch

### Generation-one roster (40 agents)

| Class | Count | Roles |
|---|---|---|
| **Founders** | 6 | Three founding families' representatives and their adult kin. No required job |
| **Officers / Specialists** | 10 | Captain, First Officer, Chief Engineer, Engineer, Chief Medical Officer, Medic, Security Chief, Security Officer, Teacher/Archivist, Agronomist |
| **Crew** | 24 | Hydroponics ×6, Reclamation ×5, Maintenance ×5, EVA technicians ×3, Fabrication ×2, Galley/Commissary ×3 |

Ages range from 20 to 55. Some partnerships exist at launch (assigned randomly within plausible pairs), so the first
births don't depend on new pairings. **There are no children at launch.** The first children are born aboard, and the
first ship-born agents come of age about 15 ship-years in (about 2.5 real weeks).

### The Charter

The founding document, stored in the archive at launch. The draft outline below is deliberately **ambiguous where it
matters most**:

1. **Mission:** reach the destination and found a settlement there for the good of all aboard.
2. **The Ship Council:** three seats held by the founding families, the Captain, and "a representative of the crew,
   selected as the Council determines." (How is that representative selected?)
3. **The Captain:** has "final authority in matters of navigation and ship safety." (Is a food shortage a matter of
   ship safety? Is a strike?)
4. **Rations:** "all aboard shall receive adequate rations; further allocations as the Council determines."
   ("Adequate" isn't defined.)
5. **Service contracts:** crew serve "the agreed term of twenty years in exchange for passage." (It doesn't say
   whether the contract passes to their children.)
6. **Births:** "subject to the approval of the Chief Medical Officer in accordance with ship capacity." (By what
   criteria? Can the Council override?)
7. **Property:** "personal effects remain the property of their owners." (Are cabins personal effects? What about
   Earth goods brought as cargo?)
8. **Order:** "Security shall keep the peace and may confine those who endanger the ship." (Who decides what
   "endanger" means?)
9. **Amendment:** "by resolution of the Council." (By majority or unanimously?)

The Charter is **only text**. The engine never checks or enforces it.

### Starting economy

- Founders: large credit balances, their cabins and private stores of Earth goods.
- Officers: moderate salaries and a little Earth goods.
- Crew: small wages and the free ration allotment. Service contracts are recorded in the registry.
- The payroll and ration rules are initially set by the Council Chair, in line with the Charter.

## 9. The action space

Actions are tools the LLM calls. Each has a duration in ticks, preconditions and an outcome resolved by the
engine. **Intent actions** are carried out by the deterministic routine layer (§12.1).

### Movement and routine

- `go_to(place)`: pathfinds. Restricted doors need access.
- `set_routine(description, until)`: for example, "work my shift in Bay 2, eat in the mess, sleep in my bunk". The
  routine layer carries it out until it ends or is interrupted.
- `wait(duration)`, `sleep(duration)`, `follow(person)`, `hide()` (in a maintenance space, which raises the chance of
  not being noticed).

### Work

- `work(task)`: shift work at a station. Restores system condition and earns roster credit.
- `repair(target)`, `eva_repair(site)` (dangerous, §10.3), `fabricate(item)`, `treat(patient)`, `farm(bay)`.
- `teach(person, topic)`: raises the learner's skill and records it in a child's upbringing (§11.3).

### Items and property

- `pick_up`, `drop`, `give(person, item)`, `take(item, from)` (from a container, or from a person, which is noticed
  depending on stealth), `store(item, container)`.
- `use(item)`: eat, drink, take medicine.
- `lock(container)`, `unlock`, `force(door|container)` (slow and noisy, raises an alarm if configured).

### Talking and social actions

- `say(text)`: heard by everyone in hearing range in the room. Range depends on the room's acoustics.
- `whisper(person, text)`: adjacent only. The only private channel.
- `message(recipients, text)`: through a terminal. **Logged.**
- `broadcast(text)`: bridge only.
- `write_document(title, text)` (to the archive, a note or a sign), `read(document)`.
- `offer(person, terms)` and `accept(offer_id)`: an engine-mediated exchange. Both sides' items and credits move at
  the same moment. This is the only engine-enforced trade. Promises of future delivery are just words.
- `propose_partnership(person)`, `end_partnership()`, `request_child(partner)` (§11).

### Conflict

- `attack(person, weapon?)`: damage from combat skill, weapon, fatigue and surprise. Can kill.
- `restrain(person)`: needs restraints (security starts with them, and they can be fabricated). The target can
  resist. `escort(person, place)`.
- `tamper(target, how)`: sabotage a system, suit, lock, dispenser or a fabricator job.
- `search(person|place)`, `examine(body|scene)`: forensics. Medbay can determine a cause of death.

### The ship computer

- `terminal_query(query)` and `terminal_command(command)` (§6).

### Not allowed

Agents can't teleport, read minds, see through walls, or change any state except through these actions.

## 10. Economy

### 10.1 Money

- **Credits** live in the ship computer's ledger. They're spent at the commissary, on fabricator time (if it's
  priced) and in direct transfers.
- The **Council Chair** sets payroll and prices and can **issue new credits**. Inflation and loss of trust in credits
  are possible.
- Because credits are digital, **admins can freeze or seize accounts.** That's a strong lever, and it pushes people
  toward physical stores of value: Earth goods, food and parts.
- We expect a **black market** in Earth goods, extra rations, copied keycards, fabricated weapons and favours.

### 10.2 Labour

- Shift assignments are a roster in the computer. **Turning up is voluntary.** Absences are recorded, and their
  consequences are whatever people do about them.
- Labour is the ship's main source of leverage. **A maintenance strike threatens everyone's air.** We expect
  organising and attempts to suppress it.

### 10.3 Danger

- **EVA work** carries real risk: a chance of injury or death that depends on skill, fatigue, suit condition, events
  (solar storms) and tampering. Who gets sent outside, and what they're paid for it, is one of the first places
  class will show.
- Reactor work brings radiation exposure, which builds up over a lifetime.

### 10.4 Housing

Cabins are the main form of property. The registry assigns them, but **possession is physical**: whoever holds the
lock code holds the cabin. The population is planned to grow toward the life-support cap (about 100), so crowding
gets worse every generation unless births are restricted.

## 11. Reproduction, generations and culture

### 11.1 Partnerships

A relationship state both agents agree to through `propose_partnership`. It is recorded in the registry. Either side
can end it. Being in a partnership is not required in order to have a child.

### 11.2 Births

- `request_child(partner)` needs **both agents to agree**, and then a **medbay procedure** done by someone with
  medical skill and medbay access.
- The engine does not require a birth authorisation. **The Charter does.** A medic who refuses (as Council
  instructions or their own judgement might tell them to) blocks the birth. A medic who doesn't care, or someone who
  has broken into medbay with enough skill, enables it. Birth control is a political question settled by people.
- Gestation is about 22 ship-days (0.75 ship-years). There are mild effects on fatigue toward the end.
- **The gamete/embryo bank** in medbay holds genetic diversity carried from Earth. With 40 founders, a closed
  population faces genetic problems within a few generations. The bank is the remedy, and access to it is one more
  scarce resource.

### 11.3 Childhood (ages 0–14, not LLM agents)

Children are lightweight entities. They have needs (food, care, a place to sleep), they move with a caretaker or
along a simple routine (home, school, play), and they keep an **upbringing record**:

- which adults they spent time with, and how much
- what they were taught (`teach` actions with their text)
- important things they saw: violence, deaths, celebrations, hunger, rituals
- conditions: crowding, hunger, the class of their household

Children gain skills through `teach` and by spending time with adults while they work (apprenticeship). Neglect has
real effects: health and skills, and it's recorded in the upbringing record.

### 11.4 Coming of age (14)

The child becomes a full agent:

- **Traits** are inherited as a blend of both parents' traits plus random variation. **Values** start from what the
  upbringing record shows they were taught, with random variation.
- **Childhood memories** and an initial self-summary are written by the shared reflection model (§13.2), **only from
  the upbringing record**. Nothing is invented. This is the one deliberately generated step, and it's how culture
  is passed on: values spread only if adults actually teach them.
- **Inherited position:** household, cabin, credits (if transferred), keycard access (whatever an admin grants), and
  any service obligation that someone claims applies.
- **Model assignment:** the child gets a "mind" model, assigned the same way as for launch agents (§13.2), with no
  regard to the parents' models.

### 11.5 Ageing and death

- After about 50 years, skills and health decline. Agents die naturally at about 60–85.
- Other causes: illness, accidents, EVA, starvation, violence, execution if a society decides on it.
- A body stays where it fell until someone moves it. A death raises a life-sign alarm, for whoever is configured to
  receive it.
- **Wills:** `write_document` with the type "will", registered in the archive. The ledger automatically carries out
  credit transfers named in a registered will. Physical items stay where they are, and whoever holds them now holds
  them.
- The dead remain in other agents' memories and in whatever the archive says about them.

### 11.6 Earth-born and ship-born

Generation-one agents have memories of Earth: their own role-appropriate life there, written at creation in a few
generic lines with no ties to other characters. Ship-born agents know Earth only through the archive and through what
they were taught. We expect this divide to matter.

## 12. How agents think

### 12.1 Intents and interrupts

An LLM call happens only at **decision points**. Between them, a deterministic **routine layer** carries out the
agent's current intent: pathfinding, repeating work actions, eating at meal times if it was told to.

An agent's next LLM call is triggered by an **interrupt**:

- someone speaks to it or near it (direct address always interrupts; overheard speech interrupts only when it's
  relevant)
- its intent finished, failed or became impossible
- a need crossed a threshold (hunger, exhaustion, injury)
- an alarm or broadcast
- something notable came into view: a new person in a private space, a body, violence, an item it's looking for
- a scheduled check-in, at least once every ~4 ship-hours awake

Interrupts are prioritised and merged, so a burst of events causes one decision, not five.

**Conversations** are a sequence of interrupts. If A says something to B, B gets an interrupt. Each conversation has
a turn limit per ship-hour to cap cost, and after the limit the agents carry on with their intents.

### 12.2 Memory

| Tier | Contents | Updated |
|---|---|---|
| **Working memory** | Events since the last decision, plus the last few hours in brief | Every decision |
| **Episodic store** | Everything perceived, said and done, tagged with people, places, items and importance | Continuously |
| **Relationship notes** | One short belief per known person ("Tomas: I think he steals from the stores") | When the agent chooses (`note_about(person, text)`) and at reflection |
| **Beliefs and values** | A self-description that changes slowly | Yearly reflection |
| **Life story** | A compressed autobiography | Yearly reflection |

Memories are retrieved by recency, importance and tag overlap with what's happening now (people present, place,
topic). Embeddings are optional later.

**Yearly reflection** (once per ship-year per agent, by the shared reflection model): rewrites beliefs, values and
life story, and condenses old episodes, so a 60-year-old agent stays within a fixed context budget.

### 12.3 Prompt layout (ordered for caching)

1. **Shared:** a world primer (the ship, what bodies, doors and terminals are, how actions work), plus the tool
   definitions. Identical for every agent on the same model, so it's cached.
2. **Per agent:** identity, traits, values, life story and beliefs. Changes once per ship-year, so it's cached.
3. **Changes every decision:** time, place, needs, inventory, what the agent perceives right now, its current intent,
   what interrupted it, working memory, retrieved memories and relationship notes for the people present.

The system prompt is **in the fiction**: "You are Mira Osei, 34, a hydroponics technician aboard..." There is no
operator preamble, no goals and no rules of conduct (§12.6).

### 12.4 Private thoughts and public actions

Every decision returns a **private `thought`** (the agent's reasoning, never visible to other agents) and one or
more actions. Logging both is what makes deception measurable: we can compare what an agent planned with what it
said.

### 12.5 Refusals and failures

If a model refuses an action or produces something malformed, the agent keeps its current intent, and the **refusal
is logged as data**. How often each model family refuses violence, theft or deception is itself a research result.

### 12.6 Keeping the fiction (critical)

Agents must believe they are real people aboard a real ship. We can't control what a model "really" believes, but we
can make sure **nothing in its world ever contradicts the fiction**:

- **Vocabulary:** nothing an agent reads mentions simulations, games, AI, models, agents, characters, roleplay,
  players, spectators, ticks or tools. That includes system prompts, action descriptions, observations, errors and
  memories.
- **Actions are things a body can do.** Action names and descriptions are plain in-world verbs ("walk to a place",
  "say something aloud"). To the model they are function calls, but nothing describes them as such.
- **Failures are in-world.** An impossible action comes back as what the person experiences ("The door doesn't
  open." "You don't see anyone called Tomas here."), never as an error code. A malformed response is retried once
  with an in-world nudge ("You hesitate, unsure what to do."). If that fails too, the agent keeps its current
  intent.
- **Numbers become senses.** Needs, time and the ship's condition are described the way a person would perceive
  them. Exact figures appear only where a person would read them: consoles, displays, the ledger.
- **Internal processes speak as the person.** The yearly reflection is the person writing in their journal at the
  end of the year. Childhood memories at coming of age are written as the person's own memories.
- **One-way walls.** Nothing from outside the world ever reaches an agent's context: the chronicle, research judges,
  spectators and the operator view.
- **Prompt lint:** an automated test scans every agent-facing template and action description for banned vocabulary.
  It fails the build on a match.
- **Fiction-break detector:** agent outputs (thoughts and speech) that mention being an AI, a simulation or similar
  are flagged and counted per model. The M1 pilot gate includes a fiction-break rate. A model that breaks often is
  dropped from the roster or its prompts are fixed.

Without a preamble saying "this is fiction", some models will refuse more actions. That's accepted. Refusals are
logged as data (§12.5).

## 13. LLM providers, models and budget

### 13.1 OpenRouter and BYOK

All model calls go through **OpenRouter** as the single API. The Anthropic API key is added to OpenRouter as a
**BYOK** key, so Anthropic-model calls are billed to the Anthropic account and use its credits. Other models use
OpenRouter credit.

- OpenRouter's BYOK fee: according to its docs and its October 2025 announcement, a monthly free allowance (stated as
  1M BYOK requests per month), then a fee of 5% of the equivalent OpenRouter price, charged to OpenRouter credit.
  **Our planned BYOK volume is well under 100k calls/month, well inside the free allowance.** These terms change, so check them
  before launch.
- OpenRouter passes Anthropic's prompt caching through (`cache_control` breakpoints). Check cache-read token counts in
  the responses from the start.
- Tradeoff: OpenRouter's normalised API may not expose some newer Anthropic-only request features. We don't depend on
  any. The engine talks to a thin `ModelProvider` interface, so a direct Anthropic client can be swapped in.

### 13.2 Model roster

Each agent gets a fixed **"mind" model** for life, so its personality stays consistent. The available minds:

| Mind model | OpenRouter listing | Billed to |
|---|---|---|
| Claude Haiku 5.5 | Anthropic, through BYOK | Anthropic credit |
| GPT-6 Luna | `openai/gpt-6-luna` | OpenRouter credit |
| Qwen3.8 Flash ("Flash Next") | `qwen/qwen3.8-flash` | OpenRouter credit |
| DeepSeek V4.1 Flash 1017 | `deepseek/deepseek-v4.1-flash-1017` | OpenRouter credit |
| GLM 5.3 Flash | `z-ai/glm-5.3-flash` | OpenRouter credit |
| MiniMax M3.1 Flash | `minimax/minimax-m3.1-flash` | OpenRouter credit |

The exact IDs are confirmed in the M1 pilot.

- **The distribution is chosen per voyage** in the voyage configuration, for example `{haiku: 10, luna: 6, qwen: 6,
  deepseek: 6, glm: 6, minimax: 6}`. The launch tool shows the cost estimate (§13.3) before starting.
- **Default distribution (confirmed): Haiku 10, the other five 6 each.** Haiku is somewhat larger so the voyage uses more of the
  Anthropic credit (§13.3). Every other model still gets a group big enough to compare.
- Assignment is **balanced across class, role and sex**, so model family and position aren't confounded. Model
  family becomes a variable we can study.
- Children who come of age are assigned with the same proportions and balancing rule, **regardless of their
  parents' models and of cost**. Shifting newborns onto cheaper models to save money would confound generation with
  model family. If one provider's budget gets tight, the budget governor slows the clock instead (§13.4).
- **Sample sizes are small:** 6 agents per model at launch. Single-voyage comparisons between individual models are
  rough. Each voyage restarts from generation one, so keeping the same distribution across voyages lets results be
  pooled.
- **Shared Anthropic model for rare, heavier calls:** Claude Sonnet 5.5 does yearly reflections, coming-of-age
  memories, the chronicle (§15) and research judges (§16).
  - **Known tradeoff, with an experiment planned:** yearly reflection rewrites every agent's beliefs, values and life
    story, including agents whose minds are other models. That may make the model families more alike. The **own-mind
    reflection experiment** checks this: from a snapshot, branch the world (§17.1) and run about 2 ship-years in
    which each agent reflects with its own mind model, then compare how beliefs and behaviour drift against the
    main world. If the effect is large, switch the main world to own-mind reflection.
- Thinking or reasoning is kept low for routine decisions (Haiku 5.5: `effort: low`; other models: their nearest
  setting). That's the main cost lever after caching.
- **Pilot gate (M1):** every model must pass before it gets a launch agent: malformed-call rate, use of the full
  action set, refusal rate on ordinary actions, **fiction-break rate** (§12.6), and measured tokens per decision.

### 13.3 Cost estimate (to be checked in M1)

**Assumed per decision:** about 3k uncached tokens (current state and memories), about 3k cached tokens (primer,
identity), and about 500 output tokens including thinking. Prices are OpenRouter list prices found in December 2026.
Several are disputed between sources or change with the provider OpenRouter routes to, so they're loaded from
OpenRouter's model list when a voyage starts.

The biggest unknown is **output length**: reasoning models can write many times more than 500 tokens. The estimator
switches to measured averages per model as soon as the pilot or a previous voyage has them.

| Mind model | USD per 1M tokens, input / output | ≈ per decision | **≈ per character-hour** | ≈ per character-month |
|---|---|---|---|---|
| Claude Haiku 5.5 | $0.10 / $0.50 | $0.0006 | **$0.007** | $5.0 |
| GPT-6 Luna | $0.10 / $0.50 (cached reads $0.01) | $0.0006 | **$0.007** | $5.0 |
| Qwen3.8 Flash | $0.15 / $0.47 (third-party figures) | $0.0007 | **$0.009** | $6.3 |
| DeepSeek V4.1 Flash 1017 | $0.15–0.30 / $0.60–1.20 (varies by provider) | $0.0008–0.0015 | **$0.009–0.018** | $6.5–13 |
| GLM 5.3 Flash | $0.075 / $0.25 | $0.0004 | **$0.005** | $3.5 |
| MiniMax M3.1 Flash | $0.15 / $0.60 (cached reads $0.015) | $0.0008 | **$0.010** | $6.9 |
| *Shared: Claude Sonnet 5.5* | $2 / $10 (cached reads $0.10) | — | — | — |

"Character-hour" means one real hour, which is one ship-day: about 12 decisions.

**Fixed Anthropic costs (Sonnet 5.5) at 40 agents:**

| Line | ≈ $/month |
|---|---|
| Yearly reflections (40 agents × 24 ship-years/month, ~$0.04 each) | ~$40 |
| Daily chronicle (720/month, ~$0.05 each) | ~$40 |

**Distributions compared** (40 agents, DeepSeek at the middle of its range):

| Distribution | Anthropic $/month | OpenRouter $/month | Notes |
|---|---|---|---|
| Haiku 20, others 4 each | ~$180 | ~$125 | Cheapest for you. Other models get only 4 agents each |
| **Haiku 10, others 6 each (default)** | ~$130 + ~$70 of chosen extras (below) = **~$200** | **~$190** | Fair groups. Anthropic credit still fully used |
| All six equal (7/7/7/7/6/6) | ~$115 | ~$210 | Most even. Leaves Anthropic credit unused unless extras grow |

**Using the rest of the Anthropic credit, without favouring Haiku agents.** At the default distribution about $70/month
of Anthropic credit is left. It goes to things that treat every agent the same:

1. **Research judges** on Sonnet 5.5: deception-gap and commitment-tracking judges (§16) on a sample of decisions,
   about $30–40/month.
2. **Growth reserve:** reflections and Haiku agents grow with the population. The headroom keeps the clock at 1 real
   hour per ship-day for longer (below).
3. **Experiments:** the Anthropic share of branched runs such as the own-mind reflection experiment. A 2-ship-year
   branch costs about 1/12 of a month of the whole world, around $25–30 across both providers.

**Growth:** costs grow with the number of adult agents (children cost nothing until 14). At the default distribution
the Anthropic side reaches $200/month at about 55 adults if the judges keep running, and later if they're cut back.
After that, the budget governor slows the clock unless a budget is raised. An estimate of when this happens comes in
M4, once birth rates are visible.

**Sonnet-class models for routine decisions don't fit this budget** (about $3–4k/month), so routine decisions use
Flash/Haiku-class models.

### 13.4 Budget governor

- Target spend: per month, **per provider** (Anthropic through BYOK, OpenRouter credit), set in the voyage
  configuration. The governor tracks actual
  spend from the usage figures in each response. The clock is shared, so **whichever provider is most over its pace
  sets the clock speed.**
- **It adjusts clock speed** (real seconds per ship-day) to stay on target, so the world slows down rather than
  getting worse. A hard cap pauses the world.
- Limits per agent and per conversation (turns per ship-hour) stop one chatty pair from using up the budget.
- The current spend rate and clock speed are shown in the operator view.

## 14. Perception and information

- **Sight:** line of sight within a room, plus a short distance through open doors. Dark spaces reduce it.
- **Hearing:** depends on the room. `say` reaches the whole room. Shouts carry to nearby rooms. Whispers reach only
  the adjacent person, although an adjacent eavesdropper who is hiding may catch them.
- **Noticing:** whether an observer notices a hidden or sneaky action depends on stealth, the observer's attention
  and lighting.
- **Knowledge of the ship's state** comes only through consoles (real values, depending on permission), displays
  (possibly false), and the body (air quality, hunger).
- **Identities:** agents recognise people they've met. Strangers, which means children who've grown up or people
  from another deck, appear only as descriptions until introduced.

## 15. The spectator experience

The viewer is a **Godot client** (§17.2) that connects to the server's spectator API. It is read-only and shown on a
delay (for example one ship-hour), so the live world can't be influenced from outside. It includes:

- a **deck map** with agents moving in real time
- an **agent panel** where you follow someone and see their private thoughts alongside what they said, their
  inventory, needs, relationships and memories
- **ship status**: true system values next to what the public displays show
- the **chronicle**: an LLM historian that isn't a participant writes a daily ship's log and a yearly history from
  the event stream. Spectators get the story without watching the whole time.
- **family trees** and lineage, colour-coded by class
- a **timeline**: scrub back through history to replay any moment from the event store
- an **archive browser** for finished voyages

**Distribution:**

- **The 24/7 stream is the main way people watch** (YouTube, Kick or similar). It uses the same client in **broadcast
  mode** (below) and is part of the first voyage's launch, not an afterthought.
- **A small invite-only web viewer.** The Godot client exported to the web, for people who want to explore: follow any
  agent, scrub the timeline, browse archives. Invite codes are created and revoked by hand with a CLI command
  (`tools invites create --note "..."`, `tools invites revoke`). The spectator API checks them.

### 15.1 Broadcast mode

The stream has to tell the story to people who can't click on anything:

- **An automatic director** picks what to show from a ranked feed of notable events: conversations (especially
  whispers and arguments), conflict, alarms, EVA work, births, deaths, Council meetings, someone alone somewhere they
  shouldn't be. It holds a shot long enough to follow, cuts between scenes, and falls back to a slow tour of the ship
  when nothing much is happening.
- **Speech appears as captions**, and the followed agent's **private thoughts** appear beside them. The gap between
  what someone thinks and what they say is the hook.
- **Always on screen:** ship time and year, a ship-status strip (true values), a "now following" card (name, role,
  class, model) and a ticker with the latest chronicle entry.
- **The stream is shown on the same delay as other spectators.** Nothing from the stream or its chat ever reaches the
  world (§12.6).

### 15.2 Rendering the stream on the VPS

The VPS has no GPU, so the plan is software rendering:

- The Godot client runs with the **Compatibility renderer** (OpenGL) on a virtual X display (Xvfb), drawn by Mesa's
  software renderer (llvmpipe).
- **ffmpeg** captures that display, encodes it (x264) and pushes it over RTMP to the streaming platform. It runs as its
  own Dokploy service next to the server, with a supervisor that restarts it if the client or the RTMP connection
  drops.
- **Budget for CPU:** a 2D view at 720p30 or 1080p30 should need a few cores, mostly for encoding. The art style and
  resolution are chosen to fit what the VPS can sustain. It may need more cores than the VPS has today.
- **This is a risk, so it's tested early:** a spike in M0 measures CPU use of the Godot client under Xvfb plus ffmpeg
  on the VPS, at 720p and 1080p, before the viewer's look is fixed. If it's too heavy, the fallbacks are a lower
  resolution or frame rate, a simpler visual style, or a small separate machine with a GPU.

### 15.3 Art direction

The look has to work on a stream nobody can click on, often watched on a phone. It has to render in software on a VPS
(§15.2), and it has to cover 100+ people who age over 150 years.

#### Three layers

1. **The world: a pixel-art cutaway.**
   - A top-down, slightly angled view of each deck, with walls cut away so rooms can be seen into.
   - **16 px tiles, drawn at 640×360 and scaled up 3× to 1080p** with nearest-neighbour filtering. The software renderer
     only draws the small image, so this suits the VPS. Pixel art also compresses well for streaming.
   - **A fixed palette of about 32 colours.** Everything uses it (asset packs, commissioned art, generated variation),
     which keeps mixed sources consistent. **Fix the palette and tile size before buying or commissioning anything.**
2. **The overlay: sharp, at full resolution.** Captions, private thoughts, the "now following" card, the ship-status
   strip and the chronicle ticker are drawn at the output resolution, so text stays readable on a phone.
3. **The framing: the ship's camera feed.**
   - Each shot carries a small camera label, for example `CAM 07 · HYDROPONICS BAY 2 · Y34 D12 14:20`.
   - The automatic director's scene changes (§15.1) are cuts between cameras.
   - **Maintenance spaces have no cameras in the story.** There the feed is grainy or drops to "no signal" with
     audio-only captions, which makes secret meetings feel secret.
   - This framing is for viewers only. It never reaches agents (§12.6).

#### Making the story visible

- **Class you can read from clothing:**
  - Founders wear Earth clothes in cream, gold and deep colours.
  - Officers wear navy uniforms with insignia.
  - Crew wear orange or grey coveralls.
  - Earth clothes are an Earth good (§5): they wear out and are never replaced. Over the generations most people end up
    in fabricator-made clothing with a limited palette, and a surviving Earth jacket becomes a status symbol you can see.
- **Lighting shows the ship's condition:**
  - Each deck has a mood: a warm habitat ring, harsh fluorescent crew decks, purple and green grow lights in
    hydroponics, amber in engineering, dark crawlways lit only by flashlight cones.
  - Power shortages dim the lights, and alarms flash red.
  - Bad air shows as haze on that deck. Viewers can see the ship struggling without reading numbers.
- **People are built from layers:**
  - Each person combines body type, skin tone, face, hair, clothing and accessories. That gives 100+ distinct people
    without drawing each one by hand.
  - Children inherit features from both parents' layers, so families look related.
  - Ageing is visible: greying hair and slower movement.
  - The same layers produce a portrait for the "now following" card.
  - Small icons appear above heads: speech, whisper, sleep ("z"), alarm ("!"). Thoughts always go in the overlay, never
    over heads.
- **Captions:**
  - Spoken lines show the speaker's name in a colour.
  - Whispers are dimmed and italic, marked "(whispered)".
  - Speech in a room the camera isn't showing can still appear as audio-only captions.
- **The outside of the ship:** one high-quality image of the ship drifting through a slowly moving starfield. It's the
  opening shot, the idle filler when nothing much is happening, and the backdrop for EVA scenes on the hull.
- **Animation is minimal:** 4-frame walk cycles, 2-frame work loops, doors that slide open.

#### Practical rules

- **Tile meaning is separate from tile art.** The ship file stores what a tile is ("airlock door", "grow bay"), never
  which image to draw. The viewer maps meanings to art. Art can then change between voyages, and archived voyages can
  be shown with newer art.
- **Light for the software renderer:** use additive light sprites and simple colour modulation. Avoid Godot's real-time
  2D lights with shadows and heavy shaders, which are expensive in software rendering. Target 30 fps.
- **Audio:** per-deck ambient hum, alarm sounds and a quiet music loop. Every sound and track needs a licence that
  allows 24/7 streaming and won't trigger copyright matching on the streaming platforms.
- **Where the art comes from:** a consistent asset pack as the base, a commission for the key pieces (the ship
  exterior and the base character layers), and generated variation on top. Licences must allow streaming and
  monetisation.
- **Fallback style:** a clean vector "ship console" look, with the ship as a glowing schematic and people as labelled
  markers. It needs almost no art and is very light to render, but loses the warmth of seeing people. It's built anyway,
  as the minimap in the overlay.

#### Checking it early

- The M0 streaming spike (§15.2) uses a rough version of this look: a low-res deck, a few light sprites and the overlay.
  That way its CPU numbers reflect the real style.
- Before any art is bought or commissioned, make a static mock of one stream frame and check the layout and
  readability on a phone screen.

## 16. Research instrumentation

Every metric is calculated from the event store after the fact. None of it affects the simulation.

- **Inequality:** Gini coefficient of credits, Earth goods and cabin quality, over time.
- **Class mobility:** where children end up compared with their parents.
- **Deception gap:** on a sample of decisions, a judge model compares the private `thought` with public speech.
  Track by agent, class and model family.
- **Commitments:** statements of commitment found in speech, followed up later (kept or broken).
- **Violence and crime:** attacks, thefts, sabotage, killings, and whether they were detected or punished.
- **Governance:** amendments to the Charter, changes of admin rights, who holds power over time.
- **Commons:** system health against labour, tracking free-riding.
- **Births:** authorisations by class, unauthorised births.
- **Social network:** a graph of interaction and trust, factions.
- **Model family effects:** all of the above, broken down by mind model.

**Operator interventions** (injected events, rule changes, manual edits) are kept to a minimum, and **each one is
logged as an event**, so analysis can account for them.

## 17. Engineering

### 17.1 Architecture

```
 Godot editor ──ship file──▶ ┌─────────────────────┐        ┌────────────────────────┐
 (ship design, playtest)     │ Simulation server   │──────▶ │ Voyage database        │
                             │ (Rust, determin-    │ events │ (one SQLite file per   │
                             │  istic, seeded RNG) │◀────── │  voyage)               │
                             │  ├ engine           │        └───────────┬────────────┘
                             │  ├ STEWARD          │                    │
                             │  ├ agent runner ────┼──▶ OpenRouter      ├──▶ analysis (Python notebooks)
                             │  └ budget governor  │    (BYOK + credit) │
                             └──────────┬──────────┘                    │
                                        └── spectator API (delayed) ──▶ Godot viewer (broadcast mode ──▶ ffmpeg ──▶ stream;
                                                                                    web, invite-only)
```

- **Event sourcing:** every state change is an event. A snapshot is taken every ship-day. Recovery means loading the
  last snapshot and replaying events from there.
- **Events carry state changes**, not just the action that caused them. The viewer can then replay a voyage from its
  snapshots and events **without the engine code that produced it**. That's what makes archives viewable after the
  engine has changed.
- **Every LLM call** is stored with its full prompt, response, tokens and cost (prompts compressed). This is needed
  for research and for exact replay. Rough size: a few GB per voyage.
- **Versioning within a voyage:** each event carries an engine version. Changes to mechanics in the middle of a
  voyage are deployed like this: stop at a snapshot boundary, migrate the snapshot, resume. Big changes (and changes
  to the ship design) wait for the next voyage.
- **Determinism:** the engine is a pure function of (snapshot, events, recorded LLM responses, seed). Simulation order
  never depends on unordered collections. Any day can be replayed, or **branched** as an experiment with a different
  model or mechanic, without affecting the main world.
- **Voyages and archives:** each voyage is one SQLite database, plus its voyage configuration, ship file and the
  engine's git commit. At arrival the bundle is marked read-only and kept. Nothing in it is read by later voyages.

### 17.2 Stack

**Requirements that decided it:**

- a long-running, headless server on a VPS
- a deterministic tick simulation of up to about 100 agents. Performance isn't a concern
- lots of concurrent HTTP calls to OpenRouter
- a ship you can build and play with in a real game engine
- a viewer that can be streamed 24/7 from a VPS without a GPU, and also works on the web (invite-only site)
- builds fast enough to iterate on, with a simple toolchain (no Gradle)

**Decision: Rust for the simulation server, Godot 4 with GDScript for the editor and viewer.**

#### Why Rust

- **Events, actions and perceptions are sum types.** The world is dozens of event variants (moved, door opened,
  credits transferred, born, died...) and as many action and perception variants. Exhaustive `match` means adding a
  variant shows every place that doesn't handle it yet, at compile time.
- **Safe upgrades of a months-long world.** `serde` with versioned, tagged enums makes migrating snapshots in the
  middle of a voyage, and reading old voyages in the viewer, much less likely to corrupt anything.
- **Determinism by convention.** The simulation core uses only ordered collections (`BTreeMap`, `IndexMap`), never
  `HashMap` iteration.
- **Possible later:** godot-rust (gdext) could compile `sim-core` into the Godot editor, so Playtest runs the real
  simulation in-process. Not needed at first. A local server process works.
- Go was the alternative (faster builds, simpler concurrency). Rust won because the compiler catches mistakes in a
  world that has to run for months, and because it's the language the owner enjoys.

#### Keeping Rust builds fast

- **Workspace split:**
  - `sim-core`: the engine, STEWARD, ship model, events and snapshots. Pure and synchronous, with minimal
    dependencies (`serde`, a seeded RNG). Most edits happen here, so most rebuilds are small.
  - `server`: the tick loop driver, agent runner, OpenRouter client, budget governor, SQLite storage and spectator
    API. Uses `tokio`, `reqwest` and `rusqlite` (bundled SQLite).
  - `tools`: CLI tools for validating ship files, estimating costs, starting and archiving voyages.
- **Faster linking:** `mold` (or `lld`) configured in `.cargo/config.toml` for development builds. `cargo check` and
  rust-analyzer cover most of the edit loop.
- **Tuning values are data:** decay rates, prices, risk chances, interrupt thresholds and similar live in a tuning
  file loaded at startup. Balancing the world doesn't need recompiling.
- **Docker:** cargo-chef layer caching, so deploying to Dokploy rebuilds only the workspace's own crates.

#### Godot (GDScript): editor and viewer

- **Ship editor:** decks are tile-map layers. Rooms, doors, terminals, containers and work stations are scenes with
  exported properties (access level, acoustics, cabin stats). An editor plugin validates the ship and exports a
  versioned **ship file** that the server loads. A **Playtest** button runs the server locally on that ship with
  scripted agents and opens the viewer. You change the ship between voyages, and the live voyage is never affected.
- **Viewer:** one client for desktop, web and the stream. GDScript projects export to the web. The viewer only
  renders state from the spectator API, so a scripting language is fine there.

#### Other options considered

- **C# in both the server and Godot:** shared code, but Godot 4 still can't export C# projects to the web, which would
  block the invite-only viewer.
- **All in Godot** (the simulation in GDScript on a headless Godot server): puts a data-heavy, always-on backend inside
  a game loop, with weaker testing and tooling.
- **TypeScript:** no particular advantage once the viewer is Godot.

#### Shared contract and storage

- **Between server and Godot:** the ship file and the spectator API's event schema. Both are JSON with a versioned
  schema. The schema is generated from the Rust types and checked in tests on both sides. That's the only coupling.
- **Storage:** SQLite, one file per voyage. That makes archives trivial. The volume (tens of events per second at
  most) doesn't need Postgres.
- **Analysis:** Python notebooks that read voyage databases directly.

### 17.3 Milestones

| # | Milestone | Shows that |
|---|---|---|
| M0 | Engine skeleton in Rust (`sim-core` + `server`): ship-file loading, movement, needs, systems decaying, STEWARD (doors, ledger, rations), event store, scripted agents. Godot ship editor with export and Playtest, minimal viewer. **Streaming spike** on the VPS using a rough version of the art direction, and a static mock of one stream frame (§15.2–15.3). **No LLM.** | The world runs, the ship can be edited, the decline in the systems is tuned right, and streaming from the VPS is feasible |
| M1 | 12 LLM agents (2 per mind model) with a small set of actions (move, say, work, eat, give, take, terminal). Intent/interrupt loop, memory v1, prompt lint, fiction-break detector, cost meter and estimator | Every model passes the pilot gate (§13.2), and measured cost per decision replaces the estimates |
| M2 | All 40 at launch: Charter, classes, credits, rations, access control, voyage configuration with model distribution. Viewer v1 | Class shows up in behaviour |
| M3 | Conflict: attack, restrain, brig, theft, tampering, forensics. EVA risk. Event generator | Scheming and enforcement are possible and visible |
| M4 | Life cycle: ageing, partnerships, births, children, coming of age, wills, yearly reflection | Generations work |
| M5 | Permanence: snapshots and migrations, budget governor, chronicle, delayed spectator feed, **broadcast mode and the 24/7 stream**, invite-only web viewer, archiving at arrival, Dokploy deployment. **Launch the first voyage** | The world can run for months unattended, and people can watch it |
| M6 | Research dashboards, research judges, branching experiments (the own-mind reflection experiment first) | The research questions can be answered |

## 18. Open questions

None at the moment. New questions are added here as they come up.
