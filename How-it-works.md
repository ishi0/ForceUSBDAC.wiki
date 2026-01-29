MTK-based Android head units treat USB audio as a secondary, app-requested output.
Even when a USB DAC (such as the Apple USB-C -> 3.5 mm adapter which is what I have been using) is correctly detected, the system audio policy never promotes USB to the primary output, so navigation sounds, UI sounds, and other system audio continue playing through the speaker.

This module works around that design limitation by aliasing USB audio as a wired headphone device.

**Key idea**

Android already knows how to:

* Automatically route all system audio to wired headphones

* Override the default speaker output when headphones are “plugged in”

Instead of fighting MTK’s USB audio policy, this module leverages that existing behavior.

**What the module does**

* Runs a Magisk service.sh script at boot

* Waits for Android and AudioService to fully initialize

* Monitors ALSA (/proc/asound/card*/id) for the presence of a USB audio device

* When a USB audio device is detected:

* Informs AudioService that wired headphones are connected

* Android automatically reroutes all audio streams (media, navigation, system sounds) away from the speaker

* When the USB audio device is removed:

* The wired-headphone state is cleared

* Audio routing returns to the speaker

This happens dynamically and requires no user interaction after installation.

**Why this works on MTK devices**

* The primary audio HAL is the only HAL allowed to become the system-wide output

* USB audio lives in a separate HAL and cannot be promoted to primary by policy alone

* Wired headphones are already fully integrated into the primary audio policy

* By presenting USB audio as a wired device, Android’s normal routing logic is reused instead of bypassed

No framework patches or AudioService modifications are required.