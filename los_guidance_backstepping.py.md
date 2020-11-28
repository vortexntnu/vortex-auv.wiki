<div class="text-blue">
  <a href="#" class="text-inherit">Module explanations line 9 ~ line 24</a>
</div>

vortex_msgs.msgs
> contains all custom ROS message types used in all workspaces

`PropulsionCommand` : Provides normalized motion command in float64 type and control mode in bool type

nav_msgs 
> defines the common messages used to interact with the navigation stack.

`Odometry` : represents an estimate of a position and velocity in free space. 

geometry_msgs 
> provides messages for common geometric primitives such as points, vectors, and poses. These primitives are designed to provide a common data type and facilitate interoperability throughout the system.

`Wrench` : This represents force in free space, separated into its linear and angular parts. <br/>
`PoseStamped` : A Pose with reference coordinate frame and timestamp. <br/>
`Pose` : A representation of pose in free space, composed of position and orientation. 


tf.transformations.euler_from_quaternion(quaternion, axes='sxyz')
> Return Euler angles from quaternion for specified axis sequence.

tf.transformations.quaternion_from_euler(ai, aj, ak, axes='sxyz')
> Return quaternion from Euler angles and axis sequence.

Dynamic_reconfigure
> purposes on providing a standard way to expose a subset of a node's parameters to external reconfiguration

from los_guidance.cfg import AutopilotConfig
> Describes parameters such as look-ahead distance, proportional gain, integrarl gain, derivative gain,saturation

actionlib
> actionlib stack provides a standardized interface for interfacing with preemptable tasks.
For example, moving the base to a target location.
actionlib will import class SimpmleActionServer, functions register_goal_callback, 
register_preempt_callback, start, publish_feedback, set_succeeded, is_preempt_requested, set_preempted, accept_new_goal
These are all described in 
https://github.com/strawlab/ros_common/blob/master/actionlib/src/actionlib/action_server.py

~~ cannot find LosPathFollowingAction, LosPathFollowingGoal, LosPathFollowingFeedback ~~