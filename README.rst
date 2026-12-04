colcon-ros-domain-id-coordinator
================================

An extension for `colcon-core <https://github.com/colcon/colcon-core>`_ to coordinate different DDS `domain IDs <https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Domain-ID.html>`_ for concurrently running tasks.

Each task gets a domain ID from the non-default ROS 2 domain IDs that should be available on a platform given that it has no special network configurations.
The task holds its domain ID until it ends, so concurrently running tasks never share one.
While a task holds a domain ID, the extension also binds a local TCP port derived from it, so concurrent colcon invocations on the same host skip domain IDs that another invocation is using.

The extension does not see ROS processes started outside of colcon.
It only avoids the domain ID set in ``ROS_DOMAIN_ID`` (or 0) when colcon starts, so a process using another domain ID on the same host can still collide with a task.
