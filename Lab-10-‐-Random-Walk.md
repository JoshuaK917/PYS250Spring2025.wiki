# Overview 

For this lab we look to study the following: a random walk in 1D, 2D, and diffusion. 

# Goals

The goal of this lab is to simulate not only a random walk in 1D and 2D, but simulate real situations that requires RNG. ADditionally, we aim to further strengthen our coding skills for future labs, projects, and courses. 

# Part 0: Random Numbers

One of the most common things that give you a random number is a dice. When you roll a dice, you have the possibility of getting a number anywhere between 0-7 (1-6). For this part of the lab we create a function that does not take in any inputs, but returns a number from one to six. 

```python
# your function rolldie here
def rolldie():
  """Simulates rolling a die and returns a random number between 1 and 6"""


  return np.random.randint(1,7)
```

We then call our function and create three histograms next to one another. Each histogram represents the relationship between the value of the dice rolled with how frequent that value appears with the number of dice rolls.

```python
# call your function and make your plot here
num_rolls = [10, 100, 1000]
fig, axes = plt.subplots(1, 3, figsize=(12, 4))

for i, rolls in enumerate(num_rolls):
  results = [rolldie() for _ in range(rolls)]
  axes[i].hist(results, bins=np.arange(0.5, 7.5), edgecolor='black')
  axes[i].set_xlabel('Value')
  axes[i].set_ylabel('Frequency')
  axes[i].set_title(f'{rolls} Rolls')

plt.tight_layout()
```

![image](https://github.com/user-attachments/assets/52a719de-d714-4b32-9b5e-50af14b1eb80)

As you can see the graphs start as a skewed distribution, but as you increase the number of dice rolls the more uniform the distribution becomes. Additionally, as you increase the number of dice rolls, the frequency of each value increases by a large margin as well.

## Part 1b: Two Random Walkers

For this subsection of part 1, we will now simulate two random walkers who take 10 steps each. The code below will make a plot of each walker's position as a function of step number. 

```python
# your code and graph here
walker1 = randomwalker(Nsteps=100)
walker2 = randomwalker(Nsteps=100)

plt.plot(walker1, 'gD', label='Walker 1')
plt.plot(walker2, 'ko', label='Walker 2')

# add labels and legend
plt.xlabel('Step Number')
plt.ylabel('Position')
plt.title('Random Walk of Two Walkers')
plt.legend()
```
![image](https://github.com/user-attachments/assets/8e7f933d-d80d-4dbf-a512-4be8077103b9)

Based on this graph, you can see that both walker 1 and walker 2 had stepped in different directions: walker 2 went up in position and walker 1 went down in position. 

## Part 1c: Calculate Mean Square Distance

For this subsection, the goal was to create a plot of the average square distance, which is x^2 as a function of step number. This time we will be using a sample of 500 walkers, each taking 100 steps. 

```python
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for n in range(Nwalkers):
  x = randomwalker(Nsteps=Nsteps)
# after each call, square the x values that are returned and add them to xsum
xsq_sum += x**2

# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave = xsq_sum / Nwalkers
```

This code creates an array of the mean square sum, creates a loop to call function, squares the x values, and finally divide by the number of walkers to get the mean square average. 

```python
# create a plot of xsq_ave versus the number of steps.
plt.plot(xsq_ave, 'o-', label='Average Squared Distance')
plt.xlabel('Step Number')
plt.ylabel('Average Squared Distance')
plt.title('Average Squared Distance vs. Step Number')
plt.legend()

# fit a polynomial to your data
coeffs = np.polyfit(np.arange(Nsteps), xsq_ave, 1)
poly = np.poly1d(coeffs)

best_fit_line = poly(np.arange(Nsteps))

# plot the best-fit polynomial with the data
plt.plot(best_fit_line, ls='--', label='Best-Fit Polynomial')
plt.legend()
```

This plot will give us the graph of the average squared versus the number of steps. We will then add a best fit to the polynomial and observe the graph. 

![image](https://github.com/user-attachments/assets/4161f5eb-0aa9-49c9-bbf3-7b9663cae6e2)

As you can see, the graph starts to jump at around 22 steps where it goes from ~ 0 average square distance to 0.200 at 40 steps. After 40 steps, the graph starts to go back down (average square distance). Between ~45 - ~80 steps, the graph stays constant at about 0.075 square distance before falling back down to 0.050 and then shooting straight up to 0.200. Finally, it falls to 0.100 average square distance.

## Part 1d: Relationship Between Step Size and Best-Fit

For this section, we repeat the same process except for step sizes of 2,3, and 4. 

```python
# Your code here
step_sizes = [1, 2, 3, 4]
slope = []

for step_size in step_sizes:
  xsq_sum = np.zeros(Nsteps)
  for n in range(Nwalkers):
    x = randomwalker(Nsteps=Nsteps, stepsize=step_size)
    xsq_sum += x**2
  xsq_ave = xsq_sum / Nwalkers

  coeffs = np.polyfit(np.arange(Nsteps), xsq_ave, 1)
  slope.append(coeffs[0])

print(slope)
``` 

This code above gives us a similar graph, except we are uses different step sizes in order to calculate the slope. 

# Part 2: Random Walk in 2D

For this part in the lab, we are going to simulate a random walker in two dimensions. We can do this by allowing the walker to make steps in of our length in a random direction. Once we do this, we can these plot our results with the following code:

```python
# create a test for your randomwalker2d function and plot the resulting (x,y) positions
x, y = randomwalker2d(Nsteps=100)

# plot the function
plt.plot(x, y, marker='o', ls='-')
plt.xlabel('X Position')
plt.ylabel('Y Position')
plt.title('Random Walker in 2D')
```
![image](https://github.com/user-attachments/assets/d3ce6b32-513b-402b-b4eb-5a68e68aa285)

Based on the graph, we can see that the walker did not just walk in one direction or the other but instead moved up, down, left, right, diagonal, etc. 

Once we do this, we can then determine how distance <r^2> scales with the number of steps. In doing so, we use the code below and we can observe the graph below that.

```python
# determine how <r^2> scales with the number of steps, as we did in Part 1
Nwalkers = 500
Nsteps = 100

rsq_sum = np.zeros(Nsteps)

# Loop over all walkers
for n in range(Nwalkers):
    x, y = randomwalker2d(Nsteps=Nsteps)
    rsq_sum += x**2 + y**2

rsq_ave = rsq_sum / Nwalkers

# Plot <r^2> vs. step number
plt.plot(rsq_ave, marker='o', linestyle='-')
plt.xlabel("Step Number (Proportional to Time)")
plt.ylabel("<r^2>")
plt.title("Mean Square Distance vs. Time in 2D")
plt.show()

# Fit a linear polynomial to see the scaling
coeffs = np.polyfit(np.arange(Nsteps), rsq_ave, 1)
print(coeffs)
```

![image](https://github.com/user-attachments/assets/42bae635-fb9a-43e8-8956-f9da53cfa7bb)

As you can see, the graph follows a weak, linear relationship between the number of steps (proportional to time) and the mean square distance (r^2). The graph starts at (0,0) and then increases to (100,100) at a somewhat constant rate. This shows that as you increase the number of steps, the mean square distance will also increase. 

# Part 3: Brownian Motion

For this section of the lab, we are going to simulate the motion of a particle in a gas during random collisions with molecules. 

```python
# Your code here
def brownian_motion(Nsteps=100, L=10):
  """Simulates a random walker taking Nsteps and returns the position array"""

  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)
  x[0] = L/2
  y[0] = L/2

  for i in range(1, Nsteps):
    angle = np.random.uniform(0, 2 * np.pi)
    x_step = np.cos(angle)
    y_step = np.sin(angle)

    while (x[i - 1] + x_step < 0 or x[i - 1] + x_step > L or
           y[i - 1] + y_step < 0 or y[i - 1] + y_step > L):
      angle = np.random.uniform(0, 2 * np.pi)
      x_step = np.cos(angle)
      y_step = np.sin(angle)

    x[i] = x[i - 1] + x_step
    y[i] = y[i - 1] + y_step

  return x, y
```

For this code, we are defining our Brownian function for 100 steps and length of 10. From here, we can generate the plot that simulates this motion with the code below.

```python
# plot the (x,y) position of the particle using 100 steps
x_100, y_100 = brownian_motion(Nsteps=100)
plt.figure(figsize=(6, 6))
plt.plot(x_100, y_100)
plt.title("Brownian Motion (100 Steps)")
plt.xlabel("X Position")
plt.ylabel("Y Position")
```

![image](https://github.com/user-attachments/assets/d1725b01-bbbd-44e0-956b-7423b9c46706)

We can see that the walker appears to starts at about (5,5) and walks randomly in motion and reaches a final position of about (8,9). 

```python
# plot the (x,y) position of the particle using 1000 steps
x_1000, y_1000 = brownian_motion(Nsteps=1000)
plt.figure(figsize=(6, 6))
plt.plot(x_1000, y_1000)
plt.title("Brownian Motion (1000 Steps)")
plt.xlabel("X Position")
plt.ylabel("Y Position")
```

We can repeat this process except for 1000 steps instead of 100. This code will make the graph even crazier. 

![image](https://github.com/user-attachments/assets/8a925491-8ae9-4c25-90fb-7aca64a34576)

As you can see, the walker walks in a random direction and the motion looks like a giant scribble on the graph. 

# Part 4: Animate the Motion

We are now going to animate our Brownian motion for the random walker. This can be done using the built-in functions of python. 

```python
from matplotlib.animation import FuncAnimation
from matplotlib import rc
```

From here, we can use our animate code to animate the motion of our random walker. 

```python
# ANIMATION CODE
# number of steps of random walker
nsteps = 150
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = brownian_motion(Nsteps=nsteps, L=L)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'bo', markersize=20)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    return point,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    # xpos and ypos should be sequences of values up to the current step
    xpos = [xrand[i]]  # Changed to take a slice of xrand
    ypos = [yrand[i]]  # Changed to take a slice of yrand
    point.set_data(xpos, ypos)
    return point,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()
```

Finally, we can run our animation. 

```python
# Run the animation here
rc('animation', html='jshtml')
anim_walker
```

![image](https://github.com/user-attachments/assets/7597fdf6-a68f-4775-891a-44fa0f8a19e0)

# Bonus: 

For this section of the lab, we can add a line to our animation. This will have a line follow the dot in the animation to 'track' the random motion. 

```python
# ANIMATION CODE
# number of steps of random walker
nsteps = 150
print(f"Our animation will have {nsteps} timesteps")
L = 10  # length of the box that the particle is in

# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = brownian_motion(Nsteps=nsteps, L=L)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0, L))

# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'bo', markersize=20)  # Blue point for particle

# Add a line for the path (this is the new part!)
line, = ax.plot([], [], lw=2, color='red')  # Red line for the path

# Initialization function
def init():
    point.set_data([], [])
    line.set_data([], [])  # Initialize line data
    return point, line

# Animation function
def animate(i):
    # xpos and ypos should be sequences of values up to the current step
    xpos = xrand[:i+1]  # Slice of xrand up to current step
    ypos = yrand[:i+1]  # Slice of yrand up to current step

    point.set_data([xpos[-1]], [ypos[-1]])  # Set data for the point
    line.set_data(xpos, ypos)  # Set data for the line

    return point, line

# Create the animation
anim_walker = FuncAnimation(fig, animate, init_func=init,
                            frames=nsteps, interval=100, blit=True)

# Close the extra figure
plt.close()
```
```python
# Run the animation here
rc('animation', html='jshtml')
anim_walker
```

The animation will fall similarly to that of the last part.

![image](https://github.com/user-attachments/assets/a280fc99-eff4-4e02-9d5b-0d7fb0a09e5d)

# Conclusion

Now that we have completed the lab, we succeeded in achieving our goals above. We modeled and simulated the motion of a random walk in one dimension, two dimensions, learned about diffusion, and animated our motion. As always, we further strengthened our coding skills and in doing so, we will be able to apply them to further labs, projects, and courses in the future. 