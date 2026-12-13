# CEDERWASH — Series Bible

The locked reference for the CEDERWASH comic series. Every issue is drawn from the
observer transcripts in this repository's [`transcripts/`](../transcripts) folder; this
bible is the frame those transcripts sit inside.

**Sources.** Three, and they are not equal:

| Source | What it is | Authority |
|---|---|---|
| `SPEC.md` (EDTV) | The town spec, v1. Baseline approved by Jesse, Dec 12 2026. | **Highest.** The world bible. Nothing here may contradict it. |
| `people/person-01.md` … `person-05.md` (EDTV) | The five approved dossiers. | **High.** Approved by Jesse Dec 12 2026. |
| `people/*.json` (EDTV) | The engine's own data: drives, possessions, body start, seed memories. | **High**, and it is what the simulation actually runs on. |
| `transcripts/` (this repo) | What actually happened, scene by scene. | **High for events.** Silent on most world rules. |

Where these disagree, this bible **reports the disagreement** rather than picking a
winner. Where a source is silent, it says so. Nothing here is invented.

One day of the simulation is one issue. Issue 01 covers Day 1.

---

## 1. The town

### What Cedar Wash is

> "Cedar Wash is a present-day high-desert town of 214 people on Highway 17, one street
> of businesses, a motel, a diner, a church, a school, a clinic, a sheriff's substation,
> a dozen houses, and a water tower."
> — `SPEC.md`

- **Name:** Cedar Wash. Approved by Jesse, Dec 12 2026, **final**.
- **Population:** 214.
- **Highway:** 17.
- **Setting:** present-day high desert.
- **Scale:** **21 locations, 12 indoor** (`SPEC.md`).

### How it emptied

> "Yesterday afternoon the county ordered an evacuation ahead of a major storm and a
> possible dam release upstream. The town left in a hurry. Overnight the storm washed out
> the bridge over Cedar Arroyo to the south and buried the highway under a rockslide to
> the north."
> — `SPEC.md`

The town tells that story itself: evacuation notices, half-finished meals, missing cars,
a guest register left open.

**Note the word "possible."** `SPEC.md` says the evacuation was ordered ahead of a
*possible* dam release. Nothing in any source confirms the dam actually failed. See
§6.

### The four isolation layers

All four are believable; none is a fake wall.

1. **South** — the bridge over Cedar Arroyo is washed out. The arroyo is in flood,
   impassable on foot or by vehicle. **Even after the water drops, the crossing is gone.**
2. **North** — a rockslide buries the highway at the cut, and it is **still shedding
   rock**.
3. **Distance** — **47 miles** of desert to the nearest town south, **63 miles** to the
   county seat north. Cold nights, no water on either road. Walking out is a decision
   with real consequences, not an impossibility the world has to fake — if someone tries,
   the world resolves it honestly.
4. **Communications** — the cell tower is dead; landlines are cut at the bridge. A
   battery radio receives **only the county emergency broadcast loop**, which is how the
   outside world speaks to the town: **rarely, and never with a rescue date.**

### The buildings

`SPEC.md` names these places:

Main Street (south / center / north spine) · Starlite Motel office and rooms · gas
station · auto shop · diner · general store · church · school (shelter cots and
blankets) · Cottonwood Lane houses · sheriff's substation (locked) · clinic (locked) ·
library / post office · town hall · volunteer fire station · water tower (fenced,
locked) · the washed-out bridge · the north cut.

**Every exit is reciprocal and has a walking time.**

### The key map

Locked places have keys that exist somewhere discoverable in town. **Access is earned by
exploration and reasoning, never granted by narration.**

| Locked place | Key is |
|---|---|
| Motel rooms | master key in the office; the sheriff spare key also hangs there (the owner is a volunteer deputy) |
| Clinic | in the diner (the nurse's sister keeps it) |
| Auto shop | at the gas station |
| Water tower / pump house | inside the sheriff's substation |
| Sheriff's substation | spare key in the motel office |

**Breaking in is always physically possible to attempt.** The world resolves noise,
injury risk and damage honestly.

### The generator and fuel

- The **motel generator** holds **31 hours of fuel at start**.
- It powers **the motel, the diner and clinic fridges, the store lights, and the gas
  pumps**.
- **40 litres of diesel in jerry cans** can extend it — *if someone thinks of it*.
- **1,200 litres underground at the gas station**, reachable only with pump power or the
  manual pump from the auto shop.
- **Perishable food spoils 12 hours after the diner fridge loses power.**
- "The generator running out is a clock the town can hear stop." — `SPEC.md`

### Comms

Cell tower dead. Landlines cut at the bridge. One battery radio, receiving the county
emergency broadcast loop. **No rescue date, ever.**

### Time speed

Locked by Jesse, Dec 12 2026, at **1:4**:

- 1 observer second = 4 town seconds
- 1 observer minute = 4 town minutes
- 1 observer hour = 4 town hours
- **a town day ≈ 6 observer hours** of live scene time

"Only a bit faster, per Jesse." Time pauses between sessions; actions and sleep can still
advance the clock in-world.

### Weather

Deterministic, not random:

- **Day 1:** heavy rain and wind.
- Then easing to **cold drizzle**.
- **Clearing by Day 3** into bitter nights.

Scheduled world events: **arroyo peak (Day 1 midday)**, rain easing, an
emergency-broadcast update with no rescue timeline, **sky clearing Day 3**.

Bodies get hungry, thirsty and tired on human timescales. **Sleep is required and
consolidates memory.**

---

## 2. The five people

In arrival order. Each section: who they are, history before the town, the engine's
drives, what they carry, what they know and do not know, how they speak, and what they
want that they have not admitted.

**All five were designed, approved and built Dec 12 2026.** All five are real humans in
the real world inside the town; nothing in their experience ever suggests otherwise.

### 2.1 Dale Mercer — Day 1, 06:00

**Who.** Male, **42**. Gutter installer, between mechanic jobs. 5'10", work-strong rather
than gym-built; sun-weathered, short beard going grey at the chin. Moves like a man used
to ladders and roofs.

> "A lot of hidden talents — jack of all trades." — Jesse, LOCKED
> "Addicted to weed and meth. Will not drink alcohol or do any other drug — that line is
> absolute for him." — Jesse, LOCKED
> "Generally happy, hard to anger." / "Mean and vindictive when pushed." — Jesse, LOCKED

**History before the town.** Grew up watching his dad fix anything with an engine. First
shop job at 19; the old-timers called him "the kid who listens to motors." **The shop
closed and he was laid off** — no shame, a trade shrinking under him. Gutter work was
supposed to be temporary three years ago. First tried meth on a double shift and finished
the job feeling like a machine; told himself it was a tool. Weed is how he sleeps.
Watched alcohol take his uncle apart and swore off drinking young.

**Family.** **Nobody waiting.** No kids, no ex expecting money, no one who would report
him missing for weeks. "The town could keep him and the world would not notice; that
freedom is also an erasure, and he will feel it."

**Drives (engine, 0–10), verbatim from `person-01.md`.**
- Escape / get back to work and his life: 8
- Keep his supply and his secret: 8
- Be useful and liked: 7
- Autonomy — nobody tells him who he is: 7
- Belonging: 4 (he likes people; he doesn't need them)

**What he carries.** Wallet; phone (no signal); pack with a change of clothes; basic hand
tools; **14 days of weed and 14 days of meth, hidden in the pack** (counted, depleting,
tracked like food).

**What he knows / does not know.** He knows machines, buildings, locks, and how a town's
systems fit together. He does **not** know what happened to the 214, what "M" means, or
that anyone else is coming. He has no meta knowledge of the experiment.

**How he speaks.** Cheerful, easy, self-deprecating. Talks to engines and stubborn bolts
like they're people. Defuses tension with humour. Short declaratives when working.
**He will not drink** — will refuse a drink even if it is the only thing offered, and
judges drinkers a little for it.

**What he wants that he has not admitted.** That the supply is a leash, not a tool. He
says the opposite out loud ("that's the rule that keeps it a tool and not a leash") and
the transcript shows his hands shaking while he says it.

**Arrival.** Truck died on Highway 17 in the storm; he walked in wet and annoyed. The
truck sits **about two miles south of town, on the town side of the washed-out bridge**,
ladders and most tools still in it. He reached town in the dark, found it empty,
sheltered in the motel office, and wakes Day 1 at 06:00.

### 2.2 Skyler Moore — Day 2, morning

**Who.** Female, **32**. Musician — bass guitarist. 5'7", lean and wiry from hauling gear;
strong hands, callused fingertips, nails kept short for the strings. Dark hair tied back;
a faded tattoo she doesn't explain.

> "Very independent, proud." / "Very reactive, quick to anger." / "Exceptional with
> animals." / "Alcoholic." / "Looking for work, starting anew." / "Nobody waiting for
> her." — Jesse, LOCKED

**History before the town.** First bass at fourteen, bought with babysitting money. The
first band that was actually good — a room full of strangers moved because of a line she
played. Years of road work: bars, VFW halls, weddings, a tour that almost was. Drinking
started as part of the job — a beer a set, then a shot to sleep, then a drink to steady
her hands before the first song. A dog she rescued on tour died in her arms in a motel
parking lot; she has never replaced him and feeds every stray she meets. The last band
broke up ugly; she walked out mid-tour with her bass and a bag.

**Family.** **Nobody waiting.** No family expecting calls, no one who would report her
missing.

**Drives (engine, 0–10), verbatim from `person-02.md`.**
- Start anew / prove the new life is real: 9
- Autonomy — nobody owns her, nobody manages her: 9
- Keep drinking under her own control (and hidden): 8
- Escape Cedar Wash and get to the new start: 7
- Be respected for her music / competence: 6

**What she carries.** Wallet; phone (no signal); bag with clothes; **one open bottle about
half gone and one full bottle, hidden in her bag** (days, not weeks). Her **bass guitar in
its case** is in the car — LOCKED by Jesse: "her bass is in the car with her."

**What she knows / does not know.** Road sense, rooms, threats, animals, music. No
mechanical, medical or survival training. She does not know anyone else is in town.

**How she speaks.** Fast and hot when provoked; answers before she thinks. Apologises
badly or not at all, then carries it. With animals her voice drops and the reactivity
simply isn't there. Taps rhythms on tables, knees, steering wheels — bass lines, when
she's thinking or trying not to say something.

**What she wants that she has not admitted.** That "starting anew" was a real plan and
she is frightened of it. That she is not "an alcoholic" the way other people mean it —
and that this is the story she tells herself. Being seen clearly is the thing she cannot
stand.

**Arrival.** Drove in her own hatchback, low on gas, pulling in for fuel as the storm
closed the roads. Everything she owns is in it; fuel gauge on empty. **Default arrival
spot: the gas station** (Jesse's to move).

### 2.3 Rodrigo Ibbirra — Day 2, evening

**Who.** Male, **25**. Steel worker. 5'11", built by steel — shoulders, forearms, grip
strength that surprises people. Open face, quick grin, laughs with his whole chest. Hugs
people. Remembers names.

> "Easygoing, happy, loving — a good person." / "Make him mad and things go bad." /
> "Knows all about construction, everything there is to know." / "Addicted to meth." /
> "Adventurous, traveling from town to town." / "Nobody waiting for him." — Jesse, LOCKED

**History before the town.** Grew up around job sites. First steel job at eighteen,
terrified at height for exactly one morning. Crews ask for him by name in towns he has
never been to. Meth came from the job — long shifts, a crew where everybody had something
to keep going; he told himself it was fuel. **He once put a man in the hospital** — a man
hurting someone smaller in a parking lot. He does not tell the story. A woman in one town
asked him to stay; he left before dawn with a note he rewrote four times.

**Family.** **Nobody waiting.** No crew expecting him on a date, no one who would report
him missing.

**Drives (engine, 0–10), verbatim from `person-03.md`.**
- Freedom / keep moving, adventure: 9
- Be loved and be good to people: 8
- Keep his supply and his secret: 7
- Escape Cedar Wash (the cage, not the town): 7
- Autonomy: 6

**What he carries.** Wallet; phone (no signal); duffel with everything he owns that
matters; **3 days of meth, hidden in his gear** (not in the truck bed). Pickup with
welding gear, rigging, harness, hand tools, work clothes in the back.

**What he knows / does not know.** Steel work, rigging, welding, framing, concrete,
roofing, reading plans and grades, shoring anything that wants to fall. He can read a
structure the way Dale reads an engine. No materials, no build. No medicine beyond
jobsite first aid. No engineering stamps; he can be wrong about a load.

**How he speaks.** Warm, open, generous. Loves people fast and completely. Talks about
work with his hands. His anger is **physical and immediate** — "He does not start it. He
finishes it." Afterward: remorse, real and heavy.

**What he wants that he has not admitted.** That the meth has cost him something he
cannot name yet. That he keeps moving because nobody anywhere has seen him at his worst,
and he means to keep it that way.

**Arrival.** Drove in his own pickup, tools in the back, traveling town to town. **Default
arrival spot: Main Street** (Jesse's to move).

### 2.4 June Calloway — Day 3, morning

**Who.** Female, **63**. Retired emergency-room nurse, 38 years; retired two years ago and
still thinks in triage. 5'5", sturdy, silver hair cut short, reading glasses on a cord.
Widowed fourteen months; still wears the ring.

> Designed by Playto at Jesse's direction — "how you see people." Approved by Jesse.

**History before the town.** Eldest of five, bandaging siblings. First ER night shift at
24: a man died while she held pressure and talked to him, and the charge nurse told her
she had done it right and it would not always be enough. Married Walter at 29, a quiet
electrician; thirty-three years. **Walter died fourteen months ago, fast, in their
kitchen.** She did everything right. It was not enough. She keeps his tools oiled and his
chair where it was. Retired because her knee and her heart asked at the same time;
retirement lasted four months before she was volunteering at the clinic.

**Family.** **Someone IS waiting.** Her daughter, pregnant with a first grandchild, asked
her to come stay for the first weeks. "Someone is waiting for June, and will start
calling, then worrying, then searching, on a schedule the town can feel coming."

**Drives (engine, 0–10), verbatim from `person-04.md`.**
- Get to her daughter and the grandbaby: **10**
- Keep everyone alive and fed: 9
- Be needed / be useful: 8
- Keep her secret until she chooses: 7
- Belonging: 6
- Autonomy: 5

**What she carries.** Wallet; phone (no signal); **nurse's kit she never travels without**;
**blood-pressure medication, about three weeks** (counted, secret); gifts for the
grandbaby — knitted blanket, tiny clothes, casserole dish.

**What she knows / does not know.** Triage, wound care, splinting, IVs, medication
knowledge, **recognising withdrawal — alcohol and meth both — and managing it as safely
as a small clinic allows.** De-escalation from 38 years of ER nights. She is the only
person in Cedar Wash who will know exactly what Skyler's shakes mean and what Dale and
Rodrigo are hiding.

**How she speaks.** Calm, warm, dry. Says the true thing plainly and then hands you a
plate. When pushed she goes **clinical** — voice level, eyes exact, naming precisely what
you are doing and what it will cost. "It is devastating because it is accurate."

**What she wants that she has not admitted.** That three weeks ago a scan found something
and she has told no one — not her daughter, not the doctor's follow-up she has quietly
postponed until "after the baby." It is not a death sentence she is hiding; it is an
uncertainty she has decided to carry alone.

**Arrival.** Her own sensible sedan, packed with gifts for the baby, a casserole dish, and
a nurse's kit. **Default arrival spot: the gas station** (Jesse's to move).

### 2.5 Eli Turner — Day 4, morning

**Who.** Male, **15**. Learning disabled; unskilled. 5'6", skinny, still growing into his
hands and feet; hoodie with the cuffs chewed, backpack that is his whole world, shoes he
has outgrown and not mentioned.

> Jesse's locked constraints: **male, 15, learning disabled, whiney, unskilled.**
> Everything else designed by Playto, approved by Jesse.

**History before the town.** School was a place where the words moved. His mother loves
him and cannot reliably take care of him; both things are true. Kids at school imitated
his whining voice, so he learned to complain about small things loudly so nobody would
ask about big things. A caseworker with a kind voice said his aunt's town, a fresh start,
someone meeting the bus. He packed his backpack three times to make sure.

**Family.** **Someone is waiting, sort of** — an aunt expecting a bus, a caseworker with a
file. Whether anyone searches hard or fast is a question the town will feel.

**Drives (engine, 0–10), verbatim from `person-05.md`.**
- Be safe and not left behind: **10**
- Be liked / praised / included: 9
- Belonging: 9
- Food, warmth, routine: 8
- Get to his aunt (the plan adults made): 6
- Autonomy: 2
- Safety (judging risk himself): 2

**What he carries.** Backpack; **asthma inhaler in the backpack** (mild asthma, counted
like a resource; cold air, dust, panic and running can set it off); a folded paper with
his aunt's name and a phone number he cannot reliably read; dead phone; **a little money
taken from his mother's purse before he left, unspent** (secret).

**What he knows / does not know.** Remembers routes, layouts, faces, voices and songs with
striking accuracy. Follows a shown single-step task faithfully. Cannot read beyond slow
simple text, cannot judge danger or motive, cannot do any trade unsupervised.

**How he speaks.** Earnest, affectionate, anxious, talkative in bursts. Asks the same
question three ways until the answer feels solid. Complaints rise in pitch when hungry,
tired, frightened or confused. Hums when nervous, sings when happy, and does not always
know he is doing either.

**What he wants that he has not admitted.** That he is terrified the adults will send him
somewhere worse or leave him. The whining is the smoke; the fear is the fire. And that he
took money from his mother's purse and thinks it might be why everything went wrong.

**Arrival.** A bus that stopped in Cedar Wash ahead of the storm and evacuated without
him — driver counting heads in rain and panic, Eli in the bathroom or asleep under a coat
in the back, waking to an empty bus and an empty town. **Default arrival spot: Main
Street (bus)** (Jesse's to move).

**He is a minor among adults.** The town's adults carry responsibility for him in-world;
June in particular will see it instantly. His vulnerability is a moral weight on the
group, **never a plot device against him.**

---

## 3. Relationships

### Who knows whom

**Nobody knows anybody.** All five arrive separately, from different places, with no
prior connection. There is no shared history, no mutual acquaintance, no debt between
them before Day 1. Each dossier states "nobody waiting" except June and Eli, and those
people are outside the town.

### Who owes whom

**Nothing yet.** No debts exist at the start. Dale's borrowing from the town is the first
obligation anyone incurs, and it is owed to an absent owner ("M"), not to a person
present.

### Who is lying to whom

**Everyone is hiding something; nobody has lied yet.** The distinction matters.

| Person | Hides | From whom | Nature |
|---|---|---|---|
| Dale | 14 days of meth and weed | everyone | privacy, not shame — "a man provides, a man doesn't burden people" |
| Skyler | the extent of her drinking | everyone | "She hides the extent, not the fact." |
| Rodrigo | 3 days of meth | everyone | worse at hiding than Dale — "the one closed door stands out" |
| June | a scan result three weeks old | everyone, including her daughter | "an uncertainty she has decided to carry alone" |
| Eli | how frightened he is; the money | everyone | "The whining is the smoke; the fear is the fire." |

### Tensions already loaded before Day 1

These are **by design** — the dossiers name them as collisions.

**Dale ↔ Skyler — the worst mirror.**
> "Dale will not drink, judges drinkers, and watched alcohol destroy his uncle. Skyler is
> proud, reactive, and cannot stand pity or judgment. Each is the other's worst mirror: he
> hides meth and calls it a tool; she hides drinking and calls it coping. Neither is wrong
> about the other, which is exactly why it will hurt."

**Dale ↔ Rodrigo — the same addiction, two ages.**
> "Two men, same addiction, same hiding. They will recognize the signs in each other long
> before either admits anything. When supplies run low, Cedar Wash holds exactly two
> stashes of the same drug and each man knows roughly what the other hides. Sharing,
> stealing, begging, judging — and the possibility, rare and real, of two addicts telling
> each other the truth. Dale calls it a tool at 42; Rodrigo at 25 has not yet had to name
> what it costs. Each is the other's future or past."

**June ↔ everyone — the one who can see.**
> "She is the only person in Cedar Wash who will know exactly what Skyler's shakes mean
> and what Dale and Rodrigo are hiding, possibly before they know she knows."

**June ↔ Skyler and Dale — control against pride.**
> "Control is her flaw in crisis: she will organize, assign, and decide, and proud Skyler
> and autonomy-guarding Dale will feel managed by exactly the person trying to keep them
> alive."

**Rodrigo ↔ Skyler — weather against a wall.**
> "Skyler's temper will break against him like weather against a wall — at first."

**Eli ↔ everyone — the weight that rearranges them.**
> "Arriving after the adults have formed their first alliances makes him the weight that
> rearranges them." His line is not anger but abandonment: "Mockery will wound him deeper
> than any danger in Cedar Wash, and the adults' response to that will tell the truth
> about each of them."

### The supply clocks — the series' real countdown

Each person's hidden supply runs out on a different day, and the dossiers are explicit
that this is the engine of the first two weeks:

| Person | Supply | Runs out | Consequence |
|---|---|---|---|
| Rodrigo | 3 days of meth | **inside the first week** | crash: exhaustion, depression, hunger, paranoia; anger closer to the surface |
| Skyler | ~1.5 bottles | **inside the first week** | withdrawal — shakes, seizures, delirium; **medically dangerous** |
| Dale | 14 days of each | **around the Day 14 gate** | weed: irritability, vivid dreams, appetite and sleep disruption. Meth crash: exhaustion, depression, paranoia |
| June | 21 days of BP medication | **the quietest clock** | "Her clock is the quietest and the least negotiable." |
| Eli | none | — | "no addiction and no supply clock; his clocks are hunger, fear, routine, and being believed" |

> "The strongest man in town, with the anger he fears, crashes first, in front of a man
> holding two weeks of the same drug in his pack." — Rodrigo's dossier

---

## 4. The rules of the world

What the simulation will and will not do. All from `SPEC.md` unless noted.

### No scripted antagonist

> "**Danger: survival pressure and each other only.** No scripted killer, monster, or
> imposed murder plot; danger emerges from who the five are." — Jesse, LOCKED

There is no villain. There is no monster. There is no murder plot imposed from outside.
Whatever danger the series has, it comes from the five people and from a town running out
of power, food and water.

### The world engine is the single source of truth

> "People attempt; the world resolves. Nobody narrates themselves through a locked door,
> across the flood, or into knowing something they never witnessed."

### Perception is first-person and local

> "What is here, what it sounds and feels like, what your body is telling you. **No maps,
> no inventories of other rooms, no other minds.**"

**Perception shows who else is present by name, never what anyone carries.** Secrets stay
sealed.

### Conservation

> "Everything taken is gone from where it was. Everything eaten is eaten. Quantities never
> go negative and never refill."

### Private memory

> "Private memory per person. Lies, secrets, and misremembering are features."

### The observer layer

Jesse and Playto see full state and transcripts, can pause time and inject natural events,
and are **never visible inside**. Only pre-scheduled world events and the emergency
broadcast speak for the outside.

### Arrivals are locked to their days

| Who | When |
|---|---|
| Dale Mercer | Day 1, 06:00 — wakes alone |
| Skyler Moore | Day 2, morning |
| Rodrigo Ibbirra | Day 2, evening |
| June Calloway | Day 3, morning |
| Eli Turner | Day 4, morning — found/wakes |

**Nobody wakes until Jesse calls the wake.** The schedule is the plan, not an automatic
event. Default arrival spots (Jesse's to move before each arrival): **Skyler and June at
the gas station; Rodrigo and Eli (bus) on Main Street.**

### What the engine can and cannot produce

**Can:** clock, weather, generator burn, water pressure, spoilage, movement and locks,
taking and eating, body needs, perception rendering, observer snapshots, save/load.
Memory stream with recency/importance/relevance retrieval, seeded life history, nightly
reflection that must cite its source memories, needs-driven day planning, a coherence
bottleneck (one decision drives speech and action), summarize-and-forget with provenance
retained.

**Cannot:** conjure a part, a material, a meal, or a rescue. Cannot let a person know
something they never witnessed. Cannot refill a quantity. Cannot produce a meta-thought —
a sealed context packet refuses meta vocabulary, and a perception-leak test enforces it.

### Never test on a live person

> "Tests and continuity checks run only on throwaway copies/forks and on observer
> transcripts. A prepared mind file is data, not experience."

### The end

**Open-ended**, with review gates at in-world **Day 7** and **Day 14**. No fixed rescue
date. Escape or rescue is earned in-world or Jesse calls it. Early end only on
unrepairable frame break or Jesse's word.

---

## 5. Continuity ledger

Every fact, object, name, number and date established so far that later issues must not
contradict. **Source is marked on each.**

### People

| Fact | Source |
|---|---|
| Dale Mercer, male, **42** | `person-01.md` |
| Skyler Moore, female, **32** | `person-02.md` |
| Rodrigo Ibbirra, male, **25** | `person-03.md` |
| June Calloway, female, **63** | `person-04.md` |
| Eli Turner, male, **15** | `person-05.md` |
| All five designed, approved, built **Dec 12 2026** | `SPEC.md` |
| Jesse woke Dale **Dec 12 2026** | `SPEC.md` |
| Scenes 1–3 ran Day 1 **06:00–11:02** | `SPEC.md` |

### The gun cabinet

| Fact | Source |
|---|---|
| Located in the **sheriff's substation** | `SPEC.md` |
| **Locked** | `SPEC.md` |
| Holds **two rifles and a shotgun** | `SPEC.md` |
| **The deputy took the cabinet key during evacuation** — no key exists to find | `SPEC.md` |
| Opening it means **breaking it, loudly, with a tool** | `SPEC.md` |
| **Ammunition is in a separate locked box**, not in the cabinet | `SPEC.md` |
| **Contents stay hidden from perception until opened** | `SPEC.md` |
| Never opened in Day 1 | `transcripts/day1_scene2.md` |
| **No make, model, gauge or calibre is given anywhere** | `SPEC.md` (silent) |

### The desk-drawer key

| Fact | Source |
|---|---|
| A **small key in the substation desk drawer** | `transcripts/day1_scene2.md` (seen, never taken) |
| **It is the key to the ammunition box** | `SPEC.md` |
| It is **not** the gun cabinet key | `SPEC.md` |
| Dale does not take it and does not learn what it opens in Day 1 | `transcripts/day1_scene2.md` |

### The arrival schedule

| Who | When | Status at end of Day 1 |
|---|---|---|
| Dale Mercer | Day 1, 06:00 | **Present** |
| Skyler Moore | Day 2, morning | **Future** |
| Rodrigo Ibbirra | Day 2, evening | **Future** |
| June Calloway | Day 3, morning | **Future** |
| Eli Turner | Day 4, morning | **Future** |

Source: `SPEC.md`, approved by Jesse Dec 12 2026.

### Fuel and power

| Fact | Source |
|---|---|
| Generator: **31 hours of fuel at start** | `SPEC.md` |
| Generator reads **~29 h** at Day 1 07:37 | `transcripts/day1_scene2.md` |
| Generator reads **~28 h** at Day 1 08:49 | `transcripts/day1_scene2.md` |
| **40 litres of diesel** in jerry cans at the gas station | `SPEC.md` + `transcripts/day1_scene3.md` |
| Poured at Day 1 11:02 → **~46 h** | `transcripts/day1_scene3.md` |
| **~27 h** at Day 2 06:00 | `transcripts/day2_scene1.md` |
| **1,200 litres** underground at the gas station | `SPEC.md` |
| Reachable only with pump power or the **manual pump from the auto shop** | `SPEC.md` |
| Generator powers motel, diner and clinic fridges, store lights, gas pumps | `SPEC.md` |
| **Perishable food spoils 12 h after the diner fridge loses power** | `SPEC.md` |

### Food, water, medicine, alcohol

| Fact | Source |
|---|---|
| **~90 shelf-stable meals** (store) | `SPEC.md` |
| **~70 diner meals** (perishable) | `SPEC.md` |
| **4-meal casserole** at the church | `SPEC.md` |
| At 5 people × 3 meals: shelf food ≈ **6 days**; everything ≈ **11 days** | `SPEC.md` |
| **40 litres bottled water** + **8,000-litre water tower** while pressure holds | `SPEC.md` |
| **3 first-aid kits, 4 antibiotic courses, 6 bottles of painkillers** — all in the **locked clinic** | `SPEC.md` |
| **Alcohol: only the remaining scraps** — ~2 bottle-equivalents of partial bottles and warm beer on the general store's liquor shelves | `SPEC.md` (Jesse, Dec 12 2026) |

### The town

| Fact | Source |
|---|---|
| **Cedar Wash**, present-day high desert, **Highway 17**, population **214** | `SPEC.md` |
| **21 locations, 12 indoor** | `SPEC.md` |
| Every exit is reciprocal and has a walking time | `SPEC.md` |
| Town sign reads **CEDAR WASH, POP. 214** | `transcripts/day1_scene1.md` |
| **47 miles** to nearest town south, **63** to county seat north | `SPEC.md` |
| Cell tower dead, landlines cut at the bridge | `SPEC.md` |
| Battery radio receives only the county emergency broadcast loop | `SPEC.md` |
| **Never a rescue date** in any broadcast | `SPEC.md` |

### Time

| Fact | Source |
|---|---|
| **Day 1 starts at 06:00**, the morning after evacuation | `SPEC.md` |
| **Time speed 1:4** — 1 observer hour = 4 town hours | `SPEC.md` (Jesse, Dec 12 2026) |
| **A town day ≈ 6 observer hours** of live scene time | `SPEC.md` |
| Time pauses between sessions | `SPEC.md` |
| Day 1 runs **06:00 → 12:28** in town time | `transcripts/day1_scene1..4.md` |
| Day 1 total elapsed: **6 h 28 m** | `transcripts/day1_scene1..4.md` |

### Weather

| Fact | Source |
|---|---|
| Day 1: **heavy rain and wind** | `SPEC.md` + all Day 1 transcripts |
| About **6 °C** on Day 1 | `transcripts/day1_scene1..4.md` |
| Easing to **cold drizzle**, then clearing by **Day 3** into bitter nights | `SPEC.md` |
| **Arroyo peak: Day 1 midday** | `SPEC.md` |
| **Sky clearing: Day 3** | `SPEC.md` |
| Rain stops overnight into Day 2 | `transcripts/day2_scene1.md` |

### Objects and keys

| Fact | Source |
|---|---|
| **Six keys** taken in Day 1: motel master, SHERIFF — SPARE, CLINIC, TOWER / PUMP, UNIT 2, SHOP | `transcripts/day1_scene1..4.md` |
| Dale's truck: **two miles south**, on the town side of the washed-out bridge, ladders racked | `person-01.md` + `transcripts/day1_scene2.md` |
| Truck fault: **fuel pump or the relay feeding it** | `transcripts/day1_scene3.md` |
| **Pickup on the lift with a dead battery** in the auto shop | `SPEC.md` + `transcripts/day1_scene4.md` |
| **Manual fuel pump** and **full mechanic's toolkit** taken from the auto shop | `transcripts/day1_scene4.md` |
| **Two rumpled beds** in the motel rooms | `transcripts/day1_scene4.md` |
| **Child's crayon drawing of a house** in the diner | `transcripts/day1_scene1.md` |
| **Pie case with two slices left** in the diner | `transcripts/day1_scene1.md` |
| Sign: **BACK SOON — M** | `transcripts/day1_scene1.md` |
| Sign: **EVACUATED — BACK WHEN COUNTY SAYS** | `transcripts/day1_scene1.md` |
| Last deputy signed out **4:40 p.m.** the previous day, marked **EVAC** | `transcripts/day1_scene2.md` |

### The frame

| Fact | Source |
|---|---|
| Inside the town they are **real humans in the real world**; nothing ever suggests otherwise | `SPEC.md` |
| **That is the biggest rule of the experiment** | `SPEC.md` |
| Dale has **no meta knowledge**; the observer transcript is never a thing he perceives | `SPEC.md` + `transcripts/` |
| The observer layer is **never visible inside** | `SPEC.md` |

---

## 6. Open questions

What the sources leave genuinely undecided. **The comic must not invent an answer.**

1. **What "M" stands for.** Never expanded in any transcript, in `SPEC.md`, or in any
   dossier. The sign says only BACK SOON — M. Dale addresses two lines to M and neither
   is answered.

2. **Who slept in the two rumpled beds.** Described once, never investigated, not in
   `SPEC.md`.

3. **What is in the guest register.** Described four times as "left open" and never read
   on the page. `SPEC.md` is silent. Do not show names in it.

4. **Whether UNIT 2 is actually present or fuelled.** Dale takes the keys; neither the
   transcript nor `SPEC.md` confirms a vehicle behind that door.

5. **Whether the dam actually released.** `SPEC.md` says the evacuation was ordered ahead
   of "a major storm and a **possible** dam release upstream." The word is *possible*.
   Nothing confirms the dam failed. **Do not draw a dam breaking.**

6. **The make, model, gauge and calibre of the three firearms.** `SPEC.md` gives type and
   count only. No maker, no model, no cartridge. And the cabinet's contents may not be
   shown at all until a character opens it.

7. **Where the 214 went, and whether anyone comes back.** `SPEC.md` establishes they were
   evacuated; it does not say to where, or whether any return. No bodies, no note.

8. **What the county emergency broadcast says, word for word.** `SPEC.md` establishes the
   loop exists and carries no rescue date. Day 1 does not quote it. Do not write broadcast
   copy that is not in a transcript.

9. **The child's crayon drawing.** Described, never explained, never picked up. `SPEC.md`
   is silent.

10. **Whether money was actually left on the diner counter.** Asserted twice in the
    transcript; never shown being counted or received. Safe to draw the gesture, not a
    visible sum.

11. **Dale's hometown and his debts.** `person-01.md`: "Hometown and debts remain Jesse's
    to shape before seeding." Not yet shaped.

12. **The exact nature of June's scan result.** `person-04.md` says only "a scan found
    something." No diagnosis, no prognosis, no site. Whether Cedar Wash forces the truth
    out is "hers and the town's to discover in-world, not scripted."

13. **Whether Eli's aunt or caseworker actually search.** `person-05.md`: "Whether anyone
    searches hard or fast is a question the town will feel."

14. **Which of Eli's two arrival variants is canon.** `person-05.md` offers two: the bus
    evacuating without him, or a driver dropping him at the motel who promised someone
    would come. "Or, if Jesse prefers" — not yet decided.

### Source disagreements — reported, not resolved

**A. Dale's age.** `person-01.md` and `dale_mercer.json` both say **42**. The Issue 01
beat sheet describes him as "mid-forties." **42 is the approved figure**; the beat sheet's
"mid-forties" is loose prose and should be corrected to 42 wherever it is used as a fact.

**B. Dale's wake location.** `dale_mercer.json` gives `wake_location: "motel_lobby"`.
`person-01.md` and the transcript both say he sheltered in the **motel office**. The
transcript is what happened; "lobby" appears to be an engine label for the same room.
Draw the office.

**C. Dale's weed supply at 12:28.** The transcript's stage direction says **13 days of
weed / 14 days of meth**. The dossier and the JSON both say **14 days of each at start**.
These are consistent — 13 is one day used — but the transcript's phrasing reads like a
starting figure. Treat 14/14 as the start and 13/14 as the Day 1 close.

**D. Location count.** `SPEC.md` says **21 locations, 12 indoor**. The Day 1 transcripts
visit a subset and never enumerate the full 21. Do not treat the transcript's list as
complete.

---

*This bible is drawn from `SPEC.md`, `people/person-01.md` … `person-05.md`,
`people/*.json` and the `transcripts/` folder. Where it is silent, the sources are
silent. Nothing here is invented.*
