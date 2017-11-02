Free pendulum discrete time equations:

thetha(k) = thetha(k-1) + dT*thetha_dot(k-1)

tetha_dot = tetha_dot(k-1) * (1 - ((dT*B)/m)) - ((dt*g)/l)*sin(tetha(k-1))

where,

g = 9.81 [m/s^2]

l = 0.61 [m]

B = 0.5 []

m = 0.5 [kg]

dt = 0.0001 [s]

https://upload.wikimedia.org/wikipedia/commons/1/1d/Simple-Pendulum-Labeled-Diagram.png