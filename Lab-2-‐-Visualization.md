# Overview

# Goals

The goals of this lab we to utilize various codes to make different plots and create visuals such as scatter plots, histograms, polar plots, etc. This is the stepping stone for plot coding that we will be using throughout the semester.

The main tool that we will be using in order to do so is matplot.lib: ```from matplotlib import pyplot as plt```

## Warmup Functions
```python 
# test modulo function here by printing the output for the two lines
print(10 % 2)
print(9 % 2)
```

```python
# create your function here
def oddeven(n):
  if type(n) != int:
    print('please enter an integer')
  elif n % 2 == 0:
    print("even steven")
  else:
    print("that's odd...")
```
These are review functions that we discussed in the last lab.

## Reading Data and Plotting it
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt

# open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
plt.plot(temperature,magnitude,'b*')

# set alpha to 0.2 so you can easily see the points
alpha=0.2

# limit the x range uto (0,13000) by using plt.xlim()
plt.xlim(0,13000)

# limit y range uto (-5,20) by using plt.ylim()
plt.ylim(-5,20)

# invert the x axis 
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis 
ax.invert_yaxis()

plt.xlabel('Temperature (K)')
plt.ylabel('Magnitude')
plt.text(10000,15, "White Dwarfs")
plt.text(5000,0, "Giants")
```

![image](https://github.com/user-attachments/assets/862f8c73-007c-4545-87e5-a38793951792)

```python
# plot again using the scatter plot command,
plt.figure(figsize=(7,6))
# invert the y axis 
ax.invert_yaxis()

plt.scatter(temperature,magnitude,c='red') # Changed c-temp to c=temp
plt.xlabel('Temperature (K)')
plt.ylabel('Magnitude')
# color code by the temperature of the star
#note that c=mycolor is how you add color to the scatter plot
```

![image](https://github.com/user-attachments/assets/709ba358-fc83-4395-a6ea-2f1d1cef4ebf)


This result comes from the data that was in http://www-personal.umich.edu/~mejn/cp/data/stars.txt

## Polar Plot
```python
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.linspace(0,2,200)

# create an array of angles, theta, that is 2*np.pi*r
theta = 2*np.pi*r

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
![image](https://github.com/user-attachments/assets/02a5c57f-10a7-489b-a3a8-2881c4a96557)

With this code, we get a polar plot that has a spiral shape to it that starts in the center and spirals out to pi(0 deg)

## Displaying an Image
```python 
from google.colab import files
uploaded = files.upload()
```
```python
# code to plot your second image here
myimage = image.imread("SSCC_PS_Stair_tower-2.jpg")

plt.imshow(myimage)
```
![image](https://github.com/user-attachments/assets/620aaa1e-5f5b-4dbb-8ffa-1c902a40e6f1)

This comes from uploading a file from your computer into the code. By using image.imread("name of your image file") it will present any image that comes from google and your computer.

## Histogram
```python 
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a solid vertical line at the average
# you can pick the color, but it should be different from the histogram
# use plt.axvline()
plt.axvline(np.mean(gauss_values), color='green')
# add code to plot dotted vertical lines at
# you can pick the color, but it should be different from the histogram
# average + std
# average - std
plt.axvline(np.mean(gauss_values)-np.std(gauss_values), color='orange', linestyle='dashed')
plt.axvline(np.mean(gauss_values)+np.std(gauss_values), color='blue', linestyle='dashed')
# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?
```
![image](https://github.com/user-attachments/assets/e4f6bad9-ef6f-4c58-8f0d-51ba1f628dab)

## Multipanel Plot
```python
# Your code here
plt.subplot(2,2,1)
plt.plot(theta,np.sin(theta))

plt.subplot(2,2,2)
plt.plot(theta,np.cos(theta))

plt.subplot(2,2,3)
plt.plot(theta,np.tan(theta))

plt.subplot(2, 2, 4)
plt.plot(theta, np.sin(theta), label='sin(θ)', color='blue')
plt.plot(theta, np.cos(theta), label='cos(θ)', color='red')
plt.plot(theta, np.tan(theta), label='tan(θ)', color='green')
plt.ylim(-10, 10)
plt.grid(True)
```

![image](https://github.com/user-attachments/assets/f254fa71-14f8-459b-aab4-0ff1bbb51899)

With these lines of code, you can create separate plots and then combine them into one plot. By changing the color, you can then identify which function in the plot is which.

## 3D Plots
```python
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
plt.title('Charge Through a Magnetic Field 3D Plot')
```

![image](https://github.com/user-attachments/assets/95494e76-e362-4d9f-a312-8b76b3901f1e)

Something that would result in this upward spiral motion is something that is familiar if you have taken gen phys before. This is what happens when a charged particle moves through a magnetic field; as it travels it spirals through as well generating the motion in the graph above.

## Your Own Plot
```python
plt.style.use('_mpl-gallery')

# Make data
np.random.seed(23212312)
n = 250

rng = np.random.default_rng()
x = rng.uniform(15, 20, n)
y = rng.uniform(5, 185, n)
z = rng.uniform(-15, 15, n)

# Plot the data
fig, ax = plt.subplots(subplot_kw={"projection": "3d"})
ax.scatter(x, y, z)
ax.set_xlabel('x-label')
ax.set_ylabel('y-label')
ax.set_zlabel('z-label')

plt.show()
``` 
![image](https://github.com/user-attachments/assets/2a63c754-40be-40dd-ab4c-845367e788ee)

Depending on which type of plot you wish to do, you can refer to a plot's code and replicate it in a python notebook. For me, I decided to 3D scatter plot with x y and z coordinates and 250 random points within the plot. 

## Conclusion

These are just a few examples of plots that can be done and will be used throughout the course and potentially in the future, depending on one's career choice.
