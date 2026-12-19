# How it basically works
- Skynet-lite client communicates with GrSim by sending UDP packets formatted in `src/proto` to 127.0.0.1, GrSim listens and simulates the commands it received.
- Therefore, there is a two-step process.
  - Build GrSim via cloning `https://github.com/RoboCup-SSL/grSim`, or `https://github.com/Cuberates/grSim` for revised build for ARM64 MacOS. This repository contained the revised version of GrSim.
  - Build all components of skynet-lite `src/` and launch the skynet-lite client. 
## Building GrSim
  - Follow instructions outlined in `grSim/INSTALL.md`
