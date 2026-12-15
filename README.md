[![Maneet Singh · Robot Learning and Physical AI · Watch the AgiBot G2 demo](./lift.svg)](https://youtu.be/Q4Gk5E1mO2U)

## AgiBot G2 · Two hands, one bin

**Can a humanoid lift a bin 20 cm and keep it level when the scene changes?** That’s the task behind my master’s thesis at PIA Automation in Amberg, Germany.

I calibrate the cameras and custom grippers on the real G2, recreate the setup in Isaac Sim and generate demonstrations with both arms. I compare π0.5, GR00T, ACT and iDP3 on the same grasping task, then test how well the learned motions transfer to hardware.

[**▶ Watch demo**](https://youtu.be/Q4Gk5E1mO2U) · [**GitHub**](https://github.com/maneett18-singh/Sim-to-real-humanoid-agibotg2) · [LinkedIn](https://www.linkedin.com/in/maneett/)

## Robotics projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://youtu.be/sgL1LTxBiLI"><img width="100%" src="https://i.ytimg.com/vi/sgL1LTxBiLI/mqdefault.jpg" alt="Watch SCARA pick and place on YouTube"></a>
<h3>SCARA pick and place</h3>
<p>I designed a custom gripper and trained a PPO policy in Isaac Lab to move objects around obstacles.</p>
<a href="https://youtu.be/sgL1LTxBiLI">▶ Watch demo</a> · <a href="https://github.com/maneett18-singh/Scara_manipulation_ppo_isaaclab">GitHub</a>
</td>
<td width="50%" valign="top">
<a href="https://youtu.be/oNKFdErx7Jw"><img width="100%" src="https://i.ytimg.com/vi/oNKFdErx7Jw/mqdefault.jpg" alt="Watch Gesture-controlled robot arm on YouTube"></a>
<h3>Gesture-controlled robot arm</h3>
<p>I used MediaPipe to track hand gestures and YOLOv8 to detect objects, then mapped gestures to commands for a simulated six-axis arm.</p>
<a href="https://youtu.be/oNKFdErx7Jw">▶ Watch demo</a> · <a href="https://github.com/maneett18-singh/Gesture-control-for-a-six-axis-robot-arm-">GitHub</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://youtu.be/7DclyGsaweo"><img width="100%" src="https://i.ytimg.com/vi/7DclyGsaweo/mqdefault.jpg" alt="Watch TurtleBot 4 exploration on YouTube"></a>
<h3>TurtleBot 4 exploration</h3>
<p>The robot finds the edge of its known map, plans a route with A* and uses the Dynamic Window Approach to steer around obstacles.</p>
<a href="https://youtu.be/7DclyGsaweo">▶ Watch demo</a> · <a href="https://github.com/maneett18-singh/Autonomous-Exploration-of-Frontier-Regions">GitHub</a>
</td>
<td width="50%" valign="top">
<a href="https://youtu.be/KtUXj_uJeRw"><img width="100%" src="https://i.ytimg.com/vi/KtUXj_uJeRw/mqdefault.jpg" alt="Watch Robot vs. robot tic-tac-toe on YouTube"></a>
<h3>Robot vs. robot tic-tac-toe</h3>
<p>Two arms take turns on a physical board. OpenCV reads the moves. In single-arm mode, a human can play against Minimax at three difficulty levels.</p>
<a href="https://youtu.be/KtUXj_uJeRw">▶ Watch demo</a> · <a href="https://github.com/maneett18-singh/robotic-arm-tic-tac-toe">GitHub</a>
</td>
</tr>
</table>

## Tools I work with

| Area | Tools and methods |
| :--- | :--- |
| Robot learning | PyTorch · LeRobot · Diffusion policies · ACT · PPO · SAC |
| Simulation | Isaac Sim · Isaac Lab · MuJoCo · URDF |
| Hardware | ROS 2 · AgiBot GDK · Camera calibration · Gripper integration |
| Perception | OpenCV · YOLOv8 · MediaPipe · U-Net |

