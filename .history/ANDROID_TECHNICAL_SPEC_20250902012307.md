# ANDROID TECHNICAL SPECIFICATION - VIRTUAL CAMERA APP

## SYSTEM ARCHITECTURE - ANDROID

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Video Files   │───▶│ Video Processor  │───▶│ Virtual Camera  │
│ (Gallery/Local) │    │ (MediaCodec/     │    │   Service       │
│                 │    │  ExoPlayer)      │    │ (Background)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                ▲                        │
┌─────────────────┐              │                        ▼
│ Android App UI  │──────────────┘              ┌─────────────────┐
│ (MainActivity)  │                             │ Camera Override │
└─────────────────┘                             │    System       │
                                                └─────────────────┘
                                                         │
                                                         ▼
                                                ┌─────────────────┐
                                                │  TikTok/Shopee  │
                                                │   Apps Access   │
                                                └─────────────────┘
```

## ANDROID CORE COMPONENTS

### 1. Virtual Camera Service
```kotlin
class VirtualCameraService : Service() {
    private lateinit var cameraManager: CameraManager
    private lateinit var videoProcessor: VideoProcessor
    private var virtualCameraDevice: CameraDevice? = null
    
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        startForeground(NOTIFICATION_ID, createNotification())
        initializeVirtualCamera()
        return START_STICKY
    }
    
    private fun initializeVirtualCamera() {
        // Override system camera access
        // Inject video frames from selected file
    }
}
```

### 2. Camera Override Implementation

#### Approach A: Accessibility Service (Non-Root)
```kotlin
class CameraAccessibilityService : AccessibilityService() {
    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        // Detect when TikTok/Shopee access camera
        if (event?.packageName in listOf("com.zhiliaoapp.musically", "com.shopee.ph")) {
            interceptCameraAccess()
        }
    }
    
    private fun interceptCameraAccess() {
        // Screen recording approach
        // Overlay video content
    }
}
```

#### Approach B: Camera HAL Hook (Root Required)
```kotlin
class CameraHALManager {
    external fun hookCameraOpen(): Boolean
    external fun injectVideoFrame(frameData: ByteArray): Boolean
    external fun releaseCameraHook(): Boolean
    
    companion object {
        init {
            System.loadLibrary("camera_hook")
        }
    }
}
```

### 3. Video Processing Engine
```kotlin
class VideoProcessor {
    private var mediaExtractor: MediaExtractor? = null
    private var mediaCodec: MediaCodec? = null
    private var surface: Surface? = null
    
    fun processVideoFile(videoPath: String) {
        mediaExtractor = MediaExtractor().apply {
            setDataSource(videoPath)
        }
        
        val format = mediaExtractor.getTrackFormat(0)
        mediaCodec = MediaCodec.createDecoderByType(format.getString(MediaFormat.KEY_MIME)!!)
        
        // Configure codec and surface for output
        mediaCodec.configure(format, surface, null, 0)
        mediaCodec.start()
        
        processFrames()
    }
    
    private fun processFrames() {
        // Decode video frames and send to virtual camera
    }
}
```

### 4. Main Android Application
```kotlin
class MainActivity : AppCompatActivity() {
    private lateinit var videoProcessor: VideoProcessor
    private lateinit var serviceConnection: ServiceConnection
    private var virtualCameraService: VirtualCameraService? = null
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        
        setupUI()
        bindToVirtualCameraService()
        requestPermissions()
    }
    
    private fun selectVideoFile() {
        val intent = Intent(Intent.ACTION_PICK, MediaStore.Video.Media.EXTERNAL_CONTENT_URI)
        startActivityForResult(intent, VIDEO_PICKER_REQUEST)
    }
}
```

## ANDROID-SPECIFIC IMPLEMENTATION DETAILS

### Camera2 API Integration
```kotlin
class Camera2Manager {
    private var cameraManager: CameraManager? = null
    private var cameraDevice: CameraDevice? = null
    private var captureSession: CameraCaptureSession? = null
    
    fun createVirtualCamera() {
        cameraManager = getSystemService(Context.CAMERA_SERVICE) as CameraManager
        
        // Create virtual camera characteristics
        val characteristics = CameraCharacteristics.Builder()
            .set(CameraCharacteristics.LENS_FACING, CameraCharacteristics.LENS_FACING_BACK)
            .set(CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL, 
                 CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL_FULL)
            .build()
            
        // Register virtual camera with system
        registerVirtualCamera(characteristics)
    }
}
```

### Video File Handling
```kotlin
class VideoFileManager {
    fun getSupportedVideoFiles(): List<VideoFile> {
        val projection = arrayOf(
            MediaStore.Video.Media._ID,
            MediaStore.Video.Media.DISPLAY_NAME,
            MediaStore.Video.Media.DURATION,
            MediaStore.Video.Media.SIZE
        )
        
        val cursor = contentResolver.query(
            MediaStore.Video.Media.EXTERNAL_CONTENT_URI,
            projection, null, null, null
        )
        
        return cursor?.use { 
            generateSequence { if (cursor.moveToNext()) cursor else null }
                .map { VideoFile.fromCursor(it) }
                .toList()
        } ?: emptyList()
    }
}
```

### Background Service Management
```kotlin
class ServiceManager {
    fun startVirtualCameraService(context: Context) {
        val serviceIntent = Intent(context, VirtualCameraService::class.java)
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            context.startForegroundService(serviceIntent)
        } else {
            context.startService(serviceIntent)
        }
    }
    
    fun createNotificationChannel(context: Context) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                CHANNEL_ID,
                "Virtual Camera Service",
                NotificationManager.IMPORTANCE_LOW
            )
            
            val notificationManager = context.getSystemService(NotificationManager::class.java)
            notificationManager.createNotificationChannel(channel)
        }
    }
}
```

## ANDROID PROJECT STRUCTURE

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/virtualcamera/
│   │   │   ├── MainActivity.kt
│   │   │   ├── services/
│   │   │   │   ├── VirtualCameraService.kt
│   │   │   │   ├── CameraAccessibilityService.kt
│   │   │   │   └── VideoProcessingService.kt
│   │   │   ├── managers/
│   │   │   │   ├── Camera2Manager.kt
│   │   │   │   ├── VideoFileManager.kt
│   │   │   │   └── ServiceManager.kt
│   │   │   ├── processors/
│   │   │   │   ├── VideoProcessor.kt
│   │   │   │   └── FrameRenderer.kt
│   │   │   ├── ui/
│   │   │   │   ├── fragments/
│   │   │   │   ├── adapters/
│   │   │   │   └── viewmodels/
│   │   │   └── utils/
│   │   │       ├── PermissionHelper.kt
│   │   │       └── Constants.kt
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   ├── values/
│   │   │   ├── drawable/
│   │   │   └── xml/
│   │   └── AndroidManifest.xml
│   └── androidTest/
└── build.gradle
```

## ANDROID MANIFEST CONFIGURATION

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.virtualcamera.tiktok">
    
    <!-- Permissions -->
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.BIND_ACCESSIBILITY_SERVICE" />
    
    <!-- Features -->
    <uses-feature android:name="android.hardware.camera" android:required="true" />
    <uses-feature android:name="android.hardware.camera.autofocus" />
    
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme">
        
        <!-- Main Activity -->
        <activity android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        
        <!-- Virtual Camera Service -->
        <service android:name=".services.VirtualCameraService"
            android:enabled="true"
            android:exported="false" />
            
        <!-- Accessibility Service -->
        <service android:name=".services.CameraAccessibilityService"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data android:name="android.accessibilityservice"
                android:resource="@xml/accessibility_service_config" />
        </service>
        
    </application>
</manifest>
```

## BUILD CONFIGURATION (build.gradle)

```gradle
android {
    compileSdk 34
    
    defaultConfig {
        applicationId "com.virtualcamera.tiktok"
        minSdk 24
        targetSdk 34
        versionCode 1
        versionName "1.0"
        
        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
    }
    
    buildTypes {
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
    
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    
    kotlinOptions {
        jvmTarget = '1.8'
    }
    
    buildFeatures {
        viewBinding true
    }
}

dependencies {
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.9.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    
    // Camera and Video
    implementation 'androidx.camera:camera-core:1.3.0'
    implementation 'androidx.camera:camera-camera2:1.3.0'
    implementation 'androidx.camera:camera-lifecycle:1.3.0'
    implementation 'androidx.camera:camera-view:1.3.0'
    
    // ExoPlayer for video processing
    implementation 'com.google.android.exoplayer:exoplayer-core:2.19.1'
    implementation 'com.google.android.exoplayer:exoplayer-ui:2.19.1'
    
    // Lifecycle components
    implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.7.0'
    implementation 'androidx.lifecycle:lifecycle-livedata-ktx:2.7.0'
    
    // Work Manager for background tasks
    implementation 'androidx.work:work-runtime-ktx:2.8.1'
    
    // Testing
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.5'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
}
```

## PERFORMANCE CONSIDERATIONS - ANDROID

### Memory Management
```kotlin
class MemoryManager {
    fun optimizeForMobile() {
        // Use object pools for frequent allocations
        // Implement proper bitmap recycling
        // Monitor memory usage in real-time
    }
    
    fun handleLowMemory() {
        // Pause video processing
        // Clear non-essential caches
        // Reduce video quality temporarily
    }
}
```

### Battery Optimization
```kotlin
class PowerManager {
    fun optimizeBatteryUsage() {
        // Use efficient encoding formats
        // Reduce CPU-intensive operations
        // Implement smart frame dropping
    }
}
```

### Android Version Compatibility
```kotlin
class CompatibilityManager {
    fun handleAPILevel() {
        when {
            Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q -> {
                // Android 10+ specific implementations
                useScopedStorage()
            }
            Build.VERSION.SDK_INT >= Build.VERSION_CODES.O -> {
                // Android 8+ specific implementations  
                useNotificationChannels()
            }
            else -> {
                // Fallback for older versions
                useLegacyImplementations()
            }
        }
    }
}
```

## TESTING STRATEGY - ANDROID

### Device Testing Matrix
```
Test Devices:
├── Samsung Galaxy S21 (Android 12) - High-end
├── Google Pixel 4a (Android 11) - Mid-range  
├── Xiaomi Redmi Note 10 (Android 10) - Budget
└── Emulator API 24 - Minimum supported

Test Scenarios per Device:
├── Video file selection and processing
├── Camera override functionality
├── TikTok/Shopee app compatibility
├── Background service stability
├── Memory and battery usage
└── Performance under load
```

### Automated Testing
```kotlin
@RunWith(AndroidJUnit4::class)
class VirtualCameraServiceTest {
    @Test
    fun testServiceStartsCorrectly() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        val serviceIntent = Intent(context, VirtualCameraService::class.java)
        
        val serviceRule = ServiceTestRule()
        val binder = serviceRule.bindService(serviceIntent)
        
        assertThat(binder).isNotNull()
    }
}
```

## DEPLOYMENT & DISTRIBUTION

### APK Build Process
```bash
# Debug build
./gradlew assembleDebug

# Release build (signed)
./gradlew assembleRelease

# Run tests
./gradlew test
./gradlew connectedAndroidTest
```

### APK Optimization
```
APK Size Optimization:
├── ProGuard/R8 code shrinking
├── Resource shrinking  
├── Vector drawables instead of PNGs
├── WebP image format usage
└── Split APKs by architecture (ARM64/ARM32)

Performance Optimization:
├── Native libraries for intensive processing
├── Hardware acceleration usage
├── Background processing optimization
└── Memory leak prevention
```

---

**Lưu ý quan trọng**: Việc override camera trên Android có nhiều hạn chế do security model. Có thể cần root access hoặc special system permissions cho full functionality. Sẽ cần test kỹ trên real devices và có backup plans cho các scenarios khác nhau.
