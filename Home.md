# About MEGURU
MEGURU (**ME**ta-collaborative **G**est**U**re-based **R**obot program b**U**ilder) is an open-source [ROS-based](https://www.ros.org/) project.<br>
With MEGURU, users can interact with both Industrial Robots and Collaborative Robots using their hands. A given number of hand-gestures has been defined in a Gestures Dictionary, and users can easily use the application to build programs on the fly.<br>
The system is, in fact, an open source alternative to traditional robot programming methods (such as the Teach Pendant), and requires little training to be used effectively.

<p align="center">
  <img height="400" src="https://github.com/Krissy93/meta-workstations-project/blob/master/images/MEGLOGO.png">
</p>

# About Meta-Workstations

We designed MEGURU especially for the manufacturing industry, with the novel idea of Meta-Workstations in mind. <br>
Industrial workstations in manufacturing industries are of three types:
1. **completely manual:** only human operators work in these workstations, using different tools which are not automated. This type of workstation is especially useful for complex assembling tasks or for the manufacturing of special custom-made pieces.
2. **completely automated:** only automated machines work in these workstations and often these are used in sequence to build a fully automated production line, where human intervention is minimal. In this case, usually different machines carry out a very specific task and the product they produce is used by other machines afterwards, in a fully-automated fashion. Industrial robots are not safe for humans, thus are kept behind safety cages to protect them from any harm.
3. **collaborative:** these have been introduced with the Industry 4.0 paradigm to improve the efficiency of manual workstations. In these workstations, both humans and automatic machines work together to carry out a specific manufacturing task, for example the assembling of a part. Collaborative Robots (Co-Bots) are often used in these workstations: a special type of antropomorphic robot with limited speed and force and a built-in safety strategy to ensure the human safety upon collision, making them perfect to work shoulder-to-shoulder with humans. Alas, due to these limitations these robots can perform only certain tasks.

Both industrial and Collaborative robots must be pre-programmed by humans to be able to carry out their specific task. This requires human workers to have a good knowledge of both robotics and robot programming (which usually depends also on the robot manufacturer). For complex tasks, the programming may require a lot of time (even weeks) and it is not adaptive to a mixed or customized production that changes over time.

To overcome these limitations, the idea is to design **"Meta-Collaborative" workstations**, where the robot can operate behind a safety cage, either physical or virtual, and the operator can interact with the robot, either industrial or Collaborative, by means of the same communication channel.

MEGURU adopts a hand-gesture communication channel, which is very easy to be learnt and used even by users with little-to-none programming experience. This intuitiveness allows users to build their programs within minutes, allowing them to adapt the production easily accordingly.