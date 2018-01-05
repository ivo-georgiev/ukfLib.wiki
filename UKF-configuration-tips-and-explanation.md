**UKF Matrix**
* All UKF matrix(except not mandatory ones) with their initial values and sizes should be defined in **ukfCfgN.c**. Please note that sizes could be different for different filters/applications.
    - **`Sc_vector[1][3] = {{α,β,κ}}` :**\
      **MANDATORY : YES**\
      **DYNAMIC: NO**\
      **Descrition** : Scaling parameters of UKF filter \
      α {10^-4 : 1} : Primary scaling parameter. Small values lead to closer selection of sigma points around current state\
      β : Secondary scaling parameter: information about the prior distribution. For Gaussian 
distributions, β =  2  is  optimal)\
      κ: Tertiary scaling parameter. Usually set to zero see  (Julier  and 
Uhlmann, 1997).

    - **`Wm_weight_vector[1][2*xL+1]`**  :\
      **MANDATORY : YES** \
      **DYNAMIC: NO**\
      **Descrition:** Weighting vector initialized once at `ukf_init()`

    - **`Wc_weight_vector[1][2*xL+1]`:**\
      **MANDATORY : YES** \
      **DYNAMIC: NO**\
      **Descrition:**  Weighting vector initialized once at `ukf_init()`

    - **`x_system_states[xL][1]`:**\
      **MANDATORY : YES** \
      **DYNAMIC: YES** Updated at every `ukf_step()` call. \
      **Descrition:** System states vector. \

    - **`x_system_states_ic[xL][1]`:**\
      **MANDATORY : YES** \
      **DYNAMIC: NO**\
      **Descrition:** Initial condition of system states used once at `ukf_init()`

    - **`x_system_states_limits[xL][3] = {{min, max, eps},..}`:**\
      **MANDATORY : NO** \
      **Descrition:** Defines physical limits for each state.

    - **`x_system_states_limits_enable[xL][1]`**:\
      **MANDATORY : NO** \
      **DYNAMIC: NO:**\
      **Descrition:** Used for On/Off of state limitation. General recommendation is to keep this control array to OFF, because state saturation could lead to distortion in observations if not selected properly.TBD

    - **`x_system_states_correction[xL][1]`:**\
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Descrition:** Auxulary matrix used to keep state correction values for each step.

    - **`u_system_input[xL][1]`:**\
      **MANDATORY : NO** \
      **DYNAMIC: YES:** If exist should be set/refreshed before every `ukf_step()` call.\
      **Descrition:** Assume that size of inputs is equal of L. Put zeros in not used array elements if real input number is smaller than array size.This matrix is not required for all system description.

    - **`u_prev_system_input[xL][1]`**:\
      **MANDATORY : NO**\
      **DYNAMIC: YES:** If exist is refreshed automatically at the end of every `ukf_step()` call.\
      **Description:**  Used to store system input from previous iteration. This matrix become **MANDATORY** if **u_system_input** matrix is defined.

    - **`X_sigma_points[L][2*xL+1]`:** \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Sigma points generated arround latest/mean system states. \
![Sigma points example](https://ars.els-cdn.com/content/image/1-s2.0-S0959152407001850-gr9.jpg)

    - **`Y_sigma_points[yL][2*xL+1]`** : Y(k|k-1)\
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Sigma points propagated through prediction equations. \
![](https://www.researchgate.net/profile/Francesco_Conte3/publication/302962681/figure/fig4/AS:360868165505031@1463049083973/Figure-32-The-principle-of-unscented-transform.ppm)

    - **`y_predicted_mean[yL][2*xL+1]`:** \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Mean of predicted measurements.

    - **`y_meas[yL][1]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Real measurements used in measurements update step of UKF filter. Actually this is input for UKF.

    - **`Pyy_out_covariance[yL][yL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Output covariance matrix.

    - **`Pyy_out_covariance_copy[yL][yL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Auxiliary matrix, which keep copy of output covariance matrix.

    - **`Ryy0_init_out_covariance[yL][yL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: NO:** \
      **Description:** Initial output covariance matrix.

    - **`Pxy_cross_covariance[xL][yL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Cross covariance matrix between states and output.

    - **`Pxx_error_covariance[xL][xL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:**

    - **`Pxx0_init_error_covariance[xL][xL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: NO:** \
      **Description:** Usually Pxx0 matrix is diagonal, with the diag elements corresponding to the expected variance.  If initial belief for the states is not very close, the Pxx0 value should be large. if initial belief for the states is confident, then we can assume a smaller Pxx0 value. 

    - **`Qxx_process_noise_cov[xL][xL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:**  Qxx matrix corresponds to the uncertainty in state equations(modeling errors, uncertainties, process noise and etc). If we are very confident in state equations, we could set Qxx close to zero. 

    - **`K_kalman_gain[xL][yL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Kalman gain matrix.

    - **`I_identity_matrix[yL][yL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Auxiliary identity_matrix

    - **`Pxx_covariance_correction[xL][xL]`** : \
      **MANDATORY : YES** \
      **DYNAMIC: YES:** Updated at every `ukf_step()` call.\
      **Description:** Correction of state/error covariance matrix for current iteration.

    - **`PredictFcn[xL] = {&Fx1,&Fx2,&Fx3,....&FxN};` where N==xL** : \
      **MANDATORY : YES** \
      **DYNAMIC: NO:** Initialized once at definition of `tUkfMatrix UkfMatrixCfgN ={..,&PredictFcn[0],..}` \
      **Description:** Arrays which points to prediction equation functions

    - **`ObservFcn[yL] = {&Hy1,&Hy2,.....,&HyM};` where M==yL** : \
      **MANDATORY : YES** \
      **DYNAMIC: NO:** Initialized once at definition of `tUkfMatrix UkfMatrixCfgN ={..,&ObservFcn[0],..}` \
      **Description:** Arrays which points to observation equation functions
\
\
Notation : \
**`xL`** is number of system states\
**`yL`** is number of measurements \
**DYNAMIC: NO:** Mean that array is not changed during **`ukf_step()`** execution OR is changed only at **`ukf_init()`** \
**DYNAMIC: YES:** Mean that array is changed during **`ukf_step()`** execution

* The structure **tUkfMatrix UkfMatrixCfgN** should be filled properly (see typedef declaration in **ukfLib.h** ). 
* There is some field inside **UkfMatrixCfgN** which are **not mandatory** and should be initialized with NULL pointers if not used:
   - x_system_states_limits - init with `{0,0,0,NULL}` if not used
   - x_system_states_limits_enable - init with `{0,0,0,NULL}` if not used
   - u_system_input - init with `{0,0,0,NULL}` if not used
   - u_prev_system_input - init with `{0,0,0,NULL}` if not used

**UKF functions**
* Prediction functions : `typedef void (* tPredictFcn)`:\
For each state, state prediction function is required(Fx1......FxN). Each element of the array PredictFcn[xL], should point to the n-th prediction functions. Function could be linear or nonlinear.
* Observation functions: `typedef void (* tObservFcn)`:\
For each measurement, observation function is required(Hy1...HyM). Each element of the array ObservFcn[yL], should point to the m-th observation functions. Function could be linear or nonlinear.