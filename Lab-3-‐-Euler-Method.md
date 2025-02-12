# Overview

# Goals

The goal of this lab is to understand and utilize the Euler method to model systems that are changing with time. By understanding how a system changes, we can determine how it changes by stepping it forward with small time intervals.

## Function Warmup 
```python 
# your function here
def calc_mean_std(myvalues):
  """calculates the mean and standard deviation for a list of numbers"""
  mean = np.mean(myvalues)
  std = np.std(myvalues)
  return mean, std
myvalues = np.random.normal(size=100,loc=100,scale=20)
# Feed the following array into your function
mean,std = calc_mean_std(myvalues)
# print out the mean and standard deviation using a formatted print statement
print(f"mean = {mean:.2f}, std = {std:.2f}")
# to print two decimal places
```
By doing this function warmup, not only will this help strength our function-writing skills, but it will also spit out a random value that prints to two decimal places.

## Euler Method
 ### Write a function to set up time and arrays
```python
# write function initialize here
def initialize(N0, tau, tmax, dt):
  """set up the time and number arrays"""
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t, n_nuclei
```

```python 
# write your calculate function here
def calculate(t, n_nuclei, dt, tau):
  """calculate the number of nuclei as a function of time"""
  for i in range(1, len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t, n_nuclei
```

```python
############################################################
# This is your main program that will call the functions.
############################################################



# define initial values
N0 = 100
tau = 1
tmax = 5
dt = 0.05


t, n_nuclei = initialize(N0, tau, tmax, dt)
# call your calculate function
calculate(t, n_nuclei, dt, tau)
print(t,n_nuclei)
```
These sets of code will provide you with an array that has each value of time (t) and number of nuclei(n_nuclei)

### Visualizing the Results
```python
# plot the number of nuclei versus time using black squares
plt.plot(n_nuclei, t, 'ks', color='black')
plt.xlabel('Number of Nuclei')
plt.ylabel('Time (s)')
plt.title('Number of Nuclei vs. Time')
# plot the analytic solution using a solid black line

tanalytical = np.linspace(0,5,100)

analytic_solution = N0 * np.exp(-t/tau)
plt.plot(analytic_solution, tanalytical, 'k-', color='black')
plt.legend(['Analytic Solution'])
plt.show()
``` 
<img width="552" alt="Screen Shot 2025-02-10 at 3 44 49 PM" src="https://github.com/user-attachments/assets/8f8769d2-4abf-4452-a8a9-8c264d9f544d" />

With the code above written correctly, the graph of 'Number of Nuclei vs. Time' should look like a downward exponential function. This is because the half life is an exponential decrease in a value with time.

### Investigating Timesteps for Accuracy
```python
##########################################################
## code to get number of nuclei and time for dt = 0.05 s
##########################################################

# initialize the arrays
t,n_nuclei = initialize(N0, tau, tmax,0.05)
initialize(N0, tau, tmax,0.05)
# call calculate, and save results to tp05, np05 (time for dt=.05s, number for dt=.05s)
calculate(t, n_nuclei, 0.05, tau)
tp05 = t
np05 = n_nuclei
print(tp05, np05)

##########################################################
## code to get number of nuclei and time for dt = 0.2 s
##########################################################


# initialize the arrays
t,n_nuclei = initialize(N0, tau, tmax,0.2)
initialize(N0, tau, tmax,0.2)
# call calculate, and save results to tp2, np2 (time for dt=.2s, number for dt=.2s)
calculate(t, n_nuclei, 0.2, tau)
tp2 = t
np2 = n_nuclei
print(tp2, np2)
##########################################################
## code to get number of nuclei and time for dt = 0.5 s
##########################################################


# initialize the arrays
t,n_nuclei = initialize(N0, tau, tmax,0.5)
initialize(N0, tau, tmax, 0.5)
# call calculate, and save results to tp5, np5 (time for dt=.5s, number for dt=.5s)
calculate(t, n_nuclei, 0.5, tau)
tp5 = t
np5 = n_nuclei
print(tp5, np5)
``` 
Similar to the coding above, we must initialize each array with the following values: N0, tau, tmax, and dt. However, dt can be written in the array as a numerical value as listing in the code, 0.05, 0.2 and 0.5. The graph should then look like this:

<img width="571" alt="Screen Shot 2025-02-10 at 3 49 09 PM" src="https://github.com/user-attachments/assets/09eff10b-3878-4743-9317-164cf258f465" />


# Conclusion 
## Background

1. An ordinary differential equation is a differential equation that is dependent on only a single independent variable.

2. A Taylor expansion is a function with an infinite sum of terms that are expressed in terms of the functions derivatives at a single point. This is useful because it allows a function (nonlinear equation) to become linear around a point.

3. The general form of the Euler method can be described as approximating solutions to first form derivatives. This is useful because it simplifies differential equations and makes it easy to approximate a solution curve.  

# Euler and Air Resistance

# Overview

We can model the motion of any system if we know the net force.

## Part 1. Modeling Motion - ignoring air resistance
```python 
# your acceleration function here
def acceleration(P, m, v):
  '''Takes in power, mass, and velocity and returns acceleration'''
  a = P / (m*v)
  return a

# initialize function here
def initialize(v0, tmax, dt):
    t = np.arange(0, tmax + dt, dt)
    v = np.zeros_like(t)
    v[0] = v0
    return t, v

# your calculate function here
def calculate(t, v, dt, P, m):
    for i in range(1, len(t)):
        v[i] = v[i-1] + (P / (m * v[i-1])) * dt
        t[i] = t[i-1] + dt
    return t, v
############################################################
# This is your main program that will call the functions.
############################################################


# define variables and initial conditions

# Your main code setup (same as before)
P = 400
m = 70
v0 = 4
dt = 0.1

# Initialize and calculate without air resistance
tnoair, vnoair = initialize(v0, tmax, dt)
tnoair, vnoair = calculate(tnoair, vnoair, dt, P, m)

# Plot the results
plt.figure(figsize=(6,6))
plt.plot(tnoair, vnoair, label='Velocity Without Air Resistance')
plt.xlabel('Time(s)')
plt.ylabel('Velocity(m/s)')
plt.title('Velocity vs Time')
plt.legend()
plt.grid()
```

By incorporating this code together, we are producing a velocity vs time graph, ignoring air resistance. The graph almost looks like a square root function.

<img width="530" alt="Screen Shot 2025-02-12 at 4 53 14 PM" src="https://github.com/user-attachments/assets/9883e29f-44fc-4c80-8b32-d5097c47077f" />

## Part 2. Adding Air Resistance
```python
# your accel_resist function here
def accel_resist(P, m, v, B2):
    a = (P / (m * v)) - (B2 * v**2 / m)  # Acceleration with air resistance
    return a

# your calculate_resist function
def calculate_resist(t, v, dt, P, m, B2):
    for i in range(1, len(t)):
        v[i] = v[i-1] + accel_resist(P, m, v[i-1], B2) * dt
        t[i] = t[i-1] + dt
    return t, v

############################################################
# This is your main program that will call the functions.
############################################################

# set up variables
P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200
rho = 1.225
C = 0.5
A = 0.33
B2 = 0.5 * (C * rho * A)

# Initialize and calculate without air resistance
tnoair, vnoair = initialize(v0, tmax, dt)
tnoair, vnoair = calculate(tnoair, vnoair, dt, P, m)

# Initialize and calculate with air resistance
tair, vair = initialize(v0, tmax, dt)
tair, vair = calculate_resist(tair, vair, dt, P, m, B2)

# Plot the results
plt.figure(figsize=(6,6))
plt.plot(tnoair, vnoair, label='Velocity Without Air Resistance')
plt.plot(tair, vair, label='Velocity With Air Resistance')
plt.xlabel('Time(s)')
plt.ylabel('Velocity(m/s)')
plt.title('Velocity vs Time')
plt.legend()
plt.grid()
```
This follows a similar set of steps when plotting velocity vs time except this time with air resistance. Once plotted, you can see the difference between velocity without air resistance vs now velocity with air resistance.

<img width="529" alt="Screen Shot 2025-02-12 at 4 59 04 PM" src="https://github.com/user-attachments/assets/d4f0c4df-9523-4308-96c7-560c3e0eaa93" />

As you can take a look at the two curves, you notice that the top curve continues to steeply increase and the bottom curve appears to plateau as time increases.

# Conclusion 

1. The Euler method is a simple, numerical technique used to approximate solutions to ordinary differential equations. It updates a system's state by using the current velocity and acceleration, making it useful for modeling dynamic systems when exact solutions are difficult or unavaiable.

2. More complex forces, like friction or drag, can be added to the equations of motion by including additional terms. These forces can be modeled mathematically and incorporated into the Euler method to stimulate more realistic systems. 

3. The accuracy of the Euler method improves with smaller timesteps. This is because the system's state is updated more frequently, reducing error. With larger timesteps, less accurate results appear due to significant changes that may occur between updates. 

4. The appropriate timesteps can be determined based on the system's behavior and required accuracy. A smaller timestep increases accuracy but requires more computation, while a lager timestep may be faster but less precise. 


