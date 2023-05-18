     Real time multiple objects detection and tracking using YOLOv5 and SORT

YOLOv5: [https://docs.ultralytics.com/yolov5/](https://docs.ultralytics.com/yolov5/)

## 1. Install CUDA (If you have)
 1. Go to the NVIDIA website and navigate to the driver download page.
 2. Select the latest driver that matches your graphics card model and operating system, and download it.
 3. Run the downloaded driver installer and follow the instructions to install the driver.
 4. Download the CUDA Toolkit from the NVIDIA developer website. Search for CUDA Toolkit and choose the version that matches your operating system.
 5. Run the downloaded CUDA Toolkit installer and follow the instructions to install it.
 6. After the installation is complete, configure the environment variables. Open the system's "Environment Variables" settings and add the CUDA-related paths to the PATH variable.
 7. To verify the installation, open a command prompt or terminal and run nvcc --version to check the CUDA compiler version.

## 2. Clone Our Git Repository (Using Download .zip)
 1. Go to the desired repository page on GitHub.
 2. On the repository page, click the "Code" button and select "Download ZIP" to download the repository.
 3. Extract the downloaded ZIP file to the desired location.
 4. Open a command prompt or terminal and navigate to the project's folder.
 5. Locate the requirements.txt file and copy it to the project's folder.
 6. In the command prompt or terminal, run the following command to install the required packages:

## 3. Clone Our Git Repository (Using Command)

  ```bash
# Clone the repository
git clone https://github.com/MoodangE/MoodangE_tracking.git

# Navigate to the project folder
cd MoodangE_tracking

# Install required packages
pip install -r requirements.txt
```