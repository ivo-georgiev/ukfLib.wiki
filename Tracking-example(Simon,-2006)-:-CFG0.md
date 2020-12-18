* [Configuration file: ukfCfg.c](https://github.com/ivo-georgiev/ukfLib/blob/master/cfg/ukfCfg.c)
* [Simulink model: ukf_cfg0.slx](https://github.com/ivo-georgiev/ukfLib/blob/master/models/ukf_cfg0.slx)
* [Reference matlab calculations script: ukf.m](https://github.com/ivo-georgiev/ukfLib/blob/master/models/ukf.m)
* [Reference paper : (Simon, 2006) Optimal State Estimation:Kalman, H-infinity, and Nonlinear Approaches](http://academic.csuohio.edu/simond/estimation/ )
* "Computer Exercise 13.21" from (Simon, 2006).      
    -  linear  prediction :\
x(k) = [n(k) e(k) ndot(k) edot(k)]' =\
= [1 0 T 0; 0 1 0 T; 0 0 1 0; 0 0 0 1;] * [n(k-1) e(k-1) ndot(k-1) edot(k-1)]' +w(k)

    - nonlinear observation :\
y(k) = [sqrt( (n(k)-N1)^2 + (e(k)-E1)^2 ) sqrt( (n(k)-N2)^2 + (e(k)-E2)^2) ]' + v(k)

where n(k) and e(k) are  the north and  east  coordinates  of  an  object, T = 0.1  s  is the  sampling time, w(k)
is the  process  noise  with covariance Q = diag(0, 0, 4, 4), v(k) is the measurement noise with covariance 
R = diag(1, 1), and (N1,E1) = (20, 0), and (N2, E2) = (0, 20) are the locations of tracking stations. x0=(0, 0, 50, 50)' P0 = I (identity matrix)
