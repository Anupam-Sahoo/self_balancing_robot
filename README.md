Arduino Self-Balancing Robot 🤖
A 2-wheel self-balancing robot built using an Arduino, an MPU9265 IMU, and a DC motor driver. This project is a classic example of a closed-loop control system, utilizing a PID controller to maintain its balance.

📜 Description
This robot dynamically balances on two wheels by continuously measuring its tilt angle and driving its wheels to counteract any lean. The "brain" of the robot is an Arduino, which reads data from an MPU9265 sensor to understand its orientation in real-time. A PID (Proportional-Integral-Derivative) algorithm then calculates the required motor speed and direction to maintain an upright position.

⚙️ How It Works
The core of this project is a feedback loop:

Sense: The MPU9265 IMU constantly measures the robot's tilt angle.

Process: The Arduino reads this angle and feeds it into a PID control algorithm.

Act: The PID algorithm calculates the precise speed and direction the motors need to turn. This command is sent to the motor driver, which powers the wheels to correct the robot's position.

This sense-process-act cycle runs hundreds of times per second, allowing the robot to react to changes and maintain its balance.

A Deeper Look at the MPU9265 Sensor
The MPU9265 is the sensory heart of this robot. It's an IMU (Inertial Measurement Unit), which is a device that measures and reports a body's specific force, angular rate, and sometimes the magnetic field surrounding the body.

The MPU9265 is a 9-axis sensor, which means it combines three different types of sensors into one tiny chip:

3-Axis Accelerometer: This measures linear acceleration. When the robot is stationary, the only acceleration it feels is gravity. By measuring which way gravity is pulling, the accelerometer can determine the robot's tilt angle. However, it's sensitive to vibrations and sudden movements, making its readings "noisy."

3-Axis Gyroscope: This measures angular velocity, or how fast the robot is rotating around its axes. It provides a very clean and immediate reading of how quickly the robot is falling over. The downside is that gyroscope readings "drift" over time, meaning small errors accumulate, eventually making the angle reading inaccurate.

3-Axis Magnetometer: This measures the Earth's magnetic field, essentially acting as a compass. While not strictly necessary for balancing, it can be used to find a stable "heading" and correct the gyroscope's long-term drift.

Sensor Fusion: The Best of Both Worlds 🤝
Neither the accelerometer nor the gyroscope alone is perfect for this task. The accelerometer is noisy but accurate long-term, while the gyroscope is precise short-term but drifts.

To get a stable and accurate angle reading, we use sensor fusion. An algorithm (like a Complementary Filter or Kalman Filter), often built into the MPU9265 library, intelligently combines the data from both sensors. It trusts the gyroscope for quick changes and uses the accelerometer to correct any long-term drift, giving the PID controller the reliable data it needs to keep the robot upright.

🛠️ Hardware Components
Microcontroller: Arduino Nano / Uno

Sensor: MPU9265 9-Axis IMU Module

Motors: 2x DC Geared Motors with Wheels

Motor Driver: L298N Motor Driver Module

Chassis: 2-Wheel Robot Chassis Kit

Power Source: LiPo Battery (e.g., 7.4V 2S) or a suitable battery pack

Wires: Jumper Wires

💻 Software & Libraries
Arduino IDE

Libraries:

Wire.h (usually included with the IDE)

A library for the MPU9265 (e.g., the MPU9250 library by Bolderflight, which is compatible).

🔌 Wiring
MPU9265 to Arduino:

VCC -> 5V

GND -> GND

SCL -> A5 (I2C Clock)

SDA -> A4 (I2C Data)

L298N Motor Driver to Arduino & Motors:

ENA -> Digital Pin ~5 (PWM enabled)

IN1 -> Digital Pin 6

IN2 -> Digital Pin 7

ENB -> Digital Pin ~10 (PWM enabled)

IN3 -> Digital Pin 8

IN4 -> Digital Pin 9

OUT1 & OUT2 -> Left Motor

OUT3 & OUT4 -> Right Motor

Power:

Connect the battery to the VCC and GND terminals of the L298N motor driver.

Connect the L298N's 5V output to the Arduino's VIN pin to power the Arduino from the same battery.

🚀 Setup & Usage
Assemble the hardware according to the wiring diagram.

Install the Arduino IDE on your computer.

Install the required libraries. Go to Sketch > Include Library > Manage Libraries... and search for the MPU9265/9250 library.

Upload the code to your Arduino board.

Calibrate the sensor. The first time you run the code, you may need to run a calibration sketch to find the zero-offsets for your specific IMU.

Tune the PID values. The Kp, Ki, and Kd constants in the code will need to be adjusted. Start with small values for Kp and Ki, and Kd at zero. Hold the robot and observe how it reacts, then slowly adjust the values until it balances on its own.

Power on the robot while holding it upright, give it a moment to stabilize, and then carefully let it go. Enjoy!

💡 Future Improvements
Remote Control: Add a Bluetooth module (like HC-05) or an nRF24L01 transceiver to control the robot's movement.

Obstacle Avoidance: Integrate ultrasonic sensors to detect and avoid obstacles.

Improved Stability: Implement a more advanced Kalman Filter for even better sensor fusion.
