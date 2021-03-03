

![](https://github.com/fxnnxc/analyse_pybullet/blob/main/assets/orbit1.gif)

Implementation of perfect circle movement by using force.


# [Multi Agent Case](https://github.com/fxnnxc/analyse_pybullet/blob/main/examples/5_rotation_physics_multiple.py)

```python
import pybullet as p 
import pybullet_data
import time 
import numpy as np 

#==============================================
# === Perfect Circle Rotation multiple case ===
#==============================================

# === setup ===
p.connect(p.GUI)
p.setAdditionalSearchPath(pybullet_data.getDataPath())

# === hyper parameters ===
num_agents = 100
radius = [np.random.random()*4+3 for i in range(num_agents)]
theta =  [np.random.random()* np.pi*2 for i in range(num_agents)] 
period = [np.random.randint(100,1000) for i in range(num_agents)]

# === create object ===
target_pos = [[radius[i] * np.cos(theta[i]), radius[i]* np.sin(theta[i])] for i in range(num_agents)]
target = [p.loadURDF("cube_small.urdf", target_pos[i]+[0], globalScaling=3) for i in range(num_agents)]
for t in target:
    p.changeVisualShape(t, -1, rgbaColor=[np.random.random(), np.random.random(),np.random.random(), 1])
    p.changeDynamics(t, -1, mass=1)
p.setTimeStep(1)


iteration = 0 
while True :
    # === vector calculus === 
    target_pos  = [p.getBasePositionAndOrientation(t)[0][:2] for t in target]
    next_pos = [[r * np.cos(the +np.pi / per *2), r* np.sin(the+np.pi / per *2)] for r, the, per in zip(radius, theta, period)]
    force = [[next_pos[j][i] - target_pos[j][i] for i in range(2)] +[0] for j in range(num_agents)]
    
    # === Physical Engine === 
    for i in range(num_agents):
        p.resetBaseVelocity(target[i], [0,0,0])
        p.applyExternalForce(target[i], -1, 
                            forceObj= force[i],
                            posObj=p.getBasePositionAndOrientation(target[i])[0],
                            flags=p.WORLD_FRAME)
        theta[i] += np.pi / period[i] *2 
    p.stepSimulation()
    time.sleep(0.1)

    iteration +=1 
```

# [Single Agent Case](https://github.com/fxnnxc/analyse_pybullet/blob/main/examples/4_rotation_physics.py)
```python
import pybullet as p 
import pybullet_data
import time 
import numpy as np 

#================================
# === Perfect Circle Rotation ===
#================================

# === setup ===
p.connect(p.GUI)
p.setAdditionalSearchPath(pybullet_data.getDataPath())

# === hyper parameters ===
radius = np.random.random()*5+2
theta =  np.random.random()* np.pi*2 
period = 100

# === create object ===
target_pos = [radius * np.cos(theta), radius* np.sin(theta)]
target = p.loadURDF("cube_small.urdf", target_pos+[0], globalScaling=5)
p.changeVisualShape(target, -1, rgbaColor=[255,255,0,1])
p.changeDynamics(target, -1, mass=1)
p.setTimeStep(1)


iteration = 0 
while True :
    # === vector calculus === 
    target_pos, _  = p.getBasePositionAndOrientation(target)
    next_pos = [radius * np.cos(theta+np.pi / period *2), radius* np.sin(theta+np.pi / period *2)]
    force = [next_pos[i] - target_pos[i] for i in range(2)] +[0]
    
    # === Physical Engine === 
    p.resetBaseVelocity(target, [0,0,0])
    p.applyExternalForce(target, -1, 
                        forceObj= force,
                        posObj=p.getBasePositionAndOrientation(target)[0],
                        flags=p.WORLD_FRAME)
    theta += np.pi / period *2 
    p.stepSimulation()
    time.sleep(0.05)

    iteration +=1 
    
```
