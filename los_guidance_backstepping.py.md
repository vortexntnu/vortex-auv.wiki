<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 9 ~ line 24</a>
</div>

vortex_msgs.msgs
> contains all custom ROS message types used in all workspaces, 

<span style="color:red">propulsionCommand.msg</span>
> Provides normalized motion command in float64 type and control mode in bool type

nav_msgs 
> defines the common messages used to interact with the navigation stack.
Odometry 
> represents an estimate of a position and velocity in free space. 
Pose
> A representation of pose in free space, composed of position and orientation. 
twist
> expresses velocity in free space broken into its linear and angular parts.

geometry_msgs 
> provides messages for common geometric primitives such as points, vectors, and poses. These primitives are designed to provide a common data type and facilitate interoperability throughout the system.
>> Wrench
>>>> This represents force in free space, separated into its linear and angular parts.
>> PoseStamped
>>> A Pose with reference coordinate frame and timestamp
>> Pose
>>> A representation of pose in free space, composed of position and orientation. 

tf.transformations.euler_from_quaternion(quaternion, axes='sxyz')
<br/>
Return Euler angles from quaternion for specified axis sequence.
tf.transformations.quaternion_from_euler(ai, aj, ak, axes='sxyz')
<br/>
Return quaternion from Euler angles and axis sequence.
