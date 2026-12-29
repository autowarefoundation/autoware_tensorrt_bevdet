# autoware_tensorrt_bevdet

BEVDet uses six camera images to detect 3D objects. See the [package guide](autoware_tensorrt_bevdet/README.md) for the model, camera order and launch commands.

## Build on ROS 2 Jazzy

Use a workspace with Autoware Core, CUDA and TensorRT. If your version of Autoware Universe still contains this package, use a separate workspace for the standalone detector. Colcon cannot build two copies of the same package.

From the workspace root, clone the detector and its vendor library, then build both packages.

```bash
git clone https://github.com/autowarefoundation/autoware_tensorrt_bevdet.git src/autoware_tensorrt_bevdet
git clone --branch 0.2.2 https://github.com/autowarefoundation/bevdet_vendor.git src/bevdet_vendor
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-up-to autoware_tensorrt_bevdet
source install/setup.bash
```
