# ANDROID PROJECT STRUCTURE & IMPLEMENTATION

## Tạo cấu trúc dự án Android cho Virtual Camera App

```
VirtualCameraTikTok/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/virtualcamera/tiktok/
│   │   │   │   ├── MainActivity.kt                    # Main UI activity
│   │   │   │   ├── services/                          # Background services
│   │   │   │   │   ├── VirtualCameraService.kt        # Core virtual camera service
│   │   │   │   │   ├── CameraAccessibilityService.kt  # Accessibility-based camera override
│   │   │   │   │   └── VideoProcessingService.kt      # Video file processing
│   │   │   │   ├── managers/                          # System managers
│   │   │   │   │   ├── Camera2Manager.kt              # Camera2 API management
│   │   │   │   │   ├── VideoFileManager.kt            # Video file operations
│   │   │   │   │   ├── ServiceManager.kt              # Service lifecycle
│   │   │   │   │   └── PermissionManager.kt           # Permission handling
│   │   │   │   ├── processors/                        # Video processing
│   │   │   │   │   ├── VideoProcessor.kt              # Video decoding/encoding
│   │   │   │   │   ├── FrameRenderer.kt               # Frame rendering
│   │   │   │   │   └── CameraFrameInjector.kt         # Frame injection to camera
│   │   │   │   ├── ui/                                # UI components
│   │   │   │   │   ├── fragments/                     
│   │   │   │   │   │   ├── VideoSelectionFragment.kt  # Video file selection
│   │   │   │   │   │   ├── CameraPreviewFragment.kt   # Camera preview
│   │   │   │   │   │   └── SettingsFragment.kt        # App settings
│   │   │   │   │   ├── adapters/
│   │   │   │   │   │   ├── VideoListAdapter.kt        # Video list RecyclerView
│   │   │   │   │   │   └── EffectListAdapter.kt       # Effects list
│   │   │   │   │   ├── viewmodels/
│   │   │   │   │   │   ├── MainViewModel.kt           # Main screen ViewModel
│   │   │   │   │   │   └── VideoSelectionViewModel.kt # Video selection ViewModel
│   │   │   │   │   └── dialogs/
│   │   │   │   │       ├── PermissionDialog.kt        # Permission request dialog
│   │   │   │   │       └── SettingsDialog.kt          # Settings configuration
│   │   │   │   ├── models/                            # Data models
│   │   │   │   │   ├── VideoFile.kt                   # Video file data class
│   │   │   │   │   ├── CameraSettings.kt              # Camera configuration
│   │   │   │   │   └── AppSettings.kt                 # App preferences
│   │   │   │   ├── utils/                             # Utilities
│   │   │   │   │   ├── Constants.kt                   # App constants
│   │   │   │   │   ├── FileUtils.kt                   # File operations
│   │   │   │   │   ├── VideoUtils.kt                  # Video utilities
│   │   │   │   │   └── LogUtils.kt                    # Logging utilities
│   │   │   │   └── receivers/                         # Broadcast receivers
│   │   │   │       └── BootReceiver.kt                # Auto-start on boot
│   │   │   ├── res/                                   # Android resources
│   │   │   │   ├── layout/
│   │   │   │   │   ├── activity_main.xml              # Main activity layout
│   │   │   │   │   ├── fragment_video_selection.xml   # Video selection UI
│   │   │   │   │   ├── fragment_camera_preview.xml    # Camera preview UI
│   │   │   │   │   ├── fragment_settings.xml          # Settings UI
│   │   │   │   │   ├── item_video_file.xml            # Video list item
│   │   │   │   │   └── notification_service.xml       # Service notification
│   │   │   │   ├── values/
│   │   │   │   │   ├── strings.xml                    # String resources
│   │   │   │   │   ├── colors.xml                     # Color definitions
│   │   │   │   │   ├── dimens.xml                     # Dimension values
│   │   │   │   │   └── styles.xml                     # UI styles
│   │   │   │   ├── values-vi/                         # Vietnamese resources
│   │   │   │   │   └── strings.xml                    # Vietnamese strings
│   │   │   │   ├── drawable/                          # Drawable resources
│   │   │   │   │   ├── ic_launcher.xml                # App icon
│   │   │   │   │   ├── ic_play.xml                    # Play icon
│   │   │   │   │   ├── ic_stop.xml                    # Stop icon
│   │   │   │   │   └── ic_camera.xml                  # Camera icon
│   │   │   │   ├── mipmap-*/                          # App icons
│   │   │   │   └── xml/
│   │   │   │       ├── accessibility_service_config.xml # Accessibility config
│   │   │   │       ├── file_paths.xml                 # File provider paths
│   │   │   │       └── network_security_config.xml    # Network security
│   │   │   └── AndroidManifest.xml                    # App manifest
│   │   ├── androidTest/                               # Instrumentation tests
│   │   │   └── java/com/virtualcamera/tiktok/
│   │   │       ├── ExampleInstrumentedTest.kt
│   │   │       ├── VirtualCameraServiceTest.kt
│   │   │       └── VideoProcessorTest.kt
│   │   └── test/                                      # Unit tests
│   │       └── java/com/virtualcamera/tiktok/
│   │           ├── ExampleUnitTest.kt
│   │           ├── VideoFileManagerTest.kt
│   │           └── CameraManagerTest.kt
│   ├── libs/                                          # Local libraries
│   │   └── camera-hook-native.aar                     # Native camera hook library
│   ├── build.gradle                                   # App build configuration
│   └── proguard-rules.pro                             # ProGuard rules
├── gradle/                                            # Gradle wrapper
├── build.gradle                                       # Project build configuration
├── gradle.properties                                  # Gradle properties
├── settings.gradle                                    # Project settings
├── README.md                                          # Project documentation
└── docs/                                              # Additional documentation
    ├── SETUP.md                                       # Setup instructions
    ├── API.md                                         # API documentation
    └── TROUBLESHOOTING.md                             # Common issues
```

## KEY FILES IMPLEMENTATION

### MainActivity.kt
```kotlin
package com.virtualcamera.tiktok

import android.Manifest
import android.content.Intent
import android.content.pm.PackageManager
import android.os.Bundle
import androidx.activity.result.contract.ActivityResultContracts
import androidx.appcompat.app.AppCompatActivity
import androidx.core.content.ContextCompat
import androidx.fragment.app.Fragment
import com.google.android.material.bottomnavigation.BottomNavigationView
import com.virtualcamera.tiktok.databinding.ActivityMainBinding
import com.virtualcamera.tiktok.services.VirtualCameraService
import com.virtualcamera.tiktok.ui.fragments.VideoSelectionFragment
import com.virtualcamera.tiktok.ui.fragments.CameraPreviewFragment
import com.virtualcamera.tiktok.ui.fragments.SettingsFragment

class MainActivity : AppCompatActivity() {
    
    private lateinit var binding: ActivityMainBinding
    
    private val requiredPermissions = arrayOf(
        Manifest.permission.CAMERA,
        Manifest.permission.RECORD_AUDIO,
        Manifest.permission.READ_EXTERNAL_STORAGE,
        Manifest.permission.WRITE_EXTERNAL_STORAGE
    )
    
    private val permissionLauncher = registerForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { permissions ->
        val allGranted = permissions.values.all { it }
        if (allGranted) {
            initializeApp()
        } else {
            // Handle permission denial
            showPermissionRequiredDialog()
        }
    }
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
        
        checkPermissionsAndInitialize()
        setupBottomNavigation()
    }
    
    private fun checkPermissionsAndInitialize() {
        val missingPermissions = requiredPermissions.filter {
            ContextCompat.checkSelfPermission(this, it) != PackageManager.PERMISSION_GRANTED
        }
        
        if (missingPermissions.isEmpty()) {
            initializeApp()
        } else {
            permissionLauncher.launch(requiredPermissions)
        }
    }
    
    private fun initializeApp() {
        // Start virtual camera service
        val serviceIntent = Intent(this, VirtualCameraService::class.java)
        startForegroundService(serviceIntent)
        
        // Load default fragment
        loadFragment(VideoSelectionFragment())
    }
    
    private fun setupBottomNavigation() {
        binding.bottomNavigation.setOnItemSelectedListener { item ->
            when (item.itemId) {
                R.id.nav_videos -> {
                    loadFragment(VideoSelectionFragment())
                    true
                }
                R.id.nav_camera -> {
                    loadFragment(CameraPreviewFragment())
                    true
                }
                R.id.nav_settings -> {
                    loadFragment(SettingsFragment())
                    true
                }
                else -> false
            }
        }
    }
    
    private fun loadFragment(fragment: Fragment) {
        supportFragmentManager.beginTransaction()
            .replace(R.id.fragment_container, fragment)
            .commit()
    }
    
    private fun showPermissionRequiredDialog() {
        // Show dialog explaining why permissions are needed
    }
}
```

### VirtualCameraService.kt
```kotlin
package com.virtualcamera.tiktok.services

import android.app.*
import android.content.Context
import android.content.Intent
import android.os.Binder
import android.os.IBinder
import androidx.core.app.NotificationCompat
import com.virtualcamera.tiktok.R
import com.virtualcamera.tiktok.managers.Camera2Manager
import com.virtualcamera.tiktok.processors.VideoProcessor
import com.virtualcamera.tiktok.utils.Constants

class VirtualCameraService : Service() {
    
    private val binder = VirtualCameraBinder()
    private lateinit var camera2Manager: Camera2Manager
    private lateinit var videoProcessor: VideoProcessor
    private var isRunning = false
    
    inner class VirtualCameraBinder : Binder() {
        fun getService(): VirtualCameraService = this@VirtualCameraService
    }
    
    override fun onCreate() {
        super.onCreate()
        createNotificationChannel()
        camera2Manager = Camera2Manager(this)
        videoProcessor = VideoProcessor(this)
    }
    
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        startForeground(Constants.NOTIFICATION_ID, createNotification())
        
        if (!isRunning) {
            initializeVirtualCamera()
            isRunning = true
        }
        
        return START_STICKY
    }
    
    override fun onBind(intent: Intent): IBinder {
        return binder
    }
    
    private fun initializeVirtualCamera() {
        try {
            camera2Manager.setupVirtualCamera()
            // Service is now ready to process video files
        } catch (e: Exception) {
            // Handle initialization errors
            stopSelf()
        }
    }
    
    fun startVideoStreaming(videoPath: String) {
        videoProcessor.processVideo(videoPath) { frame ->
            camera2Manager.injectFrame(frame)
        }
    }
    
    fun stopVideoStreaming() {
        videoProcessor.stop()
        camera2Manager.clearFrames()
    }
    
    private fun createNotificationChannel() {
        if (android.os.Build.VERSION.SDK_INT >= android.os.Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                Constants.CHANNEL_ID,
                "Virtual Camera Service",
                NotificationManager.IMPORTANCE_LOW
            ).apply {
                description = "Keeps virtual camera running in background"
                setShowBadge(false)
            }
            
            val notificationManager = getSystemService(NotificationManager::class.java)
            notificationManager.createNotificationChannel(channel)
        }
    }
    
    private fun createNotification(): Notification {
        val pendingIntent = PendingIntent.getActivity(
            this, 0,
            Intent(this, MainActivity::class.java),
            PendingIntent.FLAG_IMMUTABLE
        )
        
        return NotificationCompat.Builder(this, Constants.CHANNEL_ID)
            .setContentTitle("Virtual Camera Active")
            .setContentText("Virtual camera is running in background")
            .setSmallIcon(R.drawable.ic_camera)
            .setContentIntent(pendingIntent)
            .setOngoing(true)
            .build()
    }
    
    override fun onDestroy() {
        super.onDestroy()
        stopVideoStreaming()
        camera2Manager.release()
        isRunning = false
    }
}
```

Đây là cấu trúc project Android đầy đủ cho ứng dụng Virtual Camera. Bạn có muốn tôi tiếp tục tạo thêm các files implementation khác không?
