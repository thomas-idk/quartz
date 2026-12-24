---
audio: ✍️ Writing/💡personal notes on philosophy/mind-map-diagram-8c261cab.mp3
audio_hash: 8c261cabd68d1ecb403ee1d9b994a4e8aa4a1a8afbc334daeccbefde692699b9
---
# Mind Map — Structure Diagram

Visual structure of the canvas `Untitled.canvas`. Node IDs match [[Mind Map Export]], which holds the full verbatim text of every node. Labels here are shortened to keep the diagram readable — **use the export file for exact wording.**

## Rendered images

Upload these straight into a chat — they are sized so the text stays legible.

**Part 1 — Feelings, reason, moral framework**

![[mindmap-part1-feelings-reason.png]]

**Parts 2 & 3 — Personal life and fulfillment**

![[mindmap-part2-3-personal-life-fulfillment.png]]

## Full diagram (interactive)

```mermaid
flowchart TD

subgraph A["PART 1 — Feelings, reason, moral framework"]
  A1["A1: I have feelings, I have agency,<br/>reasons move me, my riverbed shifts,<br/>so does everyone else's"]
  A2["A2: feelings can conflict with reason,<br/>but can also be its greatest co-partner —<br/>sometimes a Phil Jackson,<br/>sometimes a Jerry Krause"]
  A3["A3: but isn't reasoning steered<br/>by a feeling? you need to feel a certain<br/>way to feel the need to reason"]
  A4["A4: all we are is a collection of feelings,<br/>volume slider up and down,<br/>as response to our environment"]
  A5["A5: maybe in this process of feelings<br/>clashing with rationale we learn to see<br/>patterns and judge them by<br/>our moral framework"]
  A6["A6: one should reason in accordance<br/>with one's understanding of right and wrong,<br/>or else inner conflict and dissonance"]
  A7["A7: feelings as basis for moral framework?<br/>reasoning therefore relies on feelings?"]
  A8["A8: emotivism? out of hinge epistemology?<br/>do hinges in moral philosophy<br/>function like emotivism?"]
  A9["A9: feeling the need to be reasonable,<br/>and feelings that aren't reasonable,<br/>clash"]
end

subgraph B["PART 2 — Personal life"]
  B0(["B0: Personal life"])
  B1["B1: feeling like i can't fully be myself<br/>in my current environment and culture"]
  B2["B2: feeling a NEED to have someone<br/>of the opposite sex to be close with,<br/>open up to, be physical with"]
  B3["B3: online i can, though with limitations<br/>when it comes to real<br/>physical interaction"]
  B4["B4: (blank node)"]
  B5["B5: wanting to move to another country<br/>like netherlands to study"]
  B6["B6: might stay in norway<br/>and do philosophy at NTNU"]
  B7["B7: wanting to do PPE — politics,<br/>philosophy and economics"]
  B8["B8: i suck at economics, makes me not<br/>want to do it, i'd need a lot of math"]
  B9["B9: philosophy degree in a nice foreign<br/>english speaking country?"]
  B10["B10: philosophy in norwegian is<br/>extremely uninteresting — the culture<br/>has given me nothing but shit<br/>my entire life"]
  B11["B11: can be solved with therapy?"]
  B12["B12: i don't know man, i see how<br/>therapy can fix the other thing here..."]
  B13["B13: i could live a fulfilling norwegian<br/>life, wife and kids, nice house...<br/>maybe therapy fixes this"]
  B14["B14: a feeling deep inside wants to go out<br/>and explore the world — expressing myself<br/>in english made me despise traits of<br/>norwegian culture that oppose who i am"]
  B15["B15: therefore going out<br/>might fix that?"]
  B16["B16: starting a family abroad... etc..."]
end

subgraph C["PART 3 — Fulfillment"]
  C1["C1: But will i be fulfilled?"]
  C2["C2: what is fulfillment?"]
  C3["C3: some level of happiness<br/>with one's current situation"]
  C4["C4: there needs to be some level of<br/>suffering for some level<br/>of pleasure to occur..."]
  C5["C5: true fulfillment must be a life of<br/>mild / just enough difficulty — things<br/>genuinely make me upset and sad,<br/>but not too harsh"]
  C6["C6: too harsh — genuinely caused me<br/>trauma and very harsh suffering"]
  C7["C7: but this is weird, i still feel fine?<br/>the suffering placed limits on my NEEDS —<br/>so is fulfillment not just lack of pleasure<br/>but needs repressed instead of met?"]
  C8["C8: oh ok, so maybe the culture shift<br/>for me is the good idea"]
  C9["C9: would i ever be happy if all my<br/>needs were to be fulfilled though?"]
  C10["C10: (blank — the map ends here)"]
end

A1 --> A2
A2 --> A3
A3 --> A4
A4 --> A1
A4 --> A5
A5 --> A6
A6 --> A1
A1 --> A7
A7 --> A6
A7 --> A5
A7 --> A8
A8 --> A9
A9 --> A5

B0 --> B1
B0 --> B2
B0 --> B4
B1 --> B3
B1 --> B5
B1 --> B6
B1 --> B11
B5 --> B7
B5 --> B9
B7 --> B8
B6 --> B10
B10 --> B1
B10 --> B12
B11 --> B12
B12 --> B13
B12 --> B14
B14 --> B15
B15 --> B9
B9 --> B16
B3 --> B13
B3 --> B16

B13 --> C1
B16 --> C1
C1 --> C2
C2 --> C3
C4 --> C5
B1 --> C6
C6 --> C8
C8 --> B16
C6 --> C7
C7 --> B2
C7 --> C2
C7 --> C4
C7 --> C8
C7 --> C9
C9 --> C10

B3 -- "CONFLICT" --> B2
B5 -- "CONFLICT" --> B6
B14 -- "CONFLICT" --> B13
C3 -- "Happiness = Pleasure?" --> C4
C5 -- "my current life therefore<br/>doesn't fit fulfillment" --> C6

linkStyle 49,50,51 stroke:#e05252,stroke-width:3px
linkStyle 52,53 stroke:#e09852,stroke-width:3px

classDef red fill:#fdeaea,stroke:#e05252,stroke-width:2px
classDef orange fill:#fdf0e4,stroke:#e09852,stroke-width:2px
classDef yellow fill:#fbf6e0,stroke:#d4b73c,stroke-width:2px
classDef green fill:#e9f7ea,stroke:#4caf50,stroke-width:2px
classDef cyan fill:#e4f5fa,stroke:#3ba7c4,stroke-width:3px
classDef blank fill:#f2f2f2,stroke:#bbb,stroke-dasharray:4 3,color:#888

class B8,B10,B14 red
class B3,C4,C6 orange
class B1,B12,B13,B15,B16 yellow
class B2,B9,B11,C8 green
class C1,C9 cyan
class B4,C10 blank
```

## Legend

| | Meaning |
|---|---|
| **Red border** | Frustration / blockers (economics-math, Norwegian philosophy, despising cultural traits) |
| **Orange border** | Suffering & pleasure terms |
| **Yellow border** | The Norway-and-therapy path |
| **Green border** | The abroad / solution-shaped path |
| **Cyan border, thick** | The two big open questions |
| **Dashed grey** | Blank nodes — thoughts left unwritten |
| **Red arrow** | Edge explicitly labelled *conflict* on the canvas |

Colours are taken from the canvas; the groupings in the table are my reading of them, not yours — the canvas does not label what each colour means.

## Reading the shape

- **B1** (*"can't fully be myself in my current environment and culture"*) is the hub — study branch, therapy branch, and the suffering branch all hang off it.
- **C7** is the second hub, and it is the only node that loops backwards into everything: back to **C2** *what is fulfillment?*, back to **C4**, forward to **C8**, and across into **B2**.
- Three edges are marked **conflict**: online vs. physical closeness, Netherlands vs. NTNU, explore-the-world vs. fulfilling-Norwegian-life. They are the same conflict at three scales.
- Part 1 and Part 2 are **not joined by any edge** on the canvas — they sit as separate regions, even though Part 1 asks whether feelings ground reasoning and Parts 2–3 are that question applied to a life.
- The final arrow, **C9 → C10**, points at an empty node.
