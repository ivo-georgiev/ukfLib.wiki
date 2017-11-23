**UKF Matrix**
* All UKF matrix(except not mandatory ones) with their initial values and sizes should be defined in **ukfCfgN.c**. Please note that sizes could be different for different filters/applications.
    - **Sc_vector[1][3] = {{α,β,κ}} :**\
      **MANDATORY : YES**\
      **Descrition** : Scaling parameters of UKF filter \
      α {10^-4 : 1} : Primary scaling parameter. Small values lead to closer selection of sigma points around current state\
      β : Secondary scaling parameter: information about the prior distribution. For Gaussian 
distributions, β =  2  is  optimal)\
      κ: Tertiary scaling parameter. Usually set to zero see  (Julier  and 
Uhlmann, 1997).

    - **Wm_weight_vector**[1][2*L+1]  :\
      **MANDATORY : YES** \
      **Descrition:**\

    - **Wc_weight_vector**[1][2***L**+1]  :\
      **MANDATORY : YES** \
      **Descrition:** \

    - **x_system_states**[L][1]:\
      **MANDATORY : YES** \
      **Descrition:** \

    - **x_system_states_ic**[L][1]:\
      **MANDATORY : YES** \
      **Descrition:**\

    - **x_system_states_limits**[L][3] = {{min, max, eps},..} :\
      **MANDATORY : YES** \
      **Descrition:** Defines physical limits for each state.\

    - **x_system_states_limits_enable**[L][1] :\
      **MANDATORY : YES** \
      **Descrition:** Used for On/Off of state limitation. General recommendation is to keep this control array to OFF, because state saturation could lead to distortion in observations if not selected properly.TBD\

    - **x_system_states_correction**[L][1] :\
      **MANDATORY : YES** \
      **Descrition:** Auxulary matrix used to keep state correction values for each step.\

    - **u_system_input**[L][1]:\
      **MANDATORY : NO** \
      **Descrition:** Assume that size of inputs is equal of L. Put zeros in not used array elements if real input number is smaller than array size.This matrix is not required for all system description.\

    - **u_prev_system_input**[L][1]:\
      **MANDATORY : NO**\
      **Description:**  Used to store system input from previous iteration. This matrix become **MANDATORY** if **u_system_input** matrix is defined.\

    - **X_sigma_points[L][2L+1]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **Y_sigma_points[yL][2L+1]** : \
      **MANDATORY : YES** \
      **Description:** Y(k|k-1)\

    - **y_predicted_mean[yL][2L+1]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **y_meas[yL][1]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **Pyy_out_covariance[yL][yL]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **Pyy_out_covariance_copy[yL][yL]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **Ryy0_init_out_covariance[yL][yL]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **Pxy_cross_covariance[L][yL]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **Pxx_error_covariance[L][L]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **Pxx0_init_error_covariance[L][L]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **Qxx_process_noise_cov[L][L]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **K_kalman_gain[L][yL]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **I_identity_matrix[yL][yL]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **Pxx_covariance_correction[L][L]** : \
      **MANDATORY : YES** \
      **Description:**\

    - **PredictFcn[L] = {&Fx1,&Fx2,&Fx3,....&FxN}; where N==L** : \
      **MANDATORY : YES** \
      **Description:**\

    - **ObservFcn[yL] = {&Hy1,&Hy2,.....,&HyM}; where M==yL** : \
      **MANDATORY : YES** \
      **Description:**\
\
\
.....TBC\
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