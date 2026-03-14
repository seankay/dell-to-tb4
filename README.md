# dell-to-tb4

Tiny Bash helper that switches a Dell monitor to its TB4/USB-C input with `ddcutil`.

## What It Does

The script runs this command:

```bash
ddcutil setvcp 60 0x19
```

- `60` is the VCP code for input source.
- `0x19` is the input value used by this setup for TB4/USB-C.

## Requirements

- `ddcutil` installed
- A monitor with DDC/CI enabled
- Permission to access monitor controls (`/dev/i2c-*` on Linux)

## Usage

```bash
chmod +x ./dell-to-tb4
./dell-to-tb4
```

## Verify

```bash
ddcutil getvcp 60
```

After running the script, the current input value should be `0x19`.

## Troubleshooting

- If you get permission errors, run with `sudo` or configure your user for `i2c` access.
- If your monitor uses a different input value, inspect capabilities and update the script:

```bash
ddcutil capabilities
```

Look for `vcp(60)` values in the output.
