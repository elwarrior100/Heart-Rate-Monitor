# Heart Rate Monitor (AVR)

Embedded C firmware for an AVR microcontroller (ATmega family): a **pulse oximeter** that measures **heart rate (BPM)** and **blood oxygen saturation (SpO2)** by photoplethysmography, using an infrared LED and a red LED, with output on an LCD.

## How it works

- Alternates the IR and red LEDs and reads the photodiode response through the ADC.
- Moving-average filtering smooths the curve and rejects false minima/maxima.
- Heart rate is derived from the minima of the IR curve over 15-second windows.
- SpO2 is estimated from the ratio of the red/IR AC and DC components.
- Results are shown on a 4-bit LCD (PORTD high nibble); LEDs indicate status.

## Files

- `main.c` — complete firmware in C (AVR: `avr/io.h`, interrupts, ADC, LCD driver).

## Context

Academic project from the Embedded Systems course (ISEP).
