# ORIC
*Real-Time Consciousness at the Edge of Signal and Action*

What happens between noticing something and deciding what it means?

Suppose a system believes it holds a position. It asks the exchange. The reply says the position is gone. A protective order still appears to be active. Which piece of evidence gives the system permission to remove that protection?

In one offline test, a single false reading was enough. The engine cancelled the stop. The simulated position was still there.

That uncomfortable example is one way into ORIC. It gives a philosophical question an observable consequence. What does a system allow itself to do while it still has grounds for doubt?

## Why start in markets?

A decision leaves traces. We can compare the signal we received, the action we intended, the order we sent and the position that remained. They can all tell different stories. Trading gives us a place to investigate those differences. Whether the method transfers to other domains is an open research question.

This repository contains the writing behind the project. There is no code here. The engine stays on a local machine while it is being tested, and the development journal is private.

## The words worth keeping

**The Temporal Slit** is the interval in which something has registered and its meaning is still taking shape. Sometimes by the time you can name a question, you have already acted on an answer.

**The Semi-Question (؟)** marks that earlier moment. You don't yet know if what you're holding is a question, or an answer that arrived before you recognized the question it resolves. It gives us somewhere to put a perception we cannot yet classify. In the example above, we can name the conflict and preserve protection while we investigate. An unresolved question can still have a precise operational consequence.

**Justment** brings three questions together. Does the move align with what I am becoming? What gives me just cause to make it? Can I own the decision and its consequences without borrowing a verdict from the room?

**Radical Responsibility** is the vow that no external court exists. You own every action and every consequence. That reaches into the record we leave behind. Write down what you believed while you could still have been wrong. When the result arrives, let it challenge that first account. Keep both.

## One project, three tracks

| Track | Work | Question |
|---|---|---|
| A · Engine | Execution and risk in a changing environment | What happened when the system acted? |
| B · Doctrine | The vocabulary, principles and their limits | Why did we give the system that permission? |
| C · Observer and Ghost | Independent observation and a history of decisions | What evidence would make us reconsider? |

Within the proposed design, two perspectives look at the same situation. **Oric** leans towards moving, **Cinder-Ella** towards protecting. Each reaches its own reading, and either may conclude against its own leaning. The Observer can register the tension between them. The Ghost preserves the record without acquiring authority over the next decision. Modes let behaviour vary without turning every variation into a separate agent.

The rule between them has not changed: **Observer may constrain. Human may override. Ghost never executes.**

## The three signals

| | Signal | What it tells us |
|---|---|---|
| **Why** | The gate: bullish or bearish | Which direction we trade |
| **What** | An order: buy or sell | That there is something to do now |
| **Reality** | The position: long, short or flat | What the exchange really holds |

No signal does two jobs. **Reality overrides belief. Always.**

## Edition note

The [March 2026 edition](https://github.com/FleaVirus/Oric/tree/3e5df63cac9b63dbfa10a35ab8b9535ce09662c2) describes a directional gate that supplies context only. A later clarification from Stefan matters when reading the personal account and the earlier trading narrative. Chapter 1 of the Doctrine has been brought in line with it.

**One alert can carry two signals.** The gate's alert first sets the direction. Then it is also an order. Every other activated timeframe sends its own order, as long as it agrees with the gate. No order has to wait for another one to confirm it. An order that reaches the engine is not yet a trade: the risk rules can refuse it, and the exchange still has to fill it.

This distinction took time to recover. A developer trying to eliminate duplicate deliveries could easily discard two genuine signals that happened to share a timestamp. The test worth keeping is whether the revised rule preserves both orders while recognising a retransmission. Read the [technical overview](Oric%20Tech%20Overview.md) for the limits of the current implementation.

The March edition also allowed a mode to suppress its guards. Today no mode may switch off the stop. That is a rule, not a guarantee. The example at the top shows how it can still fail.

**What was confirmed can be taken back.** Knowledge is confirmed within the limits of the evidence available at the time. Subsequent evidence may revoke its authority without erasing its history. The Ghost still never rewrites an entry. A later entry takes back what an earlier one concluded, and both stay. Worded by Geri, from the panel, and approved by Stefan on 29 December 2026.

## Choose a way in

- **Follow the argument.** Begin with [In My Own Words](ORIC_IN_HIS_OWN_WORDS.md), then the [Architect Manifesto](Oric%20Architect%20Manifesto.md). Read Chapters 1, 6 and 9 of the [Doctrine of ORIC](Doctrine%20of%20ORIC.md) together. Return to Chapter 13 after you have found something you disagree with.
- **Trace a decision.** Start with the [technical overview](Oric%20Tech%20Overview.md). Compare the roles in [The Symbolic Trinity](Symbolic_Trinity.md). Ask which component can change the world and which can only describe it.
- **Meet the voice.** [Oric the Sage](Oric%20the%20Sage%20-%20Field%20Notes.md) is the mythic side of the same project, written as field notes.
- **Challenge the research.** Read [Ikigai](oric_ikigai.md) and the [Symposium Paper](Symposium%20Paper.md). Pick one prediction and name an observation that would count against it. Treat the language of consciousness as a research question.

## Evidence and limits · December 2026

The private v2.70 prototype has been exercised offline against a simulated exchange. Tests also exposed unresolved cases involving stale position data, duplicate alerts, event ordering, restarts and unconfirmed fills. The recorder is a separate observation tool. Integrated Observer behaviour and live venue compatibility remain open. No return or performance claim follows from these tests. Nothing here is financial advice. Trading with leverage can lose everything you put in.

## Origins

Stefan Piros · FleaVirus

ORIC grew out of a long conversation between Stefan and a panel of AI systems that proposed, doubted and disagreed: Dudeman (Grok), Geronimo (GPT), Cloud (Claude), Vesper (Gemini) and Slit (DeepSeek). Stefan carried the words between them, and had the last one.

*In memory of BUD, Stefan’s original collaborator on the signal logic.*

If you return here after the details have faded, begin with the false reading at the top. Ask what the system knew at the instant it acted, and what you only learned afterwards. That distance is still part of the work.

**What wants to be aligned next؟**
