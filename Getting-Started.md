# Prerequisites for native Ubuntu 24.04 machines 

- ROS 2 Jazzy (We use the folder `~/ros2_ws/` to build packages)
- [SAS](https://smartarmstack.github.io/)
- [DQ robotics](https://dqrobotics.github.io) for C++ 
- [qpOASES](https://github.com/coin-or/qpOASES) + [DQ robotics Interface](https://github.com/dqrobotics/cpp-interface-qpoases)

```shell
 sudo apt-get install apt-transport-https curl build-essential
                      cmake mlocate locate git 
                      libeigen3-dev libboost-all-dev 
                      software-properties-common
```

```shell
cd ~/ros2_ws/src/ && git clone https://github.com/Adorno-Lab/sas_robot_driver_unitree_z1 --recursive
cd sas_robot_driver_unitree_z1
```

```shell
echo "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:~/ros2_ws/src/sas_robot_driver_unitree_z1/src/z1_sdk/lib/" >> ~/.bashrc
```

# Standalone Unitree Z1 configuration

### Secure the robot base and connect the power and Ethernet cables

Follow the [z1 arm](https://support.unitree.com/home/en/Z1_developer/z1) general instructions to install the arm on a solid surface.

<img width="500" alt="r1" src="https://github.com/user-attachments/assets/07239606-79a3-4835-9527-8d0e9afe5949" />

<img width="500" alt="r2" src="https://github.com/user-attachments/assets/1d7baf8e-439c-4e8c-b74b-9e8db9094a03" />

> [!NOTE]
> The connection must be done on the main Ethernet port. Do not use the auxiliary one. 
>
> <img width="500" alt="image" src="https://github.com/user-attachments/assets/713568c3-97a7-4d31-bc7d-411c4a04592c" />


### Set the Ethernet settings

Set a static IP in the same range as the IP configured in the file `z1_controller/config/config.xml`. For instance, 192.168.123.7.
> [!NOTE]
> The IP configured in `z1_controller/config/config.xml` is 192.168.123.110, which is the default IP address of the Z1 arm.
> If your Z1 unit uses a different IP address, you need to modify the `z1_controller/config/config.xml` accordingly.


<img width="500" alt="r3" src="https://github.com/user-attachments/assets/d64b6503-0ded-4249-82c9-306e6eee9baa" />

### Start the `z1_controller`

```shell
cd ~/Downloads && git clone https://github.com/unitreerobotics/z1_controller.git --recursive
cd ~/Downloads/z1_controller
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel $(nproc)
cd build
./z1_ctrl
```


