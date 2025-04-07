# Overview 

## Goals 

The goal of this lab is to not only understand what the Fourier transform is, but that almost all functions can be written as the sum of cosine and sine functions. By completing this lab, we aim to develop intuition for Fourier transforms. 

# Part 1: Summing Cosine Functions
```python
# use linspace to set up time array called t
t = np.linspace(0, 4, 100)

w = [np.pi, 2*np.pi, 4*np.pi]
A = [0.5, 1, 0.75]
phi = [np.pi/2, np.pi, 3*np.pi/2]
# set up the three cosine curves
y1 = A[0] * np.cos(w[0] * t + phi[0])
y2 = A[1] * np.cos(w[1] * t + phi[1])
y3 = A[2] * np.cos(w[2] * t + phi[2])
# sum the three curves
sumwave = y1 + y2 + y3
```
```python
# create your graph here
plt.plot(t, y1, label='y1')
plt.plot(t, y2, label='y2')
plt.plot(t, y3, label='y3')
plt.plot(t, sumwave, label='sumwave')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')
plt.legend()
```
The codes above will help us graph individual curves and the sum of each function. We first create a time array that goes from 0 to 4 with 100 steps. Then we set the angular frequency of each cosine curve as (pi, 2pi, and 4pi), as well as the amplitudes (0.5, 1, 0.75), and the phase shifts (pi/2, pi, 3pi/2). Now that we have the code for each individual cosine curve, we can plot each curve from the general formula Acos(wt + phi) vs time. Finally, we can plot the sumwave, y1 + y2 + y3 which gives us the sum of all the curves as shown below:

![image](https://github.com/user-attachments/assets/a928707b-4898-4e2d-b969-fcb65ccbd0ed)

As you can see from the graph, the curves for 1, 2, and 3, are graphed in blue, orange, and green. The red line represents the sumwave, which is adding up all of the curves together to represent one curve. 

# Part 2: Fourier Transform 
```
# take the FFT of the summed wave by passing sumwave into np.fft.rfft
# save the output into the variable Y

Y = np.fft.rfft(sumwave)

# set power equal to the absolute value of Y
power = np.abs(Y) # the power

# set n equal to the length of the time array
n= len(t)

# calculate the time step between data points
dt = t[1] - t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)


# create a figure showing power versus frequency
plt.figure(figsize=(8,6))
plt.plot(freq, power)
# label the axes
plt.xlabel('Frequency (Hz)')
plt.ylabel('Power')
plt.title('Power vs Frequency')
# add a grid using plt.grid()
plt.grid(True)
```
By using numpy's built-in function (fft) we can compute the Fourier transform of the summed wave. The following code takes the output and saves it into variable Y. Next we set power equal to the abs value of Y and set n equal to the length of the time array. Then, we calculate the time between each point and use the rfftfreq function to get the array of frequencies. Finally we can create the power vs frequency graph which looks like:

![image](https://github.com/user-attachments/assets/f234b121-285f-4bbc-ad36-c3f73d8ca0e3)

As you can see from the graph, there are three spikes in the curve between 0 and 2 Hz. The first spike reaches about 25 W, the second 50 W, and the third around 38 W. We can also graph the inverse Fourier function. 

```python
# feed Y into irfft and set the result equal to Yinv
Yinv = np.fft.irfft(Y)

# create a plot that shows Yinv vs t
plt.plot(t, Yinv, label='Inverse fft')
# overplot sumwave vs t using a dashed line
plt.plot(t, sumwave, label='Original Wave', ls='--')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')
plt.legend()
# add a grid using plt.grid()
plt.grid(True)
```

![image](https://github.com/user-attachments/assets/9f315686-bbf1-41d6-a2f7-34f7909d727b)

This code gives us the inverse of the Fourier transfer that we calculated above. We originally calculated a wave, then we computed the Fourier transformation of the wave, and then we calculated that inverse. The interesting thing is that the inverse function returns the original wave so they fall along the same curve. 

# Part 3: Analyzing the Periodicity in Sunspots.

In order to analyze the periodicity in sunspots, we must look at the data given to us. We can use the !wget command in order to 'grab' the sunspots.txt file, which gives us the observed number of sunspots for each month since January 1749. Wow. Next we can read the file and save the month and sunspots section of the data as month and nspots from the np.loadtxt('file name', unpack=True) command.

```python
# make your graph here
plt.plot(month, nspots)
plt.xlabel('Month')
plt.ylabel('Number of Sunspots')
plt.title('Number of Sunspots vs Month')
# add a grid using plt.grid()
plt.grid(True)
```
![image](https://github.com/user-attachments/assets/19a0395d-703a-49a5-b7ad-34f82572daba)

Based on the graph, we can see that there is a lot going on. The curve is fluctuating rapidly as the number of sunspots increases and decreases with a few spikes reaching a max of about 250 sunspots in month 2500. This shows that the periodicity of sunspots changes a lot with the number of months. 

## Analyzing number of sunspots using Fourier

We can use the rft function in order to analyze the number of sunspots if we wanted to.

```python
# run fft on nspots
Y_sunspots = np.fft.rfft(nspots)
```
```python
# copy code from part 2 to convert the output of fft

n = (len(nspots))

power_sunspots = np.abs(Y_sunspots[0:int(n/2)])/(n/2+1)

# the following code converts the time array to a frequency array
TMAX = (month[1]-month[0])*(n-1) / 12
df = 1/TMAX # this is the lowest frequency we can sample
frequency_sunspots=np.arange(int(n/2))*df

# convert the frequency to period: period = 1/frequency
period_sunspots = 1/frequency_sunspots

# plot the power versus period, rather than versus frequency
plt.figure(figsize=(8,6))
plt.plot(period_sunspots, power_sunspots)
# label the axes
plt.xlabel('Period (years)')
plt.ylabel('Power')
plt.title('Power vs Period')
plt.xlim(0,35)
# add a grid using plt.grid()
plt.grid(True)
```

![image](https://github.com/user-attachments/assets/f1e0bae6-a5d2-4058-aaa1-2edbecce62e4)

This plot represents the power vs the period in years for the number of sunspots. We changed the period from months to years and zoomed in to get a better look at the data. From zero years to about 5 years, the power goes up and down very periodically until it starts to increase in power and spread out. The power reaches a peak at about 11 years which represents the most amount of sunspots. This is accurate as the most amount of sunspots fall on a cycle of every 10-11 years. 

# Part 4: Build a Square Wave from Cosine

Before we code the next part of the lab, it is important to know one thing: almost all waves can be represented as a series of sine and cosine as they are fundamental wave functions. The goal is to use code to create a square wave by summing sine waves of various frequencies and amplitudes. 

```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T
t = np.linspace(0, 4, 500)

sumwave = 0

# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases

for i in range(1,50,2):
  # compute a new sine function
  y = (1/i) * np.sin(i * w0 * t)
  # plot the sine versus time
  plt.plot(t, y)
  # add the new function to the sum
  sumwave += y
# plot the sumwave vs time
plt.plot(t, sumwave, label='Square Wave Approximation', color='k',lw=3)
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')
plt.ylim(-1.00, 1.00)
plt.title('Square Wave from Cosine Functions')
plt.legend()
plt.grid(True)
```
This code takes in the period (T = 1 sec), dc offset (ao = 1), frequency (w0 = 2pi / T), and the time array from 0 to 4 with 500 steps. (t = np.linspace(0, 4, 500). With this code, we add 50 sine functions together in hopes of getting an accurate square wave, which is shown below:

![image](https://github.com/user-attachments/assets/7870a6a7-793d-484f-b7d5-7f6f091d2fdf)

Based on the graph, all the sine functions are going up and down so much due to the 500 time steps. However, our focus is on generating a square wave based on our code. The black line represents what we are looking for and we can see that the curve falls right in the middle of the square approximation. As we play around with the number of time steps and amount of sine functions, the approximation and curve itself will change. 

# Part 5: Analyzing Sound of Musical Instruments

When music is played, a sound wave is emitted. Though we cannot see it directly, we can code the waveform of various musical instruments. 

```python
# plot the waveforms
plt.figure(figsize=(12,4))
plt.subplot(1, 2, 1)
plt.plot(piano)
plt.title('Piano')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')
plt.grid(True)

plt.subplot(1, 2, 2)
plt.plot(trumpet)
plt.title('Trumpet')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')
plt.grid(True)
```
Once again using our !wget command, we can 'grab' the files for the piano and trumpet waveforms. The code plots the waveforms of each next to each other in order for us to compare the two. 

![image](https://github.com/user-attachments/assets/b5a38e1f-a873-4888-8ace-2448a651aaff)

We can see based on the two waveforms, the trumpet seems to have a more intense waveform than a piano. The piano seems more calm and subtle while the trumpet is loud and emphatic. 

## Analyzing Frequency Spectrum

```python
# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano = np.fft.rfft(piano)
# set Ppiano to the absolute value of Ypiano
Ppiano = np.abs(Ypiano)
# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet = np.fft.rfft(trumpet)
# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet = np.abs(Ytrumpet)
```
```python
# calculate the time array
timearr = np.arange(len(piano)) / 44100
# calculate dt
dt = timearr[1] - timearr[0]
# convert the output from rfft to a frequency spectrum
freq_piano = np.fft.rfftfreq(len(piano), d=dt)
freq_trumpet = np.fft.rfftfreq(len(trumpet), d=dt)

# plot power vs frequency for piano
plt.figure(figsize=(12,4))
plt.subplot(1, 2, 1)
plt.plot(freq_piano, Ppiano)
plt.title('Piano')
plt.xlabel('Frequency (Hz)')
plt.ylabel('Power')
plt.xlim(0,10000)
# plot power vs frequency for trumpet
plt.subplot(1, 2, 2)
plt.plot(freq_trumpet, Ptrumpet)
plt.title('Trumpet')
plt.xlabel('Frequency (Hz)')
plt.ylabel('Power')
plt.xlim(0,10000)
```

The following two codes are needed for us to generate the frequency spectrum of the same piano and trumpet. The first line of code computes the Fourier transformation for the piano and trumpet, like previously, using absolute values so we only see positive frequency on the spectrum. The second line of code is what we use to graph each spectrum. First we create a time array and convert the output from rfft to a frequency spectrum. Next, we plot the power vs frequency of the piano and then the power vs frequency of the trumpet. Using subplots, we can compare and contrast the two spectrum side by side. 

![image](https://github.com/user-attachments/assets/140219b8-158b-455a-934b-ca54e2e575ed)

We can see that the two frequency seems to fall from 0 to about 4500 Hz for the piano and about 8000 Hz for the trumpet. You may think that the two are different but they are actually playing the same note. How can this be? The graphs appear different due to each instrument having their own harmonics which is why the trumpet has more frequency lines compared to the piano. Another thing to note is the maximum frequency of each spectrum. Although one may look at the peak frequency of the trumpet, which is about 1044 Hz, the one we should be looking at is the leftmost frequency line. 

# Conclusion

This lab was very helpful as it offered us insight into the Fourier transformation. We found that almost all functions can be written in terms of sine and cosine functions to plot complicated systems. Additionally, we got to make a wave and its sum of cosine waves, analyzed the number of sunspots, and even determined the frequencies and harmonics of different instruments. Each lab we continue to strength our coding skills and further educate ourselves with new functions each time. 