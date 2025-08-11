### **MFC Finder V10**
**MFC Finder V10** is a PyQt5-based GUI application designed for motion capture calibration, point cloud processing, and measurement tasks.  
It integrates camera calibration workflows, point cloud alignment, and 3D reconstruction, using both video/image data and external point cloud files.

---

### **Features**
- **Project creation & management** – organize input data, calibration files, and output results.  
- **Frame discretization** – extract and view video frames at defined intervals.  
- **Checkerboard calibration** – load distorted/undistorted images, run calibration, and manage intrinsic/extrinsic parameters.  
- **Wand-based calibration** – process calibration wand images and run MATLAB EasyWand tool for DLT parameter generation.  
- **Point cloud processing** – load, crop, view, and align 3D point cloud data (PLY format).  
- **3D reconstruction** – reconstruct from stereo image/video inputs and match with point cloud models.  
- **Measurement** – measure minimum foot clearance (MFC), ground height, obstacles, and other defined regions of interest.  

---

### **Requirements**
#### **Python Libraries**
The following Python packages are required:
PyQt5
opencv-python
numpy
matplotlib
open3d
scipy
OpenEXR
Imath

#### **External Dependencies**
This application relies on:
EasyWand MATLAB Toolbox
Required for wand-based camera calibration.
Download here: https://biomech.web.unc.edu/wand-calibration-tools/
You must have MATLAB installed and the EasyWand toolbox accessible.
Artec Studio PLY Files
Point cloud files processed and exported from Artec Studio are used in .ply format for 3D model alignment and analysis.
Learn more: https://www.artec3d.com/3d-software/artec-studio

### **Usage**
Launch the application:

```bash
python MFCFinder_V10.py
```

Create or open a project.
Perform calibration using checkerboard and wand images.
Load point cloud data (Artec Studio .ply files) for alignment.
Use measurement tools to extract spatial parameters.

### **License**
This repository is provided as-is, without warranty.
Ensure you have the appropriate licenses for MATLAB, EasyWand, and Artec Studio.
