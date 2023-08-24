# TRACESWO, Manchester decoder

The protocol itself is documented in several guides by ARM. See for instance [DDI 0314H - CoreSight Components Technical Reference Manual](https://developer.arm.com/documentation/ddi0314/h), specifically chapter 11. It is also covered in my (free) book [Embedded Debugging with the Black Magic Probe](https://github.com/compuphase/Black-Magic-Probe-Book).

The original Black Magic Probe only supports Manchester mode (at the time of writing). It is also referred to as "RZ" mode (or "Return to Zero" mode).

## Rationale

The original implementation works, but it does exhibit seemingly random hang-ups. I have been unable to pinpoint the cause for this. The hang-ups appear to occur more often for bit rates above 100 kbps than for slower rates. The code is convoluted, whilst Manchester is a simple protocol.

I set out to reimplement it as a state machine. The original code has state too, but it is buried in combinations of variables. The goals were rubustness and performance. Whatever you throw at the decoder, it should recover after an idle period. I set this "recovery idle time" to 0.5 ms, but that is a fairly arbitrary choice.

## Design

The decoder is a state machine that acts on the transitions of the TRACESWO pin. On the Black Magic Probe, this pin is connected to GPIO pin 6 of port A ("PA6"). An external interrupt is set on this pin, for both rising and falling edges. Precision time-stamps are also needed, for which we use the cycle counter (`CYCCNT`, DWT unit).

The ISR for PA6 stores the decoded bytes in a ring buffer. That buffer is subsequently transmitted to the host over USB. Transfer is started by
`traceswo_flush()`. On completion of the transfer, the USB stack invokes a callback, `trace_buf_drain()`, which continues the transfer if there is more data in the ring buffer.

`traceswo_flush()` must be called on a regular basis (otherwise, transfers will never start). It is currently called from the "systick" ISR. In firmware releases up to 1.9.1, the systick interrupt runs at 100 Hz, which is rather slow. Therefore, I changed this to 1 kHz. There is already a merged PR in the "mainline" (development line) of the original project that increases the sysreq clock to 1 kHz too.

The motivation for the ring buffer is that, if there is only one producer (that writes data into the buffer) and one consumer (that reads &amp; removes data), a ring buffer is a non-locking data structure. That means that no critical sections or semaphores are needed to protect against race conditions. However, there are actually two routines that transfer data from the ring buffer to USB, `traceswo_flush()` and `trace_buf_drain()`, so technically we have *two* consumers. Therefore, the core routine that reads from the ring buffer is protected against nested execution.

## Performance

On the average, the ISR take 1.2 &mu;s. The clock for Manchester should therefore not exceed 800 kHz. The Manchester protocol has two clocks per bit, so the bit rate is half of the clock; meaning that the **maximum** bitrate is 400 kbps.

Note that the protocol has a byte overhead per packet, and a packet has a payload of 1 to 4 bytes. The naive implementation for SWO tracing that almost every blog, article and book is using, uses single-byte payloads &mdash; thus halving the *effective* data rate. See my book [Embedded Debugging with the Black Magic Probe](https://github.com/compuphase/Black-Magic-Probe-Book) for a more efficient routine to transmit trace messages.

## Further work

Higher performance may be achieved by increasing the tolerance in time deviations. With this, I mean the tolerance of transitions coming later or earlier than when they are theoretically expected. In this implementation, I chose a tolerance 12.5% of the bit period. A transition that comes more than 12.5% too early or too late, moves the decoder into `ERROR` state.

So... for every theoretical timestamp where a transition is expected, there is a margin around it. As said, currently this margin is +/- 12.5% of the bit period. If you were to relax the tolerance to 25% of the bit period, the "acceptance" margins around the theoretical timestamps for the transitions touch. There is no more gap between the margins; hence, there is no period in which a transition is invalid (it is either accepted as an early/delayed "start-of-bit" or accepted as an earle/delayed "halfway" transition). Thus, the `ERROR` state gets redundant, and the calculations to determine the criterions for the `ERROR` state are redundant as well. So the code can be simplified, and run a little faster as a consequence.
