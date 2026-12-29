# ORIC • Technical overview
December 2026 · Design and verification notes for the private v2.70 prototype

Can the engine preserve the intended decision when the timing, order or reliability of the evidence changes? That is the maintenance question this guide should help answer. For the historical terminology, read the [edition note](README.md#edition-note).

**Observed** means reproduced offline or read in the working source. **Required** describes a rule against which the prototype can fail. **Proposed** marks work whose integration remains open. This documentation repository contains no executable engine.

## 1. Follow one decision

The gate turns bullish. Two pulses arrive in the same direction, one from a fast timeframe and one from a slow one. Later, the receiver gets a retry of the fast one.

An **intent** is an order on arrival, before the risk checks and before the exchange. Every intent is an order in its own right. None of them confirms another.

| Input | Intended interpretation |
|---|---|
| Gate | Set direction. With gate trading enabled, also evaluate one buy intent. |
| First fast pulse | Evaluate its own buy intent. |
| First slow pulse | Evaluate independently even if the timestamp matches the fast pulse. |
| Verified retry | Retain the delivery record. Do not generate another intent. |
| Pulse against the gate | Refuse it. It does not turn the position. |
| Pulse before the first gate | Refuse it. There is no direction yet to agree with. |

The expected count is three intents with gate trading enabled. We cannot infer the number of submitted orders or fills from that count. A risk limit can decline an add. A pending entry can leave a later intent unresolved. Treating every receipt as an order would overcount retries. Requiring all timeframes to agree would silently change accumulation into confirmation.

**Observed.** v2.70 delivers two of the three. The slow pulse is dropped when its timestamp matches the fast one. A retry of the gate counts as a new order. Pulses against the gate, or before it, are refused as intended.

### The three signals

1. **Regime** supplies directional context. One selected timeframe supplies the gate.
2. **Pulse** supplies an opportunity to act. A gate alert can also produce a pulse. A separate timeframe does not need a second pulse as proof.
3. **Position truth** constrains which actions are possible. A local expectation cannot establish an exchange fill.

Each meaning has its own job. One alert can carry more than one meaning. The interpretation of Chapter 1 should be challenged if a reviewer cannot trace each action back to its source.

## 2. Timing and identity

**Observed.** The recorder retains separate receipts. The indicator's event label combines timeframe with bar opening time. It omits instrument and source. The v2.70 order path can suppress distinct pulses with the same side and bar. A repeated gate can add exposure. A delayed older gate can overwrite a newer direction. After a restart the gate is forgotten, so every pulse is refused until the next gate alert, or until someone sets the gate by hand. The memory of earlier alerts is gone as well, so a retry after a restart counts again.

**Required.** Retain source, instrument, timeframe, event identity, side and original timing evidence. Compare content within its source and instrument. A conflicting side under an existing identity warrants investigation. A duplicate delivery and two simultaneous opportunities must remain distinguishable after restart.

Bar open, bar close, send time and receipt time answer different questions. Two candles of different length can close together despite opening at different times. Record whether the close was supplied or estimated.

**Proposed.** Test gate-first evaluation for a shared decision time. Measure latency before setting any delay. Keep protective actions outside any entry queue. Compare both arrival orders and record which intents were considered, declined or left unresolved.

## 3. Position and order evidence

The prototype holds a single net position per instrument. **Observed:** when the exchange reports two opposing legs, it treats the position as unknown and opens nothing new.

| Evidence | Required response | Failure to test |
|---|---|---|
| Verified flat, no pending exposure | Evaluate a permitted opening | Local state is stale |
| Matching position | Evaluate an add using observed size and protection | Requested quantity exceeds filled quantity |
| Opposing position | Separate the reducing leg from the new opening. Confirm closure before considering the opening | A timeout is mistaken for closure |
| Unknown or inconsistent position | Preserve protection, reconcile and suspend new exposure | An empty or ambiguous response is treated as flat |
| Accepted order, fill unknown | Preserve pending intent and reconcile before increasing exposure | A retry submits a second full entry |

**Observed.** A synthetic false flat cleared the protective order and trade record while the fake exchange still held a position. In another injected case, the exception for an unreadable position preserved protection, while a literal unknown side was normalised to flat. The prototype's own position reader never passes that word on, so the fault is dormant. A third case does pass through it. When the side is missing and the size arrives as a plain number, a short is read as a long, and the protective order lands on the wrong side. Those inputs were injected locally. They do not establish what a particular venue returns.

**Required.** A retry limit can raise an alarm. It cannot prove the position closed. A standing stop can conflict with a reported flat and can also outlive a manually closed position. Test both. Reconcile orders, fills and fresh position evidence before clearing state or assigning a stop loss to the daily count.

## 4. Modes and the risk boundary

Modes change the response to an eligible intent. The current profiles include NORMAL, BUILD, SENTRY, SCALP, SWING and HYPE. Treat profile values as experimental. Chapter 2 of the Doctrine calls these modes moods. A mood that shifts by itself with the market is proposed. It would confer no independent authority.

**Observed.** The scaling path computes a target and checks protection before adding. Recorded size is reconciled from observed contracts. An order acknowledgement can still precede visibility of a fill. No mode switches the stop off. All six kept it in offline tests, and a deleted stop came back. The false flat in section 3 still removes it. After three full stops in one day, the prototype opens nothing new until the next day.

**Required.** After a change in size, compare the actual position with the side, amount and state of protective orders. Do not claim continuous protection from a configuration flag. Test stop rejection, partial fills, trailing replacement, manual closure and recovery after restart. A restriction on new exposure must leave a route to reduce existing risk.

**Proposed.** Before multiple instruments share an account budget, test simultaneous requests against a single reserved limit. No claim is made here for multi-venue operation, hedge execution or an optimal scaling ratio.

## 5. Observer, Ghost and human authority

**Observer may constrain. Human may override. Ghost never executes.**

The two internal perspectives can disagree about the same evidence. The Observer is intended to register the tension independently of the engine’s verdict. External reviewers examine development decisions. They have no runtime privileges.

The proposed first integration is JOURNAL. The engine can proceed under its existing controls if observation fails. Record when the Observer received its input and when its view became available. A late observation must remain distinguishable from a prediction made before execution. Constraining an order comes later, in a mode called ARMED, and only when the human has switched it on. The human can always override it, and owns the result.

The [Doctrine](Doctrine%20of%20ORIC.md), Chapters 6 and 9, supplies the longer contract. The seven Thought Mirror fields retain the origin of a thought, its salience, articulation, competing interpretations, action options, felt response and timing. REINFORCE, REWRITE and MEDITATE describe possible assessments. In JOURNAL none changes an order. Threshold reachability still needs testing against the chosen scorer.

The Ghost is designed as an append-only, consent-bound, auditable, forkable, non-executive and truth-anchored record. The entry format is in the [Symposium Paper](Symposium%20Paper.md), section 7.2. A mutable development notebook and a capture log serve narrower purposes. Neither demonstrates enforcement of that contract. Preserve the initial view, subsequent evidence and later interpretation separately. When later evidence contradicts a confirmed result, append the correction and withdraw the result. Do not edit the earlier entry.

## 6. What must stay true

Unchanged from the March 2026 edition.

1. Exchange truth is authoritative — reality always vetoes inference.
2. Ghost is non-executive under all conditions — no exceptions.
3. Semi-Question (؟) is a valid action state — ambiguity is allowed.
4. Tracks must not impersonate each other — separation is sovereignty hygiene.
5. Contracts are explicit — append-only changes, forkable interpretations, auditable boundaries.
6. Human override is eternal — sovereignty cannot be automated away.

Added in December 2026.

7. Confirmed knowledge is revocable — new evidence can withdraw its authority, never its history.

If these survive, ORIC survives.

## 7. What would count as progress?

| Check | Evidence still needed |
|---|---|
| Signal fidelity | Match closed chart events, source alert log and captured receipts across a full cycle. Include a withheld or missing signal. |
| Execution integrity | Replay retries, stale gates, partial fills, false flats and restarts. Account for all changes in orders, exposure, stops and counters. |
| Observer isolation | Compare identical runs with and without JOURNAL. Inject timeout, failure and an unwritable log. Require unchanged execution decisions and no extra exchange requests. |
| Observer usefulness | Compare against a simple baseline with outcomes specified before the run. Keep abstentions and contradictory cases. |
| Venue compatibility | Verify actual account mode, instrument units and protective order semantics separately from fake-exchange results. |

The modular extraction preserved behaviours that later tests exposed as defects. Passing a regression suite answers whether selected behaviour changed. For every future change, also ask whether the behaviour deserved to survive.
