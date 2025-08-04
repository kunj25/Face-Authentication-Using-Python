# Face Authentication System

A real-time face authentication system built with Python, OpenCV, and Flask. This application uses computer vision to detect and recognize faces through a webcam, providing a secure authentication interface.

## Features

- **Real-time Face Detection**: Uses OpenCV's Haar Cascade classifier for accurate face detection
- **Face Recognition**: LBPH (Local Binary Pattern Histogram) face recognizer for reliable identification
- **Web Interface**: Flask-based web application with live video streaming
- **Eye Detection**: Enhanced security with eye detection to prevent spoofing
- **Training System**: Custom training script to add new users to the system
- **Data Collection**: Automated face data collection with eye verification

## System Requirements

- Python 3.7 or higher
- Webcam
- Windows/Linux/macOS

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd Face-Authentication-Using-Python-main
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

   **Note**: If you encounter issues installing `dlib`, you may need to install CMake first:
   - **Windows**: Download from [cmake.org](https://cmake.org/download/)
   - **Linux**: `sudo apt install cmake`
   - **macOS**: `brew install cmake`

## Project Structure

```
Face-Authentication-Using-Python-main/
├── app.py                 # Main Flask application
├── train.py              # Face recognition training script
├── face_data.py          # Face data collection script
├── trainer.yml           # Trained face recognition model
├── requirements.txt      # Python dependencies
├── dataset/             # Face images for training
├── static/              # CSS and JavaScript files
│   ├── styles.css
│   └── scripts.js
└── Templates/           # HTML templates
    └── index.html
```

## Usage

### 1. Setting Up Face Data

Before using the system, you need to collect face data for training:

```bash
python face_data.py
```

- Enter your user ID when prompted
- Position your face in front of the camera
- The system will automatically capture 10 images when your eyes are detected
- Press 'q' to quit early

### 2. Training the Model

After collecting face data, train the recognition model:

```bash
python train.py
```

This will:
- Load images from the `dataset/` directory
- Extract face features using LBPH algorithm
- Save the trained model as `trainer.yml`

### 3. Running the Application

Start the web application:

```bash
python app.py
```

- Open your browser and navigate to `http://127.0.0.1:5000`
- The application will start real-time face authentication
- Recognized faces will show "Welcome Sir" in green
- Unrecognized faces will show "Kunj Radadiya" in red

## How It Works

### Face Detection
- Uses OpenCV's Haar Cascade classifier (`haarcascade_frontalface_default.xml`)
- Detects faces in real-time video stream
- Provides bounding box coordinates for each detected face

### Face Recognition
- Implements LBPH (Local Binary Pattern Histogram) algorithm
- Compares detected faces against trained model
- Uses confidence threshold for authentication decisions

### Security Features
- **Eye Detection**: Requires at least 2 eyes to be detected for authentication
- **Confidence Threshold**: Configurable confidence level for recognition accuracy
- **Real-time Processing**: Continuous monitoring with immediate feedback

### Web Interface
- **Live Video Stream**: Real-time camera feed with face detection overlay
- **Authentication Status**: Visual indicators for recognized/unrecognized faces
- **Responsive Design**: Works on desktop and mobile browsers

## Configuration

### Adjusting Recognition Sensitivity

In `app.py`, you can modify the confidence threshold:

```python
confidence_threshold = 100  # Lower = more strict, Higher = more lenient
```

### Adding Multiple Users

1. Run `face_data.py` for each user with different user IDs
2. Run `train.py` to retrain the model with all users
3. The system will automatically assign numeric labels to each user

## Troubleshooting

### Common Issues

1. **"No module named 'cv2'"**
   - Install OpenCV: `pip install opencv-python opencv-contrib-python`

2. **"Trainer file not found"**
   - Run `python train.py` first to create the trainer model

3. **Camera not working**
   - Ensure your webcam is connected and not in use by other applications
   - Check camera permissions in your operating system

4. **Poor recognition accuracy**
   - Collect more training images with different lighting conditions
   - Adjust the confidence threshold in `app.py`
   - Ensure good lighting during both training and recognition

### Performance Optimization

- **Lower Resolution**: Modify camera resolution in `app.py` for better performance
- **Frame Rate**: Adjust processing frequency for smoother operation
- **Model Retraining**: Periodically retrain the model with new data

## API Endpoints

The Flask application provides the following endpoints:

- `GET /` - Main web interface
- `GET /video_feed` - Live video stream
- `GET /status` - Authentication status
- `POST /start_auth` - Start authentication process
- `POST /stop_auth` - Stop authentication process

## Security Considerations

- This system is designed for educational and demonstration purposes
- For production use, consider additional security measures:
  - Multi-factor authentication
  - Liveness detection
  - Encrypted storage of face data
  - Network security for web interface

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the MIT License.

## Acknowledgments

- OpenCV for computer vision capabilities
- Flask for web framework
- Haar Cascade classifiers for face detection
- LBPH algorithm for face recognition

---

**Note**: This system is for educational purposes. Always ensure compliance with privacy laws and regulations when implementing face recognition systems.

