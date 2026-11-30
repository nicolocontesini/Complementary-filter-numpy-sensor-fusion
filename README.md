# A Complementary filter accuracy analysis 
In this repository I will explore the main issue (noises) linked to signal acquirement and prove on a graph the effect of the complementary filter. Starting from a sinusoidal wave to which an artificial Gaussian noise is applied, the project proves how the computationally inexpensive blending of sensor data (gyroscope and accelerometer) can rebuild a steady signal from a disturbed one. My objective is to visualise how the algorithm behaves in differents simulated scenarios, each of them determined by set bias and Gaussian Noise. For simplicity, I have chosen a 2D case, where we can imagine a drone flying.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### The "noise" idea

No measurement in practical application is totally aligned with a "clean" model of data acquirement. The term "noise" is used to describe these ranodm variations.   

Note: in our simulation, a Gaussian noise will be injected into a sinusoidal wave. This kind of disturb is a mathematical model widely used for simulation and tests:

- it closely mimics natural interferences, such as the noise produced by digital sensors or hardware fluctuations.

- since it is based on a normal distribution, it is highly manageable to study, analyze, and implement in software.

- its fluctuations are simply added to the clean signal, making it easier to implement algorithm able to eliminate it.

- the “Central Limit Theorem” states that the sum of a large number of independent random variables (as in this simulation) tends toward a Gaussian bell-curve distribution. [3]


### The Complementary Filter

A complementary filter is a quick and effective method for blending measurements from an accelerometer and a gyroscope to generate an estimate for orientation.

The filter works assigning specific weights to the measurements provided by the two sensors, so as to [1]:

-	smooth high-frequency spikes measured from the accelerometer
  
-	mitigate gyroscopic drift.
  
Before moving on a brief description of the two sensors considered for this simulation, consider the following statement, necessary to understand the conclusion drawn from each experiment.
In the complementary filter, the value of Bias settles at a constant limit, called B_max, described by the following equation:

$$
B(t) = B_{\max}\left(1 - e^{-k_{\text{drift}} \cdot t}\right)
$$

where k is a constant which expresses the rate at which $B(t)$ approaches $B_{\max}$, $t$ stands for time since the filter started.
Such specification is necessary because, in absence of this formula, the simulation would have lost the crucial detail of the offset: by simply adding B to the true angular velocity value, the growing offset would not be visible, since a graph plotting the measured velocity would only represent the true angular velocity simply offset by a value $B$.

## Accelerometer

A 3D accelerometer estimates the tilt angles (pitch and roll) by measuring the projections of the gravity vector. For instance, pitch is computed as:

$$
\theta = \arctan\left( \frac{a_x}{\sqrt{a_y^2 + a_z^2}} \right)
$$

where $a$ represents the acceleration measured along each respective axis ($a_x, a_y, a_z$). [1] 

However, accelerometers are highly sensitive to high-frequency noise: mechanical vibrations and external forces temporarily add up to the gravitational acceleration vector, instantly distorting the true angular measurement.
For this analysis, I assume that the sensor is only affected affected by noise from the system’s vibrations, and any static bias has been previously calibrated to zero.

## Gyroscope
A 3D gyroscope is a sensor that measures the angular rate by applying the theory of the Coriolis effect, which refers to the force of inertia that acts on objects in motion in relation to a rotating frame.
It is composed of a mass which, when experiences a force, causes a change in capacitance which is then converted into an electrical signal proportional to the angular rate.
The sensor estimates the value of $\Delta\theta$ in a 3D space computing

$$
\Delta\theta = \omega \cdot dt
$$

where omega must not be intended as the real $\Delta\theta / \Delta t$, since offset ($B$) and micro-vibrations ($mu$) occur:

$$
\omega = \omega_{\text{real}} + B + \mu
$$

In my code, I decided to consider a constantly generated Gaussian noise to simulate disturbs such as micro-vibrations :

$$
\omega_{\text{measured}} = \omega_{\text{true}} + B + \omega_{\text{noise}}
$$

## The weight α

The weight ($\alpha$) assigned to raw data is proportional to the level of accuracy expected from each sensor, considering both noise and offset (see above): for short time intervals $\tau$, the algorithm assigns higher reliability to the measurement from the gyroscope, since the accelerometer may detect high spikes in the change of pitch over time, due to noise.

Technically speaking, the algorithm applies a low-pass filter to the accelerometer and a high-pass filter to the gyroscope.
Thanks to these two sources and weights, the filter can counterbalances the gyroscope's tendency to drift and smoothes potential noise spikes detected from the accelerometer.

## The time constant τ
In a complementary filter, τ is the time constant that determines the cutoff frequency between the high-pass filter (for the gyroscope) and the low-pass filter (for the accelerometer). It represents the time scale (in seconds) at which the filter transitions from trusting the gyroscope to trusting the accelerometer. For events shorter than τ seconds, the filter relies mostly on the gyroscope to capture fast movements without vibration noise. For timescales longer than τ seconds, the filter relies on the accelerometer to correct for gyroscope drift.

- Increasing τ (e.g., 1.0 s to 5.0 s): Trusts the gyroscope longer and rejects linear acceleration or mechanical vibrations more aggressively. Larger values of τ are preferable in sustained-acceleration systems (like a fast-moving drone or car), and a low-drift gyroscope.

- Decreasing τ (e.g., 0.1 s to 0.5 s): Trusts the accelerometer more and corrects gyroscope drift faster. Smaller values of τ are preferable when the system operates in a relatively vibration-free environment, and the gyroscope drifts quickly.


```math
\tau = \frac{\alpha \cdot dt}{1 - \alpha}
```

The physical quantity also determines the offset angle around which the measurement tends to settle:

```math
\Delta\theta_{\infty} = \tau \cdot B
```


```math
\alpha = \frac{\tau f}{\tau f_c + 1}
```

and 


```math
f_c = \frac{1}{2\pi\tau}
```

where $f_c$ is the cutoff frequency.

In a complementary filter, it plays a crucial role. Tuning the cutoff frequency effectively increases or decreases the bandwidth of the low-pass filter.

- Increasing $f_c$ provides faster offset correction (limiting drift buildup), at the cost of letting more high-frequency noise through.
  
- Conversely, lowering $f_c$ effectively suppresses noisy spikes, but results in faster offset buildup.


The choice of τ depends on the environment in which the sensor is supposed to be used [5]:

| Phenomenon | Recommended $\tau$ | Reason |
| :--- | :--- | :--- |
| Gyro bias | Small $\tau$ | $b\tau = \Delta\theta_{\infty}$ |
| Linear acceleration, bumps | Large $\tau$ | Disturbance lasts for a time; the filter averages for $\tau$ |
| Vibrations | Large $\tau$ | Attenuation grows with $f \times \tau$ |


Due to the relationship between α and τ, a precise evaluation for τ is necessary. For example, using α = 0.98 at f = 50 Hz gives τ = $0.98\text{ s}$, at f = 1 kHz it gives $0.049\text{ s}$, resulting in very different behaviour. 


## RMSE 
So as to get a visible report of different results obtained through different B_max and k-drift, I decided to make the program compute the RMSE (Root Mean Square Error) for each set of 40 values, where each value corresponds to one measurement acquisition from the sensor. 
The ground truth corresponds to the clean singnal.
This measure is an appropriate evaluation metric because it represents the standard deviation of the residuals. [3]


## Method and Simulation
The following section focuses on the estimation and understanding of the filter's accuracy, obtained through a mathematical abstraction and analysis. 
My analysis is based both on the study of RMSE and graphs for different scenarios, each of them characterized by set weight (α), noise (mu/ omega_measured) and drift (B/ B_max).
So as to provide a simple and clear representation of the filter mechanism, I wrote a program which simulates it.

The np.random.normal function draws random samples from a normal distribution around a specified mean. To realistically simulate the accelerometer's sensitivity to vibrations (which cause random measurement spikes), I set a relatively high standard deviation (np.random.normal(3.0, 1)). Setting the mean to $3.0^\circ$ with a spread of $1^\circ$ models a static system held at a constant tilt angle of $3.0^\circ$, ensuring that any fluctuations around this baseline are purely induced by noise.

As a first take, make reference to the table below

(not to be intended as a test report)

| Tau interval | Accelerometer angle (degree) | Gyro omega (degree/s) | Filtered angle |
| :--- | :--- | :--- | :--- |
| 1 | 2.12863 | -0.65616 | 2.97614 |
| 2 | 2.15961 | -1.06365 | 2.94938 |
| 3 | 2.31481 | -0.47217 | 2.93207 |
| 4 | 2.61712 | -0.40057 | 2.92184 |
| 5 | 4.28818 (SPIKE!!) | 0.90776 | 2.95806 |

  
The following report shows the results obtained at different set values (I focused on alpha and drift). 
Note: α, representing the weight assigned to the two sensors, is usually a value that fluctuates between 0.90 and 0.99, causing the “complementary one” going from 0.10 and 0.01.

In the simulation I'm going to choose the most suitable τ value according to the differfent scenarios (each of them determined by set B_max and Gaussian noise)

### B_max = 0.05 °/s , noise = (0.0, 0.75), τ = 1.00 s (α = 0,990)
[Comparison1](images/comparison1.png)

[RMSE1](images/RMSE1.png)

### B_max = 0.05 °/s , noise = (0.0, 1.00), τ = 1.00 s (α = 0,990) 
[Comparison2](images/comparison2.png)

[RMSE2](images/RMSE2.png)

### B_max = 0.10 °/s, noise = (0.0, 0.50), τ = 0.35 s (α = 0,972)
[Comparison3](images/comparison3.png)

[RMSE3](images/RMSE3.png)

### B_max = 0.10 °/s, noise = (0.0, 0.75), τ = 0.35 s (α = 0,972)
[Comparison4](images/comparison4.png)

[RMSE4](images/RMSE4.png)

### B_max = 0.50 °/s, noise = (0.0, 0.75), τ = 0.15 s (α = 0,938)
[Comparison5](images/comparison5.png)

[RMSE5](images/RMSE5.png)

### B_max = 0.50 °/s, noise = (0.0, 0.75), τ = 1.25 s (α = 0,992)
[Comparison6](images/comparison6.png)

[RMSE6](images/RMSE6.png)

### Results

Since in test 2 the noise is higher (1.00 against 0.75), we expect a noisier correction: in line with the expectation, the difference between the two lies in the noticeably noisier correction in 2.

With higher $f_c$ in 3, we expect a faster offset compensation than in test 2, as can be observed in the RMSE3 graph compared to RMSE2: in RMSE3 graph data clusters near 0.125°, while the graph RMSE2 shows larger deviations. 

Both results 3 and 4, with the respective RMSE graphs, confirm our previous observations and support the explanation proposed earlier: higher $f_c$ means slower offset buildup, with a noisier result (note, in 4, higher spikes due to higher Gaussian noise standard deviation).

From the set values, we expect a noisier correction in test 5 than in test 4, and a significant offset. It is relevant to notice the effect of high $f_c$ (1.0675 Hz in 5 against 0.4549 Hz in 4): the offset almost immediately reaches its max amplitude.  

In test 6, the correction is not acceptable: due to a very low $f_c$ (the lowest in the simulation), noise is remarkably suppressed, but the correction drifts away reaching an amplitude approximately 1.7 times the ground truth.  














___________________________________________________________________________________________________________________________________________________________________________________
Nowadays, many technologies are integrated with complementary filter, thanks to the low computional expense required: the algorithm avoids large matrices (suc as the state covariance matrix in a Kalman filter), matrix multiplications and inversions. It stores only a few scalar values (such as the previous angle estimate, filter gain α, and time step Δ t).

Most common applications

• Drones and UAVs: Estimates roll, pitch, and yaw from IMU sensors (accelerometers, gyroscopes, and magnetometers) on resource-constrained flight controllers.

• Robotics and High-Vibration Environments: Tracks orientation when low compute overhead or resilience to vibration/over-ranging is needed.

• Wearables, Gait, and Biomechanics: Measures human locomotion, pedestrian navigation, or animal movement by separating slow orientation changes, mid-frequency gait, and fast strikes or vibrations.

• VR/AR: Provides responsive head or device tilt tracking using low-cost MEMS sensors.

• Signal and Audio Processing: Splits signals into complementary frequency bands (such as power- or delay-complementary filter pairs) for crossover networks and sub-band processing.
 
Among everyday applications, a notable one is in inertial navigation systems. Everytime the GPS signal is lost (think of a car travelling inside a tunnel), an IMU (if installed) is capable of reconstructing the trajectory, rather than simply leaving a straight line between the two ends of the tunnel. A Complementary filter, though, is not the most accurate solution: for example, it cannot perform auto-correction, differently from the Kalman filter which, though the computation of a weight (the Kalman Gain) within each cycle, is able to assign greater weight to the prediction than to the measurement itself (or vice-versa, accoridng to the resulting covariance matrix). 
The blending of these two algorithms is called CFK: a Kalman filter is used to estimate the gyroscope bias, and the complementary filter is then used for attitude estimation [4]. 


The inertial navigation system has strict requirements for the random drift rate of the gyroscope, and generally should reach 0.01°/h or even smaller.
Through Kalman esteem, the vehicle can still navigate and track his path precisely, even in absence of GNSS (INS (Inertial Navigation System) or Dead Reckoning).

_________________________________________________________________________________________________________________________________________________________________________________________


### Bibliography

[1] https://vanhunteradams.com/Pico/ReactionWheel/Complementary_Filters.html   

[2] Experimental comparison of Kalman and complementary filter for attitude estimation - Gonzalo F. Perez Paina, David Alejandro Gaydou, Javier Redolfi, Claudio José Paz, Luis Canali- 
 https://www.researchgate.net/publication/275957000_Experimental_comparison_of_Kalman_and_complementary_filter_for_attitude_estimation

[3] https://www.vectornav.com/resources/inertial-navigation-primer/math-fundamentals/math-filtering 

[4] Cascaded Complementary Filter Architecture for Sensor Fusion in Attitude Estimation - Parag Narkhede, Shashi Poddar, Rahee Walambe, George Ghinea, Ketan Kotecha 
https://pmc.ncbi.nlm.nih.gov/articles/PMC7998881/

[5] https://sensorimu.com/fusion/complementary
 
