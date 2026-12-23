# Hybrid Solar Tracker for a Solar-Electric Vehicle

MSc thesis project, Robotics and Mechatronics Engineering, University of Dhaka (2025).

<img src="images/robot.jpg" alt="Four-wheeled prototype on grass with a tilted solar panel, light sensors and wiring" width="420">

## The question

When should a robot trust its sensors?

A solar panel on a moving vehicle has to keep turning towards the sun. Light
sensors show where the light is, but they become unreliable under cloud. A clock
and a compass still work under cloud, but they cannot see the real sky. This
prototype uses both and switches between them as conditions change.

## What I built

A small four-wheeled prototype with a two-axis, servo-driven solar panel,
controlled by one ESP32-S3.

| Part | Role |
|---|---|
| Four light sensors | Find the brightest direction |
| Real-time clock and compass | Set the panel direction from the time of day and vehicle heading |
| Two servos | Turn and tilt the panel |
| Power sensor | Measure panel voltage, current and power |
| GPS and SD card | Location and logging |
| IoT dashboard | Remote monitoring and control |

```mermaid
flowchart LR
    L[Light sensors] --> S{Which source<br/>to trust now?}
    C[Clock + compass] --> S
    S --> P[Two-axis panel]
    P --> M[Power measurement]
    M --> D[Dashboard and log]
```

## Status

- The prototype was built and tested outdoors in sunny and cloudy conditions,
  with one session per tracking method in each condition.
- A paper is being prepared. Measured results, the switching method and the
  firmware are not included here and are planned for release after publication.
- Next step: repeat the trials over many days to see how consistent the results are.

## Contact

Md. Shafin Ahmed: [LinkedIn](https://www.linkedin.com/in/mdshafinahmed) ·
[ORCID](https://orcid.org/0009-0004-3351-9893) ·
[Other projects](https://github.com/ShafinRME)

Researchers who would like to discuss the work are welcome to get in touch.

See [NOTICE.md](NOTICE.md) for copyright.
