# Line Following Robot

A Line Following Robot is an autonomous robot that detects and follows a specific path using IR sensors and Arduino-based motor control.




 🚧 Project Status

⚠️ Work in Progress

The robot is still being built and tested.

Features

- Detects black line using IR sensors
- Automatically follows the path
- Arduino-based control system
- Simple robotic movement logic
- Beginner-friendly robotics project

 🛠 Components Used

- Arduino Uno / Nano
- IR Sensors
- L298N Motor Driver
- DC Motors
- Robot Chassis
- Wheels
- Battery Pack
- Jumper Wires

 
 ⚙️ How It Works

The IR sensors continuously read the surface below the robot.

- If the sensor detects a black line, the robot adjusts its direction.
- If the sensor detects a white surface, the robot continues moving.

Arduino processes the sensor data and controls the motors accordingly.

 💻 Technologies Used

- Arduino IDE
- Embedded C / Arduino Programming
- Robotics Fundamentals
- Sensor Integration

 🚀 Future Improvements

- Obstacle avoidance system
- PID control for smooth movement
- Bluetooth control
- Speed optimization
- Maze solving functionality

 📂 Project Structure

```bash
Line-Following-Robot/
│── code/
│── circuit-diagram/
│── README.md
