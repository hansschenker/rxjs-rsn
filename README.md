# RxJS Succinct Notation (RSN)

> A small vocabulary for describing the entire RxJS Reactive Computation Model.

RSN brings together the notation styles developed in our RxJS teaching and research projects: Cω-inspired type notation, functional notation, the minimal push abstraction, notification protocols, typed topology, operator signatures, pipeline composition, scheduling, state transitions, complete workflows and temporal notation.

The goal is to see the machine before studying its individual parts. Use the smallest notation that answers the question, and add detail only when needed.

**Status:** v0.2 — consolidated teaching notation with ASCII-first temporal extension (RSN-T), 2026-12-10. Examples target RxJS 7.8.2. RSN is an explanatory notation, not a new programming language or an official RxJS specification.

**Design principle:** ASCII-first for authoring; mathematical typography is optional. RSN complements TypeScript's compiler-facing signatures with human-readable type and policy descriptions. See [RSN-T and ASCII equivalents](#13-rsn-temporal-notation-rsn-t).

## Quick reference

| View | Notation | Question |
| --- | --- | --- |
| Value | `T` | What flows? |
| Cardinality | `T!  T?  T+  T*` | How many values? |
| Function | `T → R` | How is a value transformed? |
| Pull producer | `() → T` | How is a value requested? |
| Push consumer | `T → ()` | How is a value received? |
| Observable | `(T → ()) → ()` | What is the minimal push abstraction? |
| Cancellable Observable | `(T → ()) → Close` | How can a connection be closed? |
| Protocol | `next* (complete \| error)?` | Which notifications are legal? |
| Operator | `T* → R*` | How is a stream transformed? |
| Parameterized operator | `C → (T* → R*)` | How is behavior specialized? |
| Pipeline | `T* → U* → V* → R*` | How are transformations connected? |
| Higher-order pipeline | `T* → (R*)* → R*` | How are inner streams flattened? |
| Topology | `0→1, 1→1, N→1, 1→N, 1→0` | How many stream ports? |
| Scheduler | `d -> Action -> Close` | When is work executed? |
| Time | `t dt d @ Sch` | When do values occur and how is work scheduled? |
| Temporal operator | `d x Sch -> (T* -> T*)` | What duration and scheduler parameterize the policy? |
| Temporal condition | `dt >= d` | Has the specified duration elapsed? |
| Behavior | `S × E → S′ × A[]` | What happens on an incoming event? |
| Workflow | `∅ → T* → R* → ∅` | How do production, transformation and consumption connect? |

## Contents

1. [Cω-inspired type notation](#1-cω-inspired-type-notation)
2. [Functional notation](#2-functional-notation)
3. [Observable notation](#3-observable-notation)
4. [Protocol notation](#4-protocol-notation)
5. [Operator notation](#5-operator-notation)
6. [Pipeline notation](#6-pipeline-notation)
7. [Higher-order pipeline notation](#7-higher-order-pipeline-notation)
8. [Typed Dataflow Topology](#8-typed-dataflow-topology)
9. [Scheduler notation](#9-scheduler-notation)
10. [Reactive Operator Behavior](#10-reactive-operator-behavior)
11. [Complete workflow notation](#11-complete-workflow-notation)
12. [Teaching method](#12-teaching-method)
13. [RSN Temporal Notation (RSN-T)](#13-rsn-temporal-notation-rsn-t)

## 1. Cω-inspired type notation

Inspired by the Comega (Cω) stream/type vocabulary; the following symbols are our RSN conventions, not a claim that all are original Cω syntax.

| Symbol | Meaning |
| --- | --- |
| `T` | A value of type T |
| `T!` | Exactly one value occurrence |
| `T?` | Zero or one value occurrence |
| `T+` | One or more value occurrences |
| `T*` | Zero or more value occurrences |
| `T[]` | An array, carried as a single value when emitted |
| `T × R` | Product / pair |
| `T \| R` | Union |
| `T & R` | Intersection |
| `T → R` | Function |
| `()` | Unit; approximated by void in effect signatures |

In reactive context, `T*` denotes an Observable of T. These cardinalities describe next-value occurrences on a connection, not its completion time, success, sharing or termination guarantees. A stream that never terminates may produce no values.

| Reactive notation | Interpretation |
| --- | --- |
| `T*` | Observable of T |
| `(T*)*` | Observable of Observables |
| `(T[])*` | Observable of arrays |
| `(T × R)*` | Observable of pairs |
| `T* × R*` | A pair of Observables |
| `(T \| R)*` | Observable of union values |

### Values moving over time

A next-value trace can be described as:

```text
[(t₀, a₀), (t₁, a₁), …]     with t₀ ≤ t₁ ≤ …
```

The timestamps describe observations relative to a chosen clock or scheduler; they are not necessarily fields in the emitted values. Equal timestamps are possible, with sequence order retained. A trace may be finite or infinite. Completion, error and cancellation require additional lifecycle information. An Observable is a description of a computation, not a materialized list of its future values.

## 2. Functional notation

| Notation | Meaning |
| --- | --- |
| `T → R` | Transformation |
| `() → T` | Producer / pull step (minimal) |
| `T → ()` | Consumer |
| `() → ()` | Action |
| `T → R → S` | Curried function, T → (R → S) |
| `T → (() → R)` | Closure returning a function |
| `(T → R) → (T → R)` | Function transformer |

Business logic lives in the supplied functions. Reactive operators arrange the movement, selection, coordination and lifetime of values.

## 3. Observable notation

### Minimal push abstraction

```text
Consumer<T>   = T → ()
Observable<T> ≈ (T → ()) → ()
```

A push computation accepts a consumer and may deliver values to it over time.

```text
Pull step      () → T
Pull factory   () → (() → T)

Push consumer  T → ()
Push producer  (T → ()) → ()
```

This is the essence of the push direction, not a complete Iterator or RxJS Observable interface. It does not encode time, repeated delivery, protocol, cancellation or sharing in the type alone.

### Cancellation

```text
Close         = () → ()
Observable<T> ≈ (T → ()) → Close
```

### Full notification lifecycle

```text
Observer<T,E> = (T → ()) × (E → ()) × (() → ())
Observable<T> ≈ Observer<T,E> → Close
```

The Observer product consists of next, error and complete. Close abstracts unsubscription. In RxJS the subscription returns a Subscription, which has more capabilities than this minimal Close function. Closing a subscription stops downstream delivery and invokes applicable teardown; stopping underlying external work requires that the source supports and wires cancellation.

## 4. Protocol notation

```text
Notification<T,E> = Next(T) | Error(E) | Complete

next* (complete | error)?
```

For each connection: zero or more next notifications, optionally followed by exactly one terminal notification. Nothing is delivered after termination. A nonterminating stream is also legal (all finite prefixes obey the protocol). Unsubscription is an execution event, not a downstream complete notification.

```text
──●──●──●──|        completion
──●──●──●──#        error
──●──●──●──…        ongoing / no terminal notification yet
```

## 5. Operator notation

An operator transforms one Observable description into another:

```text
Operator              = T* → R*
ParameterizedOperator = C → (T* → R*)
```

C represents parameterization: a function, count, duration, comparator, seed, notifier or execution option.

| Operator | Succinct teaching signature |
| --- | --- |
| map | `(T → R) → (T* → R*)` |
| filter | `(T → Bool) → (T* → T*)` |
| take | `Count → (T* → T*)` |
| scan | `(S × T → S) → S → (T* → S*)` |
| debounceTime | `d -> (T* -> T*)` |
| mergeAll | `(T*)* → T*` |
| switchMap | `(T → R*) → (T* → R*)` |
| combineLatest (creation/combinator) | `A* × B* → (A × B)*` |
| share | `T* → T*` (default parameterization applied) |
| bufferCount | `Count → (T* → (T[])*)` |
| windowCount | `Count → (T* → (T*)*)` |

These signatures omit secondary arguments and overloads, e.g. index, scheduler, concurrency and configuration. A curried teaching signature need not match the JavaScript call syntax exactly.

A type describes the shape of a transformation, not its execution policy. filter, take, debounceTime and share can all have the same external stream type.

## 6. Pipeline notation

A pipeline is a composition of stream transformers.

### Level 1 — Essential type (external view)

```text
T* → R*
```

A single operator and an entire unary pipeline have the same external type shape.

### Level 2 — Composition (stage view)

```text
T* → U* → V* → R*
```

Here arrows are successive stream-processing stages, not a curried function type.

### Level 3 — Named composition (operator view)

```text
T* ──map(f)──▶ R* ──filter(p)──▶ R* ──take(5)──▶ R*
```

The type describes what flows and the named arrow identifies the operator policy.

### Level 4 — Functional composition (algebraic view)

```text
F : T* → U*
G : U* → V*
H : V* → R*

Pipeline = H ∘ G ∘ F
Pipeline : T* → R*
```

Given a source s, the descriptions produced by s.pipe(F, G, H) and H(G(F(s))) express the same composition.

### Level 5 — Expanded push notation (first-principles view)

```text
Observable : (T → ()) → ()

Operator / Pipeline :
((T → ()) → ()) → ((R → ()) → ())
```

With lifecycle and cancellation:

```text
(Observer<T,E> → Close) → (Observer<R,E′> → Close)
```

A pipeline transforms one push computation into another. Constructing the pipeline is not the same as connecting it. For a cold source, subscription activates independent execution; a shared or externally live source may already be active.

## 7. Higher-order pipeline notation

```text
T* ──projection──▶ (R*)* ──flattening policy──▶ R*
```

| Operator | Conceptual decomposition | Policy |
| --- | --- | --- |
| mergeMap | map → mergeAll | Allow overlap (up to configured concurrency) |
| switchMap | map → switchAll | Only latest; unsubscribe previous inner |
| concatMap | map → concatAll | Queue and subscribe sequentially |
| exhaustMap | map → exhaustAll | Ignore while busy |

```text
(T → R*) → (T* → R*)
```

All four share an external type. The distinguishing information is the policy over time.

The decomposition expresses the conceptual projection and flattening structure, not unconditional implementation equivalence. For example exhaustMap does not invoke the projection for ignored values, and concatMap defers projection of queued values. map(f) followed by exhaustAll/concatAll invokes f earlier or for additional values, which matters if f throws, has effects or captures changing state. mergeMap with bounded concurrency has a similar projection-timing distinction.

## 8. Typed Dataflow Topology

Port counts describe the structure, not the number of emitted values.

```text
Production       ∅ → T*             0 → 1
Transformation   T* → R*            1 → 1
Combination      A* × B* → R*       2 → 1
Distribution     T* → T* × T*       1 → 2
Consumption      T* → ∅             1 → 0
```

`∅` means no stream port here, not the empty Observable, void or the TypeScript never type. An N-input or N-output topology generalizes the corresponding binary topology. Distribution does not by itself imply shared execution: branching a cold description can create independent subscriptions unless sharing is made explicit.

| Structural transformation | Notation |
| --- | --- |
| Buffering | `T* → (T[])*` |
| Windowing | `T* → (T*)*` |
| Higher-order projection | `T* → (R*)*` |
| Flattening | `(T*)* → T*` |

## 9. Scheduler notation

```text
Action   = () → ()
Close    = () → ()

Schedule = Action → Close
Schedule = d -> Action -> Close
```

Fully expanded immediate/default scheduling abstraction:

```text
(() → ()) → (() → ())
```

A scheduler determines when and in what execution context work is scheduled. Close models cancellation of pending scheduled work. This is a teaching abstraction; actual RxJS SchedulerLike and scheduled actions also support scheduler time, state and rescheduling. Cancellation cannot undo an action that already ran.

Time originates from sources or clocks/schedulers. Operators use them to impose temporal policies. In ASCII RSN-T, `d` is the specified duration and `Sch` is the scheduler; see [Section 13](#13-rsn-temporal-notation-rsn-t).

## 10. Reactive Operator Behavior

The ROB-SN view (Reactive Operator Behavior — Set Notation) describes the internal machinery:

```text
f : S × E → S′ × A[]
f(S, E) = (S′, A[])
```

| Symbol | Meaning |
| --- | --- |
| S | Current state |
| E | Incoming event |
| S′ | Next state (same state space S) |
| A[] | Ordered sequence of actions |

The event space may include upstream next/error/complete, timer events, inner notifications and unsubscription. Actions can include emitting, subscribing, unsubscribing, scheduling, cancelling timers or terminating. State is local to a connection unless a sharing policy explicitly changes its scope.

Example: take(2), for next(x) events while active:

```text
(0, next(x)) → (1, [emit(x)])
(1, next(x)) → (2, [emit(x), complete, closeUpstream])
```

This is a pedagogical transition sketch, not the complete RxJS implementation; a complete model must address early completion, errors, reentrancy, synchronous sources and unsubscription.

**Operator = State Transition + Action Policy**

Mealy state machines, reactive BDD and trace-based verification offer complementary ways to describe and test this behavior.

## 11. Complete workflow notation

```text
ENTER              PIPELINE            EXIT
Production         Transformation      Consumption

∅ ─────────▶ T* ─────────────────▶ R* ─────────▶ ∅
```

The workflow connects a source description to transformation policies and an effect. Activation, cancellation and sharing belong to the execution model.

### Example — live search

```text
∅
 → Query*          query source
 → Query*          debounceTime(300ms)
 → Query*          distinctUntilChanged
 → (Result*)*      map(search)
 → Result*         switchAll
 → Result*         share
 → ∅               render
```

This is the conceptual structure; the code uses switchMap to combine projection and latest-only flattening.

- Values: queries become results; RxJS does not interpret their domain meaning.
- Time: wait for a 300 ms gap in queries, subject to debounceTime's completion behavior.
- Cancellation: a new accepted query unsubscribes the previous inner search; aborting actual I/O depends on the search source.
- Concurrency: only the latest inner is connected.
- Sharing: share multicasts a connected search execution to overlapping subscribers, without replay by default.
- Activation: connecting a subscriber starts cold upstream execution; live UI events occur independently.
- Termination: an uncaught search or source error terminates the workflow; use a recovery policy when required.

```typescript
import {
  debounceTime,
  distinctUntilChanged,
  share,
  switchMap
} from 'rxjs';

// Given query$: Observable<Query>,
// search: (query: Query) => Observable<Result>,
// render: (result: Result) => void.

const results$ = query$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(search),
  share()
);

const subscription = results$.subscribe(render);

// On view destruction:
// subscription.unsubscribe();
```

### Example — state remembers

```text
Action* ──scan(update, initialState)──▶ Model*
        ──shareReplay(1)──────────────▶ Model*
        ──render─────────────────────▶ ∅
```

For a lifecycle-bound state stream, explicitly select the replay and connection policy (for example shareReplay({ bufferSize: 1, refCount: true })). scan remembers the accumulated state per connection; shareReplay makes the latest emitted model available to later subscribers within the replay lifecycle. Neither guarantees that the initial state is emitted before the first action; use startWith when required.

## 12. Teaching method

Use **Intuition → Specification → Verification**.

1. Identify the players and what moves over time.
2. Write the Cω-inspired stream types.
3. Identify the topology and name each pipeline stage.
4. Select the execution policies: time, concurrency, cancellation, sharing, recovery and termination.
5. Specify transitions and actions where type signatures alone are insufficient.
6. Verify behavior with notification traces, marble tests and invariants.
7. Implement using RxJS last.

A useful exercise is to compare filter, take, debounceTime and share. Their identical outer type, T* → T*, reveals why an operator signature is necessary but insufficient to specify reactive behavior.

## 13. RSN Temporal Notation (RSN-T)

### ASCII-first design principle

RSN is a human-readable companion to the compiler-facing TypeScript signatures on RxJS.dev. The authoring notation should work in plain text, Markdown, TypeScript comments, JSON-based Reactive Knowledge Units and LLM prompts. Mathematical typography is an optional presentation style, not a prerequisite.

The existing mathematical examples remain valid. Use these equivalent ASCII spellings for authoring:

| Mathematical | ASCII | Meaning |
| --- | --- | --- |
| `→` | `->` | Function or transformation; successive stage in a pipeline view |
| `×` | `x` | Product / together with |
| `∅` | `none` | No stream port (not EMPTY) |
| `′` | `'` | Updated version |
| `≈` | `~=` | Conceptual approximation |
| `∘` | `compose` | Function composition (outermost function first) |
| `…` | `...` | Continuation |
| `≥` | `>=` | At least |

The ASCII `x` is a product operator when used between expressions (with spaces), not multiplication. In a function type, arrows associate to the right; in a pipeline view they denote successive stages. Named pipeline arrows can be written `--map(f)-->`. Existing cardinality, grouping, unit, union, intersection and array symbols are already ASCII.

### 13.1 Time alphabet

| ASCII | Optional mathematical style | Meaning | Example |
| --- | --- | --- | --- |
| `t` | t | Point in time on a chosen clock | 1000 ms |
| `dt` | Δt | Measured elapsed duration | 450 ms |
| `d` | τ (tau) | Specified duration parameter | 300 ms |
| `@` | @ | Occurrence at a point in time | `a @ t` |
| `Sch` | Σ (sigma) | Scheduler | asyncScheduler |

**dt is measured. d is specified.** They describe durations in compatible units, usually milliseconds with the default RxJS time scheduler. The letters t, dt and d denote temporal quantities; in a signature d abbreviates the type of the supplied duration. Sch denotes the scheduler parameter/type.

```text
a @ t                       occurrence
dt = t2 - t1                elapsed time
t + d                       future deadline
dt >= d                     temporal condition

d -> T*                     temporal production (general shape)
d -> (T* -> T*)             temporal transformation
d x Sch -> (T* -> T*)       scheduler-aware transformation
```

An Observable is a description of a reactive computation, not a stored trace. One possible next-value trace of a connection is:

```text
T* ~= [a0 @ t0, a1 @ t1, a2 @ t2, ...]
       where t0 <= t1 <= t2 <= ...
```

This shorthand describes a trace, not a type equality. Timestamps annotate observed occurrences; they need not be part of the payload. Simultaneous timestamps retain their notification order. The complete trace also needs lifecycle events. Time comes from sources and clocks/schedulers; operators select temporal policies.

### 13.2 debounceTime — from type to temporal policy

**Level 1 — Type signature**

```text
d -> (T* -> T*)
```

A duration parameterizes a stream transformation. The value type is unchanged, but not necessarily the number of emitted values.

**Level 2 — Named temporal transformation**

```text
T* --debounceTime(d)--> T*
```

**Level 3 — Temporal intention**

```text
T* --latest after silence >= d--> T*
```

Read: emit the latest pending value once the source has been silent for the specified duration. On normal source completion, flush a pending value immediately instead of waiting.

**Level 4 — Occurrence and scheduler**

```text
a @ t -> a @ (t + d)
         if no newer value arrives before the scheduled emission

d x Sch -> (T* -> T*)
```

The first expression is an idealized normal-operation rule for a source that stays open and a scheduler that executes on time, not an unconditional type or timing guarantee. A newer value supersedes the pending one and sets a new deadline. At equal timestamps, event/scheduler ordering determines which action runs first. Real scheduler execution can occur later than its deadline.

### 13.3 Example — values moving over time

```text
d = 300 ms

Input:   A @ 0, B @ 100, C @ 200, D @ 700
Output:  C @ 500, D @ 1000
```

```text
time (ms)   0   100 200 300 400 500 600 700 800 900 1000
source      A   B   C                   D
output                          C                   D
```

A and B are superseded. C and D survive their silence periods. The source stays open throughout the example; the clock is idealized.

Contrast with delay:

```text
delay(d)          a @ t -> a @ (t + d)     every next value
debounceTime(d)   a @ t -> a @ (t + d)     latest pending value
```

Both have the signature `d -> (T* -> T*)`, but their temporal policies differ. These expressions concern next notifications under normal operation, not terminal notification timing.

### 13.4 Temporal behavior and lifecycle (ROB-SN)

```text
S x E -> S' x A[]
```

Conceptually the state remembers the latest pending value and its deadline, if any. The scheduler supplies the timing events; the operator selects the response.

| Incoming event | Action policy |
| --- | --- |
| `next(a) @ t` | Remember a and set deadline to t + d |
| New value before pending emission | Supersede the pending value and move the deadline |
| Scheduled check with `dt >= d` and a pending value | Emit that value and clear pending state |
| Scheduled check with `dt < d` | Wait until the updated deadline |
| complete | Emit pending value, if any, then complete and release scheduled work |
| error | Discard pending value, propagate error and release scheduled work |
| unsubscribe | Cancel scheduled work and discard pending value without downstream completion |

This is a policy model for RxJS 7.8.2, not a claim that the implementation allocates a fresh timer for each incoming value. It can reuse a scheduled action and reschedule when the latest deadline has moved. State and scheduled work belong to the connection; debounceTime introduces no implicit sharing.

### 13.5 Temporal operator family

| Operator | Essential ASCII signature | Principal temporal policy |
| --- | --- | --- |
| debounceTime | `d -> (T* -> T*)` | Latest after silence |
| throttleTime | `d -> (T* -> T*)` | Emit first, then suppress for d (default leading behavior) |
| auditTime | `d -> (T* -> T*)` | Latest at the end of an event-triggered interval |
| sampleTime | `d -> (T* -> T*)` | Sample the latest new value periodically |
| delay | `d -> (T* -> T*)` | Shift each next value by d |
| bufferTime | `d -> (T* -> (T[])*)` | Collect values over time intervals |
| windowTime | `d -> (T* -> (T*)*)` | Group values into temporal streams |
| interval | `d -> N*` | Produce an increasing counter periodically, first after d |
| timer (one-shot) | `d -> N!` | Emit 0 once after d and complete, if not cancelled |
| timeInterval | `T* -> (dt x T)*` | Attach elapsed time since subscription or previous next |
| timestamp | `T* -> (t x T)*` | Attach the occurrence time |

N denotes a non-negative integer. The signatures abstract away options and overloads. timer's exactly-one cardinality assumes normal uncancelled execution; cancellation can prevent its emission. The product forms for timeInterval and timestamp describe the conceptual pair; RxJS emits objects with interval/value or timestamp/value properties. Scheduler-dependent time measurements are relative to the selected clock, not necessarily wall-clock timestamps.

### 13.6 Verification and implementation

With RxJS TestScheduler, verify a burst of values, an isolated value, a newer value before the deadline, completion before the deadline, error before the deadline, unsubscription and explicitly ordered same-frame events. Test separate subscriptions independently unless an explicit sharing policy is applied.

```typescript
import { asyncScheduler, debounceTime } from 'rxjs';

// Given source$: Observable<T>.
const quiet$ = source$.pipe(
  debounceTime(300, asyncScheduler)
);

// Connecting activates the pipeline for a cold source.
// The subscription owns cancellation of scheduled work.
const connection = quiet$.subscribe(render);
// On teardown: connection.unsubscribe();
```

Reference: [debounceTime API](https://rxjs.dev/api/operators/debounceTime) and [RxJS 7.8.2 implementation](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/debounceTime.ts).

### 13.7 Unified dimensions of RSN

| Dimension | Question | ASCII notation |
| --- | --- | --- |
| Type | What flows? | `T` |
| Cardinality | How many values? | `* + ? !` |
| Topology | Where do values flow? | `-> x` |
| Time | When do values flow? | `t dt d @ Sch` |
| Behavioral policy | What rules govern the computation? | Named policies and `S x E -> S' x A[]` |

**ASCII for authoring. Mathematical notation for presentation. RSN semantics for understanding.**

## Related projects

- [rxjs-from-first-principles](https://github.com/hansschenker/rxjs-from-first-principles) — the Reactive Computation Model and its foundations.
- [rxjs-ts-shorthand-notation](https://github.com/hansschenker/rxjs-ts-shorthand-notation) — compact type signatures.
- [rxjs-tdt](https://github.com/hansschenker/rxjs-tdt) — Typed Dataflow Topology.
- [rxjs-operator-behavior-set-notation](https://github.com/hansschenker/rxjs-operator-behavior-set-notation) — formal transition/action notation.
- [rxjs-operator-mealy-tuples](https://github.com/hansschenker/rxjs-operator-mealy-tuples) — operator state-machine semantics.
- [rxjs-semantic-topology](https://github.com/hansschenker/rxjs-semantic-topology) — connected reactive semantic knowledge.
- [rxjs-ops](https://github.com/hansschenker/rxjs-ops) — operator semantics.
- [rxjs-rag](https://github.com/hansschenker/rxjs-rag) — reactive knowledge units and retrieval.
- [rxjs-construction-engine](https://github.com/hansschenker/rxjs-construction-engine) — constructing executable reactive workflows.

RSN is a compact human-readable companion to these projects. It is not a replacement for their formal behavioral specifications, semantic knowledge or executable tests.

## Authors and acknowledgement

Hans Schenker — concept, direction and RxJS teaching research.

ChatGPT (OpenAI, GPT-6.2) — co-author and main contributor to the consolidation and exposition of RSN.

---

```text
T    *    x    ->    ()
t    dt   d    @     Sch
```

Values, streams, composition, computation and time.

**The domain can change. The RxJS machine stays the same.**
