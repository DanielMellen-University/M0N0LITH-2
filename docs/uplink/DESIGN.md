# Uplink design

Uplink is a top-down arena shooter for 2 to 4 players over the network, written in Relic. It uses peer-to-peer rollback netcode (GGPO style) over UDP, with our own reliability and sequencing layer. This doc explains the three ideas the rest of the work builds on: rollback, input delay, and the packet format. The packet code is `uplink/packet.relic`.

## Why rollback

The game simulates in fixed ticks, say 60 a second. Every tick, each player produces one input: which way they move, whether they shoot. The simulation is deterministic: the same inputs on the same tick always give the same state, on every machine. That is the whole trick. Peers never send positions or health; they send inputs, and every peer runs the same simulation.

The problem is time. Your input for tick 100 is ready now, but a peer's input for tick 100 takes some milliseconds to reach you. Waiting for it before simulating tick 100 makes the game feel as slow as the worst connection.

Rollback does not wait. When a peer's input for a tick has not arrived, predict it, usually by repeating their last known input, and simulate on. When the real input arrives late, compare it with the prediction:

- If it matches, nothing changes. Most predictions are right, because players mostly keep doing what they were doing.
- If it differs, go back to the saved state at that tick, put the real input in, and resimulate forward to the present. The corrected present replaces the predicted one.

Because resimulation is fast and late inputs are usually only a few ticks old, the correction is small: a player who turned a moment ago appears to turn now, instead of the whole game pausing. Saving the state each tick and resimulating a handful of ticks is the price, so the simulation must be cheap to copy and exact to rerun: fixed tick, fixed-point positions, seeded random numbers, no clock or host state inside the simulation.

## Input delay

Prediction works better when it has less to predict. Input delay holds your own input back a few ticks before it applies, locally and in what you send. With a delay of 2 ticks at 60 ticks a second, your input applies about 33 ms after you press it, and your peers get those 33 ms to receive it before its tick is simulated. Fewer of their predictions are wrong, so fewer rollbacks are visible.

The trade is responsiveness: too much delay and your own player feels sluggish, too little and remote players jitter as predictions get corrected. The delay is a setting (backlog item 8), chosen per session, and every peer uses the same one so inputs line up on the same ticks. Rollback covers what delay cannot: a packet that is lost or very late still arrives, gets corrected for, and play goes on.
