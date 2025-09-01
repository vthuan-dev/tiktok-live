# TECHNICAL SPECIFICATION - VIRTUAL CAMERA PROJECT

## SYSTEM ARCHITECTURE

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Video Files   │───▶│ Video Processor  │───▶│ Virtual Camera  │
│  (MP4/AVI/MOV)  │    │   (FFmpeg)       │    │   (DirectShow)  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                ▲                        │
┌─────────────────┐              │                        ▼
│ Control Panel   │──────────────┘              ┌─────────────────┐
│ (Desktop App)   │                             │   Streamlabs    │
└─────────────────┘                             │      OBS        │
                                                └─────────────────┘
                                                         │
                                                         ▼
                                                ┌─────────────────┐
                                                │ TikTok/Shopee   │
                                                │   Live Stream   │
                                                └─────────────────┘
```

## CORE COMPONENTS

### 1. Virtual Camera Driver
```
Component: Virtual Camera Interface
Technology: DirectShow Filter / OBS Virtual Camera
Responsibility:
- Create virtual camera device visible to all applications
- Accept video stream input from video processor
- Output processed video to streaming applications
```

### 2. Video Processing Engine
```
Component: Video Stream Processor  
Technology: FFmpeg / OpenCV
Responsibility:
- Read various video file formats
- Process video streams (resize, convert, loop)
- Handle audio synchronization
- Real-time streaming to virtual camera
```

### 3. Control Application
```
Component: Desktop Control Interface
Technology: WPF (.NET) hoặc Electron
Responsibility:
- File selection and playlist management
- Playback controls (play/pause/stop/loop)
- Settings configuration
- Real-time preview window
```

## DETAILED TECHNICAL SPECS

### Virtual Camera Implementation

#### Option 1: DirectShow Filter (Recommended)
```cpp
// Pseudo-code structure
class VirtualCameraFilter : public CBaseFilter {
    // Input pin for receiving processed video
    CVideoInputPin* m_pInputPin;
    
    // Output pin for streaming to applications  
    CVideoOutputPin* m_pOutputPin;
    
    // Video format negotiation
    HRESULT SetMediaType(const CMediaType* pmt);
    
    // Frame processing and delivery
    HRESULT Deliver(IMediaSample* pSample);
};
```

#### Option 2: OBS Virtual Camera Integration
```cpp
// Using OBS Virtual Camera SDK
#include "obs-frontend-api.h"

class OBSVirtualCamWrapper {
    obs_source_t* source;
    obs_output_t* virtualcam_output;
    
public:
    bool StartVirtualCamera();
    bool StopVirtualCamera(); 
    void UpdateFrame(uint8_t* frame_data);
};
```

### Video Processing Pipeline

```python
# Python implementation with FFmpeg
import ffmpeg

class VideoProcessor:
    def __init__(self):
        self.input_stream = None
        self.output_stream = None
        
    def process_video(self, input_file, output_format):
        stream = ffmpeg.input(input_file)
        
        # Video processing chain
        stream = ffmpeg.filter(stream, 'scale', 1920, 1080)
        stream = ffmpeg.filter(stream, 'fps', fps=30)
        
        # Output to virtual camera
        stream = ffmpeg.output(stream, 'pipe:', 
                              format='rawvideo', 
                              pix_fmt='bgr24')
        
        return ffmpeg.run(stream, pipe_stdout=True)
```

### Control Application Architecture

```csharp
// C# WPF Application Structure
namespace VirtualCameraApp
{
    public class MainViewModel : INotifyPropertyChanged
    {
        private VideoProcessor videoProcessor;
        private VirtualCameraManager vcamManager;
        private PlaylistManager playlistManager;
        
        // File Management
        public ObservableCollection<VideoFile> VideoFiles { get; set; }
        public VideoFile SelectedVideo { get; set; }
        
        // Playback Controls  
        public ICommand PlayCommand { get; set; }
        public ICommand StopCommand { get; set; }
        public ICommand PauseCommand { get; set; }
        
        // Settings
        public VideoSettings CurrentSettings { get; set; }
    }
    
    public class VideoSettings
    {
        public Resolution OutputResolution { get; set; }
        public int FrameRate { get; set; }
        public bool LoopEnabled { get; set; }
        public AudioSettings Audio { get; set; }
    }
}
```

## DATA FLOW DIAGRAM

```
[User Selects Video] 
        │
        ▼
[Load Video File] → [FFmpeg Processing] → [Format Conversion]
        │                                           │
        ▼                                           ▼
[Preview Window] ← [Processed Frames] ← [Virtual Camera Output]
                                                    │
                                                    ▼
                                         [Streamlabs Detection]
                                                    │
                                                    ▼
                                            [TikTok Live Stream]
```

## FILE STRUCTURE

```
VirtualCameraProject/
├── src/
│   ├── VirtualCamera/          # Virtual camera driver code
│   │   ├── DirectShowFilter.cpp
│   │   ├── VirtualCameraManager.cpp
│   │   └── CameraDevice.h
│   ├── VideoProcessor/         # Video processing engine
│   │   ├── FFmpegWrapper.cpp
│   │   ├── VideoDecoder.cpp
│   │   └── StreamProcessor.h
│   ├── ControlApp/            # Desktop application
│   │   ├── MainWindow.xaml
│   │   ├── ViewModels/
│   │   ├── Models/
│   │   └── Services/
│   └── Common/                # Shared utilities
│       ├── Logger.cpp
│       ├── Configuration.cpp
│       └── Utils.h
├── libs/                      # Third-party libraries
│   ├── ffmpeg/
│   ├── obs-studio/
│   └── directshow/
├── resources/                 # Application resources
│   ├── icons/
│   ├── templates/
│   └── samples/
├── docs/                     # Documentation
├── tests/                    # Unit tests
└── build/                    # Build outputs
```

## PERFORMANCE REQUIREMENTS

### System Requirements
```
Minimum:
- Windows 10 (64-bit)
- 4GB RAM
- Integrated GPU
- 1GB storage space

Recommended:  
- Windows 11 (64-bit)
- 8GB+ RAM
- Dedicated GPU (GTX 1050 or equivalent)
- 2GB+ storage space
- SSD for better video file access
```

### Performance Targets
```
Video Processing:
- Support up to 4K (3840x2160) input videos
- Output at 1080p@30fps minimum
- CPU usage < 30% for 1080p streaming
- Memory usage < 500MB during operation
- Startup time < 5 seconds

Virtual Camera:
- Compatible with 95%+ of streaming applications
- Latency < 100ms from video file to virtual camera output
- Support simultaneous access by multiple applications
- No dropped frames during continuous operation
```

## INTEGRATION POINTS

### Streamlabs OBS Integration
```
Requirements:
- Virtual camera appears in Streamlabs source list
- Supports common resolutions (720p, 1080p, 4K)
- Compatible with Streamlabs scene switching
- Audio sync maintained through transitions

Testing Checklist:
□ Virtual camera detected in Sources
□ Video quality maintained in Streamlabs
□ Audio synchronization working
□ No conflicts with other cameras
□ Scene transitions working smoothly
```

### TikTok Live Integration  
```
Verification Points:
- Streamlabs successfully connects to TikTok Live
- Video quality meets TikTok streaming requirements
- Audio levels appropriate for live streaming
- No encoding errors or stream drops
- Viewer sees smooth, professional-quality stream

TikTok Requirements:
- Minimum 720p resolution
- Stable internet connection
- Proper audio levels (-12dB to -6dB)
- Consistent frame rate (30fps preferred)
```

## TESTING STRATEGY

### Unit Testing
```cpp
// Example unit test for video processor
TEST_F(VideoProcessorTest, ProcessMP4File) {
    VideoProcessor processor;
    std::string input_file = "test_video.mp4";
    
    bool result = processor.LoadVideo(input_file);
    EXPECT_TRUE(result);
    
    auto frame = processor.GetNextFrame();
    EXPECT_NE(frame, nullptr);
    EXPECT_EQ(frame->width, 1920);
    EXPECT_EQ(frame->height, 1080);
}
```

### Integration Testing
```
Test Scenarios:
1. Video File → Virtual Camera → OBS Detection
2. Multiple Video Formats → Consistent Output  
3. Long Duration Streaming → Memory Stability
4. Multiple Applications → Virtual Camera Access
5. System Resource Usage → Performance Monitoring
```

### User Acceptance Testing
```
User Scenarios:
1. New user installs and runs application
2. User selects video file and starts streaming
3. User switches between different video files
4. User configures quality settings
5. User runs extended streaming session (2+ hours)

Success Criteria:
- Application intuitive without manual
- Video streaming works within 30 seconds of setup
- No crashes during normal operation
- Quality settings take effect immediately
- Professional-quality output suitable for live streaming
```
