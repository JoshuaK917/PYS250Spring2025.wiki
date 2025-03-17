# Overview 

In class, we reviewed the units needed for this lab, mainly our distances which are measured in Astronomical Units (AU) and the time measured in years.

# Goals 

The goal of this lab is to not only continue to strength our coding skills, but also model the motion of a planet orbiting a star. To start, we will modeling Earth's motion around the Sun using code that can adapt to model other two-body systems. 

# Initialize the Function
```python
# write your initialize function here
def initialize(x0, y0, v0x, v0y, tmax, dt):
  """ Initialize arrays"""

  nsteps = int(tmax/dt)
  tarr = np.zeros(nsteps)
  xarr = np.zeros(nsteps)
  yarr = np.zeros(nsteps)
  vxarr = np.zeros(nsteps)
  vyarr = np.zeros(nsteps)

  tarr[0] = 0
  xarr[0] = x0
  yarr[0] = y0
  vxarr[0] = v0x
  vyarr[0] = v0y

  return tarr, xarr, yarr, vxarr, vyarr
```
For this code, to initialize the function, we input the following: initial x-pos, initial y-pos, initial x-vel, initial y-vel, total time, and time steps. This will then create an array for the needed variables: tarr, xarr, yarr, vxarr, vyarr. Finally, the function will return the following arrays, time, x-pos, y-pos, x-vel, and y-vel. 

# Distance 

When can then write a function for distance in order to calculate the distance between the Earth and Sun given the Earth's x and y positions.

```python
# write your distance function here
def distance(x, y):
  """ Calculate the distance between Earth and Sun"""
  r = np.sqrt(x**2 + y**2)
  return r
```
Using the equal above, r = np.sqrt(x**2 + y**2) will give us the distance between the Earth and Sun.

## Calculate Function

The next step is to write a code to calculate our function. 

```python
# write your calculate function
def calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer=True):
  """ Calculate velocity and position"""
  for i in range(1, len(tarr)):
    r = distance(xarr[i-1], yarr[i-1])
    tarr[i] = tarr[i-1] + dt
    vxarr[i] = vxarr[i-1] + -(4*np.pi**2 * xarr[i-1] / r**3) * dt
    vyarr[i] = vyarr[i-1] + -(4*np.pi**2 * yarr[i-1] / r**3) * dt
    if cromer == True:
      xarr[i] = xarr[i-1] + vxarr[i] * dt
      yarr[i] = yarr[i-1] + vyarr[i] * dt
    else:
      xarr[i] = xarr[i-1] + vxarr[i-1] * dt
      yarr[i] = yarr[i-1] + vyarr[i-1] * dt

  return tarr, xarr, yarr, vxarr, vyarr
```

This code will take in the following inputs, which are each array initialized before: tarr, xarr, yarr, vxarr, vyarr, and time step dt. The following function should then calculate the x and y velocities as well as time, and then return the following arrays in order, tarr, xarr, yarr, vxarr, and vyarr. 

# Make Plots
```python
# write your calculate function
def calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer=True):
  """ Calculate velocity and position"""
  for i in range(1, len(tarr)):
    r = distance(xarr[i-1], yarr[i-1])
    tarr[i] = tarr[i-1] + dt
    vxarr[i] = vxarr[i-1] + -(4*np.pi**2 * xarr[i-1] / r**3) * dt
    vyarr[i] = vyarr[i-1] + -(4*np.pi**2 * yarr[i-1] / r**3) * dt
    if cromer == True:
      xarr[i] = xarr[i-1] + vxarr[i] * dt
      yarr[i] = yarr[i-1] + vyarr[i] * dt
    else:
      xarr[i] = xarr[i-1] + vxarr[i-1] * dt
      yarr[i] = yarr[i-1] + vyarr[i-1] * dt

  return tarr, xarr, yarr, vxarr, vyarr
```

This function is important because it will write out the code necessary for our plots and main function. This code takes in the arrays from before, and uses the plt.figure in order to generate our plots. 

# Main Function and Running the Program
```python
# write your main function here
def main(x0, y0, v0x, v0y, tmax, dt, cromer=True):
  """ Main Function"""
  tarr, xarr, yarr, vxarr, vyarr = initialize(x0, y0, v0x, v0y, tmax, dt)


  tarr, xarr, yarr, vxarr, vyarr = calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer)


  make_plots(tarr, xarr, yarr, vxarr, vyarr)

  return tarr, xarr, yarr, vxarr, vyarr
```

```python
x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi  # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```

These two codes are very important as the main function is the key to modelling the motion of the Earth around the Sun. The main function takes in all necessary inputs from previous code, calls each of our functions and returns the arrays like in the initialize, and calculate functions. To run the code we we need plug in our initial values and call our main function which then gives us the graph below. 

<img width="881" alt="Screen Shot 2025-03-16 at 9 04 51 PM" src="https://github.com/user-attachments/assets/3c9a7919-1c87-4f3e-b06f-94616ef4423f" />

As the Earth travels around the Sun, the orbit appears to be a complete "circle" and based on the colormap on the right, as it circles the Sun, it travels one year to complete its orbit, which is 365.25 days. There are very slight dips in the radius curve but no major spikes occur. With time, the speed appears to star from 6 AU/yr, dips down, and then returns back to 6 AU/yr similarly with the velocity. 

# Modifying Initial Velocity
```python
# write your code here to increase the initial velocity by one

x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi + 1 # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
``` 

If you wanted to see how the motion would change, you can edit the initial conditions above in order to model it.

<img width="885" alt="Screen Shot 2025-03-16 at 9 26 57 PM" src="https://github.com/user-attachments/assets/aafafd45-4be6-4c73-99d3-45e46bc6a8e3" />

As you can see from the graph, it is significantly different than the first graph. The orbit is now a semi circle and completes the orbit faster. 

```python
# write code to decrease initial velocity by one
x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi - 1 # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```

<img width="884" alt="Screen Shot 2025-03-16 at 9 22 37 PM" src="https://github.com/user-attachments/assets/7cba36ec-1af4-4cb4-af94-3d0d69ff9068" />

When the initial velocity changes, the orbit becomes elliptical and the distance between the Earth and Sun varies. The speed is faster near the Sun at the perihelion and slower farther away at the aphelion. This maintains an inverse relationship between speed and distance. As for Kepler's Laws, the results align with Kepler's first and second laws. Kepler's first law says that orbits are elliptical, with the Sun at one focus and Kepler's second law says that planets sweep equal areas in equal time, which explains the varying speed. 

# Stability of Orbit
```python
x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```
```python
x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 3 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```
```python
x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```

<img width="884" alt="Screen Shot 2025-03-16 at 9 43 40 PM" src="https://github.com/user-attachments/assets/84f01355-f48c-4621-b49a-abf4fc963889" />

<img width="880" alt="Screen Shot 2025-03-16 at 9 45 53 PM" src="https://github.com/user-attachments/assets/42fcd169-1857-4da4-a9ce-a5487bf53c73" />

<img width="885" alt="Screen Shot 2025-03-16 at 9 46 24 PM" src="https://github.com/user-attachments/assets/b0cb69c1-3f24-4af7-b9a5-b97250f05190" />

These three graphs represent the change in time (years) from 2, 3, and 4 years. The orbit remains stable as you increase the years. However, the radius and velocity curves change. As you increase the years, the amount of dips in the graph change: for two years there are two dips, for three years there are three dips, and for four years there are four dips. 

# Euler vs Euler-Cromer
```python
x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=False)
```

<img width="882" alt="Screen Shot 2025-03-16 at 9 50 33 PM" src="https://github.com/user-attachments/assets/ae8d7961-b504-4b99-8a89-050be8eb58be" />

Compared to the Euler-cromer method, the Euler method is not an appropriate method to use in order to model planetary motion. Due to its inability to conserve energy, it leads to an unphysical spiraling orbit as shown in the graph above. The radius gradually increases as the speed gradually decreases. The radius increasing indicates that the Earth is moving further away with each revolution and the speed decreasing indicates the Earth is moving away, while the grav. potential is decreasing. 

# Conclusion

Now that we successfully modeled planetary motion, we can go a step further and adapt our code to model the motion of another planet, or even a comet. 

```python
a = 1.52
e = 0.093

x0 = a * (1+e)
y0 = 0.0
v0x = 0
v0y = np.sqrt(4 * np.pi**2 * (1-e) / (a * (1+e)))

tmax = 5
dt = 0.01

tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```
By with this code, we can adapt our planetary motion code to model the motion of Mars. Similarly to earth with tmax = 3, the curves follow a similar path. Additionally, the orbit looks exactly like a perfect circle.

<img width="882" alt="Screen Shot 2025-03-16 at 10 05 40 PM" src="https://github.com/user-attachments/assets/4de734ef-e095-437b-8331-f692491f99cc" />