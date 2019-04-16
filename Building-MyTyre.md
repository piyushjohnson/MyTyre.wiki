## Step 1: Clone Repository

Execute the following on your preferred shell to get all project files locally

```bash
git clone --recursive https://github.com/piyushjohnson/MyTyre.git
```

## Step 2: Setup Android SDK

In order to successfully build application on your system, consider following software's pre-installed 

1. Android Studio
2. Android SDK 
3. Android Emulator

For more detailed info about this refer to [this](https://github.com/piyushjohnson/MyTyre#pre-requisites) section

## Step 3: Setup build system

The original project is built with gradle build system

### Building with Android Studio

* In Android Studio, go to File → Import Project…
* Select the root directory of the MyTyre's repository and click "OK".
* Select "import project from external model"
* Select "gradle" in the list below "import project from external model" and click "Next"
* Select "Use default gradle wrapper". You can also configure Android Studio to use the version of gradle that is installed on your system, but you have to make sure that it is compatible with the project's setup. See Building on the command-line with gradle for a detailed description of the wrapper script.
* Click "Finish".

### Building with Gradle

* You can either use the version of gradle that is installed on your system or the wrapper script gradlew in the project's repository. It is recommended to use the wrapper script because it will always use a version of gradle that is compatible with the project setup and it will update itself automatically if necessary.
* If you use the version of gradle that is installed on your system, make sure to use the latest version of gradle.
8 You may need to set ANDROID_HOME to point to your Android SDK before running Gradle

* The wrapper script can be found in the project's root folder. On Windows, you should use gradlew.bat, on all other operating system you should gradlew. You can execute the usual gradle commands by replacing the gradle command with ./gradlew. For example

```bash
gradle assembleDebug
```

becomes

```bash
./gradlew assembleDebug
```

* Gradle will download the project's dependencies automatically when building the project.

### Installing on emulator or physical device

Before packaging .apk file do consider to have installed a emulator or device with minimum API level 21(LOLLIPOP)

#### Building & Installing debug APK

```bash 
gradle assembleDebug
```

> Make sure to connect your device with system

```bash
gradle installDebug
```

### Building & Installing release APK

**Adding Soon**

