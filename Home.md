Welcome to the Anomaly_detection_at_SWaT wiki!
The main propose of this project is to implement a code that can detect attacks on CPS by looking at anomalies at sensors measurements. 
The approach is to use an LSTN-RNN to predict the normal next observation and then compare it with the measured observation, after that use CUSUM to decide if the observation was an anomaly or not. 