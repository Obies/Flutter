# splash_screens

This is a simple project that shows how to implement a splash screen before navigating to the
home screen

## Getting Started

**As preference, we created a separate ".yaml" file for the splash screen settings**

### Step 1:
    - In your existing/new flutter project, add the flutter_native_splash package

### Step 2:
    - In your root project directory, add a new file named native_splash.yaml

### Step 3:
    - In native_splash.yaml add the following code without ``:
  - `flutter_native_splash:
  android: true
  ios: true
  web: true

  background_image: "assets/logos/splash_image.jpg"
  #image: "assets/logos/splash_image_resize.jpg"

  android_12:
    image: "assets/logos/splash_image.jpg" `

### Step 4:
    - Run the command: dart run flutter_native_splash:create --path=path/to/your/file.yaml

### Step 5:
  **Note this code is for running the splash screen on initialization**
  - Navigate to your main.dart file and add the following code to these functions:
  `void main() {
  WidgetsBinding widgetsBinding = WidgetsFlutterBinding.ensureInitialized();
  FlutterNativeSplash.preserve(widgetsBinding: widgetsBinding);
  runApp(const MyApp());
}`

   - `class _MyAppState extends State<MyApp> {
  @override
  void initState() {
    super.initState();
    initialization();
  }

  void initialization() async {
    print('pausing...');
    await Future.delayed(const Duration(seconds: 2));
    print('unpausing');
    FlutterNativeSplash.remove();
  }`

  ### Additional Resources when facing errors:
    - [title](https://pub.dev/packages/flutter_native_splash)
    - [title](https://www.youtube.com/watch?v=U1BErwaE3zo)
  
  **NOTE** - When using the Chrome emulator ensure you have flutter native splash enabled to true for the "web" option


