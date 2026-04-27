I will not be helping with these, they could break or be removed at any point.

Always refer to the [Official CSP Wiki](https://github.com/ac-custom-shaders-patch/acc-extension-config/wiki/Misc-%E2%80%93-Server-extra-options) for all other config options.

# Server Scripts

```ini
[SCRIPT_...]
SCRIPT=""   ; Public URL goes here
CHECKSUM=""  ; sha256 hash of script as a string
CHECKSUM_ALT=""  ; Alternate sha256 hash of script as a string
REQUIRED=0   ; Load required to join server, CSP closes game if script can't be loaded ; 0 or 1
REFRESH_PERIOD=0  ; Periodic refresh of script in seconds ; 0 or more
```

# Misc

```ini
[ANTICHEAT_SCAN]
SIGNATURE=   ; No idea what goes here, probably a sha256 of something
```

# Experimental Extended Physics

These may be removed at any point in the CSP update cycle. Introduction build numbers are next to each option

```ini
[SHADOWS_PREVIEW] ;Introduced in 1.80preview108
ENABLED=0  ; Enable feature ; 0 or 1
TEMPERATURE_MULT=1 ; Temperature change multiplier ; 1 or more
SURFACE_Y=1  ; I have no idea
```

```ini
[EXTRA_RULES]
SLIPSTREAM_MULT=1 ; Change strength of slipstream, same effect as the singleplayer option
SLIPSTREAM_GAIN_MULT=1 ; Change the the slipstream curve
```

# Mumble Voice Chat

Integrated into CSP since 1.80preview218 aka build 2363
Allows the use of the in-game Voice Chat app to connect to the server's specific Mumble channel. Requires the joining player to use at least the version of CSP above.
I do not recommend using at the same time as the first implementation, however they will still work at the same time.

```ini
[MUMBLE_INTEGRATION]
HOST = ''    ; IP or URL address of the Mumble server
PORT = 64738    ; Port of the Mumble server, default 64738
PASSWORD = ''   ; Password of the Mumble server
CHANNEL = 'Root'  ; Default channel to join on the Mumble server
POSITIONAL_AUDIO = true  ; Move the audio with the position of the other drivers, true or false
POSITIONAL_MAX_DISTANCE = 50 ; Distance where you can no longer hear other drivers
```

To use the in-game app:

1. Make sure the joining players are using the required CSP version listed above
2. Enable the GUI module
3. Enable the app

<img width="906" height="108" alt="telegram-cloud-photo-size-4-6015928767471530056-y" src="https://github.com/user-attachments/assets/d9695e83-3a5b-499e-8ff2-ffe32cd9ef86" />

4. The app will automatically open and connect to the Mumble server.
5. The App can be opened from the taskbar in-game:

<img width="307" height="186" alt="telegram-cloud-photo-size-4-6018140486650409007-m" src="https://github.com/user-attachments/assets/ac32f174-0186-4256-8670-9c722280328c" />


6. The app will then look like this, showing other available channels if configured. Settings can be accessed by the gear-cog on the app.

<img width="767" height="482" alt="telegram-cloud-photo-size-4-6016136905881661652-x" src="https://github.com/user-attachments/assets/878f3e18-6ecf-4395-8aa6-ccbd1a0f014f" />