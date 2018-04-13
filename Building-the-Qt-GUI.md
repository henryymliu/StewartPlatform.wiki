NB: These instructions are for Windows, but should be applicable to macOS and Linux as well.

1. Download Qt Creator from here: https://www.qt.io/download (requires a Qt account)
2. During installation, ensure that the latest version of Qt x64 is installed (currently 5.10.1).
3. If not done already, ensure that a) the Leap Motion service is installed and b) the Leap Motion SDK is extracted to a convenient folder.
4. Create a new user environment variable called `LEAP_SDK` that points to the LeapSDK folder.
5. Once Qt Creator is installed, open GUI.pro from the GUI folder in this repository. Ensure to configure the compiler (Visual Studio 2015/2017 recommended) as well.