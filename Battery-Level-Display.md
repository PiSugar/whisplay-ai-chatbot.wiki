# Battery Level Display

The battery level indicator on the screen requires the **PiSugar Power Manager** to be installed. This applies to PiSugar 2 and PiSugar 3 hardware.

## Installation

Run the following commands on your Raspberry Pi:

```bash
wget https://cdn.pisugar.com/release/pisugar-power-manager.sh
bash pisugar-power-manager.sh -c release
```

After installation, the battery percentage and color indicator will automatically appear in the status bar of the Whisplay display.

## Color Coding

| Battery Level | Color |
|---|---|
| > 30 % | Green `#34d351` |
| 11 – 30 % | Orange `#ff7700` |
| ≤ 10 % | Red `#ff0000` |

## More Information

- [PiSugar Power Manager repository](https://github.com/PiSugar/pisugar-power-manager-rs)
- [PiSugar official website](https://www.pisugar.com)
