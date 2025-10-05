## Normal (RGB)
A standard normal map visualization, where the X, Y, and Z components of surface normals are encoded into the R, G, and B channels. Commonly used in 3D rendering to represent surface orientation.

![](https://github.com/user-attachments/assets/008bfef0-7a12-4c60-8841-e054a3d0640b)


## Flow (RGB)
An optical flow visualization using the common flow_viz color encoding, where hue represents motion direction and saturation indicates magnitude. Widely used in computer vision benchmarks.
![](https://github.com/user-attachments/assets/68a012e1-da43-4d23-8c52-86e57cb32c9f)


## Diverge (Mono)
A monochrome diverging colormap that emphasizes deviations from a central reference point. Ideal for highlighting differences above and below a threshold.
| Viridis | Diverge |
|-|-|
|![](https://github.com/user-attachments/assets/93925ddc-626f-46b7-9680-0f48d1ecb7b8)|![](https://github.com/user-attachments/assets/e280a85a-adb3-47c8-b423-b348113b6f8a)|

## Twilight (Mono)
A smooth, cyclic colormap designed for phase or periodic data, where the starting and ending values represent the same state (e.g., 0 and 2π). Ideal for visualizing wrapped angles or continuous oscillations without introducing artificial discontinuities.
| Viridis | Twilight |
|-|-|
|![](https://github.com/user-attachments/assets/c0fc5529-991d-4876-a949-9fa84fbe32e5)|![](https://github.com/user-attachments/assets/67a8ed85-e93c-4521-9560-014037d2802d)|

## Random (Mono)
A non-ordered mapping where numeric proximity does not imply visual similarity. Useful for index maps or categorical labels, where values are identifiers rather than magnitudes.
| Viridis | Random |
|-|-|
|![](https://github.com/user-attachments/assets/0d5bb423-1705-46d8-a14c-79c798dadb34)|![](https://github.com/user-attachments/assets/d2db9cd7-6286-4b7b-9cb6-fe11129ffb3f)|