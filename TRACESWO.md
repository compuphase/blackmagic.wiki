# TRACESWO, Manchester decoder

The protocol itself is documented in several guides by ARM. See for instance [DDI 0314H - CoreSight Components Technical Reference Manual](https://developer.arm.com/documentation/ddi0314/h), specifically chapter 11. It is also covered in my (free) book [Embedded Debugging with the Black Magic Probe](https://github.com/compuphase/Black-Magic-Probe-Book).

The original Black Magic Probe only supports Manchester mode (at the time of writing). It is also referred to as "RZ" mode (or "Return to Zero" mode).

## Rationale

The original implementation works, but it does exhibit seemingly random hang-ups. I have been unable to pinpoint the cause for this. The hang-ups appear to occur more often for bit rates above 100 kbps than for slower rates. The code is convoluted, whilst Manchester is a simple protocol.

I set out to reimplement it as a state machine. The original code has state too, but it is buried in combinations of variables. The goals were rubustness and performance. Whatever you throw at the decoder, it should recover after an idle period. I set this "recovery idle time" to 0.5 ms, but that is a fairly arbitrary choice.

## Design

The decoder is a state machine that acts on the transitions of the TRACESWO pin. On the Black Magic Probe, this pin is connected to GPIO pin 6 of port A ("PA6"). An external interrupt is set on this pin, for both rising and falling edges. Precision time-stamps are also needed, for which we use the cycle counter (`CYCCNT`, DWT unit).

<div align="center"><img src="https://github.com/compuphase/blackmagic/assets/11457347/7f70abb8-7f07-4ea4-9d3f-c81f215b871c" width="450"></div>

The TRACESWO pin is idle low. A sequence starts with a start bit, which is a 1 bit. For this variant of Manchester encoding, the "1" bit has a falling transition (high to low) halfway the bit, and a "0" bit has a rising transition (low to high) halfway. So the start bit has a falling transition, but it comes from idle (already "low"). Therefore, the pin must first go high on the start of the bit (otherwise, it cannot drop to low halfway). The ISR for PA6, when coming from `IDLE`, takes a timestamp for the rising edge on the start and the falling edge halfway the start bit. From that, it calculates the clock period and the criterions for decoding the next transition stream.

During decoding, the ISR actually synchronizes on the halfway bit. There is guaranteed to be a transition halfway each bit (except for the `space` criterion, which effectively ends a stream and returns to "idle"), but there need not be a transition on the start of a bit. So it is simply easier to synchronize on the halfway bit. All transitions are still checked, for whether they are close to where a transition is expected. These are the red bars in the figure. The delta timestamp for the next transitions is calculated, and an error margin is applied. If a transition is captured, its timestamp is checked against these margins. When the timestamp falls within a margin, the transition is handled, otherwise there is a decoding error (and the `ERROR` state is entered).

Assuming no errors, the ISR for PA6 decodes the bits, collects these into bytes and stores the bytes in a ring buffer. That buffer is subsequently transmitted to the host over USB. Transfer is started by `traceswo_flush()`. On completion of the transfer (and after the remote host confirms reception), the USB stack invokes a callback: `trace_buf_drain()`. The callback continues the transfer if there is more data in the ring buffer.

`trace_buf_drain()` already existed in the original implementation, but `traceswo_flush()` is new. This function (`traceswo_flush()`) must be called on a regular basis (otherwise, transfers will never start). It is currently called from the "systick" ISR. In firmware releases up to 1.9.1, the systick interrupt runs at 100 Hz, which is rather slow. Therefore, I changed this to 1 kHz. There is already a merged PR ([PR #1536](https://github.com/blackmagic-debug/blackmagic/pull/1536)) in the "mainline" (development line) of the original project that increases the sysreq clock to 1 kHz too.

The motivation for the ring buffer is that, if there is only one producer (that writes data into the buffer) and one consumer (that reads &amp; removes data), a ring buffer is a non-locking data structure. That means that no critical sections or semaphores are needed to protect against race conditions. However, there are actually two routines that transfer data from the ring buffer to USB, `traceswo_flush()` and `trace_buf_drain()`, so technically we have *two* consumers. Therefore, the core routine that reads from the ring buffer is protected against nested execution.

## Performance

On the average, the ISR takes a little less than 1.1 &mu;s. The clock for Manchester should therefore not exceed 900 kHz. The Manchester protocol has two clocks per bit, so the bit rate is half of the clock; meaning that the **absolute maximum** bitrate would be 450 kbps. But then, the microcontroller would be full-time busy handling interrupts, having no time for any other processing. In a more realistic scenario, a bitrate of 300 kbps is achievable.

Note that the protocol has a byte overhead per packet, and a packet has a payload of 1 to 4 bytes. The naive implementation for SWO tracing that almost every blog, article and book is using, uses single-byte payloads &mdash; thus halving the *effective* data rate. See my book [Embedded Debugging with the Black Magic Probe](https://github.com/compuphase/Black-Magic-Probe-Book) for a more efficient routine to transmit trace messages.

## Considerations for further work

Higher performance may be achieved by increasing the tolerance in time deviations. With this, I mean the tolerance of transitions coming later or earlier than when they are theoretically expected. This refers to the "margins" that I mentioned, and the red bars in the graph. In this implementation, I chose the margin as &pm;12.5% of the bit period. A transition that comes more than 12.5% too early or too late, moves the decoder into `ERROR` state.

So... if you were to relax the tolerance to &pm;25% of the bit period, the red bars in the graph would touch. There is then no more gap between the margins; hence, there is no period in which a transition is *invalid* (it is either accepted as an early/delayed "start-of-bit" or accepted as an early/delayed "halfway" transition). Thus, the `ERROR` state gets redundant, and the calculations to determine the criteria for the `ERROR` state are redundant as well. So the code can be simplified, and run a little faster as a consequence.

Another check that eats cycles is that for the buffer overrun condition. Even with the current **absolute maximum** data rate limit of 450 kbps (and with the assumption that `traceswo_flush()` is indeed called every millisecond), the ring buffer will only hold 57 bytes maximum. Since the ring buffer is 128 bytes right now, checking for a buffer overflow seems redundant.