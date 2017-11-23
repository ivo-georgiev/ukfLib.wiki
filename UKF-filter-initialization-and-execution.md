If ukfCfgN.c and ukfCfgN.h files are ready initialization and execution is as follow: \

`#include "ukfCfgN.h"` 

`int main(void)` \
`{`\
`boolean tf = 0;` \
`tUKF ukfIO;` \
`.....` \
**`tf = ukf_init(&ukfIO, &UkfMatrixCfgN);`** \

`if(tf == 0 ){` \
&nbsp;&nbsp;&nbsp;&nbsp; `while(1){` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`float64 * const py = ukfIO.input.y.val;` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`float64 * const pu = ukfIO.input.u.val;` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`.....` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`//load measurement for current iteration` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`py[0] = 0;//put your first measurement here` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`py[1] = 0;//put your second measurement here` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`......`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`py[n] = 0;//put your n-th measurement here`\

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`//load system inputs if exist for current iteration` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pu[0] = 0;//put your first system input` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pu[1] = 0;//put your second system input` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`......`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pu[m] = 0;//put your m-th system input` \

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**`ukf_step(&ukfIO);`** \
&nbsp;&nbsp;&nbsp;&nbsp;`}` \
`}` \
`}` \

[Real usage example: test2.c](https://github.com/ivo-georgiev/ukfLib/blob/master/test2.c)