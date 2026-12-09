# ECSE Week 15 Project Log

## 11/30 Out Sick
- Out sick, worked on report asynchronously, completed my section parts 7 and 8

## 12/2 First Day of Presentation
- Attended First day of presentations, listen to and asked questions

## 12/4 End of Class
- Second day of presentations, presented and celebrated end of course
- Returned lab kit to Devontae


# Team 1 — Internal Team Meeting Minutes

**Project:** Memorial bird-feeder deer deterrent  
**Date:** Wednesday, December 2, 2026  
**Time:** 12:45–1:45 p.m.  
**Location:** Glennan Lounge, in person  
**Attendees:** Joe Falkenburg, Ayan Sheikh, Emmett Gillespie, and Daniel Lim (all present)  
**Minutes recorded by:** Joe Falkenburg, team secretary

## Rehearsal and speaker handoffs

We ran through the talk in speaking order, checked our timing, and practiced the handoffs. Hearing the four sets of independently written notes aloud exposed places where the next speaker started explaining something a teammate had just covered. We agreed who would give each point its full explanation and changed the next speaker’s wording to refer back to it. We also used the timed run to decide what to trim and made those edits during rehearsal.

## Prototype recheck

We checked the camera’s aim so the feeder and the approaching person would be in view. We also checked that the feeder-mounted vibration sensor moved with the feeder. With one of us simulating a deer reaching toward and disturbing the feeder, we followed the ESP32-S3’s serial output from motion detection through camera evaluation. We saw the light flash and heard the alarm.

On a separate walk-past, motion registered, the camera captured images, and the serial output showed a completed evaluation and a decision to keep the deterrent off. The light and alarm stayed off as intended. Seeing the completed evaluation let us distinguish that walk-past from an attempt in which motion registered but the camera timed out before supplying an image. We inspected the connections and retried capture. We documented the intermittent timeout and observed a successful run with the same setup.

## Camera reliability, wiring, and future testing

We discussed having the controller retry a capture after a timeout. To investigate the intermittent failures, we proposed repeating captures with the setup held fixed and checking camera power and connections across runs. We wanted to record timeouts separately from completed evaluations that kept the deterrent off. We also discussed securing the feeder-unit wiring and adding strain relief so servicing or removing the unit would put less stress on the board.

For nighttime operation, the camera needs a usable image before the controller can decide whether to trigger the deterrent. We considered briefly lighting the scene when the PIR motion sensor detects movement, using infrared illumination, and comparing captures under existing and added light to see how much illumination was needed.

We proposed marking distances from the camera and repeating the same approach at each mark. Comparing where the PIR registered motion with what the camera subsequently reported would help us identify the range at which an approaching subject still produced a qualifying camera result. Repeating the approach from each distance would show how consistently it did so.

## Clock integration and feeder-board follow-up

Joe reported that the updated main-controller firmware compiled. He followed up with Daniel on the Wi-Fi channel question he had raised on November 29\. The feeder-mounted board sends vibration notifications over the main controller’s local network. Joining household Wi-Fi to set the clock could change the channel of that local network. Daniel’s documentation identified the network and the vibration message. We still needed the sender firmware and build configuration to check how the feeder board would reconnect after a channel change.

Daniel agreed to send Joe the feeder-board source and build configuration. Joe proposed flashing the updated main-controller firmware and testing the clock and controls on hardware. Joe and Daniel agreed to coordinate the two-board check. The presentation took priority, and the timing of that integration before the end of the semester remained uncertain.   