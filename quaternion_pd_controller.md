****************  Written by Jaehyeong Hwang ***************** <br/>
*** explaining theory behind quaternion_pd_controller.cpp *** <br/>
***************** First written on 19.10.2020 ********************<br/>

<div class="text-blue">
  <a href="#" class="text-inherit">Line 10</a>
</div>
m_r_G(r_G) : the center of gravity, expressed in body frame.<br/>
m_r_B(r_B) : the center of buoyancy, expressed in body frame<br/>
m_W(W) : the weight of ROV <br/>
m_B(B) : the Buoyancy of ROV<br/>
<br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 15 ~ 23 </a>
</div>
m_c : the orientation gain. It will be used in proportional gain matrix<br/>
m_c_i : the orientation integral gain. It will be used in integral gain matrix.<br/>
m_K_d : the derivative gain matrix<br/>
m_K_x : the position error gain matrix<br/>
m_K_i : the integral gain matrix<br/>
m_K_d, m_K_i will be used calculation of final pid gain.<br/>
<br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 28 </a>
</div>
Rotation matrix R converts from inertial frame to body frame. In quaternion parameters, rotation matrix is like this.<br/>

![Rotation matrix](https://latex.codecogs.com/gif.latex?%5Cboldsymbol%7BR%7D%28%5Cboldsymbol%7Bq%7D%29%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bccc%7D%20%5Ceta%5E%7B2%7D&plus;%5Cepsilon_%7B1%7D%5E%7B2%7D-%5Cepsilon_%7B2%7D%5E%7B2%7D-%5Cepsilon_%7B3%7D%5E%7B2%7D%20%26%202%5Cleft%28%5Cepsilon_%7B1%7D%20%5Cepsilon_%7B2%7D-%5Ceta%20%5Cepsilon_%7B3%7D%5Cright%29%20%26%202%5Cleft%28%5Cepsilon_%7B1%7D%20%5Cepsilon_%7B3%7D&plus;%5Ceta%20%5Cepsilon_%7B2%7D%5Cright%29%20%5C%5C%202%5Cleft%28%5Cepsilon_%7B1%7D%20%5Cepsilon_%7B2%7D&plus;%5Ceta%20%5Cepsilon_%7B3%7D%5Cright%29%20%26%20%5Ceta%5E%7B2%7D-%5Cepsilon_%7B1%7D%5E%7B2%7D&plus;%5Cepsilon_%7B2%7D%5E%7B2%7D-%5Cepsilon_%7B3%7D%5E%7B2%7D%20%26%202%5Cleft%28%5Cepsilon_%7B2%7D%20%5Cepsilon_%7B3%7D-%5Ceta%20%5Cepsilon_%7B1%7D%5Cright%29%20%5C%5C%202%5Cleft%28%5Cepsilon_%7B1%7D%20%5Cepsilon_%7B3%7D-%5Ceta%20%5Cepsilon_%7B2%7D%5Cright%29%20%26%202%5Cleft%28%5Cepsilon_%7B2%7D%20%5Cepsilon_%7B3%7D&plus;%5Ceta%20%5Cepsilon_%7B1%7D%5Cright%29%20%26%20%5Ceta_%7B7%7D%5E%7B2%7D-%5Cepsilon_%7B1%7D%5E%7B2%7D-%5Cepsilon_%7B2%7D%5E%7B2%7D&plus;%5Cepsilon_%7B3%7D%5E%7B2%7D%20%5Cend%7Barray%7D%5Cright%5D)
</p>
<br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 29</a>
</div> 
returns restoringForceVector(R), which is basically restoring force vector g. In underwater, gravitational force and buoyancy force acts through center of gravity and center of buoyancy for each. It is calculated in line 110 ~ 115 and described in the book of Fossen, <HANDBOOK OF MARINE CRAFT HYDRODYNAMICS AND MOTION CONTROL>.<br/>


![Rotation matrix](https://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20%5Cboldsymbol%7Bg%7D%28%5Cboldsymbol%7B%5Ceta%7D%29%20%26%3D-%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%20%5Cboldsymbol%7Bf%7D_%7Bg%7D%5E%7Bb%7D&plus;%5Cboldsymbol%7Bf%7D_%7Bb%7D%5E%7Bb%7D%20%5C%5C%20%5Cboldsymbol%7Br%7D_%7Bb%20g%7D%5E%7Bb%7D%20%5Ctimes%20%5Cboldsymbol%7Bf%7D_%7Bg%7D%5E%7Bb%7D&plus;%5Cboldsymbol%7Br%7D_%7Bb%20b%7D%5E%7Bb%7D%20%5Ctimes%20%5Cboldsymbol%7Bf%7D_%7Bb%7D%5E%7Bb%7D%20%5Cend%7Barray%7D%5Cright%5D%20%5C%5C%20%26%3D-%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%20%5Cboldsymbol%7BR%7D%5E%7B%5Ctop%7D%5Cleft%28%5Cboldsymbol%7B%5CTheta%7D_%7Bn%20b%7D%5Cright%29%5Cleft%28%5Cboldsymbol%7Bf%7D_%7Bg%7D%5E%7Bn%7D&plus;%5Cboldsymbol%7Bf%7D_%7Bb%7D%5E%7Bn%7D%5Cright%29%20%5C%5C%20%5Cboldsymbol%7Br%7D_%7Bb%20g%7D%5E%7Bb%7D%20%5Ctimes%20%5Cboldsymbol%7BR%7D%5E%7B%5Ctop%7D%5Cleft%28%5Cboldsymbol%7B%5CTheta%7D_%7Bn%20b%7D%5Cright%29%20%5Cboldsymbol%7Bf%7D_%7Bg%7D%5E%7Bn%7D&plus;%5Cboldsymbol%7Br%7D_%7Bb%20b%7D%5E%7Bb%7D%20%5Ctimes%20%5Cboldsymbol%7BR%7D%5E%7B%5Ctop%7D%5Cleft%28%5Cboldsymbol%7B%5CTheta%7D_%7Bn%20b%7D%5Cright%29%20%5Cboldsymbol%7Bf%7D_%7Bb%7D%5E%7Bn%7D%20%5Cend%7Barray%7D%5Cright%5D%20%5Cend%7Baligned%7D)
<div class="text-blue">
  <a href="#" class="text-inherit">Line 32 ~ 62 </a>
</div> 
R describes rotation matrix in quaternion. K_p is the proportional gain matrix which is described in line 65 ~ 69. K_i is the integral gain matrix which is described in line 71 ~ 75. x_d_smooth refers to the reference model, that is described in line 140 ~ 159. errorVector denotes for the error between desired value x_d, the result of referenceModel(x,x_d). restoringForceVector(R) is the restoring force vector we have talked about it above.
<br/><br/>
Integral windup is a phenomenon that can be happened when large changes in setpoint occurs and the integral term accumulates a significant error during the rise (windup), thus overshooting and continuing to increase as this accumulated error is unwound(Wikipedia). Integrator anti-windup should be implemented in order to avoid that the integrator integrates up beyond the saturation limits of the actuators. maxPoseGain is maximum position gain value to saturate position. maxAttGain is to saturate attitude. Integral is the integral gain matrix which is multiplication between integral gain matrix K_i and error vector z.<br/><br/>


<div class="text-red">
  <a href="#" class="text-inherit">How did the control law was achieved.</a>
</div> 

Lyapunov function is used to decide if the control system is stable or not. Lyapunov function, the sum of potential and kinetic energy was used for this PID controller.
<br/><br/>
<img src="https://latex.codecogs.com/gif.latex?V_1%20%3D%20%5Cfrac%7B1%7D%7B2%7D%28%5Cnu%5ETM%5Cnu&plus;z_1%5ETK_1z_1%29" />
<br/><br/>
By applying Lasalle's invariant theorem the controller achieves LAS(Local Asymptotically Stable) state.
Basically, this code is based on nonlinear pd quaternion controller, from the thesis of Fossen, Fjellstad, O.-E. and T. I. Fossen (1994). Quaternion Feedback Regulation of Underwater Vehicles, Proceedings
of the 3rd IEEE Conference on Control Applications (CCA'94), Glasgow, August 24-26, 1994, pp. 857-862
https://www.fossen.biz/TTK4190/papers/FjellstadFossen%20CCA94.pdf

<br/>
however Kristoffer Rakstad Solberg who wrote this code added integral action to diminish disturbance caused by wind and waves. So the final PID controller looks like this.
<br/><br/>
<img src="https://latex.codecogs.com/gif.latex?%5Ctau_%7BP%20I%20D%7D%3D-K_%7Bd%7D%20v-K_%7Bp%7D%28q%29%20z_%7B2%7D&plus;g%28q%29-K_%7Bi%7D%28q%29%20%5Cint_%7B0%7D%5E%7Bt%7D%20%5Ctilde%7Bz%7D_%7B2%7D%28%5Ctau%29%20d%20%5Ctau" >
<br/><br/>
Let’s look into the error vector z which is described in line from 97 to 108.<br/>
<br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 65 ~ 69</a>
</div> 
Proportional gain matrix is described in this line. 
<br/><br/>
<img src="https://latex.codecogs.com/gif.latex?K_%7Bp%7D%28q%29%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bcc%7D%20R%5E%7BT%7D%28%5Cboldsymbol%7Bq%7D%29%20K_%7Bx%7D%20%26%200_%7B3%20%5Ctimes%203%7D%20%5C%5C%200_%7B3%20%5Ctimes%203%7D%20%26%20c%20I_%7B3%20%5Ctimes%203%7D%20%5Cend%7Barray%7D%5Cright%5D" />
<br/><br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 71 ~ 75</a>
</div> 
Integral gain matrix is described in this line.
<br/><br/>
<img src="https://latex.codecogs.com/gif.latex?K_%7BI%7D%28q%29%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bcc%7D%20R%5E%7BT%7D%28%5Cboldsymbol%7Bq%7D%29%20K_%7Bi%7D%20%26%200_%7B3%20%5Ctimes%203%7D%20%5C%5C%200_%7B3%20%5Ctimes%203%7D%20%26%20m_c%20I_%7B3%20%5Ctimes%203%7D%20%5Cend%7Barray%7D%5Cright%5D" />
<br/><br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 77 ~ 94</a>
</div> 
Integral windup prevention function is described. The code is explained in line 32 ~ 62
<br/><br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 97 ~ 108</a>
</div> 
The purpose of attitude control is to make current state reach to the desired state. The body frame should conincide with the desired frame. It can be expressed as 
 <img src="https://latex.codecogs.com/gif.latex?%5Ctilde%7Bq%7D%20%3D%20%5Cbar%7Bq_d%7Dq" />

 Quaternion error is given by the product of desired state \bar{q_d} and current state q. error_body is difference between current position x and desired position x_d. errorVector function will return a 6*1 vector consisted of error of position and error of attitudes.
<br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 110 ~ 115</a>
</div> 
From line 110 to 115 restoring force vector is defined. The expression is described in the book of Fossen, HANDBOOK OF MARINE CRAFT HYDRODYNAMICS AND MOTION CONTROL.
<br/><br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 117 ~ 122</a>
</div> 
sgn  function returns the sign of value.
<br/><br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 125 ~ 137</a>
</div>
circleOfAcceptance function returns acceptable distance between current position and desired position which is lower than pre-defined value R. A new setpoint is released whenever the vehicle is within the boundaries of the sphere of acceptance
<br/><br/>
<img src="https://latex.codecogs.com/gif.latex?distance%20%3D%5Csqrt%7B%28x_1-x_1_d%29%5E2&plus;%28x_2-x_2_d%29%5E2&plus;%28x_3-x_3_d%29%5E2%7D" >
<br/><br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Line 140 ~ 159</a>
</div>
Tustin's method was used for transform continuous time system to discrete time system in reference model. I won't go into too much in this theory. But by choosing the damping ratio as 1.0 and natural frequency as 0.1 we can get a critically damped and rapid reference model. By using Matlab, we can get the transfer function as 
<br/><br/>
<img src="https://latex.codecogs.com/gif.latex?%5Cfrac%7Bx_%7Bd%7D%7D%7Bx_%7Br%20e%20f%7D%7D%28z%29%3D%5Cfrac%7B6.219%20%5Ctimes%2010%5E%7B-6%7D%20z%5E%7B2%7D&plus;1.244%20%5Ctimes%2010%5E%7B-5%7D%20z&plus;6.219%20%5Ctimes%2010%5E%7B-6%7D%7D%7Bz%5E%7B2%7D-1.99%20z&plus;0.99%7D" >
<br/>
As we can see in the code the reference model can be calculated.