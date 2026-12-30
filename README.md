# Adeept 5-DOF Robotic Arm for Isaac Gym

A unified URDF and STL mesh set for the Adeept 5-DOF robotic arm, specifically optimized for high-performance physics simulations like **NVIDIA Isaac Gym**.

---

## 🚀 Overview
This repository provides a simulation-ready URDF model of the Adeept 5-DOF Robotic Arm. Each link has been carefully aligned with its rotation pivot at the origin (0,0,0) to ensure stable and intuitive joint control.


![Adeept Arm Preview](resources/images/robot_arm.png)



## 📂 Project Structure
- `resources/urdf/`: Contains the master `.urdf` file.
- `resources/meshes/`: Includes all `.stl` link files.

## 🛠️ Key Features
- **Pivot-Aligned Meshes**: No more visual offsets. All meshes rotate around the global origin.
- **Simulation Optimized**: Includes simplified collision boxes and realistic inertial properties for Isaac Gym.
- **Mimic Joint Support**: Pre-configured mimic tags for parallel gripper control.

### Model details
- **Collision**: 11 boxes fitted around the link meshes: one each for `link1`, `link4` and `link5`, and two each for `link2`, `link3` and the two gripper fingers. The gear and shaft of each finger have no collision shape.
- **Inertial**: the centre of mass and inertia tensor of every link are computed from its mesh at uniform density and scaled to the link mass. The masses (0.82 kg in total) are estimates, not measurements.
- **Gripper**: `joint_gripper_right` mimics `joint_gripper_left` with a multiplier of -1, so the two fingers move as mirror images. A positive `joint_gripper_left` angle closes the gripper.

## 📥 Loading the Model

Clone the repository first:

```bash
git clone https://github.com/naldori/adeept-arm-urdf.git
```

The URDF refers to its meshes as `package://meshes/<name>.stl`, and the files are in `resources/meshes/`, so `resources/` is the root directory a loader needs. Units are metres; no scale factor is needed.

The model has six revolute joints: `joint1` to `joint4` for the arm, and `joint_gripper_left` and `joint_gripper_right` for the two fingers. The base link is `link1`.

Loaders that support `<mimic>`, such as yourdfpy, drive the gripper through `joint_gripper_left` alone. Isaac Gym and PyBullet do not apply the tag and keep all six joints independent, so set `joint_gripper_right` to the negative of `joint_gripper_left` yourself.

### Isaac Gym

Pass `resources` as the asset root and the URDF path relative to it:

```python
from isaacgym import gymapi

gym = gymapi.acquire_gym()
sim = gym.create_sim(0, 0, gymapi.SIM_PHYSX, gymapi.SimParams())

asset_root = "adeept-arm-urdf/resources"
asset_file = "urdf/arm.urdf"

asset_options = gymapi.AssetOptions()
asset_options.fix_base_link = True  # keep link1 fixed to the world

arm_asset = gym.load_asset(sim, asset_root, asset_file, asset_options)
```

If Isaac Gym reports that it cannot resolve a mesh file, use the copy with relative mesh paths described under [Other loaders](#other-loaders).

### PyBullet

PyBullet finds the meshes from the location of the URDF, so the file can be loaded directly:

```python
import pybullet as p

p.connect(p.DIRECT)  # or p.GUI for a window
arm = p.loadURDF("adeept-arm-urdf/resources/urdf/arm.urdf", useFixedBase=True)
```

### Other loaders

Loaders that read `package://` strictly as a ROS package name report that the meshes cannot be found, because `meshes` is not a ROS package. Either map the prefix to the `resources` directory, as in this [yourdfpy](https://github.com/clemense/yourdfpy) example:

```python
import yourdfpy

root = "adeept-arm-urdf/resources"
robot = yourdfpy.URDF.load(
    f"{root}/urdf/arm.urdf",
    filename_handler=lambda fname: fname.replace("package://", f"{root}/"),
)
```

or, from the repository root, write a copy of the URDF whose mesh paths are relative to the URDF file:

```bash
sed 's#package://meshes/#../meshes/#g' resources/urdf/arm.urdf > resources/urdf/arm_relative.urdf
```

## 📜 Disclaimer
This data is not an official release from Adeept and has been developed independently for personal educational and simulation purposes. The creator is not responsible for any issues arising from the use of this data in hardware or software environments.

## 🤝 Attribution
This project is based on the [Adeept 5-DOF Robotic Arm](https://www.adeept.com/).

## 📄 License
Released under the MIT License. See [LICENSE](LICENSE).
