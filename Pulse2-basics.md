Pulse2 revolves around two types of pulses, "gate" and "signal". Gate pulses are used to toggle gates, which transmit or block signals. Signal pulses do nothing, but can be converted into gate pulses. Pulses always propogate to directly adjacent cells that will accept them.

This simple pattern shows each type of cell:

![Pulse2 demonstration pattern](https://github.com/ishanpm/pulse-ca/raw/master/pulse2demo.gif)

* Blue cells transmit signal pulses.
* Green cells also transmit signal pulses.
* Red cells block signal pulses.
* Cyan setters toggle a group of green and red using a gate pulse.
* Yellow getters turn a gate pulse back into a signal pulse.

Unlike typical electronic circuits, which take some inputs and then output a function of those inputs (for example, AND or NOT), Pulse2 logic more closely resembles the switching of train tracks. Pulses flow into gates, causing them to activate, and then another pulse leaves the gate. Larger designs usually have a single "spark" that activates each component in a definite sequence, with pairs of green and red lines diverting it to a specific destination.

[[This|Components]] page contains pictures and explanations of some components used in Pulse2 designs.