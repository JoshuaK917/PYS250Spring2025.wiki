# Overview 

In 1985, there was an earthquake that occurred in Mexico City, a devastating one in fact. The earthquake damaged many buildings, specifically with heights of 6 - 15 stories, and in that range many of those buildings actually collapsed. Although many buildings collapsed, the buildings that did not were shorter than the 6 - 15 story range and taller than that range.

## Goals

The goal of this lab is to analyze seismic data during the Mexico City earthquake. Once again, we will be using the Fourier transformation to determine the dominant frequencies in the surface waves. Additionally, we will continue to further our coding skills and continue to apply them to real-world situations. 

# Part 0: Review of Fourier Transforms
```python
Generating the Fourier Spectrum
The Fourier transform can be obtained using the rfft function in the np.fft module. The result will be a vector of length N.
Y(f) = np.fft.rfft(y(t))

To get the Fourier spectrum, take the absolute value of  𝑌(𝑓)  to get the amplitude.

The following command can be used to generate an array of frequencies:

frequencies = np.fft.rfftfreq(N, d=dt)

You will sometimes see that people plot the Fourier amplitudes np.abs(Y) divided by the number of data points,  𝑁 , so that the values are not too large.
```

This is simply a review of the Fourier transform for future labs, and just in case you may have forgot.

# Part 1: Earthquakes from 1984-1986

## 1.1 Visualizing the data
```python
# your code here
plt.figure(figsize=(10,10))
plt.scatter(equakes['longitude'], equakes['latitude'], s=equakes['mag'])
plt.xlabel('longitude')
plt.ylabel('latitude')
plt.title('Earthquakes from 1984-1986')
plt.grid(True)
```

This code creates a scatter plot of the path of earthquakes based on the longitude, latitude, and the magnitude from 1984 to 1986.

![image](https://github.com/user-attachments/assets/5c3bcdf3-e1a2-441c-ba6f-2eb322be3568)

As you can see, the earthquakes do not fall a specific pattern and are not evenly distributed across the surface of Earth. They tend to fall along specific regions, particularly on the edge of the tectonic plates. 

## 1.2 Show the Distribution of Magnitudes
```python
# plot histogram of magnitudes
mybins = np.arange(2, 9, 0.5)

# create histogram
plt.hist(equakes['mag'], bins=mybins)

# set the y axis to log scale
plt.yscale('log')

# show the plot with title and labels
plt.xlabel('magnitude')
plt.ylabel('number of earthquakes')
plt.title('Earthquakes from 1984-1986')
plt.grid(True)

# Calculate the fraction of earthquakes with magnitude of 8
total_eqrthquakes = len(equakes)
eqrthquakes_with_mag_8 = np.sum(equakes['mag'] == 8)
fraction = eqrthquakes_with_mag_8 / total_eqrthquakes
print(f"The fraction of earthquakes with magnitude of 8 is {fraction}")
```

This code creates a histogram that contains the magnitudes of the earthquakes. We will set the range of the histogram so it captures the magnitudes from 2 to 8.5, using steps of 0.5. After doing this, we can plot the histogram and also calculate the fraction of earthquakes with a magnitude of 8. 

![image](https://github.com/user-attachments/assets/45f945d3-561f-4c24-9edf-82068f7c7d62)

Based on the distribution, we can see that this is a right-skewed distribution, with the highest magnitudes falling from ~ 2.5 to 5 and tailing off after 5. Additionally, the average magnitude for earthquakes from 1984-1986 is about 5 and the fewest being greater than 7.5-8.5. The fraction of earthquakes during this time period with a magnitude of 8 is about 0.102%.

# Part 2: Analyze Seismic Waves
```python
# your code to grab the file using wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv
```

First we must 'grab' this csv file which contains five columns, n (measurement number), time of measurement, acceleration, velocity, and displacement. This file contains data from a seismograph located in Mexico City during the earthquake. 

```python
# your code to read in the file use Table.read
from astropy.table import Table
seismic_data = Table.read('mex1985_waveform.csv')
# print the table so you can see the names of the columns
print(seismic_data)
```

From here, we can read the table of the csv file and then print the seismic data so that we can see what we are working with. The table prints each column and the values below. 

## 2.1 Plot the Time Series Data
```python
# plot the amplitude of acceleration, velocity, and displacement versus time
fig, axs = plt.subplots(3, 1, figsize=(10, 10))

# plot acceleration
axs[0].plot(seismic_data['time'], seismic_data['accel'])
axs[0].set_xlabel('time (s)')
axs[0].set_ylabel('acceleration (cm/s^2)')
axs[0].set_title('Acceleration')

# plot velocity
axs[1].plot(seismic_data['time'], seismic_data['vel'])
axs[1].set_xlabel('time (s)')
axs[1].set_ylabel('velocity (cm/s)')
axs[1].set_title('Velocity')

# plot displacement
axs[2].plot(seismic_data['time'], seismic_data['displ'])
axs[2].set_xlabel('time (s)')
axs[2].set_ylabel('displacement (cm)')
axs[2].set_title('Displacement')
```

This code will give us three plots versus time: acceleration, velocity, and displacement. After writing these lines of code we get the following graphs:

![image](https://github.com/user-attachments/assets/7eb55284-b786-4bcf-8ae9-4ee8be8d29ec)

The acceleration plot fluctuates significantly, indicating the intensity of the ground shaking during the earthquake. the peaks in the acceleration graph occur between 50 and 75 seconds and then fluctuates much smaller and back towards 0 m/s^2. The velocity plot fluctuates similarly to that of the acceleration but has a slightly smoother pattern. The bottom plot shows gradual increase and then decrease, indicating the overall movement of the ground during and after the earthquake. 

## 2.2 Determine the Frequency Spectrum
```python
# your code to calculate fft here
accel_fft = np.fft.rfft(seismic_data['accel'])
vel_fft = np.fft.rfft(seismic_data['vel'])
displ_fft = np.fft.rfft(seismic_data['displ'])

# calculate frequencies
N = len(seismic_data['time'])
dt = seismic_data['time'][1] - seismic_data['time'][0]
frequencies = np.fft.rfftfreq(N, d=dt)

# plot the Fourier spectrum of the acceleration, velocity, and displacement data
fig, axs = plt.subplots(3, 1, figsize=(10, 10))

axs[0].plot(frequencies, np.abs(accel_fft))
axs[0].set_xlabel('Frequency (Hz)')
axs[0].set_ylabel('Amplitude')
axs[0].set_title('Acceleration Spectrum')

axs[1].plot(frequencies, np.abs(vel_fft))
axs[1].set_xlabel('Frequency (Hz)')
axs[1].set_ylabel('Amplitude')
axs[1].set_title('Velocity Spectrum')

axs[2].plot(frequencies, np.abs(displ_fft))
axs[2].set_xlabel('Frequency (Hz)')
axs[2].set_ylabel('Amplitude')
axs[2].set_title('Displacement Spectrum')

plt.tight_layout()
```

Similar to the three plots above, we are now going to plot Fourier spectrum for the acceleration, velocity, and displacement data from above using np.fft. We use the code from above to create three subplots displayed together to show the frequency (Hz) versus Amplitude for each fft function (accel, vel, and displ). 

![image](https://github.com/user-attachments/assets/afd7df48-42f1-4921-ab53-3d22c4e707d4)

As you can see from the graphs the behavior for each follows the same pattern. There are some notable differences in each however. First, each graph appears to peak at a different amplitude; acceleration peaks at 60000, velocity peaks at ~ 20000, and displacement peaks at ~ 6000. The similarities of each graph is that the all sharply rise and peak at around the same frequency, and level off from ~ 3 and onward. This level off indicates the moments after the earthquake and seismic waves occur. 

```python
# your code to plot the results here for frequencies up to the Nyquist frequency
# Plot the Fourier spectrum focusing on dominant frequencies
fig, axs = plt.subplots(3, 1, figsize=(10, 10))

axs[0].plot(frequencies, np.abs(accel_fft))
axs[0].set_xlabel('Frequency (Hz)')
axs[0].set_ylabel('Amplitude')
axs[0].set_title('Acceleration Spectrum (Dominant Frequencies)')
axs[0].set_xlim(0, 1)
axs[1].plot(frequencies, np.abs(vel_fft))
axs[1].set_xlabel('Frequency (Hz)')
axs[1].set_ylabel('Amplitude')
axs[1].set_title('Velocity Spectrum (Dominant Frequencies)')
axs[1].set_xlim(0, 1)

axs[2].plot(frequencies, np.abs(displ_fft))
axs[2].set_xlabel('Frequency (Hz)')
axs[2].set_ylabel('Amplitude')
axs[2].set_title('Displacement Spectrum (Dominant Frequencies)')
axs[2].set_xlim(0, 1)

plt.tight_layout()
```

For the next few subplots, we are focusing on the dominant frequencies of each plot. This is essentially just zooming in on the Fourier spectrum to where the dominant frequencies are displayed. 

![image](https://github.com/user-attachments/assets/64056e0d-7a67-4177-bca3-37370ca33a06)

The frequencies with the maximum amplitude is 0.489 which is ~ 0.5 Hz. The larger amplitudes, which are the dominant frequencies, fall over the range of about 0.361 Hz to 0.522 Hz. 

![image](https://github.com/user-attachments/assets/1eb1134a-8fdb-49d0-9e0e-d0bdde5e1a5e)

This graph is the same spectrum as before just limiting the x-axis to 0.6 Hz. This represents the range where the dominant frequency falls under for each spectrum. We set x-lim to 0.6 because the frequencies >= 0.6 indicate the aftermath of the earthquake and seismic wave. 

```python
# max frequency
max_amplitude_index = np.argmax(np.abs(accel_fft))
max_frequency = frequencies[max_amplitude_index]

print(f"Frequency of maximum amplitude: {max_frequency:.3f} Hz")

threshold = 0.5 * np.max(np.abs(accel_fft))
dominant_frequencies = frequencies[np.abs(accel_fft) > threshold]

print(f"Range of dominant frequencies: {dominant_frequencies.min():.3f} Hz to {dominant_frequencies.max():.3f} Hz")

dominant_periods = 1 / dominant_frequencies

print(f"Range of dominant periods: {dominant_periods.max():.3f} s to {dominant_periods.min():.3f} s")
```

The following lines of code are used to answer questions 4-6 above.

# Part 3: Recommending Changes 

This part of the lab asks us to make any specific changes to avoid building structures that will succumb to the destruction of another earthquake. After some thought and consideration, as well as videos provided to display an earthquake (rotating table), we answered the following questions:

7. Based on this, what size buildings would resonate if another similar earthquake struck near Mexico City?

- Buildings with approximately 17 to 100 stories would be most susceptible to potential damage if another similar earthquake near Mexico City occurred. Specifically, buildings with heights between 6 and 15 stories would resonate most strongly with the dominant frequencies of the earthquake waves.

What changes, if any, would you recommend to the building code regarding the construction of new multistory buildings? Justify your response.

- Avoid constructing buildings with a natural frequency that falls within the range of dominant frequencies of the earthquake waves.

- Conduct thorough site-specific seismic hazard assessments before construction. This would help to identify potential risks and inform the design and construction of buildings.

- Implement stricter seismic design standards for buildings in the susceptible height range. This could involve using stronger materials, incorporating damping systems to absorb vibrations, and ensuring adequate ductility to withstand large deformations.

# Part 4: Summary of Results

Analyzing seismic data is crucial for understanding the frequencies and amplitudes of the seismic waves generated during the earthquake. This information can be used to identify the natural frequencies of buildings that are most vulnerable to resonance and to develop building codes that mitigate the risk of future damage. 

1. We observed the data from earthquakes between 1984 and 1986 with magnitudes from 2.5 to 8.5. This was used to understand the earthquakes location and magnitude distribution where we found most of the earthquakes to fall along the tectonic plates and have an average magnitude of ~ 5. 

2. We also used a time series dataset of acceleration, velocity, and displacement recorded by a seismograph in Mexico City during the earthquake. It was used to analyze the dominant frequencies of the seismic waves. 

3. Plots of acceleration, velocity, and displacement over time showed oscillations with periods of around 2-3 seconds. 

4. Fourier transforms of the seismic data revealed dominant frequencies between ~ 0.361 Hz and 0.522 Hz, with a peak around 0.489 Hz (~ 0.5 Hz). 

5. The dominant frequencies of the seismic waves align with the natural frequencies of buildings with approx. 17 to 100 stories. Specifically, buildings with heights between 6 and 15 stories resonate most strongly with these frequencies, leading to increased susceptibility of damage. 

6. By implementing the recommendations above, the safety and resilience of buildings in Mexico City and the surrounding area can be significantly improved to mitigate future impact. 

# Conclusion

After completing this lab, once again we applied the Fourier transform to real-world situations. In this lab we took a look at the Mexico City Earthquake in 1985, used the Fourier transform to model the seismic waves, and thought ahead towards the future: necessary precautions so this destruction does not happen again. 