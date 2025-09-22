# README.md

# Octocopter Design for Fish Population Surveying

This project involves the design and construction of an octocopter drone tailored for surveying fish populations using a stereo camera and machine learning technology. The drone is developed in collaboration with **Sea Stereo**, a startup focused on providing innovative solutions for animal morphology research.

## Project Overview

The octocopter design was chosen for its efficiency and safety, allowing for longer flight times with smaller, more efficient motors. This drone aims to operate in no-fly zones while minimizing disturbance to fish populations, providing accurate data collection for potential customers such as fish farm owners and government agencies.

## Table of Contents
- [Design Specifications](#design-specifications)
- [Design Solution](#design-solution)
- [Project Results](#project-results)
- [Conclusion](#conclusion)

## Design Specifications

### Performance Requirements
- **Payload Capacity:** 5 lbs (including stereo camera)
- **Flight Time:** Extended duration with efficient motor and battery selection
- **Safety:** Reduced noise and propeller downwash
- **Design Focus:** Stability and reliability in wet environments

### Key Performance Metrics
- **Budget:** Under $2000
- **Weight:** Approximately 5 lbs
- **Thrust:** Sufficient to lift the drone and additional payload

## Design Solution

### Overall Assembly
The octocopter features a **Thicc 3.0 frame** from Shendrones, designed for eight motors in a coaxial configuration. This design allows for a compact and agile drone while maintaining sufficient thrust. The frame is primarily made of carbon fiber, providing an excellent strength-to-weight ratio.

### Physical Components
- **Landing Gear:** Constructed from carbon fiber tubes and a 3D printed attachment for stability.
- **Battery Protection:** A carbon fiber plate safeguards the battery, with a three-walled support for easy access and maintenance.
- **Flight Controller Spacer:** A custom spacer was designed to accommodate necessary solder connections for the flight controller.
- **Camera Mount:** Designed to point the camera downward for effective environmental monitoring.

### Electronic System
The electronic system includes:
- **Motors:** Selected the **Avenger 3110** motors for their cost-effectiveness and efficiency.
- **Batteries:** Two **6000 mAh 6S LiPo batteries** rated at 100 C, providing the necessary power.
- **ESCs:** Chose **TMOTOR F55A Pro 4-in-1 ESCs** to simplify wiring and control multiple motors.
- **Flight Controller:** Integrated with **ArduPilot** for streamlined control and compatibility with various components.

Diagram of electric control systems:

<img width="499" height="270" alt="image" src="https://github.com/user-attachments/assets/742f9514-b3ea-4146-94e0-e26976bc00b7" />

### Design Summary
The drone's total cost was **$1,198.20**, well within budget, allowing for additional testing materials and design iterations. The drone's weight aligns with the target specifications, ensuring it can lift the required payload effectively.

## Project Results

The team conducted initial flight tests to evaluate the drone's performance. Testing began at **5% throttle**, gradually increasing in increments of 5%. The drone successfully lifted off at **40% throttle**, demonstrating its capability to carry the SeaStereo attachment, which adds an additional 5 lbs.

### Flight Test Observations
- **Initial Testing:** Conducted with only the top propellers for safety.
- **Liftoff Capability:** Confirmed that the drone can lift its own weight along with the additional payload.

## Conclusion

The octocopter design successfully meets the requirements for surveying fish populations without disturbance. By utilizing a custom design approach, the team has created a reliable and efficient drone that operates within budget constraints. The project has laid a solid foundation for future development, including further testing and optimization of components.

### Future Work
- Improve mounting harness and add redundancies for critical components
- Conduct additional flight tests with full propeller configurations.
- Explore enhancements for video communication and data collection capabilities.

### Artifacts

Schematic and simulation of switch converter used during intial planning:

<img width="467" height="155" alt="image" src="https://github.com/user-attachments/assets/e2081c4d-703a-4e4d-bb1a-743678391484" />
<img width="360" height="160" alt="image" src="https://github.com/user-attachments/assets/8130faed-b5b1-4f62-b925-381bc7a4ac1a" />

CAD for electronics case:

<img width="220" height="132" alt="image" src="https://github.com/user-attachments/assets/0a204fbe-b17e-475a-b332-a91a960134e4" />

Camera mount and CAD:

<img width="335" height="132" alt="image" src="https://github.com/user-attachments/assets/9893dd95-5266-41a1-b345-4a09d5478b62" />

Battery mount and CAD:

<img width="467" height="175" alt="image" src="https://github.com/user-attachments/assets/ad913732-2652-4cd9-acbd-5ddb201155df" />

Bill of Materials:

<img width="559" height="258" alt="image" src="https://github.com/user-attachments/assets/1b3d9292-dc08-4135-ab68-2764aa1bcb28" />

This project exemplifies the application of engineering principles to create a practical solution for ecological research, balancing performance, cost, and functionality.
