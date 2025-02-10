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
