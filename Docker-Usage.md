1- docker build "directory_of_docker_image" 

2-) docker images 

-> 

 REPOSITORY   TAG             IMAGE ID       CREATED       SIZE

<none>       <none>          e56b64e2258e   5 hours ago   3.6GB

ros          foxy-ros-base   6fdfad7062a1   11 days ago   737MB

3-) docker run -it "none_image_id"

## For ros2 lg svl bridge

colcon build --cmake-args '-DCMAKE_BUILD_TYPE=Release'


. ~/ros2-lgsvl-bridge/install/setup.bash

lgsvl_bridge &

after you can see ros2 topic list
