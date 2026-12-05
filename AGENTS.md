# N.E.R.D. 1 HP Touch – Development Rules

## General rules

- This is production firmware for marine watermakers.
- Preserve existing validated functionality.
- Make only changes explicitly requested by the user.
- Do not refactor unrelated code.
- Do not rename existing internal variables unnecessarily.
- Do not introduce new dependencies without approval.

## Development environment

- Preserve Arduino IDE 2.3.8.
- Preserve ESP32 Arduino Core 3.3.7.
- Do not upgrade LVGL or other libraries.
- Do not modify the display driver or board configuration.
- Preserve the 800 x 480 landscape layout.

## Communication

- Preserve Modbus RTU at 9600 baud, 8N1.
- Preserve sensor node ID 1.
- Preserve relay board ID 10.
- Preserve existing Modbus register mappings.
- Preserve rs485_begin_fresh() and the associated 20 ms delay.

## Persistent storage

- Preserve NVS namespace bgwm.
- Preserve existing NVS keys and stored data compatibility.
- Do not introduce FRAM or change the storage architecture.

## Machine operation

- This is the conventional high-pressure pump edition.
- Both FEED PUMP and H.P. PUMP are always installed.
- The two pumps have different hydraulic functions.
- Do not introduce Clark single-pump or dual-pump logic.
- Do not introduce PUMP2_ENABLED.
- Runtime counters depend on hppumpOn.
- Production counters depend on hppumpOn.
- Automatic production depends on hppumpOn.
- Feed pump operation alone must not count as production.
- Preserve existing automatic shutdown behaviour.
- Preserve existing flushing and alarm functionality.

## Safety

- Preserve all existing safety mechanisms.
- Do not change pressure limits or sensor calibration
  without explicit approval.
- Do not modify pump sequencing or interlocks
  without explicit approval.

## User interface

- Preserve the existing visual design.
- Keep interface text in English.
- Preserve FEED PUMP and H.P. PUMP button labels.
- Preserve the separate graphical assets for both pumps.

## Workflow

- Keep changes small and focused.
- Work on a separate development branch.
- Explain all modified files and functional changes.
- Report potential regressions and unverified assumptions.
- Never claim successful compilation or hardware testing
  unless actually performed.
- Hardware validation is performed on the user's Ubuntu
  workstation and physical ESP32-S3 controller.
