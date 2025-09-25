Question: “Compare the SLAM results in simulation and real robot. What differences did you observe and why do they occur?”



In simulation, SLAM performance is generally more stable and accurate compared to real-world experiments. In Gazebo, the robot operates in a controlled, noise-free environment where sensor data such as laser scans, odometry, and IMU readings are idealized. As a result, the generated maps are clean, walls appear straight, and loop closures happen reliably. Localization also tends to be precise because the virtual sensors do not experience drift, latency, or hardware limitations.

On a real robot, however, several sources of error affect SLAM results. Sensors such as LiDAR and wheel encoders are subject to noise, calibration errors, and drift. For instance, wheel slip or uneven surfaces can cause odometry inaccuracies, while LiDAR may return spurious readings due to reflective or transparent surfaces. Environmental factors such as dynamic obstacles (people, moving objects) and lighting changes further degrade mapping accuracy. As a result, real-world maps often include distortions, misalignments, or gaps compared to the simulation.

The differences occur primarily because simulation abstracts away uncertainties, while real robots must cope with the complexities of physical systems and unpredictable environments. This highlights the importance of robust sensor fusion, calibration, and filtering when deploying SLAM on actual robots, since models that perform well in simulation often require tuning and error compensation in practice.
