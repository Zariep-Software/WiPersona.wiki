When using WiPersona in OBS Studio and OBS Filters are used, WiPersona will not detect those filters since are only on the OBS video output, however, there is a workaround:

1. In OBS, enable "Audio Monitoring" for the Microphone
2. With an audio routing software (`qpwgraph` on Linux->Pipewire, `VB-Audio` on Windows), route the OBS output to the browser (normally listed as "Chromium") input, depending on your preferences, you can also disconnect the OBS Monitor from the system output.

Example with `qpwgraph`:

![image](https://github.com/user-attachments/assets/dc78e5fb-40d5-4cb0-a573-8eb842172602)

