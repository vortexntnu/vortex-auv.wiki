Jaehyeong Hwang started writing on 28.11.2020
<br/>
breaking down the code of los_guidance_backstepping.py
* * *


<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 9 ~ line 24</a>
</div>

`vortex_msgs.msgs`
> contains all custom ROS message types used in all workspaces

`PropulsionCommand` : Provides normalized motion command in float64 type and control mode in bool type

`nav_msgs`
> defines the common messages used to interact with the navigation stack.

`Odometry` : represents an estimate of a position and velocity in free space. 

`geometry_msgs`
> provides messages for common geometric primitives such as points, vectors, and poses. These primitives are designed to provide a common data type and facilitate interoperability throughout the system.

`Wrench` : This represents force in free space, separated into its linear and angular parts. <br/>
`PoseStamped` : A Pose with reference coordinate frame and timestamp. <br/>
`Pose` : A representation of pose in free space, composed of position and orientation. 

MARTE
> MARTE
>> MARTE

`tf.transformations.euler_from_quaternion(quaternion, axes='sxyz')`
> Return Euler angles from quaternion for specified axis sequence.

`tf.transformations.quaternion_from_euler(ai, aj, ak, axes='sxyz')`
> Return quaternion from Euler angles and axis sequence.

`Dynamic_reconfigure`
> purposes on providing a standard way to expose a subset of a node's parameters to external reconfiguration

`from los_guidance.cfg import AutopilotConfig`
> Describes parameters such as look-ahead distance, proportional gain, integrarl gain, derivative gain,saturation

`actionlib`
> actionlib stack provides a standardized interface for interfacing with preemptable tasks.
For example, moving the base to a target location.
actionlib will import class SimpmleActionServer, functions register_goal_callback, 
register_preempt_callback, start, publish_feedback, set_succeeded, is_preempt_requested, set_preempted, accept_new_goal
These are all described in 
https://github.com/strawlab/ros_common/blob/master/actionlib/src/actionlib/action_server.py

~~cannot find LosPathFollowingAction, LosPathFollowingGoal, LosPathFollowingFeedback~~

`AutopilotBackstepping`
> This refers to BacksteppingDesign in the file backstepping_control.py, which defines acceleration proportional values and velocity proportional values that should be used in mass matrix M.class AutopilotBackstepping updates gains for the system inertia matrix M.
System inertia matrix M=M_RB+M_A for underwater vehicle follows symmetry considerations 
>>
<a href="https://www.codecogs.com/eqnedit.php?latex=\begin{array}{c}&space;M&space;={\left[\begin{array}{cccc}&space;m-X_{\dot{u}}&space;&&space;-X_{\dot{v}}&space;&&space;-X_{\dot{w}}&space;\\&space;-X_{i}&space;&&space;m-Y_{\dot{v}}&space;&&space;-Y_{\dot{w}}&space;\\&space;-X_{\dot{w}}&space;&&space;-Y_{\dot{w}}&space;&&space;m-Z_{\dot{w}}&space;\\&space;-X_{\dot{p}}&space;&&space;-m&space;z_{g}-Y_{\dot{p}}&space;&&space;m&space;y_{g}-Z_{\dot{p}}&space;\\&space;m&space;z_{g}-X_{\dot{q}}&space;&&space;-Y_{\dot{q}}&space;&&space;-m&space;x_{g}-Z_{\dot{q}}&space;\\&space;-m&space;y_{g}-X_{\dot{r}}&space;&&space;x_{g}-Y_{\dot{r}}&space;&&space;-Z_{\dot{r}}&space;\\&space;-X_{\dot{p}}&space;&&space;m&space;z_{g}-X_{\dot{q}}&space;&&space;-m&space;y_{g}-X_{\dot{r}}&space;\\&space;-m&space;z_{g}-Y_{\dot{p}}&space;&&space;-Y_{\dot{q}}&space;&&space;m&space;x_{g}-Y_{\dot{r}}&space;\\&space;m&space;y_{g}-Z_{\dot{p}}&space;&&space;-m&space;x_{g}-Z_{\dot{q}}&space;&&space;-Z_{\dot{r}}&space;\\&space;I_{x}-K_{\dot{p}}&space;&&space;-I_{x&space;y}-K_{\dot{q}}&space;&&space;-I_{z&space;x}-K_{\dot{r}}&space;\\&space;-I_{x&space;y}-K_{\dot{q}}&space;&&space;I_{y}-M_{\dot{q}}&space;&&space;-I_{y&space;z}-M_{\dot{r}}&space;\\&space;-I_{z&space;x}-K_{\dot{r}}&space;&&space;-I_{y&space;z}-M_{\dot{r}}&space;&&space;I_{z}-N_{\dot{r}}&space;\end{array}\right]}&space;\end{array}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\begin{array}{c}&space;M&space;={\left[\begin{array}{cccc}&space;m-X_{\dot{u}}&space;&&space;-X_{\dot{v}}&space;&&space;-X_{\dot{w}}&space;\\&space;-X_{i}&space;&&space;m-Y_{\dot{v}}&space;&&space;-Y_{\dot{w}}&space;\\&space;-X_{\dot{w}}&space;&&space;-Y_{\dot{w}}&space;&&space;m-Z_{\dot{w}}&space;\\&space;-X_{\dot{p}}&space;&&space;-m&space;z_{g}-Y_{\dot{p}}&space;&&space;m&space;y_{g}-Z_{\dot{p}}&space;\\&space;m&space;z_{g}-X_{\dot{q}}&space;&&space;-Y_{\dot{q}}&space;&&space;-m&space;x_{g}-Z_{\dot{q}}&space;\\&space;-m&space;y_{g}-X_{\dot{r}}&space;&&space;x_{g}-Y_{\dot{r}}&space;&&space;-Z_{\dot{r}}&space;\\&space;-X_{\dot{p}}&space;&&space;m&space;z_{g}-X_{\dot{q}}&space;&&space;-m&space;y_{g}-X_{\dot{r}}&space;\\&space;-m&space;z_{g}-Y_{\dot{p}}&space;&&space;-Y_{\dot{q}}&space;&&space;m&space;x_{g}-Y_{\dot{r}}&space;\\&space;m&space;y_{g}-Z_{\dot{p}}&space;&&space;-m&space;x_{g}-Z_{\dot{q}}&space;&&space;-Z_{\dot{r}}&space;\\&space;I_{x}-K_{\dot{p}}&space;&&space;-I_{x&space;y}-K_{\dot{q}}&space;&&space;-I_{z&space;x}-K_{\dot{r}}&space;\\&space;-I_{x&space;y}-K_{\dot{q}}&space;&&space;I_{y}-M_{\dot{q}}&space;&&space;-I_{y&space;z}-M_{\dot{r}}&space;\\&space;-I_{z&space;x}-K_{\dot{r}}&space;&&space;-I_{y&space;z}-M_{\dot{r}}&space;&&space;I_{z}-N_{\dot{r}}&space;\end{array}\right]}&space;\end{array}" title="\begin{array}{c} M ={\left[\begin{array}{cccc} m-X_{\dot{u}} & -X_{\dot{v}} & -X_{\dot{w}} \\ -X_{i} & m-Y_{\dot{v}} & -Y_{\dot{w}} \\ -X_{\dot{w}} & -Y_{\dot{w}} & m-Z_{\dot{w}} \\ -X_{\dot{p}} & -m z_{g}-Y_{\dot{p}} & m y_{g}-Z_{\dot{p}} \\ m z_{g}-X_{\dot{q}} & -Y_{\dot{q}} & -m x_{g}-Z_{\dot{q}} \\ -m y_{g}-X_{\dot{r}} & x_{g}-Y_{\dot{r}} & -Z_{\dot{r}} \\ -X_{\dot{p}} & m z_{g}-X_{\dot{q}} & -m y_{g}-X_{\dot{r}} \\ -m z_{g}-Y_{\dot{p}} & -Y_{\dot{q}} & m x_{g}-Y_{\dot{r}} \\ m y_{g}-Z_{\dot{p}} & -m x_{g}-Z_{\dot{q}} & -Z_{\dot{r}} \\ I_{x}-K_{\dot{p}} & -I_{x y}-K_{\dot{q}} & -I_{z x}-K_{\dot{r}} \\ -I_{x y}-K_{\dot{q}} & I_{y}-M_{\dot{q}} & -I_{y z}-M_{\dot{r}} \\ -I_{z x}-K_{\dot{r}} & -I_{y z}-M_{\dot{r}} & I_{z}-N_{\dot{r}} \end{array}\right]} \end{array}" /></a>

`AutopilotPID` : defines basic pid controller 

`from reference_model.discrete_tustin import ReferenceModel`
> From discrete_tustin.py class ReferenceModel, determines the reference model by using Tustin’s method. Tustin's method was used for transform continuous time system to discrete time system in reference model. I won't go into too much in this theory. But by choosing the damping ratio as 1.0 and natural frequency as 0.1 we can get a critically damped and rapid reference model. By using Matlab, we can get the transfer function.

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 61 ~ line 74</a>
</div>

`updateState`
> is used in callback function, specified in line 213. It will update position and velocities. 

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 76 ~ line 84</a>
</div>

`setWayPoints`
> updates next way points. 

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 86 ~ line 88</a>
</div>

`Distance`
> calculates distance between current position and the next waypoint.

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 90 ~ line 92</a>
</div>

`sphereofAcceptance`
> suggests condition of the distance that is allowable.

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 93 ~ line 109</a>
</div>

`getEpsilonVector`
> resulted epsilon vector is the coordinates of the AUV in the path-fixd reference frame for a straight line going from the reference point to target position the path-tangential angle alpha is used for rotation matrix. transpose matrix of Rotation matrix is denoted as R_T and is used to calculate epsilon vector.

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 113 ~ line 117</a>
</div>

`quat2euler`
> Describes transformation from quaternion to euler angle.
Euler_from_quaternion From tf.transformations, euler angle yaw can be calculated.

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 121 ~ line 150</a>
</div>

`lookaheadBasedSteering`
> lookahead-based steering is less computationally intensive than enclosure-based steering.

In order to get to the intersection point p_los, 
1. manta has to turn its angle as parallel as the straight line segment. It is expressed as self.chi_p.
1. Then, it has to turn its heading directly to the p_los. The angle is expressed as self.chi_r

For lookahead-based steering, the course angle assignment is separated into two parts
- <a href="https://www.codecogs.com/eqnedit.php?latex=\chi_d(e)&space;=&space;\chi_p&space;&plus;&space;\chi_r(e)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\chi_d(e)&space;=&space;\chi_p&space;&plus;&space;\chi_r(e)" title="\chi_d(e) = \chi_p + \chi_r(e)" /></a>
- <a href="https://www.codecogs.com/eqnedit.php?latex=\chi_p&space;=&space;\alpha_k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\chi_p&space;=&space;\alpha_k" title="\chi_p = \alpha_k" /></a>

which is a path-tangential angle, while,

<a href="https://www.codecogs.com/eqnedit.php?latex=\chi_r(e)&space;:=&space;arctan(\frac{-e}{\Delta})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\chi_r(e)&space;:=&space;arctan(\frac{-e}{\Delta})" title="\chi_r(e) := arctan(\frac{-e}{\Delta})" /></a>

So the desired heading self.chi_d is calculated from the sum of path-tangential angle and velocity-path relative angle.

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 152</a>
</div>

~~_feedback, _result cannot find the source~~

<br/>
<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 158 ~ line 184</a>
</div>

`rospy.init_node('los_path_following')`
> Initializes ROS node by specifying name of the node as los_path_following. 

`self.sub = rospy.Subscriber('/odometry/filtered',Odometry, self.callback, queue_size=1)`
> ‘/odometry/filtered’ signifies the topic name, we are going to subscribe this topic.
Odometry topic is going to be used for this. 
Queue_size is the size of outgoing message queue used for asynchronous publishing. A good queue size is different depending on variables. Briefly speaking, bigger queue size will only use more memory 

`self.pub_thrust = rospy.Publisher('/manta/thruster_manager/input', Wrench, queue_size=1)`
> Node is publishing to the /manta/thruster_manager/input, using the message type Wrench, with queue size 1.

`self.pub_desired = rospy.Publisher('/manta/los_desired', Odometry, queue_size=1)`
> As same as the code in line 164, this node is publishing to the /manta/los_desired , using Odometry message type with queue size 1

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 168 ~ line 171</a>
</div>
assigns requisite classes.

* * *
<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 174 ~ line 184</a>
</div>
unclear

* * *

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 189 ~ line 193</a>
</div>
Geometric task should be satisfied. It is to force the system output to converge to a desired path parametrized by a continuous scalar variable

IN order to reference model work, we have to put heading angle as continuous. However arctangent function, which was used to obtain heading angle is discontinuous at -pi and pi. So before being input to reference model, \psi_ref is being wrapped. From line 197 to 198 Tustin method which was also used in pd_quaternion controller, is being used to calculate desired heading. Result of reference model \psi-d then will be un-wrapped from line 200 to 210.

![tustin](https://user-images.githubusercontent.com/71170784/100685938-96de1f00-337d-11eb-9644-00f708963349.png)

`def callback(self, msg):`
> After updating current position, velocities, and goal.
Position was updated by quat2euler function described in line from 113 to 119
Velocities was updated by updateState function described in line from 61 to 74
Goal was updated by lookaheadBasedSteering function described in line from 121 to 150.
As written in the description from line 230 to 233, assuring wrapping by executing fixHeadingWrapping function
Desired speed u_d, desired acceleration, u_d_dot
Desired heading psi_d, desired yaw rate r_d, rate of desired yaw rate r_d_dot are assigned by the result of reference model.

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 243 ~ line 253</a>
</div>
By using Odometry.msg included in nav_msgs of ROS, we can estimate position and velocity.
Quaternion converted from euler angles are assigned to estimated position.
Desired velocity u_d and yaw rate r_d are assigned to estimated velocity by using Twist(TwistwithCovariance message)

`self.pub_desired.publish(los_msg)`
> los_msg is published to /manta/los_desired topic, that we described in line 165

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 256</a>
</div>

`tau_d = self.autopilot.backstepping.controlLaw(self.los.u, self.los.u_dot, u_d, u_d_dot, self.los.v, self.psi, psi_d, self.los.r, r_d, r_d_dot)`

![tau](https://user-images.githubusercontent.com/71170784/100686528-cd686980-337e-11eb-910c-a5c33eb84623.png)

![image](https://user-images.githubusercontent.com/71170784/100686341-69de3c00-337e-11eb-95f3-7d758c086b22.png)
![image](https://user-images.githubusercontent.com/71170784/100686373-79f61b80-337e-11eb-9848-adf184dcca9e.png)

The desired tau is set like this. Which makes the Lyapunov function less than 0,which eventually makes the system UGAS(Uniformly Globally Asymtotically Stable). 

* Code break 
<br/>
autopilot is AutopilotBackstepping class in autopilot.py file, which looks like this.

![image](https://user-images.githubusercontent.com/71170784/100686694-26380200-337f-11eb-9150-42fae612710b.png)

Inside AutopilotBackstepping class, it uses BacksteppingControl class which is described in the file backstepping_control.py
And the control law function returns tau, 

![image](https://user-images.githubusercontent.com/71170784/100686782-51225600-337f-11eb-89c1-b09aee70ba9c.png)

Which is the result of Lyapunov’s Indirect method to decide whether the system is stable or not.

![image](https://user-images.githubusercontent.com/71170784/100686858-7b741380-337f-11eb-8545-6ad38903e2df.png)

<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 257</a>
</div>
PID is autopilot.py and depthController function look like this in the file.


![image](https://user-images.githubusercontent.com/71170784/100686946-a3fc0d80-337f-11eb-8c0a-861c7eae8c7f.png)

Error e is derived by the difference between desired depth and current depth.
Control force tau will be calculated by regulate function. regulate function is originated from PIDregulator  class in PIDregulator.py

![image](https://user-images.githubusercontent.com/71170784/100687079-ea516c80-337f-11eb-8055-88e0fffd6b98.png)

P = 25.0, I = 0.024, D = 3.5, Sat = 5.0 were used for pid controller.

![image](https://user-images.githubusercontent.com/71170784/100687185-1bca3800-3380-11eb-904a-17fb535aea7a.png)

Wrench() represents force separated into linear and angular, force and torque.
Thrust force in x direction is first row of tau_d.
Likewise thrust force in y and z direction are assigned by second row of tau_d and tau_depth_hold each. Third row of tau_d is assigned to torque in z direction.
Thrust_msg is published to /manta/thruster_manager/input topic, that we described in line 164

