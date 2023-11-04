# Power Sense Calibration
The Black Magic Probe has level shifters, so that the target device does not need to run at the same voltage as the debug probe. The Black Magic Probe runs at 3.3 V, the target may run at any voltage between 1.65 V and 5.5 V. The level shifters adjust the voltages of the logic/debug pins to what either side expects to see.

Low-powered devices may also be powered from the Black Magic Probe, provided that these run on 3.3 V and take no more than 100 mA. To that end, `TPWR` is enabled (which stands for "Target Power").

## The Problem
The problem is that at the hardware level, the Black Magic Probe has no protection *at all* to prevent targets drawing too much power or to block *back-feeding* (the situation where the target device runs at a voltage above 3.3 V and feeds that into the Black Magic Probe). If `TPWR` is enabled, the internal supply (for the logic of the Black Magic Probe) and the external power (on the `Vref` pin) are linked together.

Especially in the back-feeding scenario, you may damage your Black Magic Probe. Regarding the over-current scenario, the voltage regulator is claimed to have thermal protection (it shuts down when it gets too hot). This avoids immediate damage, but you may imagine that the lifespan of the regulator decreases when over-current is the norm rather than the exception.

## The Fix
Mitigation strategies have to be implemented in software. One measure has already been implemented a few years ago ([PR #930](https://github.com/blackmagic-debug/blackmagic/pull/930)): you cannot enable `TPWR` when there is already a voltage sensed on `Vref`. So if the target device is "on" and you would accidentally enable `TPWR`, this is blocked.

That leaves the other scenario: `TPWR` is already enabled *before* the target is connected (or switched on).

Now, as stated, the Black Magic Probe can sense the voltage on `Vref`, using an ADC. The issue is that the reference voltage of the ADC is  tied to the 3.3 V regulator output, and when `TPWR` is enabled, the output of the regulator and `Vref` are linked. Thus, when the target back-feeds 5 V into the Black Magic Probe, the ADC still measures it as 3.3 V because its reference voltage also raised to 5 V.

The original project handles this in [PR #1434](https://github.com/blackmagic-debug/blackmagic/pull/1434). At a regular interval, an internal 1.2 V reference in the MCU is measured with the ADC. The value you want to see, is close to 1489 (1.2V / 3.3V * 4096). A deviation from this value means that the ADC reference is off, which in turn means that the supply voltage is off. When the amount by which it is off exceeds a limit, `TPWR` is disabled.

## The Problem with the Fix
One problem is purely implementation. [PR #1434](https://github.com/blackmagic-debug/blackmagic/pull/1434) uses the same ADC for measuring the `Vref` and the internal 1.2 V reference. A measurement takes three steps: 1) setting it up, 2) waiting for completion and 3) reading the output. Measuring `Vref` is done when enabling `TPWR` or when doing a scan for targets (`swdp_scan` or `jtag_scan`); measuring the internal 1.2 V reference is done on a timer interrupt. Without measures to guarantee mutual exclusion, a measurement for the internal reference may interrupt the measurement for `Vref`, making it return an invalid result.

This is not a far-fetched scenario: it came to light when using a Black Magic Probe with [PR #1434](https://github.com/blackmagic-debug/blackmagic/pull/1434) in production to program about 100 target devices. I observed that on various occasions, the probe refused to enable `TPWR` because it sensed voltage (while this was quite impossible), or that an `swdp_scan` reported a wildly incorrect target voltage. Also note that taking an ADC sample is hardly an atomic operation: there are three steps, and the second one (waiting for completion) is typically a loop.

Protection against back-feeding works fairly well &mdash; *fairly* because the intent is to switch `TPWR` off when the voltage exceeds 3.6 V, and I had to go to 3.8 V before it was turned off. The bigger problem is over-current: even when drawing almost 600 mA and measuring the voltage at `Vref` at 2.8 V, `TPWR` remained enabled because the measurement of the 1.2 V internal reference indicated that the supply voltage was still 3.1 V (just within the limit). This is caused by the dual mosfet between the voltage regulator and the `Vref` pin, which is used as a switch for `TPWR`. The mosfet's data sheet claims a "low on-resistance" of 0.7 Ohm typical, but that still gives a voltage drop of 0.4 V at 600 mA.

## The Improved Design
I handled the race condition by measuring the 1.2 V internal reference in the main loop when the Black Magic Probe is idle. It is no longer called on an interrupt, so accesses to the ADC are guaranteed to be in sequence (because all accesses are on the same thread).

Testing whether the voltage stays within limits, is done in two steps. The first is to regularly sample the 1.2 V internal reference. The value that is read, is used to derive a correction factor for the supply voltage. Then, the voltage at `Vref` is sampled, and it is corrected with the factor calculated earlier. If `TPWR` is active, the (corrected) `Vref` should be close to 3.3 V. When it drops below 3.2 V or raises above 3.4 V, `TPWR` is disabled. Since we measure `Vref`, the voltage drop over the mosfet is bypassed. And since we calibrate the ADC reference from the internal 1.2V reference, the measurement of `Vref` is relative to that fixed internal reference too.