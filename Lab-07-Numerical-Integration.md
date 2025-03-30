# Overview

There are many techniques for implementing numerical integration.

# Goals 

The goals of this numerical integration lab are to write code to implement the trapezoid method of integratoin, use this function to calculate the integral of different situations, and compare the function to that of python's built-in integrators. 

# Parts:

## Part 1: Write the Trapezoid Integratoin Method
```python
# write your function here
def trap(y, x):
  """Integrate using the trapezoid method and return f(x) between xmin and xmax"""

  Atotal = 0
  for i in range(1,len(x)):
    A = 1/2 * (y[i] + y[i-1]) * (x[i] - x[i-1])
    Atotal =  Atotal + A

  return Atotal
```

This code called trap, takes in the array of y values and array of x values (spanning from xmin to xmax) to start. Next the function integrates the trapezoid method and finally returns the integral of f(x) between the xmin and xmax. This can be done with the area of a trapezoid (A) + Atotal (0) which produces the integral of f(x) which is Atotal.

## Part 2: Calculate the Area Under the Half Circle
```python
# write your function mycircle here
def mycircle(x, r=2):
  """Returns the y values of the circle with the radius of 2"""

  y = np.sqrt(r**2 - x**2)

  return y
``` 

It is important to consider the area of a half circle using the trapezoid method. The general equation of a circle is r^2 = x^2 + y^2. Given the radius r = 2, we can solve for the y value and thus get the equation: f(x) = y = sqrt(2^2-x^2). As for the function itself, we name the function mycircle, we write a function to return the y values of the circle with radius of 2.

```python
### Calculate area under the half circle
x = np.linspace(-2, 2, 100)
y = mycircle(x, r=2)
A = trap(y, x)

print(f"The area under the half circle is: {A:.5f}")
```

The next step is to calculate this area of the half circle using integration. First, we set an array of x values that fall between -2 and 2 with 100 divisions. Then we calculate the corresponding y values for the function and then calculate the area under the circle. Finally, we calculate the area and found it to be 6.27644. 

```python
### Accuracy of Integral
print(math.isclose(A, 2*np.pi, abs_tol = 1e-2))
percent_error = (A - 2*np.pi) / (2*np.pi) * 100
print(f"percent_error = {percent_error}")
```

Now that we have the area of the half circle, we can now determine the accuracy based on the accepted value of the integral which comes from the percent error equation above. We found that our area is close to the accepted value (true) and found the percent error value to be -0.107. 

### Impact of Spacing the x array
```python
# Calculate the area with 1000 steps
x1000 = np.linspace(-2, 2, 1000)
y1000 = mycircle(x1000, r=2)
A1000 = trap(y1000, x1000)
print(f"Area = {A1000}")
print(math.isclose(A1000, 2*np.pi, abs_tol = 1e-2))
percent_error1000 = (A1000 - 2*np.pi) / (2*np.pi) * 100
print(f"percent_error1000 = {percent_error1000}")
``` 

One thing that we can do now that we now the accuracy of our integral, we can repeat the calculations from above except change the number of steps to 1000. The area increases by a slight value to 6.28300, the accuracy remains true (close to the accepted value) and the percent error falls to -0.00335.

## Part 3: Integral of Gaussian Distribution
```python
# Function for Gaussian Function (Normal distribution)
def mygauss(x, mean, sigma):
  """Takes in the inputs and calculates the gaussian function"""

  fx = 1/(np.sqrt(2*np.pi)*sigma) * np.exp(-0.5*((x-mean)/sigma)**2)

  return fx
```
Based on the Gaussian distribution function above, we can write a function called mygauss that takes in the following inputs: x, mean, (avg. of a distribution) and sigma (the standard deviation of the distribution). Then it calculates f(x) and returns that function f(x). 

### Integrate the Gaussian
```python
# Set parameters
sigma = 1
mean = 0

# Generate x values
xgauss = np.linspace(-sigma, sigma, 1000)

# Calculate y values
ygauss = mygauss(xgauss, mean, sigma)

# Integrate using the trapezoid method
Agauss = (trap(ygauss, xgauss))

# Print the result
print(f"The area under the gaussian is: {Agauss:.5f}")

# Expected answer (from Wikipedia)
expected_answer = 0.682689492137  # Approximately 68.27%

# Calculate percent error
percent_error = (Agauss - expected_answer) / expected_answer * 100

# Print percent error
print(f"Percent error: {percent_error:.5f}%")
```
```python
# Set parameters
sigma = 1
mean = 0

# Generate x values for -2σ to 2σ
xgauss = np.linspace(-2*sigma, 2*sigma, 1000)

# Calculate y values
ygauss = mygauss(xgauss, mean, sigma)

# Integrate using the trapezoid method
Agauss = (trap(ygauss, xgauss))

# Print the result
print(f"The area under the gaussian is: {Agauss:.5f}")

# Expected answer (from Wikipedia or other resources)
expected_answer = 0.9544997361036416  # Approximately 95.45%

# Calculate percent error
percent_error = (Agauss - expected_answer) / expected_answer * 100

# Print percent error
print(f"Percent error: {percent_error:.5f}%")
```
```python
# Set parameters
sigma = 1
mean = 0

# Generate x values for -3σ to 3σ
xgauss = np.linspace(-3*sigma, 3*sigma, 1000)

# Calculate y values
ygauss = mygauss(xgauss, mean, sigma)

# Integrate using the trapezoid method
Agauss = (trap(ygauss, xgauss))

# Print the result
print(f"The area under the gaussian is: {Agauss:.5f}")

# Expected answer (from Wikipedia or other resources)
expected_answer = 0.9544997361036416  # Approximately 95.45%

# Calculate percent error
percent_error = (Agauss - expected_answer) / expected_answer * 100

# Print percent error
print(f"Percent error: {percent_error:.5f}%")
```

These three lines of code represent the integrals of the Gaussian distribution with different values of sigma. First we integrated the guassian between -sigma and sigma, to which we found the area to be 0.68269 and the percent error to be -2.0E-5%. Next we calculated the same integral except from -2sigma to 2sigma, to which we found the area to be 0.95450 and the percent error to be -3.0E-5%. Finally, we calculated the integral between -3sigma and 3sigma, to which we found the area to be 0.99730 and the percent error to be 4.48406%. 

## Part 4: Using Built-In Functions
```python
# import scipy.integrate.trapezoid
import scipy.integrate
# set up x and y arrays for the half circle
x = np.linspace(-2, 2, 100)
y = mycircle(x, r=2)
# call scipy.integrate.trapezoid to perform the integration
A = scipy.integrate.trapezoid(y, x)
# print your result and the expected answer in a formatted print statement
print(f"Area for built-in function is: {A:.5f}")
```
For this section of the lab, we need to revist parts 1 and 4 in ordert to use the built-in functions to comeplete this integration. This code requires the function scipy.integrate.trapezoid in order to perfrom the integration. The function takes in the x and y arrays for the half circle, calls the scipy.integrate.trapezoid function, and prints out the expected answer in the formatted print statement. The area for the built-in function comes out to be 6.27644, which is the same area calculated in part 1. 

```python
# import scipy.integrate.trapezoid
import scipy.integrate
# set up x and y arrays for the gaussian
xgauss = np.linspace(-sigma, sigma, 100)
ygauss = mygauss(xgauss, mean, sigma)
# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
Agauss = scipy.integrate.trapezoid(ygauss, xgauss)
# print your result and the expected answer in a formatted print statement
print(f"Area for built-in function is: {Agauss:.5f}")
```
This function follows the same code from above in order to find the area of the built-in function. After changing the range from -2,2 to -sigma to sigma, we find out that the area comes out to 0.68267. This area is the same as the area from above (0.68269). 

## Part 5: Calculating Area Using Monte Carlo
```python
# your monte carlo function here
def mcintegrate(x, y, npoints, visualize=False):
  """Create a plot of the Monte Carlo Integration"""

  xmin = np.min(x)
  xmax = np.max(x)
  ymin = np.min(y)
  ymax = np.max(y)
  xpoints = np.random.uniform(low=xmin, high=xmax, size=npoints)
  ypoints = np.random.uniform(low=ymin, high=ymax, size=npoints)
  goodflag = (ypoints < mycircle(xpoints))
  Ngood = np.sum(ypoints < mycircle(xpoints))
  Ntotal = len(xpoints)
  integral = (Ngood/Ntotal)*(xmax-xmin)*(ymax-ymin)
  if visualize:
    plt.figure()
    plt.plot(x,mycircle(x), 'k', label = 'y-sqrt(4-x^2)')
    plt.plot(xpoints[goodflag], ypoints[goodflag], 'bo', label='good')
    plt.plot(xpoints[~goodflag], ypoints[~goodflag], 'ro', label='bad')
    plt.title(f'The area of the graph is {integral}')
    plt.xlabel('x')
    plt.ylabel('y')
    plt.legend()

  return integral
```
Step 1 of the Monte Carlo method involves developing pseudo code for a function that will calculate the area of a half circle. Based on the pseudo code we can then write a function called mcintegrate which does the following: contain an optional argument (visualize=True) which should create a plot with the following information: integrated with a solid black line, the points that fall below the curve (blue circles), the points that fall above the function (red circles), and an appropriate title that reports the area. 

```python
# your code to calculate the area of a half circle using monte carlo
x = np.linspace(-2, 2, 10000)
y = np.linspace(0, 2, 10000)
npoints = 1000

mcintegrate(x, y, npoints, visualize=True)
```
We have our main function so now we can run the integration of the Monte Carlo method in order to display the area of a half circle. The area of a half circle then looks like an upside down parabola. 

![Half Circle area](https://github.com/user-attachments/assets/e7ea8064-e2cc-4969-b380-ef66166c66b5)

Based on the graph of the area curve, we can see that majority of the points fall below the curve, which are good, while not as much fall above the curve, which are bad. The curve itself represents the function y = sqrt(4-x^2). 

# Conclusion
Now that we have completed the lab, we have learned how to use numerical integration to calculate and map out the integral of different physical situations. Similar to any other lab we have done in the past, we have reinforced our coding skills and continue to improve and apply them to real world situations each time. 