# Sprint 3 — Motion Planning, Communication & Hardware Integration (4–6 weeks) ⚙️

**Goal:** Implement the G-code-like command generator, reliable serial streaming and flow control, Arduino firmware for motion control, and hardware integration tests.  
**Duration:** 4–6 weeks

## Objectives
- Motion command generator (G00/G01 etc.) from sampled splines
- Serial streaming manager with flow control, ACK/ERR handling
- Arduino firmware: command parser, command buffer, motion planner
- Hardware integration: mounting, motor calibration, homing
- End-to-end integration tests and final QA

## Key Tasks
- [ ] Implement `/gcode/generate` endpoint and sampling strategies (adaptive sampling)
- [ ] Implement serial manager with ACK/RESEND and BUSY handling
- [ ] Implement Arduino firmware features: homing, M114 position reporting, M03/M05 draw on/off
- [ ] Implement streaming control UI (Start/Pause/Resume/Stop) with progress reporting
- [ ] Create mechanical mount docs and basic BOM for testing
- [ ] Run integration tests and tune motion parameters
- [ ] Add safety features: emergency stop, limit clamp, and tests

## Acceptance Criteria
- Host → Arduino streaming completes a sample drawing without errors
- Arduino reports positions and status via `M114`/status messages
- System can recover from a simulated `ERR` or `BUSY` response
- Hardware is able to draw a simple square reliably

## Deliverables
- `examples/sample.gcode` files and logs of a successful run
- Firmware compiled and documented for one supported board (e.g., Mega2560)
- Hardware integration guide and calibration checklist

## Blockers / Risks
- Mechanical coupling reliability and friction can be significant
- Real-time timing issues on low-end Arduino boards — hardware-dependent

---
*Success tip:* Automate a small integration harness that can play a short `.gcode` file through the serial manager and verify `POS` updates/responses for CI-style regression tests when hardware is available. ✅
