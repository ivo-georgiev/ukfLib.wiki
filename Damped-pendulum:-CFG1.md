* [Configuration file: ukfCfg1.c](https://github.com/ivo-georgiev/ukfLib/blob/master/cfg/ukfCfg1.c) 
* [Simulink model: ukf_cfg1.slx](https://github.com/ivo-georgiev/ukfLib/blob/master/models/ukf_cfg1.slx)

Free pendulum discrete time equations:\
[(free Latex editor1: convert all math equations)](http://www.sciweavers.org/free-online-latex-equation-editor) \
OR,\
[(free Latex editor2: convert all math equations)](http://www.codecogs.com/latex/eqneditor.php)\
* thetha(k) = thetha(k-1) + dT*thetha_dot(k-1)

* tetha_dot(k) = tetha_dot(k-1) * (1 - (dt * B)/m) - (dt * g)/L) * sin(tetha(k-1))\
where,

* g = 9.81 [m/s^2]

* L = 0.61 [m]

* B = 0.5 []

* m = 0.5 [kg]

* dt = 0.0001 [s]

![](http://webassign.net/question_assets/ncsucalcphysmechl3/lab_7_1/images/figure8.png)
* Simulation results \
![pendulum scope](http://gdurl.com/9xzl)