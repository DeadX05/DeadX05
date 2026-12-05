Hi, I'm Boburjon 👋

Third-year Robotics & Intelligent Systems student at Constructor University Bremen. I build robot software in ROS 2 and Python, write embedded firmware in C/C++ for ESP32, and I like making systems that are tested, containerised and documented.

📍 Bremen, Germany
💬 Uzbek · Russian · English (C1) · German (B1)
📫 bobur.rajab05@gmail.com · LinkedIn
🤖 Featured projects
Autonomous Inspection Robot · ROS 2 Humble · team of 2

A TurtleBot3 that patrols 5 ArUco-marked stations of a simulated industrial site, flags visual anomalies and writes inspection reports. My part: the Nav2 waypoint follower, anomaly detector, inspection scheduler, live dashboard and JSON/CSV/PDF reporting; 4 launch configurations (simulation, Nav2 + SLAM, hardware, intelligence stack), a Docker image and a GitHub Actions build/test workflow. The package is covered by 34 pytest tests. ROS 2 Nav2 SLAM Toolbox Gazebo OpenCV Docker GitHub Actions pytest

Multi-Robot Coordination · ROS 2 · team of 2

Two robots share a grid map and receive tasks from a central allocator over ROS 2 topics. My part: designed and built the whole system: map publisher, task allocator, robot agent nodes and launch/config files. The allocator gives each task, by priority, to the idle robot with the shortest obstacle-aware path, verified by 6 unit tests. ROS 2 Python path planning unit testing

CAN-Bus Joint Controller · ESP32 · team of 2

Two ESP32 nodes on a 250 kbit/s CAN bus: the joint node runs 100 Hz PID position control of an N20 motor with encoder feedback; the supervisor node sends commands and logs telemetry. My part: designed the CAN command/status protocol (IDs 0x100/0x110, 0.1° resolution), wrote the supervisor firmware (command entry, live status, CSV telemetry logging), ran end-to-end integration tests (steady-state error 0.0–0.5° over −45° to 180°) and wrote the documentation. C/C++ ESP32 CAN (TWAI) PID embedded

ROS Memory Game – Franka Panda · ROS · team of 4

A memory game where a Franka Panda arm shows a block sequence and the player repeats it, using computer vision and MoveIt. My part: the game node (sequence generation, scoring, timeout handling) that coordinates the vision and motion nodes; a virtual robot model for simulation testing; fixed block detection and tuned the arm motion to run on the real robot; documentation. ROS MoveIt OpenCV Franka Panda

HRI: Legibility of Robot Motion · ROS 1 / MoveIt

A human–robot interaction study on a UR5e arm comparing predictable and legible reaching motions: participants guess which of four cubes the robot is reaching for and rate their confidence. My part: ran the study game in experiment sessions, tested the game flow for errors and adjusted the participant interface (e.g. the highest possible score). HRI UR5e MoveIt user study

AI Racing Coach · GenAI Hackathon 2026 · team of 3 — frontend · backend

Streams real autonomous-racing telemetry from Yas Marina Circuit (ROS 2 MCAP logs) into Foxglove over WebSocket, with a live HUD and coaching overlay on the camera feed. My part: frontend and backend work on data processing and integration logic, plus end-to-end testing of the app and server. Python WebSocket Foxglove MCAP

🛠️ Tech stack
Area	Tools
Languages	Python · C · C++ · C# (basic)
Robotics	ROS · ROS 2 (Humble, Foxy) · Nav2 · SLAM Toolbox · MoveIt · Gazebo Classic · RViz
Embedded	ESP32 · CAN bus (TWAI, MCP2551) · PID control · motor drivers · encoders
Vision & AI	OpenCV · ArUco · camera calibration · optical flow · ML fundamentals
Engineering	Linux · Git · Docker · GitHub Actions · pytest · Foxglove
🏆 Also
🥉 3rd place, Sumo Robot Challenge 2026: CAD to competition in 4 weeks, with a 3D-printed chassis and a custom ESP32 control board.
🦆 Duckietown robots: ROS perception and navigation pipelines (Robotics Information Systems Lab).
