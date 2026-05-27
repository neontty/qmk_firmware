# GMMK Pro ANSI — Custom Keymap (gmmk_pro_ansi_1)

Keymap location: `keyboards/gmmk/pro/rev1/ansi/keymaps/gmmk_pro_ansi_1/`

## Changes from default

### Keymap (`keymap.c`)
- Layer 0: bottom-right key changed from `KC_END` to `KC_INS`
- Layer 1: media keys on F-row, RGB Matrix controls throughout, `QK_BOOT` on `\`, `NK_TOGG` on N, `KC_HOME`/`KC_END` on PgUp/PgDn side keys

### Debounce (`config.h` + `rules.mk`)
- `DEBOUNCE 12` — raised from default 5ms to 12ms to suppress switch chatter
- `DEBOUNCE_TYPE = sym_defer_pk` — waits for 12ms of signal stability before registering; more robust than the default `sym_defer_g` against long bounce events

### USB polling (`config.h`)
- `USB_POLLING_INTERVAL_MS 1` — explicit 1000Hz polling (matches firmware default but documented here)

## Build

```bash
qmk compile -kb gmmk/pro/rev1/ansi -km gmmk_pro_ansi_1
```

Flash the resulting `.hex` via QMK Toolbox. Enter bootloader with **FN + `\`**.
