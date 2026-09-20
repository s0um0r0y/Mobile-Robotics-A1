# Mobile robotics Monsoon 2025 - Assignment 1

![image](./assets/q1_data/output/1776460386.414835930.jpg)
- Q1 P1
```
              LiDAR point cloud
                     │
                     │ 3D points (X,Y,Z)
                     ▼
          Homogeneous coordinates
                     │
                     ▼
        LiDAR → Camera transformation
                     │
                     ▼
          Camera coordinates (X,Y,Z)
                     │
              Z > 0 filtering
                     │
                     ▼
         Perspective projection
                     │
                     ▼
               pixel (u,v)
                     │
          image-boundary filtering
                     │
                     ▼
          Draw green point on RGB
```
- Q1 P2
```
                LiDAR point cloud
                    │
                    ▼
                Transform LiDAR → Camera coordinates
                    │
                    ▼
                Remove points behind camera
                    │
                    ▼
                Project 3D points → image pixels
                    │
                    ▼
                Remove pixels outside image
                    │
                    ▼
                Get depth Z for each projected point
                    │
                    ▼
                Sort points by depth
                    │
                    ▼
                Remove depth outliers (2nd–98th percentile)
                    │
                    ▼
                Normalize depth to [0,255]
                    │
                    ▼
                Apply JET colormap
                    │
                    ▼
                Draw colored LiDAR points on RGB image
```
- Q2 P1
```
              Euler angles
                   ↓
              Rotation Matrix
             ↙             ↘
      Axis-Angle         Quaternion
```
- Q2 P2
```
                Euler angles
                    ↓
                Rotation matrix R(α,β,γ)
                    ↓
                Jacobian J
                    ↓
                SVD
                    ↓
                smallest singular value → 0
                    ↓
                rank 3 → rank 2
                    ↓
                Gimbal lock
```
- Q2 P3 (animation)

```
                Initial position
                    ↓
                Change gamma
                    ↓
                Change beta
                    ↓
                Change alpha
                    ↓
                Sweep beta → π/2
                    ↓
                Pause at gimbal lock
                    ↓
                Change alpha/gamma while locked
```