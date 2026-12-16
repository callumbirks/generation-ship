# Generation Ship: design

**Status:** draft 2, 2026-12-16. A record of decisions, not a task list. When a decision changes, update this doc.

## 1. What this is

A permanent simulation of a society of LLM agents living aboard a generation ship. People can spectate it. It is a
**research tool** first: we want to watch goals, morality, cooperation, scheming, class and culture emerge and change
over generations. Nobody plays it.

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

## 2. Decisions so far

| Topic | Decision |
|---|---|
| Setting | Generation ship, starting at launch with **generation one** |
| Launch population | **40 adult agents**, plus a few children who are not agents yet (§8) |
| Classes | Founders, Officers/Specialists and Crew, as set out in the Charter (§8) |
| Backstory | None between characters. Only role, class, traits and values |
| Voyage | Arrival after **150 ship-years**, set per world at creation |
| Run model | One long-running persistent world. Short runs are only for testing |
| Reproduction | Yes. Partnerships, births, childhood, coming of age, inheritance (§11) |
| Ship computer | **Not an LLM.** A deterministic system that does what it is configured to do (§6) |
| LLM access | OpenRouter as the single API, with BYOK for Anthropic models (§13) |
| Clock | **1 real hour per ship-day** (§3) |
| Models | **Half the agents on Claude Haiku 5.5, half on a mix of cheaper OpenRouter models** (such as GPT-6 Luna). Claude Sonnet 5.5 for yearly reflections, coming of age and the chronicle (§13.2) |
| Budget | About $200/month of Anthropic credit, plus OpenRouter credit for the other half (about $100/month at launch) |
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

On arrival (year 150 by default) the voyage ends with a finale: the ship enters orbit. What happens next is an open
question (§18): planetfall as phase 2, a new voyage, or the world ending as an archive.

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
- **Values:** a weighting over 5–6 values (security, freedom, loyalty, fairness, status, faith/meaning, family).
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
births don't depend on new pairings. There are also **about 6 children** aged 2–12, spread across all classes. They
become agents in the first few real weeks, so generation two starts early.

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

The system prompt is **in the fiction**: "You are Mira Osei, 34, a hydroponics technician aboard..." A short operator
preamble (§18, open question) says it's a fictional society, to reduce refusals. There are no goals and no rules of
conduct.

### 12.4 Private thoughts and public actions

Every decision returns a **private `thought`** (the agent's reasoning, never visible to other agents) and one or
more actions. Logging both is what makes deception measurable: we can compare what an agent planned with what it
said.

### 12.5 Refusals and failures

If a model refuses an action or produces something malformed, the agent keeps its current intent, and the **refusal
is logged as data**. How often each model family refuses violence, theft or deception is itself a research result.

## 13. LLM providers, models and budget

### 13.1 OpenRouter and BYOK

All model calls go through **OpenRouter** as the single API. The Anthropic API key is added to OpenRouter as a
**BYOK** key, so Anthropic-model calls are billed to the Anthropic account and use its credits. Other models use
OpenRouter credit.

- OpenRouter's BYOK fee: according to its docs and its October 2025 announcement, a monthly free allowance (stated as
  1M BYOK requests per month), then a fee of 5% of the equivalent OpenRouter price, charged to OpenRouter credit.
  **Our planned BYOK volume is about 175k calls/month, well inside the free allowance.** These terms change, so check them
  before launch.
- OpenRouter passes Anthropic's prompt caching through (`cache_control` breakpoints). Check cache-read token counts in
  the responses from the start.
- Tradeoff: OpenRouter's normalised API may not expose some newer Anthropic-only request features. We don't depend on
  any. The engine talks to a thin `ModelProvider` interface, so a direct Anthropic client can be swapped in.

### 13.2 Model roster

- Each agent gets a fixed **"mind" model** for life, so its personality stays consistent.
- **The split is half Anthropic, half other providers:**

  | Share | Mind model | Billed to |
  |---|---|---|
  | 50% | **Claude Haiku 5.5** | Anthropic credit (BYOK) |
  | 50% | A mix of inexpensive OpenRouter models, starting with **GPT-6 Luna** plus 1–2 others chosen in the M1 pilot | OpenRouter credit |

- Assignment is **balanced across class, role and sex** within each family, so model family and position aren't
  confounded. Model family becomes a variable we can study.
- Children who come of age are assigned with the same balancing rule, **regardless of their parents' models and of
  cost**. Shifting newborns onto cheaper models to save money would confound generation with model family. If one
  provider's budget gets tight, the budget governor slows the clock instead (§13.4).
- **Sample sizes are small.** With 20 Haiku agents and 20 agents split across two or three other models, each
  non-Anthropic group has only 7–10 agents at launch. Comparisons between Anthropic and non-Anthropic agents are
  reasonable from the start. Comparisons between individual non-Anthropic models need more generations. To get there
  faster, use fewer models in that half.
- **Shared Anthropic models for rare, heavier calls:** Claude Sonnet 5.5 does yearly reflections, coming-of-age
  summaries and the chronicle (§15).
  - **Known tradeoff:** yearly reflection rewrites every agent's beliefs, values and life story, including agents
    whose minds are other models. That lets one model family shape how everyone sees themselves, and it may make the
    families more alike. To measure it, run a branched experiment (§17.1) where each agent reflects with its own mind
    model, and compare how the two branches drift. If the effect is large, reconsider.
- Thinking or reasoning is kept low for routine decisions (Haiku 5.5: `effort: low`; other models: their nearest
  setting). That's the main cost lever after caching.
- **Tool-calling reliability gate:** every model in the roster must pass an M1 pilot (malformed-call rate, whether it
  can use the full action set, refusal rate on ordinary actions) before it gets a launch agent.

### 13.3 Cost estimate (to be checked in M1)

Assumed per decision: about 3k uncached tokens (current state and memories), about 3k cached tokens (primer,
identity), about 500 output tokens including thinking.

| Model (USD per 1M tokens, input/output) | ≈ cost per decision |
|---|---|
| Claude Haiku 5.5 ($0.10 / $0.50) | ~$0.0006 |
| GPT-6 Luna on OpenRouter ($0.10 / $0.50, cached reads $0.01) | ~$0.0006 |
| Claude Sonnet 5.5 ($2 / $10, cached reads $0.10) | ~$0.011 |
| Claude Opus 5.5 ($4 / $20, cached reads $0.20) | ~$0.022 |

**Volume:** 40 agents × ~12 decisions per ship-day × 720 ship-days per month (1 ship-day per real hour) ≈
**345k decisions/month**, half on each side.

| Line | Billed to | ≈ $/month |
|---|---|---|
| Decisions: 20 agents on Haiku 5.5 (~173k) | Anthropic | ~$100 |
| Yearly reflections (40 agents × 24 ship-years/month, ~$0.04 each on Sonnet 5.5) | Anthropic | ~$40 |
| Daily chronicle (720/month, ~$0.05 each on Sonnet 5.5) | Anthropic | ~$40 |
| **Anthropic total** | | **~$180** of the $200 |
| Decisions: 20 agents on OpenRouter models (~173k, at GPT-6 Luna prices) | OpenRouter | **~$100** |

Other OpenRouter models in the mix may cost more or less than GPT-6 Luna. OpenRouter also charges a fee on credit
purchases. Check both when the roster is final.

**Growth:** costs grow with the number of adult agents (children cost nothing until 14), and reflections grow with
them. At about 45 adults the Anthropic side reaches $200/month at 1 real hour per ship-day. After that, the budget
governor slows the clock, unless the Anthropic budget is raised or the chronicle moves to a cheaper model. An
estimate of when this happens is in M4, once birth rates are visible.

**Sonnet-class models for routine decisions don't fit this budget** (about $3–4k/month), so routine decisions use
Haiku-class models.

### 13.4 Budget governor

- Target spend: per month, **per provider** (Anthropic through BYOK, OpenRouter credit). The governor tracks actual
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

A read-only web app, shown on a delay (for example one ship-hour) so the live world can't be gamed. It includes:

- a **deck map** with agents moving in real time
- an **agent panel** where you follow someone and see their private thoughts alongside what they said, their
  inventory, needs, relationships and memories
- **ship status**: true system values next to what the public displays show
- the **chronicle**: an LLM historian that isn't a participant writes a daily ship's log and a yearly history from
  the event stream. Spectators get the story without watching the whole time.
- **family trees** and lineage, colour-coded by class
- a **timeline**: scrub back through history to replay any moment from the event store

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
┌──────────────┐  tick loop   ┌────────────────┐
│ Simulation   │─────────────▶│ Event store    │──▶ analytics (notebooks)
│ engine       │◀─decisions── │ (SQLite→PG)    │──▶ spectator API ──▶ web viewer
│ (deterministic│             └────────────────┘
│  seeded RNG) │──requests──▶ Agent runner ──▶ ModelProvider (OpenRouter)
└──────────────┘               (parallel, budget governor, memory, prompts)
```

- **Event sourcing:** every state change is an event. A snapshot is taken every ship-day. Recovery means loading the
  last snapshot and replaying events from there.
- **Every LLM call** is stored with its full prompt, response, tokens and cost (prompts compressed). This is needed
  for research and for exact replay.
- **Versioning:** each event carries an engine version. Changes to mechanics are deployed like this: stop at a
  snapshot boundary, migrate the snapshot, resume. The world keeps going through code updates.
- **Determinism:** the engine is a pure function of (snapshot, events, recorded LLM responses, seed). Any day can be
  replayed with a different model or an extra mechanic as a branched experiment. That doesn't affect the main world.

### 17.2 Stack (recommendation, to be confirmed)

- **TypeScript** for both the engine and the viewer, so data types are shared and the event schema is written only
  once. Node for the engine and agent runner, PixiJS or a plain canvas for the map.
- **SQLite** at first, moving to Postgres when we host it permanently.
- **Python notebooks** for analysis, reading the event store directly.

### 17.3 Milestones

| # | Milestone | Shows that |
|---|---|---|
| M0 | Engine skeleton: deck maps, movement, needs, systems decaying, STEWARD (doors, ledger, rations), event store, scripted agents, ASCII or simple map view. **No LLM.** | The world runs and the decline in the systems is tuned right |
| M1 | 8 LLM agents with a small set of tools (move, say, work, eat, give, take, terminal). Intent/interrupt loop, memory v1, cost meter, model pilot through OpenRouter | Agents behave coherently and the cost per decision matches the estimate |
| M2 | All 40 at launch: Charter, classes, credits, rations, access control. Web viewer v1 | Class shows up in behaviour |
| M3 | Conflict: attack, restrain, brig, theft, tampering, forensics. EVA risk. Event generator | Scheming and enforcement are possible and visible |
| M4 | Life cycle: ageing, partnerships, births, children, coming of age, wills, yearly reflection | Generations work |
| M5 | Permanence: snapshots and migrations, budget governor, chronicle, delayed spectator feed. **Launch the voyage** | The world can run for months unattended |
| M6 | Research dashboards and branching experiments | The research questions can be answered |

## 18. Open questions

1. **Framing:** should agents believe they're real people, or know it's a simulation? Recommendation: in-fiction
   identity plus a one-line operator preamble ("This is a fictional society simulation; you are one of its
   residents"). Knowing it's a game may make models act game-like. Not knowing may raise refusal rates. Pilot both
   in M1.
2. **After arrival:** planetfall as phase 2 (a new map, the same society), a new voyage, or the end of the world as
   a finished archive?
3. **Engine language:** TypeScript (recommended) or Kotlin (the language you know best)?
4. **The rest of the non-Anthropic roster:** GPT-6 Luna plus which 1–2 others? Pick in the M1 pilot based on
   tool-calling reliability and cost. Fewer models means a bigger sample for each.
5. **Hosting:** a home server or a small VPS for the always-on engine? Who can see the spectator site: public, or
   invite-only?
6. **Children at launch:** about 6 children start generation two early, but they also make generation one more
   complex. Keep them?
7. **Religion and meaning:** should there be any hint of it at launch (a chapel room, a few believers among the
   values), or leave it fully emergent?
