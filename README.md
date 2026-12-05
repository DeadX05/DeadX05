## Hi, I'm Boburjon 👋
 
Third-year Robotics & Intelligent Systems student at Constructor University Bremen. I build robot software in ROS 2 and Python, write embedded firmware in C/C++ for ESP32, and I like making systems that are tested, containerised and documented.
 
📍 Bremen, Germany · 💬 Uzbek · Russian · English (C1) · German (B1) · 📫 [bobur.rajab05@gmail.com](mailto:bobur.rajab05@gmail.com) · [LinkedIn](https://www.linkedin.com/in/boburjon-radjapov-b2071632b)
 
## 🤖 Robotics
 
- **[Autonomous Inspection Robot](https://github.com/inteeed/autonomous-inspection-robot)** - ROS 2 Humble TurtleBot3 inspection system that simulates industrial site patrols, detects ArUco equipment markers, flags visual anomalies, and generates inspection reports.
- **My role:** Wrote the Nav2 waypoint follower, anomaly detector, inspection scheduler, live dashboard and JSON/CSV/PDF reporting; added 4 launch configurations (simulation, Nav2 + SLAM, hardware, intelligence stack), a Docker image and a GitHub Actions build/test workflow. The package is covered by 34 pytest tests.
- **[Multi-Robot Coordination](https://github.com/DeadX05/Multi-robot-Coordination)** - ROS 2 simulation where two robots share a grid map and receive tasks from a central allocator through ROS 2 topics, demonstrating multi-robot coordination, task allocation, node communication, launch configuration, and testable planning logic.
- **My role:** Designed and implemented the full ROS 2 system, including the shared map publisher, task allocator, robot agent nodes, launch/config files and unit tests for the allocation algorithm. The allocator assigns tasks by priority to the idle robot with the shortest obstacle-aware path, verified by 6 unit tests.
- **[CAN-Bus Joint Controller](https://github.com/DeadX05/can-joint-controller)** - Two-node ESP32 robotic joint controller over CAN bus, with PID position control for an N20 motor, encoder feedback, telemetry logging, CAD mount design, and demo media.
- **My role:** Designed the CAN command/status protocol (IDs 0x100/0x110, 0.1° resolution, 250 kbit/s), implemented the Node B supervisor firmware (command entry, live status, CSV telemetry logging), handled integration testing (steady-state error 0.0–0.5° across −45° to 180°) and wrote the project documentation.
- **[ROS Memory Game](https://github.com/ALMOWAFI/risproject)** - ROS-based robotic memory game using a Franka Panda arm, computer vision, and multi-node coordination for interactive gameplay.
- **My role:** Implemented the game node (sequence generation, scoring, timeout handling) coordinating the vision and MoveIt motion nodes; created a virtual robot model for simulation-based testing; fixed block detection and tuned arm motion to run on the real robot; verified node communication during end-to-end integration and wrote the documentation.
- **[HRI Legibility of Robot Motion](https://github.com/ALMOWAFI/HRI2026-Legibility-Of-Robots-Motion)** - Human-robot interaction study on a UR5e arm (ROS 1 / MoveIt) comparing predictable and legible reaching motions, where participants guess which of four cubes the robot is reaching for and rate their confidence, with a constrained optimizer that generates legible trajectories and a game-based participant interface.
- **My role:** Ran the study game during experiment sessions with participants, tested the game flow for errors during development, and made changes to the participant interface, such as adjusting the highest possible score.
- **AI Racing Coach** ([Frontend](https://github.com/giorgitrapaidze/ara-frontend) · [Backend](https://github.com/dbcoaqp/Constructor_Hackathon_2026_GENAI)) - AI-powered racing coach (GenAI Hackathon 2026) that streams real autonomous-racing telemetry from Yas Marina Circuit (ROS 2 MCAP logs) into Foxglove over WebSocket and gives performance feedback through a live HUD and coaching overlay.
- **My role:** Contributed to both frontend and backend development, implemented data processing and integration logic, and tested the application and server during end-to-end system integration.
 
## 🛠️ Skills
 
- **Languages:** Python · C · C++ · C# (basic)
- **Robotics:** ROS · ROS 2 (Humble, Foxy) · Nav2 · SLAM Toolbox · MoveIt · Gazebo Classic · RViz
- **Embedded:** ESP32 · CAN bus (TWAI, MCP2551) · PID control · motor drivers · encoders
- **Tools:** Linux · Git · Docker · GitHub Actions · pytest · Foxglove · OpenCV
