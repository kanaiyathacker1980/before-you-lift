<img src="icon.png" width="110" alt="">

# Before You Lift

See what each shelf in your room can take, before you pick up the box. A native Kotlin app for PICO spatial headsets.

![A bedroom where the bed and each shelf have a green or red label with a guideline weight](screenshot.png)

## Install

1. Download `before-you-lift.apk` from [Releases](../../releases/latest).
2. Start the PICO emulator (tested on 6.3.1).
3. Run `adb install before-you-lift.apk` and open **Before You Lift**.

## Try it

1. Allow hand tracking and room access, and wait a few seconds for the labels. In the bedroom scene there are four shelves on the right and a bed in front.
2. Leave the box at 12 kg. Tap the label on the bed, then the red shelf label that says 7 kg. The panel says "5 kg over the guideline".
3. Press **Start again**, tap the bed, then the lowest shelf. It says "Within the guideline".
4. Drag **Your box** to 6 kg and try the high shelf again.

The figures come from the HSE leaflet INDG143, Manual handling at work. They are a guideline, not a safe limit. The app is not connected with HSE, and it does not replace a proper assessment at work.

So far it has been tested in the emulator only, not on a headset.
