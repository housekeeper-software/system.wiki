### 简介  
Outdoor版本是比较独立的SIP协议和音视频媒体服务的封装，可用于室外机和物业中心管理、别墅门口机等场景。不包含其他的协议，也不依赖其他的组件。  
### Camera的使用  
我们只针对Android版本。在通常的情况下，外接双目USB摄像头，可能在android上层并不能同时打开，所以，SDK提供了通过Linux V4L2驱动直接摄像头的方法。要实现人脸识别和双目活检，需要同时开启RGB和IR摄像头。RGB负责采集图像，IR也会采集红外图像，并用来进行活体检测。  
一般，RGB摄像头需要通过IntercomManager.setPreviewFilter开启。IR摄像头需要调用 JavaUsbVideoCamera对象来打开。RGB摄像头可以使用android Camera方式打开，也可以选择UVC方式打开，在于怎么配置。IR摄像头需要用UVC模式打开。 
摄像头的配置参数在SDK中单独提出来了，影响到所有的版本，包含IOS版本也做了修改。   
~~~
 public static class CaptureConfig {
    public int capture_video_width; 
    public int capture_video_height;
    public int capture_video_fps;
    public int capture_video_format;

    public int camera_type;
    public String camera_name;
    public boolean uvc;
    public int max_cache;

    public CaptureConfig() {
      this.capture_video_width = 640; //视频宽度
      this.capture_video_height = 480;//视频高度
      this.capture_video_fps = 25; //帧率
      this.capture_video_format = 7;////PIXEL_FORMAT_NV21 //视频期望输出格式，但未必支持，不过没关系，SDK会处理
      this.camera_type = 1; //1：表示使用前置后置来选择，2：表示使用名称来选择，如果uvc=true,则为2
      this.camera_name = IntercomConstants.kFrontCameraName; //如果camera_type=2，这里提供设备名称，比如USB摄像头:/dev/video0...
      this.uvc = false; //是否使用V4L2驱动打开，只有双目场景可能需要，具体根据硬件特性来定
      this.max_cache = 4; //为避免频繁分配内存，底层使用内存池采集图像，这里是内存池的大小，一般为4即可，低速设备因为内存池的限制会主动丢帧，但这个行为正是我们需要的。  
    }
    移动端的uvc=false, camera_type =1,camera_name=前置后置，这个不需要改变。
~~~  
IntercomManager.switchCamera(String conf):  
这里需要传CaptureConfig生成的json字串。切换摄像头，可以改变分辨率，帧率等。这些方面做了增强。  

### 图像分辨率改变  
在室外机需求中，可以将RGB摄像头图像变成竖屏。具体做法如下：  
1）不要切换摄像头分辨率，因为限制于USB的带宽，高于640*480分辨率的两路摄像头是打不开的。  
2）先将updatePreviewSurface（null)，此刻，底层会结束屏幕显示  
3）java层调整Surface的纵横比，比如调整到1：2，再设置到底层  
4）底层重新计算surface的纵横比，然后对图像进行剪裁，最后在渲染到surface上。  
注意：在剪裁的时候，保持高度不变，只是剪裁宽度，使图像不会变形。比如，开始surface比例是4:3，底层会用640*480显示。  
等到surface比例是1:2，底层保持480不变，根据1：2的比例，宽度应该是240.所以，最终显示的图像会从中间截取240，每边丢掉120个像素。  

### JavaUsbVideoCamera  
JavaUsbVideoCamera 在接口中可以渲染到指定的surface上，但实际上不会显示出来。  
可以通过静态方法：getCameraInfo 获取设备中所有USB相机的详细信息  
USB相机启动，除了指定CaptureConfig之外，还需要指定max_cache_frames，也就是，作为IR检测的特殊应用，USB相机会缓冲一段时间的图像，比如给了max_cache_frames=4，则大概缓冲200ms的图像。当RGB检测到人脸数据的时候，此刻通过 getImageArray(timestamp)，获得离这个RGB图像采样时间最靠近的那个IR图像。根据虹软的说明，应该获取 NV21的格式。  
~~~
byte[] irbuf = new byte[640 * 480 * 3 / 2];
long diff = usbVideoCamera.getImageArray(timestamp, 7, 640, 480, irbuf);
if (diff < 0 || diff > 200000)
  return;  
~~~
nv21的图像字节大小如上计算。返回 diff表示IR图像的采样时间和RGB时间差，单位微秒。-1表示出错了，可以放弃本次检测。  

### 视频编码尺寸和摄像头输出尺寸分离  
~~~
  public int video_encode_codec_width;
    public int video_encode_codec_height;
~~~  
这个表示视频编码给室内机的宽高，不需要与摄像头分辨率相同。这个情况是应该低性能的室内机而设置的。在某些场景下，我们可以以低分辨率编码，降低码流。  
### 服务器配置  
outdoor中许多参数需要由服务器来配置，以适应不同的项目需求。上述的就是一例。    

