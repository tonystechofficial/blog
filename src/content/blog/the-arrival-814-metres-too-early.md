---
title: "The GPS app said \"you have arrived\" 814 metres too early"
description: "How a small telemetry pipeline in a React Native navigation app turned a tester's vague message into a replayable trip, a failing test and a fix."
pubDate: 2026-12-05
track: "infrastructure"
tags: ["react-native", "telemetry", "gps", "debugging", "mongodb"]
sources: ["react-native/une-telemetrie-de-test-pour-une-app-react-native.md", "react-native/asyncstorage-android-plafonne-a-6-mo.md", "android/android-15-coupe-le-reseau-d-une-app-en-arriere-plan.md"]
---

I work on a turn-by-turn navigation app for Android. It is written in React Native on top of the Mapbox navigation SDK, with an Express and MongoDB API behind it. Its particularity is the voice: the instructions are played from recordings made by real speakers, in languages that phone speech engines do not cover well.

Its bugs are of an awkward kind. Nothing crashes. A tester drives, something odd happens, and I receive a message: "it said I had arrived, but the trip was not over". By then the trip is over, the phone is far away, and there is no stack trace because, for the code, nothing went wrong.

A crash reporter is silent on all of this. I needed to know what the phone had done, second by second, so I built a small telemetry pipeline for the test phase.

## Collect what answers a tester's question

I started from the messages, not from a list of metrics. "It spoke the wrong language" needs the voice chosen and the reason. "It went quiet" needs the instructions that were skipped, not only those that were played. So each event has a time, a sequence number within the session, a type, a name and a few fields:

| Type | What it tells me |
| --- | --- |
| `screen`, `tap` | What the tester saw and touched |
| `http` | Each API call: status, duration, error, never the request body |
| `voice` | Each instruction: recording or phone voice, or why it was skipped |
| `nav` | Every 10 seconds while guiding: distance and time left, next maneuver |
| `location` | A position every 10 seconds: accuracy, speed, age of the fix |
| `storage`, `error`, `log` | Refused writes, exceptions, console lines |

The `storage` type comes from another bug of the same week. One phone could no longer get past the language screen. On Android, AsyncStorage is a SQLite database capped at 6 MB by default, and the app had been filling it for weeks with cached route responses of about 100 KB each. The cache key contained the car's position, so an entry was almost never read again and never deleted. Once full, the database refused everything, including the choice of voice made on that screen.

The code has three layers: pure rules (what to keep, what to strip, what to retry), an engine whose clock, network and files are injected, and a thin layer of React Native hooks. The first two are tested without a phone.

## The pipeline had bugs too

Fifty tests were green. The emulator still found four problems, and each one would have cost me the data I was after.

**One bad key blocked everything.** A console line starting with "1." became a field name containing a dot. The MongoDB driver I use refuses such a key, and the whole batch with it. The API answered 500, the phone sent the same batch again, forever. Two fixes: field names now accept only letters, digits, `_`, `:` and `-`, and the phone follows the OTLP rule for retries.

```ts
const RETRYABLE = [429, 502, 503, 504];

// null: the server never answered
const outcome = (status: number | null) => {
  if (status === null || RETRYABLE.includes(status)) return 'retry';
  return status >= 200 && status < 300 ? 'sent' : 'drop';
};
```

A dropped batch is counted in the next one, so a hole in the data is visible. After the fix, 552 events out of 552 were stored, with no gap in the sequence numbers.

**Timers stop in the background.** React Native pauses JavaScript timers when the app leaves the screen, so a timer that sends every 20 seconds sends nothing. Now the first event past the due time triggers the send.

**Android 15 cuts the network.** Without a foreground service, the app lost its connection 5 to 6 seconds after leaving the screen. The failed attempts made the retry delay grow, so events arrived 20 seconds after the return to the app, and after a longer absence it could have taken up to 5 minutes. Coming back to the app now resets that delay: the waiting events arrive 2 seconds later.

**Errors turned into `[{}]`.** `JSON.stringify` writes an `Error` as an empty object. The storage failures I wanted to read were blank until I serialised their name and message myself.

## Reading the trip instead of asking for it

A few days later came the message about the early arrival. My plan had a first step: ask the tester for the time, the start, the destination and the app version. I did not need it. The trip was in the database.

The `nav` events showed the arrival declared while the route still had 814 metres to go, about three minutes of driving. The `voice` events showed the arrival recording played in full, then nothing, until the tester stopped the guidance 97 seconds later.

The geometry explained the rest. The route drove past the destination on the other side of the road, continued, made a U-turn and came back. The app had its own arrival check, a straight-line one: less than 25 metres from the end point, you have arrived. The car was indeed less than 25 metres away. It was also 814 metres short.

It also cleared a suspect. The tester was using one particular language, so the recordings looked guilty. Replaying the same route on an emulator with a different voice gave the same early arrival, twice, with 797 and 798 metres left. The language had nothing to do with it.

## The fix is one more question

Being close is not enough, the route must also be nearly finished:

```ts
const hasArrived = (metresToEnd: number, routeMetresLeft: number) =>
  metresToEnd < 25 && routeMetresLeft <= 50;
```

I wrote the test first, on a route of the same shape. Before the fix, 8 cases out of 12 failed, including the one that mattered: 21 metres from the end, 814 metres of route left, "arrived". After it, all 12 passed.

Then I drove the route again on the emulator. The app passed the destination without a word, with 801, 789 and 782 metres left at three successive checks. It played its 7 remaining instructions, the U-turn included, and announced the arrival at the end of the route.

The replay paid twice. While checking it, I noticed that the U-turn was announced as "continue straight ahead", a separate bug that nobody had reported.

## A trip is personal data

This telemetry is not anonymous, and I do not pretend it is. A list of positions is somebody's journey. That shaped the design as much as the debugging did:

- Tokens and keys are stripped on the phone, then again on the server. Typed text and stored values are never collected, although a searched place does appear in the URL of the search call.
- Everything goes to the app's own API, with no third party. MongoDB deletes it after 30 days, and the phone's address is not stored.
- There are two switches: one in the admin dashboard, which makes phones stop and erase what they were holding, and one in the build. By default the telemetry is not in the build at all.
- In France, this kind of collection goes beyond the service the user asked for, so it needs their information and consent. The project's documentation makes that a condition before testers receive such a build.

When I investigated the trip, I kept the coordinates and street names out of the repository. The test uses an invented route with the same shape.

## What I keep

- Bugs that do not crash need a record of decisions: which voice, why this instruction was skipped, how much route was left.
- Number the events and count what is lost. Without that, a gap in the data looks like a quiet phone.
- A telemetry pipeline must survive its own bad data: retry only what can succeed later, drop and count the rest.
- Green tests did not find the paused timers or the network cut. A real Android system did.
- A distance in a straight line says where you are, not how far you still have to drive.
- Collect precisely, for a short time, with an off switch.
