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

The goal of this lab is to replicate the motion of a simple harmonic oscillator by utilizes the Euler method and the Euler-cromer method. Additionally, like every other lab now and later, we will continue to strengthen our coding skills and understanding of what each function takes in, what it does, and what it returns. 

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

```python
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = position[0] # m
vx0 = velocity[0] # m/s

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.043
m = 0.150 # kg
k = m * omega**2

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T / 100

# set tmax to 5x the period
tmax = 5 * T

# DO NOT create time here with np.arange
# time will be created in initialize()

# call initialize
t, x, v = initialize(x0, vx0, tmax, dt)

# call calculate
t, x, v = calculate(t, x, v, k, m, dt)

# plot position versus time
plt.figure(figsize=(8, 6))
plt.plot(t, x, label = 'Euler')
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title('Euler Position vs Time')
plt.grid(True)
plt.axhline(0, ls = '--', color = 'k')

# overplot your analytic solution from Part 1
# Plot the analytic solution
# Use t instead of datatime for plotting the analytic solution to ensure matching dimensions
analytical_solution = position_analytical(A, omega, phi, t)


plt.plot(t, analytical_solution, label = 'Analytic') # Use t for both plots
plt.legend()
```
From here we can write our main program which generates the motion of mass on a spring using the Euler method. 

<img width="622" alt="Screen Shot 2025-03-11 at 5 54 57 PM" src="https://github.com/user-attachments/assets/3651f00c-3f13-4872-aaeb-21a69ab4953f" />

As you can see from the graph, the position versus time curve for the Euler method gradually increases over time. The position oscillates back and forth and gradually increases in position over time. Compared to the analytical curve of the graph, the line constantly fluctuates right along the equilibrium point of 0 m. 

### Conservation of Energy
```python
# Your plot of energy vs time here
E = 0.5 * m * v**2 + 0.5 * k * x**2
plt.figure()
plt.plot(t, E)
plt.xlabel("Time (s)")
plt.ylabel("Energy (J)")
plt.title('Energy vs Time')
plt.grid(True)
``` 
For the next step, we use the code above to plot the total energy versus time for the Euler solution. 

<img width="575" alt="Screen Shot 2025-03-11 at 6 00 25 PM" src="https://github.com/user-attachments/assets/289f87f0-4801-4439-9eb6-6e7fff6c3ae3" />

As time increases, we can see the total energy of the system exponentially increase. Based on this information, we can conclude that the Euler method is not ideal for modeling oscillatory motion. The Euler method as shown does not conserve energy over time, leading to an unrealistic increase. 

## Part 3: Motion using Euler-cromer Method
```python
# copy your main function cell from above
# call euler_cromer_calculate instead of calculate
x0 = position[0] # m
vx0 = velocity[0] # m/s

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.043
m = 0.150 # kg
k = m * omega**2

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T / 100

# set tmax to 5x the period
tmax = 5 * T

# DO NOT create time here with np.arange
# time will be created in initialize()

# call initialize
tcromer, xcromer, vcromer = initialize(x0, vx0, tmax, dt)

# call calculate
# Pass tcromer, xcromer, and vcromer to euler_cromer_calculate
tcromer, xcromer, vcromer = euler_cromer_calculate(tcromer, xcromer, vcromer, k, m, dt)

# plot position versus time
plt.figure(figsize=(10, 6))
plt.plot(tcromer, xcromer, label = 'Euler-Cromer')
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title('Euler-Cromer Position vs Time')
plt.grid(True)
plt.axhline(0, ls = '--', color = 'k')

# overplot your analytic solution from Part 1
# Plot the analytic solution
datatime = np.linspace(0, tmax, 1000)
A = 0.043
T = 0.75
omega = 2 * np.pi / T


analytical_solution = position_analytical(A, omega, 0.76, datatime)

plt.plot(datatime, analytical_solution, label = 'Analytic')
plt.legend()
```

<img width="853" alt="Screen Shot 2025-03-11 at 6 09 27 PM" src="https://github.com/user-attachments/assets/bed4c6df-c693-4050-bc72-c6a7db7c3ef8" />

Similar to the main program for the graph above in part 2, we use a very similar code, except in this section we change each array and add cromer to it. This will give us a similar looking graph however, the Euler-cromer curve oscillates back and forth at a constant period. As with the Euler method, the analytical solution falls along the equilibrium position of 0 m and slightly oscillates at a constant period. 

```python
# copy your total energy vs time plot from above
# but plot the output from the Euler-Cromer solution here
E = 0.5 * m * vcromer**2 + 0.5 * k * xcromer**2
plt.figure()
plt.plot(tcromer, E)
plt.xlabel("Time (s)")
plt.ylabel("Energy (J)")
plt.title('Energy vs Time')
plt.grid(True)
```
<img width="584" alt="Screen Shot 2025-03-11 at 6 18 27 PM" src="https://github.com/user-attachments/assets/bf408001-d13b-4df2-ac57-4ab4139e7550" />

This graph represents the energy vs time graph of the Euler-cromer method. The difference between this graph and the Euler method is, instead of an exponential increase, the energy fluctuates constantly with time. 

### Speed vs Position
```python
# Calculate total energy (kinetic + potential)
# Initialize an empty array for total energy
E_total = np.zeros(len(xcromer))

# Loop to calculate energy at each time step using xcromer and vcromer
for i in range(len(xcromer)):
  KE = 0.5 * m * vcromer[i]**2
  PE = 0.5 * k * xcromer[i]**2
  E_total[i] = KE + PE

# Plot v_x vs x with color coding by time
plt.figure(figsize=(8,6))
plt.scatter(xcromer, vcromer, c=tcromer, cmap='viridis')  # Use xcromer, vcromer, tcromer
plt.colorbar(label='Time (s)')  # Color bar to show time values
plt.xlabel("Position (m)")
plt.ylabel("Velocity (m/s)")
plt.title('Velocity vs Position (Euler-Cromer with Damping)')
plt.grid(True)
```
<img width="667" alt="Screen Shot 2025-03-11 at 6 24 45 PM" src="https://github.com/user-attachments/assets/c5682598-f447-4f9c-8db5-cfa41b1647f2" />

This plot represents the velocity versus position graph of a damped oscillator. Based on observations, we can see that the graph is a circular shape which reinforces the idea that we are dealing with a simple harmonic oscillator. On the side of the graph there is a color bar that represents the time progression. The transition from darker to lighter colors suggests that the system is evolving over time. Since the shape remains nearly circular, the damping effect is small. 

# Conclusion

Now that we have practiced the Euler and Euler-cromer method for a simple harmonic oscillator, we can utilize this for other types of motion. In the next lab, we will continue to not only grow our coding skills but reinforce our understanding of how to model motion with the Euler and Euler-cromer method. We will utilize the two methods and other information within this lab, to model planetary motion. 