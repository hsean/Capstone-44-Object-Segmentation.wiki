[Original Guide Link](http://larrylisky.com/2014/03/03/installing-pcl-on-ubuntu/)

As of this time, this installation guide results in performance problems. I do   
not know if the performance problems are caused by this installation process   
or pcl 1.8; Therefore, I highly recommend following the pcl 1.7.2 guide unless you    
need pcl 1.8. **This guide will be left up for reference**   

The following steps require the use of a terminal on Ubuntu 14.04.3   

### **Step 01: Install PCL** 
```  
sudo apt-get update  
sudo apt-get install git  

cd ~/Documents    
git clone https://github.com/PointCloudLibrary/pcl.git pcl-trunk    
ln -s pcl-trunk pcl    
```
### **Step 02: Install Prerequisites**
```
sudo apt-get install g++ 
sudo apt-get install cmake cmake-gui 
sudo apt-get install doxygen   
sudo apt-get install mpi-default-dev openmpi-bin openmpi-common   
sudo apt-get install libflann1.8 libflann-dev 
sudo apt-get install libeigen3-dev 
sudo apt-get install libboost-all-dev 
sudo apt-get install libvtk5.8-qt4 libvtk5.8 libvtk5-dev 
sudo apt-get install libqhull* 
sudo apt-get install libusb-dev 
sudo apt-get install libgtest-dev 
sudo apt-get install git-core freeglut3-dev pkg-config 
sudo apt-get install build-essential libxmu-dev libxi-dev  
sudo apt-get install libusb-1-0-dev graphviz mono-complete 
sudo apt-get install qt-sdk openjdk-7-jdk openjdk-7-jre 
sudo apt-get install phonon-backend-gstreamer 
sudo apt-get install phonon-backend-vlc 
``` 
### **Step 03: Install Kinect Support**
To install OpenNI, do:
```
mkdir ~/kinect 
cd ~/kinect 
git clone https://github.com/OpenNI/OpenNI.git 
```
And change the branch to unstable: 
```
cd OpenNI 
git checkout unstable 
```
Run these lines to install OpenNI: 
```
cd Platform/Linux/CreateRedist/ 
chmod +x RedistMaker 
./RedistMaker 
cd ../Redist/OpenNI-Bin-Dev-Linux-x64-v1.5.8.5 
sudo ./install.sh 
```
Now download another repository to the kinect folder: 
```
cd ~/kinect/ 
git clone https://github.com/ph4m/SensorKinect.git 
```
And change the branch to unstable 
```
cd SensorKinect 
git checkout unstable 
```
And run these lines to install SensorKinect: 
```
cd Platform/Linux/CreateRedist/ 
chmod +x RedistMaker 
./RedistMaker 
cd ../Redist/Sensor-Bin-Linux-x64-v5.1.2.1/ 
chmod +x install.sh 
sudo ./install.sh 
```
### **Step 04: Compile and  Install PCL** 
Change to pcl source directory
```
cd ~/Documents/pcl 
mkdir release 
cd release 
cmake -DCMAKE_BUILD_TYPE=None -DBUILD_GPU=ON -DBUILD_apps=ON -DBUILD_examples=ON .. 
make 
```
Install PCL 1.8
```
sudo make install 
```