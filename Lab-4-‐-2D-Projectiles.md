# Overview 
# Goals
The goal of this lab is similar to the previous lab, which is to utilize the Euler method to model systems that are changing with time. The reason for this is because we can then determine how the system changes by stepping it forward in time using tiny intervals of time (dt). 

## Function Warmup 
Before starting the lab it is important to continue building function-writing skills.
```python
# your function here
def calculate_grades(grades, weights):
  """ Calculate the course grade according to the following weights"""
  course_grade = np.sum(grades * weights)
  return course_grade
# create a list of grades
grades = np.array([85, 90, 80, 95, 100])
# create the list of weights
weights = np.array([0.35, 0.15, 0.20, 0.10, 0.20])

# Feed the following array into your function
course_grade = calculate_grades(grades, weights)
# print out your course grade
# use a formatted print statement to print two decimal places
print(f"Your course grade is {course_grade:.2f}")
```

This code will start with defining and calculating our function which is the grades and weights. Next you will create a list of the grades and weights separately. Then you will feed the array into our function to print the course grade according to that weight. Finally your course grade for the following weight will be spit out to two decimal places. 

## Projectile Motion
The next step in this lab is to model 2D projectile motion by applying the Euler method, be sure to include air resistance.
```python
# enter the mass, radius of cannon ball
m = 4.5 # what is a good value for the mass of a cannon ball (kilograms)
r = 0.102 # radius of cannon ball (meters)

# enter acceleration
g = 9.8 # m/s

# enter initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# calculate the initial x and y velocities
v0x = v0 * np.cos(theta0)
v0y = v0 * np.sin(theta0)

# enter time step dt
dt = 0.01
``` 
The following parameters will help us in calculating the 2D projectile motion. These parameters are crucial such as the mass and radius of the cannonball, the acceleration of gravity, the angle of motion, the speed of the cannonball, the conversion of angle to radians, the x,y velocities, and finally the time steps. 

### Air Resistance
```python
# calculate B2 here and save it as myB2
C = 0.5
rho = 1.225 # kg / m**3
A = np.pi * r**2

B2 = 0.5 * C * rho * A
print(f"B2 = {B2:.3f}")
``` 
The following code listed above helps us calculate the air resistance in this case for B2. The following equation is B2 = 1/2 C * rho * A, where C is a constant (0.5), rho is the density of air (1.225 kg/m^3), and A is the cross-sectional area of the cannonball which can be defined as (pi * r^2). 

### Calculate the y-acceleration
```python
# write your function to calculate the vertical acceleration
def ay(v, vy, m, B2=0):
  """ Calculate the vertical acceleration"""
  ay = -g - (B2 / m) * v * vy
  return ay
print(f'the acceleration in the y direction is {ay(v0, v0y, m, B2):.2f} m/s')
```
This code above helps us solve for the vertical acceleration. It is important when calculating this to keep track of the direction of velocity and make sure the drag force is always opposite of the velocity. To do so we get the following equation: ay = -g - (B2 / m) * v * vy, where -g is gravity due to the downward direction, B2 is the calculated air resistance (0.010), m is the mass of the cannonball, v is the velocity (700 m/s), and vy is the y velocity (v0 * np.sin(theta0). 

### Calculate the x-acceleration
```python
# write your function to calculate the horizontal acceleration
def ax(v, vx, m, B2=0):
  """ Calculate the horizontal acceleration"""
  ax = -(B2 / m) * v * vx # Changed to calculate the horizontal acceleration
  return ax # Changed to return ax instead of ay
print(f'the acceleration in the x direction is {ax(v0, v0x, m, B2):.2f} m/s')# Changed to call ax instead of ay
```
Similarly to the y-acceleration we can calculate the x acceleration in a similar way. However, since it is the x acceleration, gravity is not affected and thus the equation can be written as: -(B2 / m) * v * vx, where B2 is the calculated air resistance (0.010), m is the mass of the cannonball, v is the velocity (700 m/s), and vx is the x velocity (v0 * np.cos(theta0). 

## When to Stop the Calculation
```python
# write your calculate function to compute the Euler solution for position and velocity
# NOTE: this function will initialize the x/y position and velocities as empty lists
def euler_method(v0x, v0y, x0, y0, m,B2):
  """Calculate the Euler solution for position and velocity"""
  #theta0 = np.radians(theta0_deg)
  #v0x = v0 * np.cos(theta0)
  #v0y = v0 * np.sin(theta0)
  x = [x0]
  y = [y0]
  vx = [v0x]
  vy = [v0y]
  i = 1
  t = [0]
  while y[i-1] >= 0:
    # Calculate v before using it in ax and ay functions
    v = np.sqrt(vx[i-1]**2 + vy[i-1]**2)

    x.append(x[i-1]+vx[i-1] * dt)
    y.append(y[i-1]+vy[i-1] * dt)
    # Corrected the order of arguments to ax and ay
    vx.append(vx[i-1]+ax(v, vx[i-1], m, B2=B2)*dt)
    vy.append(vy[i-1]+ay(v, vy[i-1], m, B2=B2)*dt)
    t.append(t[i-1]+dt)
    i = i + 1

  return x, y, vx, vy, t
```
It is important to understand when to stop the calculation. Since the opposite does not fall infinitely, we must make note of when the object hits the ground. Therefore, we can stop the calculation when a certain time limit is reached or when the maximum distance is exceeded. As for the code above, what does it do? This code calculates the function to complete the Euler solution for position and velocity. The code takes in each parameter of x and y position, x and y velocity and simulates the trajectory of the object under gravity and air resistance using the Euler method. 

## Running the Code and Plotting the Results
```python
# Call your function to run the calculation
x, y, vx, vy, t = euler_method(v0x, v0y, x0, y0, m, B2)
``` 
After returning each of the necessary parameters it is important to catch the function and call it in order to run the calculation.

```python
# plot your results
plt.plot(x,y,'r*')
plt.xlabel('x-position (meters)')
plt.ylabel('y-position (meters)')
plt.title('Projectile Motion with Air Resistance')
plt.legend('Projectile Motion')
plt.show()
```
Next we can plot the graph of the 2D projectile motion with air resistance which then looks like this:

<img width="586" alt="Screen Shot 2025-02-23 at 5 48 25 PM" src="https://github.com/user-attachments/assets/ecc477f1-dd61-4d56-af12-9c437c556023" />

As you can see, the object follows a parabolic shape where it rises to a position of ~ (1000, 520) for x,y respectively. 

## Exploring Range
Now that we have our graph of the projectile motion of the cannonball with air resistance, what would happen if we fired it at different angles. In this case we can do so with the code below:
```python
#
theta0_deg = np.arange(15,90,15)
v0x = v0 * np.cos(theta0)
v0y = v0 * np.sin(theta0)
x0 = 0
y0 = 100
print(m,B2)

#x, y, vx, vy, t = euler_method(55, 60, x0, y0, m, B2)

plt.figure()
for j in theta0_deg:
  v0x = v0 * np.cos(np.radians(j))
  v0y = v0 * np.sin(np.radians(j))
  x, y, vx, vy, t = euler_method(v0x, v0y, x0, y0, m, B2)
  plt.plot(x,y,label=f'{j} degrees')
plt.xlabel('x-position (meters)')
plt.ylabel('y-position (meters)')
plt.title('Projectile Motion with Air Resistance')
plt.legend()
plt.show()
``` 
By applying the theta0_deg = np.arange(15,90,15) we are essentially changing the value for theta from 15 degrees to 90 degrees, increasing by steps of 15 degrees. In doing so, we can generate a plot similar to above for the projectile motion with air resistance for each new angle. 

<img width="595" alt="Screen Shot 2025-02-23 at 5 54 48 PM" src="https://github.com/user-attachments/assets/a5911efa-cef9-4be2-b8e4-8b5b98a0b004" />

Now, we can see each degree at which we fire the cannonball on the same graph. With this done we can now identify some similarities and differences about each curve below.

# Conclusion
## Summary Questions

1. How does the range vary with the initial angle of the projectile?

The range varies with the initial angle of the projectile at higher angles and lower angles. Specifically, at 45 degrees the range is maximized due to a balance of velocity in both x and y direction. For higher angles, >45, the projectile goes much higher but travels shorter (greater y position, smaller x position), and for lower angles, < 45, the projectile travels a shorter distance but instead at a shorter height (smaller y position, smaller x position).

2. Compare the range values for with and without air resistance.

With air resistance present, the range of the projectile is reduced. This is because air resistance acts in the opposite direction as the motion of the projectile. Additionally, with air resistance, the drag causes the projectile to slow down versus without where the projectile maintains its velocity in the x and y direction.

Now that we have completed lab 4, we can reflect on what we did. We utilized the Euler method in order to model a system, in this case a 2D projectile with air resistance acting on it, and how that system changes with time. As a result, we noticed that air resistance plays a huge role in projectile motion as a whole. Finally, we displayed how changing the angle of which an object is fired under the act of air resistance and where air resistance would affect that projectile motion. 