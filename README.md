# Priority-Based Load Shedding System

## Overview
A power-system concept project that sheds (disconnects) lower-priority electrical loads first during a power shortage, while keeping essential loads supplied for as long as possible.

## Tools / Components
- Load priority classification (essential vs. non-essential loads)
- Relay-based switching for connecting and disconnecting loads
- Control logic / microcontroller-based decision making
- Indicator lamps or display for load status
- Regulated DC power supply for the control circuit

## What I Did
- Classified loads by priority and defined the shedding sequence
- Designed the switching arrangement so non-essential loads are disconnected first
- Tested the sequence under simulated shortage conditions
- Documented the concept and its relevance to reliable power distribution in Bangladesh

## Concepts Used
Load management, relay switching, power-system reliability, and control logic.

## Test Scenarios

- Normal supply: all priority levels remain connected and indicators match the actual relay states.
- Limited supply: non-essential loads disconnect first, then lower-priority loads if the shortage continues.
- Recovery: reconnect loads in reverse priority order with a short delay to avoid a sudden inrush.
- Fail-safe: if the controller loses power, essential loads should not depend on software alone to stay supplied.
