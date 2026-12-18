# Upper-limb-multimodal-data
Including synchronously collected electromyography, IMU data, and six dimensional force signal data
The dataset includes data from seven subjects, with 1 set of data files per subject. Each set contains sEMG and IMU data (stored in a .csv file), six-axis force/torque data (stored in a .txt file with the same base filename as the corresponding sEMG and IMU data file), and the velocity ratios of individual motion segments (stored in v_rate1.txt).
The sampling frequencies of the sEMG, IMU, and six-axis force signals are 2148 Hz, 317 Hz, and 20 Hz, respectively.
In the sEMG and IMU data files, columns 1–6 contain the sEMG signals, while columns 7–12 contain the IMU signals. The six-axis force data consist of three-axis force and three-axis torque measurements.
The muscles corresponding to the sEMG channels, the placement locations of the IMU sensors, and the mounting position of the six-axis force/torque sensor are illustrated in Fig1(a) of the manuscript.
The velocity ratios correspond to the nine motion segments within each complete movement cycle, as illustrated in Fig1(b) of the manuscript. Each set of data files contains six complete movement cycles.
The duration of each motion segment can be calculated from its corresponding velocity ratio using the following equation:

t=5/v_rate

where t denotes the duration of the motion segment in seconds, and v_rate denotes the corresponding velocity ratio.
