---
title: NocturNation App — Specification
status: Draft (working copy)
owner: Jason Ratcliffe
started: 2026-10-09
---

# NocturNation App — Specification

**Status:** Early draft. Vision + personas being captured first; feature spec and architecture follow once the shape of "what this is for" is settled.

**Scope of this document:** the operator-facing application that will drive a NocturNation fleet. The device firmware is covered in [`architecture.md`](architecture.md), [`manuals/protocol-manual.md`](manuals/protocol-manual.md), and the Epic series. This spec covers the laptop / phone / tablet-side application that becomes the "server" referenced in the OTA discussion and the "Director UI" referenced in [[project-ble-espnow-coexistence-motivation]].

---

## 1. Vision

*To be written. Working thesis so far: NocturNation already has a working fleet of audience-merch Lumes and bootstrap Directors; the app is what turns that fleet from a developer-and-hobbyist system into something a cosplayer, dancer, dance instructor, or lighting director can use without reading source code.*

Open questions to answer here:

- Is this one app, or a family (punter-facing vs operator-facing)?
- Which platforms are first-class (mobile / desktop / web)?
- What's the single-sentence pitch for each persona?
- Is it a free download, a paid app, or something else?

---

## 2. Personas

Each persona captures: who they are, how they relate to a NocturNation fleet, what they're trying to do, and what success looks like from their point of view. Features in §4 trace back to persona needs here.

### 2.1 Punter

A concert or festival goer who loves music and being immersed in the show.

- **Casual punters** will wear a wristband if offered and might purchase traditional merchandise (T-shirts etc.).
- **Augmenting punters** will creatively add to what they're wearing specifically for the show — a strip sewn into a jacket, a glow-element on a hat, a sign that lights up on the drop.

Relationship to NocturNation: wears or carries one or more Lumes during a show. May or may not own them past the gig (festival-rental vs purchase-and-keep both plausible).

### 2.2 Cosplayer

A person who likes to dress up in a costume. May or may not dance to music.

Relationship to NocturNation: integrates Lumes into a costume. Cares about aesthetic fit (colour, placement, timing to music if relevant to the character or scene). Likely to want fine control over which Lumes do what, and likely to re-use the costume across multiple events.

### 2.3 Dancer

A person who dances in an amateur or professional capacity to an audience. Unlike a punter, they'll have more detailed choreographed acts.

Relationship to NocturNation: wears Lumes as part of a performance. The lighting is choreographed alongside the dance, not just reactive to music. Timing matters down to the beat; what lights up where matters down to the pixel.

### 2.4 Dance Instructor

Someone who trains a troupe of dancers and is likely to want to put on a show and have members of their school compete in competitions.

Relationship to NocturNation: operates a fleet of Lumes worn by their dancers. Needs to configure groupings, choreograph lighting cues with the choreography, run the show at the venue (potentially an unfamiliar venue), and reset between acts. Also needs to look after the fleet between gigs — charging, pairing, who has what.

### 2.5 Lighting Director

A backstage artist at a show who is responsible for both the technical and artistic elements of lighting a performance.

Relationship to NocturNation: integrates NocturNation output alongside a conventional lighting rig (DMX, Art-Net). Thinks in cues, scenes, timecode. The audience's wearables are one more "fixture" on the lighting desk. Needs the NocturNation side to be as predictable and testable as the rest of their rig — see also [[epic-10-music-orchestrator]] for the DMX-adjacent angle.

### 2.6 Promoter

A person responsible for marketing an event at a high level. Not usually on-site in a technical capacity; cares about ticket sales, audience experience, and the event's identity.

Relationship to NocturNation: sees the fleet as part of the show's visual signature and a differentiator in marketing material. May commission branded Lumes (DirectorID-keyed logos per [[project-director-id-tagging]]). Not usually a hands-on operator — but can be a buyer or sponsor-side decision-maker.

### 2.7 Artistic Director

The person responsible for setting the performance in a manner that is pleasing to the Punters.

Relationship to NocturNation: owns the creative direction that the Lighting Director then realises technically. Thinks in moods, palettes, narrative arcs across the whole show, not individual cues. May never touch the app themselves — but their intent drives what cue authors (and the LD) build. Analogous to the Show author in [[developing-shows]].

### 2.8 Lighting Engineer

Responsible for technically wiring up the lighting for a performance under the direction of the Lighting Director.

Relationship to NocturNation: deploys and tests the fleet on the day. Pairs Directors, hands out audience merch or sets up installed Lumes, verifies groups, troubleshoots a dropped Lume mid-show. The LD says "I want three warm-white washes on stage-left dancers at the key change"; the Lighting Engineer makes it so and makes sure it keeps working.

### 2.9 (reserved) — further personas as they come up

---

## 3. Event contexts

NocturNation covers a wide range of event types, not a single use case. The app needs to serve all of these — but at different levels of complexity and automation.

- **Choreographed show** — a small troupe performing a prepared routine. Low fleet count (10s of Lumes), tight timing, cue-driven. Dance Instructor + Dancers.
- **Gig with a Lighting Director** — a music performance where NocturNation sits alongside a conventional rig. Mid-to-large fleet, LD-driven, timecode-synced. Punters + LD + Artistic Director + Lighting Engineer.
- **Sporting event** (e.g. a rugby club) — crowd-wide ambient lighting, less tightly cued, more group-level and reactive. Large fleet, light-touch operation. Punters + Promoter + possibly no on-site operator.
- **Festival** — multiple stages, multiple performances in sequence, fleet handed out at the gate. Overlaps the gig and sporting event contexts.

The spec should make clear which features are first-class for which context, since a feature that's essential for a Dance Instructor's rehearsal may be irrelevant for a rugby club.

Event context and lighting context (§4) are independent axes — a single gig can mix all three lighting contexts at once (crowd wristbands + a dancer troupe + a solo performer in a bespoke costume), and the same lighting context (e.g. Personal) can show up at a wildly different scale depending on event context.

---

## 4. Lighting contexts

Where §3 captures the *event* the fleet is part of, this section captures how the fleet is deployed and controlled. These are orthogonal to event type: a festival might involve all three at once.

### 4.1 Personal Lighting

An individual has one or more wearables that is either controlled by themselves or a Lighting Director.

- Smallest unit of control: one person, one app session, often one Director (which may be a phone or a hardware bootstrap Director).
- Primary personas: Punter (augmenting), Cosplayer, Dancer (solo).
- The owner-controls-their-own case needs the app to be approachable by a non-technical user. The LD-controls-the-individual case needs the fleet to be addressable from an external control plane.

### 4.2 Band Lighting

A group of individuals have one or more wearables each that are part of a coordinated performance.

- Fleet is pre-grouped, pre-paired, choreographed. The Dance Instructor's natural home.
- Primary personas: Dancer, Dance Instructor, Artistic Director. LD and Lighting Engineer appear once the band is part of a bigger show.
- Needs: group editing (not per-device), rehearsal / playback / sync, offline operation (venues without reliable WiFi), pack-up/pack-down between acts.

### 4.3 Marching Band / Walking Performer

A drumming or walking band uses a Director (typically a StickC on a pole) running an audio-reactive `Show()` to respond to the ensemble's own acoustic sound. The ensemble carries wearables; the pole-mounted Director listens, analyses, and drives them.

- Director and Lumes travel together as a self-contained unit — no venue infrastructure, no DMX desk, no LD.
- The acoustic environment changes continuously as the band moves (indoor / outdoor / crowd density / proximity to the Director), so **beat-detection sensitivity must be tuneable on-the-fly** without stopping the show.
- Primary tuning gesture: operator opens the phone app → changes a sensitivity slider → app pushes the new value to the pole-mounted Director over BLE or ESP-NOW (CONFIG_WRITE path, Epic 21). No physical access to the Director needed — it's on a pole.
- Primary personas: a Dance Instructor or band leader walking alongside with a phone.

### 4.4 Crowd Lighting

Some Punters in a crowd have a wearable, and the Lighting Director for the Performance coordinates their wearables in conjunction with the main lighting via a Lighting Desk.

- Largest fleet count; sparsest control. Individual Lumes don't matter — group-level and ambient behaviour dominate.
- Primary personas: Punter (casual, augmenting), Lighting Director, Lighting Engineer, Promoter.
- Needs: integration with a conventional lighting desk (DMX / Art-Net), robust under adversarial RF, resilient to Lumes dropping in and out (people move, batteries die, devices get rebooted). Zero per-device setup at the venue — devices self-configure or ship pre-configured.

---

## 5. Scope

*To be written. Needs to answer: what's in, what's out, what's deferred to v2.*

Candidate boundary lines to decide:

- One codebase for all personas, or a split (e.g. punter app vs. operator app)?
- Is the app a Director in its own right (BLE central / ESP-NOW bridge), or does it talk only to a hardware Director?
- Does it host the pair register, or sync with a per-user register?
- Does it carry show content (cue files, bitmaps), or author them?

---

## 6. Features

*To be derived from personas (§2), event contexts (§3), lighting contexts (§4), and vision (§1). Each feature should trace to at least one persona and name the (event × lighting) context combinations it serves.*

---

## 7. Non-functional requirements

*To be written. Candidate topics: reliability (gig-floor failure modes), update cadence, offline operation, data ownership, accessibility, platform support.*

---

## 8. Open questions

- Does an app-driven Director replace the StickC Director, run alongside it, or depend on it?
- OTA — in-scope or out-of-scope for v1? (Discussion 2026-10-09 pointed at WiFi-STA pull-from-local-AP as the only viable transport; liability of letting non-owners trigger an update remains open.)
- Where does per-user state live? (Local only / cloud-synced / peer-shared.)
- Monetisation and licensing model.

---

## 9. References

- [`architecture.md`](architecture.md) — device-side architecture; the app plugs into the wire protocols defined there.
- [`manuals/protocol-manual.md`](manuals/protocol-manual.md) — normative ESP-NOW wire spec, including §8 authenticated config channel.
- [`manuals/ble-service.md`](manuals/ble-service.md) — BLE GATT service the app would speak as a central.
- [`manuals/operator-workflow.md`](manuals/operator-workflow.md) — current StickC-driven operator flows; the app will subsume most of these.
- Related memory: [[project-ble-espnow-coexistence-motivation]], [[epic-21-shipped]], [[project-device-tier-model]], [[project-audience-merch-model]].

---

## Document history

- **2026-10-09**: Initial skeleton. §2 populated with eight personas (Punter, Cosplayer, Dancer, Dance Instructor, Lighting Director, Promoter, Artistic Director, Lighting Engineer). New §3 "Event contexts" captures the span from choreographed troupe through gig / sporting event / festival. New §4 "Lighting contexts" (Personal / Band / Crowd) captures the deployment-and-control axis — orthogonal to event type.
- **2026-10-14**: Added §4.3 Marching Band / Walking Performer — pole-mounted Director runs an audio-reactive show, operator tunes beat sensitivity live from the phone app over BLE/ESP-NOW.
