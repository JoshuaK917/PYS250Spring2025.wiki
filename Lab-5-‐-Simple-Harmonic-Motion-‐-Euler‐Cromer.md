# Overview
Part 1: Visualize Data and Determine Analytic Solution

Plot data of mass oscillating on a spring
determine the analytic solution
check your answer with me!
Part 2: Model Motion with the Euler Method

Implement the Euler method
Compare Euler solution with your analytic solution
Plot the energy of the Euler solution vs time.
Part 3: Model Motion with the Euler-Cromer Method

Implement the Euler-Cromer method
Compare Euler-Cromer solution with your analytic solution
Plot the energy of the Euler solution vs time.

# Goals

The goal of this lab is to replicate the motion of a simple harmonic oscillator by utilizes the Euler-cromer method. 

## Visualize and Analyze the Data
```python
# code to plot your position vs time data here
plt.plot(time,pos)
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title('Position vs Time')
plt.grid(True)
```

<img width="587" alt="Screen Shot 2025-03-11 at 4 27 03 PM" src="https://github.com/user-attachments/assets/bf160803-0659-41d4-9797-078f1ce19166" />

This code results in the following graph above. The graph shows an oscillating curve between the position and time around a central equilibrium position (+/- 0.04). The shape is periodic, which means it repeats over time with a constant period and the amplitude is the maximum displacement from the equilibrium (+/- 0.04).

### Determine Parameters/Analytical Solution
```python
# values of period and amplitude from the graph

A = 0.043 # amplitude in m
T = 0.75 # period in sec
phi = 0.76 # phase constant
``` 
```python
# calculate omega
omega = np.pi * 2 / T
print(omega)
```
```python
# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
def sho_position(A, omega, phi, T):
  """Calculate the position of the SHO"""
  y = A * np.cos(omega * T + phi)
  return y

t_analytic = np.linspace(0, T, 1000)
analytic_solution = sho_position(A, omega, phi, T)
```
```python
# enter your code to plot your data and analytic solution
# be sure to use your function

# Plot the data
plt.scatter(time, pos)
# Plot the analytic solution
# Use t_analytic instead of time for plotting the analytic solution
plt.plot(time, pos)
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title('Position vs Time')
plt.grid(True)
```

This will then give us our plot of the analytical solution over the position versus time graph. When looking at the graph, we can see that the analytical solution falls exactly on the original position versus time graph. 

<img width="586" alt="Screen Shot 2025-03-11 at 5 25 28 PM" src="https://github.com/user-attachments/assets/555ec5ad-b209-4443-8020-3d5f37e0c0b8" />

## Part 2
```python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(k, m, x):
  """This function calculates the acceleration of a mass oscillating on a spring
  description: Calculate the acceleration using Hooke's law

  parameters: using the initial values for the spring constant (k), mass (m),
  and displacement (x)

  return:
  Hooke's law: F = -k * x
  Newton's second law: F = m * a
  Therefore, a = -k * x / m
  """
  # your code here
  acceleration = -(k / m) * x
  return acceleration
```
By doing this, we are writing an function to calculate the acceleration. By inputting the spring constant k, mass m, and displacement from equilibrium x, we can calculate the acceleration using Hooke's Law. therefore the acceleration is -(k / m) * x. 

```python
# write your initialize function
# be sure to include your multi-line comment string
def initialize(x0, v0, tmax, dt):
  """
  description: This function creates and initializes the position,
  velocity arrays, and time arrays


  parameters:
  x0: initial position (m)
  v0: initial velocity (m/s)
  tmax: total time (s)
  dt: time step (s)

  return:
  time array, position array, velocity array

  """
  # Create arrays with the correct size using np.zeros
  nsteps = int(tmax / dt)
  t = np.zeros(nsteps)
  x = np.zeros(nsteps)
  v = np.zeros(nsteps)
  t[0] = 0
  x[0] = x0
  v[0] = v0

  return t, x, v
``` 
This code, similar to the other, creates and initialize the position, velocity, and time arrays. By inputting the following: initial position x0, initial velocity v0, total time tmax, and the time steps dt, it should calculate the number of time steps, create the following arrays using np.zeros and return the following arrays. 
