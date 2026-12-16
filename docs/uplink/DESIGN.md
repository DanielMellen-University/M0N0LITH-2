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

## Packet format

Every UDP datagram is one packet: an 8-byte header, then the input payload. Numbers are big-endian (network order). `uplink/packet.relic` encodes and decodes exactly this:

| Bytes | Field | Meaning |
|---|---|---|
| 0 to 1 | sequence number | 16-bit, counts up by one per packet sent, wrapping from 65535 to 0 |
| 2 to 3 | ack | 16-bit sequence number of the newest packet received from the peer |
| 4 to 7 | ack bitfield | 32 bits; bit i is set when the packet with sequence `ack - 1 - i` was received |
| 8 on | payload | the input bytes for one tick, as the game defines them |

The ack and bitfield are how a sender learns what arrived without a reply per packet. Each packet a peer sends reports the newest 33 packets it has received from you: the ack itself, plus the 32 before it in the bitfield. The reliability layer (backlog item 4) uses that to resend inputs that never landed and to drop duplicates. Sequence numbers wrap, so comparisons use serial-number arithmetic: `packet.seq_after(a, b)` says whether `a` is the later of the two, across the wrap.

A packet is small on purpose. One input per packet, sent every tick, means a lost packet is one tick of input, and the next packet's ack bitfield already tells the sender it is missing. The payload format belongs to the game (movement, shooting), not to this layer.

## One rollback, step by step

Two players, Ana and Bo, 60 ticks a second, input delay 2. Bo's packets take about 50 ms, so Ana usually simulates 3 ticks before Bo's input for them lands.

1. Tick 100: Ana presses right. With delay 2, that input applies at tick 102, and Ana sends it now in a packet. Bo's input for tick 100 has not arrived, so Ana predicts it: Bo keeps moving left, as at tick 99. Ana simulates tick 100 with her own delayed input and the prediction, and saves the state.
2. Ticks 101 and 102: same again. Bo is predicted moving left, states are saved, Ana's own inputs apply on schedule.
3. Bo's packet for tick 100 arrives. It says Bo actually pressed jump at tick 100, not left. The prediction was wrong.
4. Ana loads the saved state from the start of tick 100, puts Bo's real jump input in, and resimulates ticks 100, 101 and 102. For 101 and 102, Bo's inputs still have not arrived, so the prediction is now "keeps doing what tick 100 did": the jump carries through.
5. The resimulated present replaces the old one. On screen, Bo jumps a fraction of a second after pressing it, and Ana's own movement never paused. If Bo's tick 101 input then arrives and matches the new prediction, nothing happens at all.

That is the whole loop: predict, save, and when a late input disagrees, rewind and resimulate. Everything else in Uplink exists to feed it: packets that carry inputs and acks, a reliability layer that gets every input there eventually, a deterministic simulation that can be saved and rerun, and a delay setting that keeps corrections rare and small.

## What the simulation must guarantee

Rollback only works if resimulation is exact, so the arena simulation (backlog items 5 and 6) keeps these rules:

- Fixed tick: state advances one tick per input set, never by elapsed time.
- Fixed-point positions and velocities: no floats in the simulation, so rounding cannot differ between machines.
- Seeded random numbers from `std/random`: the seed is part of the saved state, so a resimulated tick draws the same numbers.
- State is a plain value that can be copied each tick and restored on rollback; nothing outside it (clock, files, sockets) is read while simulating.

Peers can check they agree by swapping state checksums (backlog item 13): if two peers' checksums for a tick differ, the simulation has diverged and the session says so instead of drifting silently.

## Packet code

`uplink/packet.relic` is the format above as code:

- `packet.encode(seq, ack, ack_bits, payload)` gives the packet bytes, ready for `std/udp`.
- `packet.decode(data)` gives `{seq, ack, ack_bits, payload}`, and fails on anything shorter than the 8-byte header.
- `packet.seq_next(seq)`, `packet.seq_after(a, b)` and `packet.seq_before(a, b)` handle the 16-bit wrap.
- `packet.acked(seq, ack, ack_bits)` says whether an ack and bitfield report a packet as received; `packet.ack_bit(ack_bits, ack, seq)` builds a bitfield to send.
- `packet.bytes(data)` lists byte values for tests and debugging.

Out-of-range fields fail naming the call, as `packet.encode(): seq must be from 0 to 65535, got 65536`. Tests are the `uplink_packet*` goldens.
