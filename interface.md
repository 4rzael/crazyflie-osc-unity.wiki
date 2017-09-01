# Interface

Here, we will describe how to run the project, and explain the interface.

* First, run the crazyflie-osc server. You should get something like this : ![](./images/interface/CrazyflieOsc.png)

* Then run the unity scene in edit mode, and go in scene view
  ![](./images/interface/PressPlay.png)

* You should see drones in the scene. Wait a little. Once a drone is connected, you should see its battery bar filled, and a position marker (small cube of the same color) positioning itself to the current drone position.

![](./images/interface/DroneConnected.png)

* In the scene tree, click on the drone (or DronesManager if using a swarm), and click on the button `Start Position Sync`. You should see the drones going at their current positions.

![](./images/interface/StartPositionSync.png)

* Move the Drone Gameobject (you can select multiple of them in the scene tree) using the 3D arrows on the screen. You're drone should be going at the requested position in the real life. (NOTE : Don't forget to make the GameObject go up in order for them to takeoff).

![](./images/interface/MoveDrone.png)
