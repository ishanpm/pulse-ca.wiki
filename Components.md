(todo: add part images)

## Clock

One of the simplest components, this emits a pulse at a periodic rate. The length of the loop can be extended or reduced to create any period. Period 6 clocks are best implemented as a period 12 clock with two signals in it.

## Striped wire

Setters and getters adjacent to cells of the same type will not transmit signals. This can be a useful property for creating compact delay loops, or for when you just really need to cram in one more wire.

## Crossover

This is not a true crossover; it will destroy signals if two attempt to cross at the same time.

An XOR crossover that supports 6-tick logic is also possible.

## Demultiplexer

This component uses AND and NAND outputs to select the path of a bus.

## Lookup table

This component outputs a set of pulses based on the state of the input lines. It outputs two pulses from a single input, so some extra circuitry is needed to cancel one of them. The output lines can be folded together to form a pulse stream, or used separately.

## Acculumator & counter

The accumulator is a versatile component. By removing the extra space and inputs, it can act like a small binary counter. The output lines can safely be changed by other components.

## Stream generator

This component creates a 6-tick stream of pulses, capped at the beginning with an extra pulse. Pulse streams are a compact way of communicating between components.

## Stream-to-pair and Pair-to-stream

The stream-to-pair converter converts a signal into a pair of lines, corresponding to the presence and absence of pulses. It expects a stream of a fixed length, usually a power of two. It consists of two parts, a clock that turns on for a set duration, and a pair of AND-NOT gates that compare the clock against the input.

The pair-to-stream converter takes two lines and outputs only the top line, with an extra pulse added to the beginning to make a valid pulse stream. It can accept a signal of any length.

## Shift register

This shift register holds a one or zero. When it is written to, it will output its previous value. It is designed to be easily integrated into 6-tick logic. However, attempting to toggle them directly using a gate pulse will break them, so they can only be written to by their input lines.

This alternate design for the shift register cannot handle 6-tick logic, but can be safely toggled directly, making it a good candidate for bi-directional shift registers or for connecting to accumulators.