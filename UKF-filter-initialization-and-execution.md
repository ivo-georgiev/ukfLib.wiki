If you are ready with creation of ukfCfgN.c and ukfCfgN.h file initialization and execution is as follow: \

`#include "ukfCfgN.h"` 

`int main(void)` \
`{`\
`boolean tf = 0;` \
`tUKF ukfIO;` \
`tf = ukf_init(&ukfIO, &UkfMatrixCfgN);` \
`if(tf == 0 ){` \
> > `while(1){` \
> > > > `float64 * const py = ukfIO.input.y.val;` \
> > > > `py[0] = 0;//put your first measurement here` \
> > > > `py[1] = 0;//put your second measurement here` \
> > > > `py[n] = 0;//put your n-th measurement here` \
> > > > `ukf_step(&ukfIO);` \
> > `}` \
`}` \