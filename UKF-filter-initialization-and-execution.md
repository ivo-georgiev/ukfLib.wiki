If you are ready with creation of ukfCfgN.c and ukfCfgN.h file initialization and execution is as follow: \

`#include "ukfCfgN.h"` \

`int main(void)` \
`{`\
`boolean tf = 0;` \
`tUKF ukfIO;` \
`tf = ukf_init(&ukfIO, &UkfMatrixCfgN);` \
`if(tf == 0 ){` \
> > `while(1){` \
> > > > `(void)ukf_step(&ukfIO);`
> > `}`
`}`