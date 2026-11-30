# NEXUS HOST — Android Local Beta

Premium local Python bot manager for Android. Developer: **@ittizar**.

## What this beta includes
- Compose-based dark premium dashboard.
- Import `.py` files using Android's file picker.
- Embedded Python 3.11 runtime through Chaquopy.
- Launch scripts in a foreground service.
- Bot list and basic start/stop request UI.
- GitHub Actions debug APK build.

## Build
Push the project to GitHub, then open **Actions → NEXUS HOST APK Build**. The workflow locates `settings.gradle.kts` in the checked-out repository and builds that project directly.
Download the `NEXUS-HOST-APK` artifact after a successful run.

## Important limitations — read before using
- This is a local beta, not a cloud hosting service.
- Android may stop background work due to battery management, OEM task killers, force-stop, reboot, or OS restrictions. It cannot guarantee 24/7 uptime.
- Arbitrary Python code cannot be safely force-killed inside the shared interpreter. Stop is cooperative: a bot script must periodically check `nexus_should_stop(__file__)` and exit cleanly. A stop request is retained even if it arrives while the worker is starting.
- Python `print()` output is available in Android Logcat under Python stdout / stderr and NEXUS_HOST tags; this beta does not yet stream full stdout into the in-app console.
- Chaquopy supports many pure-Python packages, but not every pip package or native extension. Add required packages to the `pip` block in `app/build.gradle.kts` and rebuild. Runtime pip installation of arbitrary requirements is not included.
- Do not import or run untrusted `.py` files. Scripts execute with the app's permissions and can access its private files and network permission.
- The project source is provided; an APK has not been built or device-tested in this environment.

## Suggested graceful-stop pattern
```python
import time
from bot_executor import nexus_should_stop

while not nexus_should_stop(__file__):
    # Do your bot work here
    time.sleep(1)
```

## Compatibility
- minSdk 24 (Android 7.0+)
- Target SDK 35
- Python 3.11
- Chaquopy 17.2.0
