In this weeks lab, we wrote code to determine the 2-D projectile with the air resistance.

To begin with, we will put in the value of our basic variable or constant.
```python
# enter the mass, radius of cannon ball
m = 100 # what is a good value for the mass of a cannon ball
r = 0.6#radius of cannon ball

# enter acceleration
g = -9.8

# enter initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# calculate the initial x and y velocities
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)

# enter time step dt
dt = 0.01
```

Since we counted in the air resistance, we will need to determine the coefficient of air resistance B2, B2=(1/2)*C*p*A, where C is a constant, p is the density of air, and A is the cross-sectional area of the object.  The corresponding python code is:
```python
# calculate B2 here and save it as myB2
def myB2(C, rho, A):
  B2 = 0.5*C*rho*A
  return B2
```

With the coefficient of air resistance B2, we can determine the acceleration caused by the drag of air to the object.  We will determine the drag in the y direction, so a(drag,y)=-(B2/m)*v*vy
The code to determine the acceleration of the object in the y direction is:
```python
# write your function to calculate the vertical acceleration
def ay(v, vy, m):
  ```this function calculates the acceleration due to air resistance and gravity in the y direction```
  return -myB2(0.5, 1.225, np.pi*r**2)/m*v*vy + g
```
Then we will determine the acceleration in the x direction, where the acceleration caused by the drag in the x direction is a(drag,x)=-(B2/m)*v*vx
```python
# write your function to calculate the horizontal acceleration
def ax(v, vx, m):
  ```this function calculates the acceleration due to air resistance in the x direction```
  return -myB2(0.5, 1.225, np.pi*r**2)/m*v*vx
```
Now, we can see that the the acceleration is related to the velocity.  This means it is hard for us to solve for the position with the traditional method.  Then, we will use the Euler method.
```python
def calculate(x0, y0, v0x, v0y, dt):
  ```this function calculates the position and velocity of an object using the Euler method```
  x = [x0]
  y = [y0]
  v = [np.sqrt(v0x**2 + v0y**2)]
  vx = [v0x]
  vy = [v0y]
  t = [0]
  i = 1
  while y[i-1]>=0 :
    x.append(x[i-1]+vx[i-1]*dt)
    vx.append(vx[i-1]+ax(v[i-1], vx[i-1], m)*dt)
    y.append(y[i-1]+vy[i-1]*dt)
    vy.append(vy[i-1]+ay(v[i-1], vy[i-1], m)*dt)
    v.append(np.sqrt(vx[i]**2 + vy[i]**2))
    t.append(t[i-1]+dt)
    i=i+1
  return x, y, vx, vy, t
```
As we have determined all the values we needed, we can start to plot a graph that shows the projectile
```python
plt.plot(x, y)
plt.xlabel('x (m)')
plt.ylabel('y (m)')
plt.title('Projectile Motion')
plt.show()
plt.plot(vx, vy)
plt.xlabel('Vx (m/s)')
plt.ylabel('Vy (m/s)')
plt.title("Projectile Motion Velocity")
plt.show()
```
the plot looks like:
![Untitled](https://github.com/user-attachments/assets/5087f1c5-319a-4b5b-889b-5ebb0ecf860d)
![Untitled](https://github.com/user-attachments/assets/80123ae7-9183-44c3-807b-904ed4da3de4)
Further more, we can see how the initial angle affects the travel of the project
```python
 m = 100
r = 0.6
g = -9.8

theta0_deg = np.arange(15,90,15)
v0 = 700
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0
dt = 0.01

for i in range(len(theta0_deg)):
    v0x_i = v0 * np.cos(np.radians(theta0_deg[i]))
    v0y_i = v0 * np.sin(np.radians(theta0_deg[i]))
    x, y, vx, vy, t = calculate(x0, y0, v0x_i, v0y_i, dt)
    plt.plot(x, y, label=f'{theta0_deg[i]} degrees')

plt.xlabel('x (m)')
plt.ylabel('y (m)')
plt.title('Projectile Motion')
plt.legend() # Add a legend to distinguish trajectories
plt.show()
```
the graph is
![Untitled](https://github.com/user-attachments/assets/81f6a7e1-818f-4b7a-b412-f2a54041dbc1)
An interesting thing that we find out from this graph is that as the angle increases, the distance that the object can travel in the x-direction will decrease.  But under the model without air resistance, the angle that the object can travel the maximum distance is 45 degree.