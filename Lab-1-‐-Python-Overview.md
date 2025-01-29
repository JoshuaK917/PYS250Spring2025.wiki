# Goals
For the first lab of this course, the goal was to help review the basics of python and the basics of coding that including: python syntax, markdown, loops, conditionals, functions, and basic plotting. The reason for doing this is to understand basic coding which may help after graduating from Siena. 

# Overview
Some examples of the basic coding for python in each section are listed below:

### Markdown
```python
(1 point each)

1. Write out some text in bold, italics, and both.
**Hello**

*World*

***Hello World***
```

This can be down using the markdown tool which is located at the top of the python notebook toolbar.

### Lists
```python 
fib = [1,2,3,5,8,13,21,34,55,84]
```

Lists are very important in python/jupyterhub as it helps you gather lots of information or numerical values, especially when downloading data from an outside source. 

### Loops
#### While Loop:
```python
number = 0
while number <= 10:
  if number % 2 == 0:
    print(number)
  number += 1
```
#### For Loop:
```python
for number in range(11):
  if number % 2 == 0:
    print(number)
```


### Conditionals
```python
# Test whether or not 18/2 is the same as 36/4
Equal = 18/2 == 36/4
if 18/2 == 36/4:
  print("True")
else:
  print("False")
```

### Functions:
```python
myfeet = np.arange(1000,20000,1000)
print(myfeet)

mymiles = feet2miles(myfeet)
print(mymiles)
```

### Plotting 
```python 
# Plot Velocity vs Time
plt.subplot(3, 1, 2)
plt.plot(t, v_t, label="Velocity", color="blue")
plt.axhline(0, color='black', linestyle='--', linewidth=0.7)
plt.xlabel("Time (s)")
plt.ylabel("Velocity (m/s)")
plt.title("Velocity vs Time")
plt.grid()
```
This code helps create a plot, more specifically a subplot, which divides a figure into certain parameters of your choosing. Once the appropriate variables are defined and your code is written out, you should get something like this:


![Unknown-14](https://github.com/user-attachments/assets/6ef86b27-81d8-4374-b09b-993317b5d2cb)


### Conclusion
Now that we have reviewed the basics of python and coding, with more practice you may soon become a coding expert. 
