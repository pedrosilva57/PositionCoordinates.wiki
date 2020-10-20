In this section are presented the related technologies, which were found during the research phase. Only the techniques used in the system are detailed, however, there are many other techniques and technologies which were studied. These are divided into three types: wireless-based, simple sending, and multiple sensing-based.

# Wireless based location
Besides Fingerprinting, other wireless-based techniques were studied, like distance estimation based on RSSI, and triangulation.

## Fingerprinting
This technique allows for higher precision than other wireless-based techniques, such as simple distance estimation and triangulation, by creating a database of distance measures in previously known coordinates, whose information serves to validate the distance measures obtained during the localization phase [1][5][2].

It involves two stages: the training phase and a query phase. In the training phase, the database or fingerprinting map is built, by collecting the RSS measured for each of the AP detected, in several points of the building, registering these values - fingerprints - and the respective location, which is known. In the query phase, the user inquires about his location, and the current RSS values measured for each AP, which will be compared to the values stored in the database. The selected position, which will be approximated, is the one that most closely matches the measurements made.

The main advantage of this technique is the fact that most buildings already have a wireless infrastructure, so no extra equipment is necessary. How- ever there are many disadvantages, such as the training phase required to obtain the location is extremely complex and tedious, having to be repeated if there are changes in the environment, which renders the fingerprints collected invalid; the variability of the signal, due to the propagation conditions, which makes the characteristics observed by the user different from the ones recorded during training, having an impact in the final results; and, the fact that the localization error could be high, depending on the technology used and the network coverage.

To overcome these problems there are solutions, that, for example, use the RSS values observed by the users to update the database, locating the fingerprint through Dead Reckoning, or using other technologies, such as Bluetooth, to divide the map into sub-spaces. This allows the observed fingerprints to be unique, improving precision.

# Multiple sensing-based location
Another technique analyzed in this category was Urban Sensing and Activity Recognition.

## Dead Reckoning
This technique is based on the assumption that the user’s initial position is known, utilizing GPS or other [2]. Based on this information, it calculates the current location by determining the trajectory in space, using data provided by the phone’s sensors [2] [5] [4]. 

With the accelerometer, it is possible to detect when the user has taken a step [2]. Using the magnetometer, which is the base for the compass, and the gyroscope to correct the error caused by the presence of metallic and electrical equipment in the environment, the direction of the step is calculated. By multiplying the number of steps with the step size, the traveled distance is determined.

This technique is simple and does not require any additional infrastructure or devices, since it uses sensors present in almost any smartphone today. However, there are a few problems with this technique, like the starting point having to be known; the quality of the sensors, which are affected by noise that can derail the position estimation, accumulating error over time. Because of this, it is normally used together with other techniques.

# References
[1] H. L. Artur Baniukevic, Christian S. Jensen. Hybrid Indoor Positioning With Wi-Fi and Bluetooth: Architecture and Performance. 2013.

[2] A. E. M. F. M. Y. R. R. C. He Wang, Souvik Sen. No need to war-drive: Unsupervised indoor location. 2012.

[3] T.-N. D. Y. J. X. L. U.-X. T. Ran Liu, Chau Yuen. Indoor Positioning using Similarity-based Sequence and Dead Reckoning without Training. 2017.

[4] Y. H. Wonho Kang. SmartPDR: Smartphone-Based Pedestrian Dead Reckoning for Indoor Localization. 2015.

[5] H. J. Q. Z. Y. C. S. L. X. Zhenghua Chen, Han Zou. Fusion of WiFi, Smartphone Sensors and Landmarks Using the Kalman Filter for Indoor Location. 2015.