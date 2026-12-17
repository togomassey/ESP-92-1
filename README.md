# ESP92/1

![ESP-92-1](screenshot.png)

**44-algorithm effect for Akai MPC**

ESP92/1 is a stereo effect plugin for Akai MPC. It provides 44 algorithms across reverb, delay, EQ, dynamics, amp, pitch, modulation, and utility processing, inspired by the Ensoniq DP/4 and classic studio hardware.

## Features

- 44 effect algorithms in a single plugin
- Stereo effect processing (2 inputs / 2 outputs)
- Touchscreen interface with MAIN pages and a CONFIG tab
- Direct control from MPC knobs and Q-Links
- 101 factory presets organised by effect type

## Requirements

- **MPC:** MPC OS 3.10.1 or later, with *External Plugin Support* enabled
- **Format:** Stereo effect, 2 inputs / 2 outputs

## Using ESP92/1

The MPC interface provides **Page A**, **Page B**, and **Page C** under MAIN, plus a separate **CONFIG** tab.

- **PREV / NEXT** selects among the 44 algorithms. The display shows the current algorithm number (`01`–`44`) and algorithm name.
- Touch a parameter control or use a knob to select it. The data wheel edits the selected parameter, and Q-Links follow the current selection.
- Parameter values are shown as clear numeric or setting values depending on the control type.
- Switching algorithms resets the mapped controls to that algorithm’s default settings.

### CONFIG

- **Input Mode:** **Stereo** keeps left and right channels separate. **Sum L+R** feeds a mono sum to both channels.
- **ADC/DAC Emulation:** **On** enables the full classic converter-style character. **Off** keeps the same signal path with that colouring disabled. Changing this setting briefly resets the effect.
- **Bypass:** Passes the input directly to the output.
- At sample rates other than 44.1 kHz, the plugin passes audio through unprocessed as a safety fallback.

## Factory Presets

ESP92/1 includes 101 factory presets in the plugin’s `Presets/` folder, organised into **Reverb**, **Delay**, **EQ**, **Dynamics**, **Amp**, **Pitch**, **Modulation**, and **Misc** folders.

Selecting a factory preset loads the algorithm, its parameters, Mix, and default Input, Output, Input Mode, Bypass, and ADC/DAC Emulation settings. Presets saved on the MPC retain your current Input, Output, Mix, and CONFIG settings.

## Installation

See the `INSTALL.txt` file included in the distribution package for installation, update, and uninstall instructions.

## Licence

Freeware, provided AS IS, without warranty of any kind.

"MPC" and "Akai Professional" are trademarks of inMusic Brands, Inc. This plugin is not made or endorsed by inMusic Brands, Inc. All other trademarks belong to their respective owners.
