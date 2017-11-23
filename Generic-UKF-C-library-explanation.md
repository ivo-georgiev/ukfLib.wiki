**UKF Matrix**
* All UKF matrix(except not mandatory ones) with their initial values and sizes should be defined in **ukfCfgN.c**. Please note that sizes could be different for different filters/applications.
    - **Sc_vector**[1][3] = {{alpha,betha,kappa}} :\
      **MANDATORY : YES**\
      **Descrition** : Scaling parameters of UKF filter
    - **Wm_weight_vector**[1][2*L+1]  :\
      **MANDATORY : YES** \
      **Descrition:**  
    - **Wc_weight_vector**[1][2***L**+1]  :\
      **MANDATORY : YES** \
      **Descrition:** 
    - **x_system_states**[L][1]:\
      **MANDATORY : YES** \
      **Descrition:** 
    - **x_system_states_ic**[L][1]:\
      **MANDATORY : YES** \
      **Descrition:**
    - **x_system_states_limits**[L][3] = {{min, max, eps},..} :\
      **MANDATORY : YES** \
      **Descrition:** Defines physical limits for each state.
    - **x_system_states_limits_enable**[L][1] :\
      **MANDATORY : YES** \
      **Descrition:**Used for On/Off of state limitation. General recommendation is to keep this control array to OFF, because state saturation could lead to distortion in observations if not selected properly.TBD
    - **x_system_states_correction**[L][1] :\
      **MANDATORY : YES** \
      **Descrition:** Auxulary matrix used to keep state correction values for each step
    - **u_system_input**[L][1]:\
      **MANDATORY : NO** \
      **Descrition:** Assume that size of inputs is equal of L. Put zeros in not used array elements if real input number is smaller than array size.This matrix is not required for all system description.
    - **u_prev_system_input**[L][1]:\
      **MANDATORY : NO**\
      **Description:**  Used to store system input from previous iteration. This matrix become **MANDATORY** if **u_system_input** matrix is defined.
    - **X_sigma_points[L][2L+1]** : \
      **MANDATORY : YES** \
      **Description:**
\
\
.....TBC
Notation : **L** is number of system states
* The structure **tUkfMatrix UkfMatrixCfgN** should be filled properly (see typedef declaration in **ukfLib.h** ). 
* There is some field inside **UkfMatrixCfgN** which are **not mandatory** and could be initialized with NULL pointers:
   - x_system_states_limits
   - x_system_states_limits_enable
   - u_system_input
   - u_prev_system_input

**UKF functions**
* Prediction functions : typedef void (* tPredictFcn)
* Observation functions: typedef void (* tObservFcn)