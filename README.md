# RoboLab Studio

A browser-based virtual robotics lab where students write code, watch a simulated robot run it, and learn control, sensing and AI concepts without buying hardware.

**Live demo:** _add your GitHub Pages link here after step 4 of the setup_

## The problem

Engineering students get little hands-on practice with autonomous robots. Physical kits are costly and fragile, and one robot cannot serve a class of 60 or more. RoboLab gives every student their own robot in a browser tab, for free, with no installation.

## What it does

| Page | Purpose |
|---|---|
| Home | Overview of the platform |
| Practice | Guided tasks plus a custom task, each opening the simulator with the right parts and starter code |
| Robot | 360° 3D model of the robot with part-by-part explanations and wiring |
| Build | Choose which sensors and parts to install; wiring updates automatically |
| Simulate | Code editor beside a 3D lab: orbit, chase and top views, draggable balls and obstacles, custom line drawing |
| Learn | Q-learning (reinforcement learning): the robot learns a route by trial and error, with a live reward chart and policy arrows |

**Simulated hardware:** HC-SR04 ultrasonic sensor, IR line sensors, camera module, differential-drive gear motors with encoders, Arduino-class controller, motor driver and battery. Optional sensor noise and motor mismatch.

## Run it

No build step and no server. Download `index.html` and open it in Chrome or Edge. Three.js is bundled inside, so it works offline.

## Robot API (JavaScript)

```js
robot.forward(m)   robot.backward(m)   robot.turn(deg)   robot.turnLeft(deg)   robot.turnRight(deg)
robot.setMotors(left, right)   // -1 to 1
robot.stop()   sleep(seconds)   print(...)
robot.getDistance()   // ultrasonic, cm
robot.getLine()       // {left, right}
robot.getCamera(colour)
robot.getPosition()   robot.getHeading()
```

## Tech

Plain HTML, CSS and JavaScript in a single file. Three.js (MIT licence) is bundled for 3D. There is no backend, no database and no API key; the physics, sensor models and Q-learning run in the browser.

## Limitations (honest)

- Simulated, not photoreal: the 3D models are built from code and are proportioned like the real parts.
- 2D movement physics with simplified friction and wheel slip.
- Code is JavaScript. It does not run directly on Arduino (C++) or Raspberry Pi (Python), though the logic transfers.
- Progress is not saved and tasks are not auto-graded yet.

## Roadmap

- Python library for Raspberry Pi with the same commands as the simulator
- Task scoring and progress tracking
- Supervised learning (behaviour cloning) and a small CNN on the camera feed
- Randomised environments
- Pilot study with students for the paper

## Team

Harshith Yeerakar – B.Tech CSE (AI & ML), KG Reddy College of Engineering and Technology,

Built with AI-assisted development (Claude, by Anthropic) for code generation and testing.
