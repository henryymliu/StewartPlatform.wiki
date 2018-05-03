**THIS ONLY WORKS FOR WINDOWS AND MACOS x64**

In the `python` folder, there is a `LeapMotionControl.py` script that can be run to control the platform via Leap Motion only.

1. Ensure Python 2.7 is installed on the system (for macOS, use the version downloaded from python.org, not builtin nor Homebrew versions).
2. Install numpy and pyserial: `pip install numpy pyserial`
3. Ensure platform and Leap Motion controller is plugged in/powered, and run `python LeapMotionControl.py`