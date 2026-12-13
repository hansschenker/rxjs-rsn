# RxJS Succinct Notation (RSN)

> A small vocabulary for describing the entire RxJS Reactive Computation Model.

RSN brings together the notation styles developed in our RxJS teaching and research projects: Cω-inspired type notation, functional notation, the minimal push abstraction, notification protocols, typed topology, operator signatures, pipeline composition, scheduling, state transitions, complete workflows, temporal notation and compositional temporal policy notation and sensitivity notation.

The goal is to see the machine before studying its individual parts. Use the smallest notation that answers the question, and add detail only when needed.

**Status:** v0.4 — Sensitivity Algebra (RSN-S), 2026-12-13, building on the v0.3 ASCII-first temporal policy extension (RSN-TP) and RSN-T. Examples target RxJS 7.8.2. RSN is an explanatory notation, not a new programming language or an official RxJS specification.

**Design principle:** ASCII-first for authoring; mathematical typography is optional. RSN complements TypeScript's compiler-facing signatures with human-readable type and policy descriptions. See [RSN-T and ASCII equivalents](#13-rsn-temporal-notation-rsn-t) and [RSN-TP](#14-rsn-temporal-policy-notation-rsn-tp) and [RSN-S](#15-rsn-sensitivity-algebra-rsn-s).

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
| Temporal policy | `[!\|--\|!]*` | Which values are emitted at the interval boundaries? |
| Combined operator expression | `d [!\|--\|!]* (T* -> T*)` | What are the parameter, principal policy and stream type? |
| Sensitivity | `a`, `T`, `a + T`, `-`, `?` | Which dimension governs the policy? |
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
14. [RSN Temporal Policy Notation (RSN-TP)](#14-rsn-temporal-policy-notation-rsn-tp)
15. [RSN Sensitivity Algebra (RSN-S)](#15-rsn-sensitivity-algebra-rsn-s)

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

A type describes the shape of a transformation, not its execution policy. filter, take, debounceTime and share can all have the same external stream type. RSN-TP (Section 14) adds a compositional policy expression, keeping the underlying type signature intact.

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

Type signatures describe the value flow. The additional RSN-TP column exposes the principal temporal policy. Read the symbols using the [policy alphabet and grammar in Section 14](#14-rsn-temporal-policy-notation-rsn-tp).

| Operator | Essential ASCII signature | RSN-TP policy | Principal temporal policy |
| --- | --- | --- | --- |
| debounceTime | `d -> (T* -> T*)` | `(---\|!)*` | Latest after silence |
| throttleTime | `d -> (T* -> T*)` | `[!\|--]*` | Emit first, then suppress for d (default leading behavior) |
| auditTime | `d -> (T* -> T*)` | `[--\|!]*` | Latest at the end of an event-triggered interval |
| sampleTime | `d -> (T* -> T*)` | `(/\|+!)*` | Sample the latest new value at each periodic tick |
| delay | `d -> (T* -> T*)` | `@+` | Shift each next value by d |
| bufferTime | `d -> (T* -> (T[])*)` | `(/[])*` | Collect values into arrays over successive time intervals |
| windowTime | `d -> (T* -> (T*)*)` | `(/<>)*` | Open successive live temporal streams |
| interval | `d -> N*` | `(/n++)*` | Produce an increasing counter periodically, first after d |
| timer (one-shot) | `d -> N!` | `--0!` | Emit 0 once after d and complete, if not cancelled |
| timeInterval | `T* -> (dt x T)*` | `@dt` | Attach elapsed time since subscription or previous next |
| timestamp | `T* -> (t x T)*` | `@t` | Attach the occurrence time |

N denotes a non-negative integer. The signatures abstract away options and overloads. timer's exactly-one cardinality assumes normal uncancelled execution; cancellation can prevent its emission. The product forms for timeInterval and timestamp describe the conceptual pair; RxJS emits objects with interval/value or timestamp/value properties. Scheduler-dependent time measurements are relative to the selected clock, not necessarily wall-clock timestamps.

These are principal policy sketches, not complete operator specifications. The table uses the default leading configuration of throttleTime, non-overlapping default time windows for bufferTime and windowTime, a one-shot relative timer, and the standard periodic clocks. The same principal policy can describe operators with different renewal or termination rules. See Section 14.5.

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
| Sensitivity | What dimension governs behavior? | `a`, `T`, `a + T`, `-`, `?` |
| Behavioral policy | What rules govern the computation? | RSN-TP expressions and `S x E -> S' x A[]` |

**ASCII for authoring. Mathematical notation for presentation. RSN semantics for understanding.**

## 14. RSN Temporal Policy Notation (RSN-TP)

RSN-T tells us **when** a value occurs and how time parameterizes a computation. RSN-TP makes the principal temporal strategy visible inside the expression itself.

A user who reads T* can derive its value type and cardinality from its symbols. A user who reads a policy expression should likewise be able to derive its principal behavior from the policy alphabet.

### 14.1 Elementary policy alphabet

| Symbol | Meaning in policy context |
| --- | --- |
| `!` | Emission point |
| `\|` | Value / selection |
| `!\|` | Emit the first eligible value at the leading boundary |
| `\|!` | Emit the latest pending value at the trailing boundary |
| `--` | Fixed duration d with no downstream next emissions in the waiting phase |
| `---` | Silence: duration d with no upstream next arrivals |
| `[P]` | One fixed event-triggered interval policy P |
| `(P)` | Group a policy P |
| `*` | Repeat the preceding entire policy zero or more times |

Read from left to right. The order of the emission point and value symbols expresses first versus latest selection:

~~~text
!|      first / leading
|!      latest / trailing
!|--|!  first, wait, latest
~~~

The first/latest meaning belongs to the two-symbol combinations. A standalone ! or | is not a complete selection policy. In particular, trailing emission requires a pending value; it is not a duplicate of an already emitted leading value.

The symbols -- and --- are deliberately different:

~~~text
--       output restriction: no next emissions during fixed waiting
---      input condition:    no new next arrivals for d
~~~

Upstream values can still arrive during --; they can be ignored or remembered depending on the selection policy. Waiting is not itself a promise to discard input. For debounceTime, --- begins with a pending value and its deadline is reset by any newer value until silence lasts for d.

These are principal next-value policies, not descriptions of error, completion or unsubscription.

### 14.2 Grouping and policy cardinality

**Grouping determines scope. Cardinality follows grouping.**

~~~text
[P]       one interval policy
[P]*      repeat the entire interval policy zero or more times

(---|!)   one silence-selection cycle
(---|!)*  repeated silence-selection cycles
~~~

The repetition marker must appear outside the closing bracket or parenthesis. The earlier [P*] spelling is not the notation for repeating an entire interval.

| Expression | Meaning |
| --- | --- |
| `T*` | Zero or more values of type T |
| `(T x R)*` | Zero or more pairs |
| `(T*)*` | Zero or more streams |
| `(P)*` | Zero or more policy cycles |
| `[P]*` | Zero or more interval policy cycles |

Policy repetition expresses the possibility of repeated cycles while a connection remains active. It does not independently start a clock, guarantee a particular number of emissions, or imply infinite execution.

Square brackets identify the event-triggered fixed-interval family, with the first interval opened by a qualifying source value. The exact conditions for opening subsequent intervals are a separate renewal rule. Parentheses group any policy without introducing a time interval.

### 14.3 Parameter + Policy + Type

Preserve the essential type signature and enrich its presentation with a policy:

~~~text
Type:     d -> (T* -> T*)
Policy:   [!|--|!]*

Combined: d [!|--|!]* (T* -> T*)
          Parameter + Policy + Type
~~~

The combined form is a teaching abbreviation, not a TypeScript type or an alternative function arrow. When formal type information is required, keep the arrow in the separate signature.

~~~text
debounceTime       d (---|!)*    (T* -> T*)
throttleTime       d [!|--]*     (T* -> T*)
auditTime          d [--|!]*     (T* -> T*)
throttleTime       d [!|--|!]*   (T* -> T*)   leading + trailing
~~~

When the scheduler matters, expose Sch in the parameterization:

~~~text
(d x Sch) [!|--|!]* (T* -> T*)
~~~

A concrete duration can replace d, for example `300ms [!|--|!]* (T* -> T*)`. Separate type and policy fields are appropriate for Reactive Knowledge Units (RKUs). The combined form is appropriate for teaching and human-readable descriptions.

### 14.4 Configuration becomes behavioral composition

The TypeScript declaration describes the callable API:

~~~typescript
throttleTime<T>(
  duration: number,
  scheduler: SchedulerLike = asyncScheduler,
  config?: ThrottleConfig
): MonoTypeOperatorFunction<T>
~~~

To discover a specific emission strategy, a learner must consult ThrottleConfig and the operator's semantics. RSN makes the chosen strategy visible in the expression:

| Leading | Trailing | RSN-TP | Principal next-value behavior |
| --- | --- | --- | --- |
| true | false | `[!\|--]*` | Emit first, wait without emitting, repeat |
| false | true | `[--\|!]*` | Wait, emit latest pending value, repeat |
| true | true | `[!\|--\|!]*` | Emit first, wait, emit latest pending value, repeat |
| false | false | `[--]*` | No next emissions |

~~~text
[ !| -- |! ] *
  |  |  |    |
  |  |  |    +-- repeat the whole interval
  |  |  +------- latest pending value
  |  +---------- fixed waiting phase
  +------------- first eligible value
~~~

Spaces in the expanded diagram are for teaching; the canonical compact spelling is `[!|--|!]*`.

For the human description, no separate ThrottleConfig object is needed. For execution in RxJS 7.8.2, the API still uses its actual arguments:

~~~typescript
source$.pipe(
  throttleTime(300, asyncScheduler, {
    leading: true,
    trailing: true
  })
);
~~~

No change to the RxJS API is implied. The aim is to replace behavioral configuration with behavioral composition in the description, not remove the actual API contract.

### 14.5 Distinguish principal emission policy from complete semantics

A policy expression must not be mistaken for a unique executable operator identifier. For example:

~~~text
auditTime                         d [--|!]* (T* -> T*)
throttleTime (trailing-only)       d [--|!]* (T* -> T*)
~~~

Both emit a latest pending value at a trailing boundary. However, auditTime waits for a new source value to open its next interval; throttleTime with trailing enabled starts a new interval after a trailing emission while the source remains active.

Counterexample with d = 300 ms, idealized scheduler, and a source that remains open:

~~~text
Input:                         A @ 0, B @ 100, C @ 400

auditTime:                     B @ 300, C @ 700
throttleTime trailing-only:    B @ 300, C @ 600
~~~

The trailing-only throttle interval from 300 to 600 already exists when C arrives. The audit interval for C only starts at 400.

Other distinctions include:

- debounceTime flushes a pending value on normal source completion even before its silence deadline.
- Leading plus trailing does not repeat an isolated leading value at the trailing boundary if no new value is pending.
- Cancellation closes scheduled work without emitting a terminal completion notification.
- Real and virtual scheduler time and the order of equal-time events can affect the trace.
- These temporal operators do not themselves share their execution between downstream subscriptions.

Use ROB-SN for exact transition and action rules:

~~~text
S x (E @ t) -> S' x A[]
~~~

A complete specification includes interval triggers and renewal, pending-value selection, scheduler ordering, completion/error handling, cancellation and sharing. A principal policy expression is a compact view, not a substitute for those rules or verification.

### 14.6 Extended temporal policy vocabulary

The following additional ASCII symbols retain compact policy sketches for the other temporal operators in Section 13.5. They are secondary conventions; the core selection alphabet above is the primary teaching vocabulary.

| Symbol | Meaning in policy context |
| --- | --- |
| `/` | Tick of an independent periodic clock, first after d in these examples |
| `\|+!` | Emit the latest fresh value, if any since the previous selection |
| `@+` | Shift each next occurrence by d |
| `[]` | Accumulate and emit a collection (array) at a collection boundary |
| `<>` | Create a live stream window |
| `n++` | Emit a counter starting at zero, then increment |
| `0!` | Emit zero once |
| `@dt` | Attach measured elapsed time to each value |
| `@t` | Attach clock time to each value |

The + in |+! marks freshness, not policy repetition. The ++ in n++ is the counter shorthand. Empty [] is the collection token here; nonempty [P] groups an interval. The token [] also denotes arrays in the type grammar.

~~~text
sampleTime     d (/|+!)*   (T* -> T*)
delay          d @+        (T* -> T*)
bufferTime     d (/[])*    (T* -> (T[])*)
windowTime     d (/<>)*    (T* -> (T*)*)
interval       d (/n++)*   N*
timer          d --0!      N!
timeInterval   T* @dt      (dt x T)*
timestamp      T* @t       (t x T)*
~~~

For windowTime with its default successive windows, the initial window opens immediately on subscription; subsequent ticks close the previous window and open the next. The /<> shorthand describes repeated window boundaries, not the initial opening. bufferTime similarly starts its first collection immediately. Overlapping windows/buffers, additional parameters and terminal behavior require more detailed descriptions.

### 14.7 Mathematical inspiration and readability

RSN borrows the economy and compositionality of mathematical notation, rather than requiring a different metaphor for each abstraction:

- Generic types (TypeScript-inspired): T.
- Functions (Haskell-inspired arrow): T -> R.
- Cardinality (Cω and regular-expression-inspired): T*, T+, T?.
- Products and alternatives: T x R, T | R.
- Time and scheduling: t, dt, d, @, Sch.
- State-machine behavior: S x (E @ t) -> S' x A[].

Classical regular expressions describe regular languages and have equivalent finite-automaton representations. RSN borrows grouping, alternation and cardinality conventions, but is not a regular expression engine or a fully formalized language. RxJS operators may use arbitrary state, arbitrary user functions and dynamically connected streams; they need not be finite automata.

~~~text
Types + Functions                  T -> R
Types + Functions + Streams        T* -> R*
Temporal behavior                  a @ t
Parameter + Policy + Type          d [!|--|!]* (T* -> T*)
State + timed event -> actions     S x (E @ t) -> S' x A[]
~~~

Meaning through composition is the educational goal. Learn the elementary symbols, combine them, and derive the principal behavior instead of memorizing a different named abstraction or configuration for each use case.

Design principles:

1. ASCII-first for authoring; mathematical typography is optional.
2. Make the principal behavior visible rather than hiding it behind configuration.
3. Reuse the smallest consistent symbol vocabulary; introduce new symbols only when needed.
4. Grouping determines scope; cardinality follows grouping.
5. Prefer compositional meaning over memorized terminology, without losing the essential distinction between type and behavior.
6. Keep the notation as succinct as possible, but as readable as necessary.
7. Use named policies, words, traces and ROB-SN whenever a compact expression is insufficient.

The readability test: can a learner decompose the expression into familiar symbols, derive the principal behavior, and construct it again from the desired behavior? If not, prefer a clearer expression.

Type grammar and policy grammar are complementary contexts. For example, ! means exactly one in the type expression T!, and emission point in a policy; | means union in a type, value selection in a policy, and completion in a conventional RxJS marble diagram. Do not read RSN-TP expressions as literal marble diagrams.

**RSN = Type Algebra + Policy Algebra** is our teaching principle, not a claim that all algebraic laws or formal semantics have already been established.

**Think in RSN. Specify the behavior. Implement in RxJS.**

References: [throttleTime API](https://rxjs.dev/api/operators/throttleTime), [ThrottleConfig](https://rxjs.dev/api/index/interface/ThrottleConfig), [RxJS 7.8.2 throttle implementation](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/throttle.ts), and [RxJS 7.8.2 audit implementation](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/audit.ts).

## 15. RSN Sensitivity Algebra (RSN-S)

**Which dimension of a reactive sequence governs the represented behavior?**

Start with the fundamental time-value model. An Observable describes a lazy computation; an execution can produce a finite or potentially infinite ordered sequence of next occurrences:

~~~text
[(T0, a0), (T1, a1), ...]

T  = occurrence time
a  = value (payload)
~~~

Time and value are the two dimensions of each next occurrence. The timestamps describe the trace under observation, not necessarily fields of the emitted objects. Completion, error and cancellation belong to the additional protocol/lifecycle model.

### 15.1 Elementary sensitivity alphabet

| Symbol | Meaning |
| --- | --- |
| `a` | Value-sensitive — behavior depends on ordinary data payload or a supplied value/state projection. |
| `T` | Time-sensitive — behavior depends on a clock, scheduler, Control Source or relative progress of active executions. |
| `a + T` | Combined sensitivity — both dimensions govern the represented policy. |
| `-` (display: `—`) | Neither explicitly; e.g. ordinal position, count, fixed lifecycle or structural policy. |
| `?` | Parameterization-dependent sensitivity, appended to its dimension. |

The three principal forms are `a`, `T` and `a + T`. The ASCII `-` is the authoring equivalent of the em dash in the Reactive Semantic Matrix. Examples of optional dimensions are `a?`, `T?` and `a + T?`. A missing classification is not the same as `-`.

~~~text
a          value
T          time
a + T      value and time

-          neither explicitly
a?         optional value sensitivity
T?         optional time sensitivity
a + T?     value sensitivity, optionally temporal
~~~

Here `T` names the time dimension, whereas `T` in the Type Algebra is a generic payload type; RSN-T uses lowercase `t` for a specific clock reading. The `+` between dimensions means combined dependence, not arithmetic, occurrence count or policy repetition. The postfix `?` qualifies sensitivity, not value cardinality. These are context-specific notation conventions.

### 15.2 Examples

| Operator | Sensitivity | Intention |
| --- | :---: | --- |
| map | `a` | Project each value. |
| filter | `a` | Select by payload predicate. |
| scan | `a` | Accumulate state from values. |
| debounceTime | `T` | Select latest after silence. |
| auditTime | `T` | Select latest at a data-activated interval boundary. |
| sample | `T` | Select fresh latest on an external Control Source next. |
| sampleTime | `T` | Select fresh latest on periodic ticks. |
| delay | `T` | Postpone each occurrence. |
| delayWhen | `a + T` | Select an independent release control for each value. |
| switchMap | `a + T` | Project admitted values and supersede active inner execution. |
| groupBy | `a + T?` | Group by key; optional duration governs group lifetime. |
| take | `-` | Select by occurrence count. |
| bufferCount | `-` | Batch by count/stride, not by payload content or clock. |
| bufferTime | `T` | Batch by scheduled boundaries. |

Sensitivity describes the represented operator policy and parameterization, not arbitrary code inside a user function. A selector may ignore its value argument; a Control Source may emit synchronously or without any clock. Time sensitivity therefore does not imply that the operator introduces scheduling. Merely carrying a payload or occurring in time does not establish sensitivity. Count, position and fixed protocol progression are not elapsed time.

### 15.3 Sensitivity is independent of occurrence preservation

| Sensitivity | Non-lossy on normal execution/drain | Potentially lossy |
| --- | --- | --- |
| `a` | map | filter |
| `T` | delay | debounceTime |

Occurrence preservation concerns whether every input occurrence is represented downstream; it is not information invertibility, one-to-one output cardinality, absence of duplication or immunity to errors and cancellation. Dynamic shifting with delayWhen is control-dependent: a selected control next releases its associated value, completion without next drops it, and a never-ending silent control can leave it pending. Batches, live chunks and higher-order execution require explicit preservation scope.

### 15.4 Relation to the Reactive Semantic Matrix

~~~text
Topology - Sensitivity - Family - Parameter - Policy - Type - RSN

RSN combined operator expression = Parameter + Policy + Type
~~~

Sensitivity is an independent semantic classification axis, not a new operator family or a replacement for the combined operator expression. The name Sensitivity Algebra refers to the compact combination of dimension markers; it does not claim a complete formal algebra of composition laws.

- [RSM v0.2.0](https://github.com/hansschenker/rxjs-rsm/blob/e45f3b8256e9f5c1db34e236e4a11fb1203a6410/README.md#sensitivity--the-two-fundamental-dimensions) applies this notation to the full matrix inventory.
- [Canonical RKU dimensions](https://github.com/hansschenker/rxjs-rag/blob/d3ff1de38bd66cc0b19d9e16312c4a060f2725f2/knowledge/dimensions.json) represent sensitivity.value and sensitivity.time independently (yes/no/conditional/not-classified).
- [OP-14](https://github.com/hansschenker/rxjs-rag/blob/58a178444f974d7bf6c4a3f785484728bc9b7898/docs/OP-14.md) applies sensitivity and occurrence preservation to temporal gating and shifting; the RAG snapshot classifies these new fields for the ten OP-13/14 operators.
- [RKU catalog](https://github.com/hansschenker/rxjs-rku/blob/3aa04d68b116076c4b595acd606e711d7112e6c2/cards/README.md) displays the scoped Temporal Behavior profiles.

**Sensitivity tells us what governs the behavior. Policy tells us how the behavior operates.**

## Related projects

- [rxjs-from-first-principles](https://github.com/hansschenker/rxjs-from-first-principles) — the Reactive Computation Model and its foundations.
- [rxjs-ts-shorthand-notation](https://github.com/hansschenker/rxjs-ts-shorthand-notation) — compact type signatures.
- [rxjs-tdt](https://github.com/hansschenker/rxjs-tdt) — Typed Dataflow Topology.
- [rxjs-operator-behavior-set-notation](https://github.com/hansschenker/rxjs-operator-behavior-set-notation) — formal transition/action notation.
- [rxjs-operator-mealy-tuples](https://github.com/hansschenker/rxjs-operator-mealy-tuples) — operator state-machine semantics.
- [rxjs-semantic-topology](https://github.com/hansschenker/rxjs-semantic-topology) — connected reactive semantic knowledge.
- [rxjs-ops](https://github.com/hansschenker/rxjs-ops) — operator semantics.
- [rxjs-rag](https://github.com/hansschenker/rxjs-rag) — reactive knowledge units and retrieval.
- [rxjs-rsm](https://github.com/hansschenker/rxjs-rsm) — Reactive Semantic Matrix, application of the Sensitivity axis.
- [rxjs-rku](https://github.com/hansschenker/rxjs-rku) — human-readable semantic cards.
- [rxjs-construction-engine](https://github.com/hansschenker/rxjs-construction-engine) — constructing executable reactive workflows.

RSN is a compact human-readable companion to these projects. It is not a replacement for their formal behavioral specifications, semantic knowledge or executable tests.

## Authors and acknowledgement

Hans Schenker — concept, direction and RxJS teaching research.

ChatGPT (OpenAI, GPT-6.2) — co-author and main contributor to the consolidation and exposition of RSN.

---

```text
T    *    x    ->    ()
t    dt   d    @     Sch
!|   |!   --   ---   [P]*
a    T    a + T      -    ?
```

Values, streams, composition, computation, time, policy and sensitivity.

**The domain can change. The RxJS machine stays the same.**
