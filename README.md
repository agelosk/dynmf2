# DynMF2: Rigid Motion Factorization by Expectation-Maximization for Monocular 4D Reconstruction and Motion Segmentation
### [Project Page](https://agelosk.github.io/dynmf2/) | [Paper](https://arxiv.org/abs/2611.34931)

[Agelos Kratimenos](https://agelosk.github.io/)<sup>1*</sup>,
[Yile Hua](https://huayile.github.io/)<sup>1*</sup>,
[Kostas Daniilidis](https://www.cis.upenn.edu/~kostas/)<sup>1,2</sup>  
<sup>1</sup>University of Pennsylvania &nbsp; <sup>2</sup>Robotics Institute, Athena RC  
<sup>*</sup>Equal contribution

<img src='imgs/teaser.jpg'/>

DynMF2 reconstructs a dynamic scene from a single casual video by explaining its motion with a
handful of rigid SE(3) trajectories. Building on [DynMF](https://github.com/agelosk/dynmf), every
point follows exactly one trajectory, never a blend. The factorization is computed directly from
3D point tracks by Expectation-Maximization: the M-step fits each rigid motion in closed form to
its points, and the E-step reassigns each point to the motion that explains it best. The
background is one more motion, the camera's, so no masks are needed. Requery, merge and split then
revise the set of motions, so their number follows the scene. The same motions give 4D
reconstruction, 3D tracking and motion segmentation.

## Code

Coming soon.
