# Flying Fire Fighter

**A radio-controlled hexacopter for a high-rise firefighting concept**  
G. H. Patel College of Engineering and Technology · Electronics and Communication Engineering · December 2019 – May 2020

![Full 24-second flight test showing takeoff and climb](images/flight-test.gif)

[Download the original-resolution MP4 · 4.9 MB, silent](https://raw.githubusercontent.com/hab-1996/Flying-Fire-Fighter/main/videos/flight-test.mp4) · [One-page project portfolio](docs/project-portfolio.pdf) · [Aircraft before takeoff](images/hexacopter.png)

## What we built

Could a drone lift a firefighting hose to a point that crews on the ground struggle to reach? Our three-person team started with the aircraft. We assembled a six-motor prototype, integrated its flight controls and flew it outdoors using a lithium-polymer (LiPo) battery.

The recording shows a manually controlled takeoff and climb. We proposed a ground power supply and a hose system for a later version. We did not test either system or measure a firefighting payload.

## Flight hardware

| Subsystem | Components |
| --- | --- |
| Airframe and propulsion | Hexacopter frame, six brushless motors, propellers and electronic speed controllers (ESCs) |
| Power | Onboard LiPo battery and power distribution wiring |
| Flight control | DJI NAZA-M Lite flight controller and GPS module |
| Radio control | FlySky FS-i6 transmitter and FS-iA6B receiver |

### How the flight system worked

```mermaid
flowchart LR
    TX["Pilot · FlySky FS-i6"] -->|Radio| RX["FS-iA6B receiver"]
    RX --> FC["DJI NAZA-M Lite"]
    GPS["GPS module"] --> FC
    FC -->|Motor commands| ESC["ESCs"]
    BAT["LiPo battery"] --> PD["Power distribution"]
    PD -->|Power| ESC
    ESC --> M["Six motors and propellers"]
```

This diagram shows the main signal and propulsion power paths. The pilot controlled the aircraft throughout the recorded flight.

## Assembly and testing

We mounted the motors and propellers, soldered the power connections, paired the radio equipment and calibrated the flight controller. We resolved setup issues before the outdoor test. I worked with my teammates on assembly and configuration and personally piloted the aircraft.

| Before takeoff · 00:00 | Lift-off · 00:07.5 | Climb · 00:10 |
|:---:|:---:|:---:|
| ![Hexacopter on the grass](images/hexacopter.png) | ![Aircraft clear of the ground](images/takeoff.png) | ![Hexacopter climbing above the field](images/flight.png) |

## What would we test next?

Ground power could reduce the battery mass carried onboard, but the aircraft would then have to lift a cable as well as a hose. The first question is whether the mass saved would outweigh the suspended load at the intended height.

A follow-up study would measure available lift, motor current and temperature under controlled loads, then assess how cable drag and hose movement affect stability. Payload capacity, endurance and performance near water remain open questions.

## Team and credits

**Project team** — Muhammad Hasan Al Banna, Chaitanya Ambhorkar and Riyad Hossain  
**Faculty supervisor** — Dr. Kavindra Jain

This repository documents our bachelor's project. The video, preview and stills come from the flight recording embedded in slide 15 of our final presentation. The portfolio summarizes the work from my perspective as a team member and pilot.
