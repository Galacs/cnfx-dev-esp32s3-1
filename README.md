# CNFX Dev ESP32S3 1

*2026-04-12 - 2026-04-13*

Dev esp32s3 based main board for the cnfx series

## IC List

- ESP32-S3FH4R2 (Main MCU)
- LDL212 (MCU 3v3 LDO)
- SN65HVD230DR (CAN transceiver)
- WS2812B (RGB addressable led)
- TPS259472 (+5V input efuse)
- MLT-5020 (buzzer)

## Related repositories

- [Valrobotik/cnfx-can](https://github.com/Valrobotik/cnfx-can) (shared CNFX CAN library)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)

## Pin definitions

```c
#define RGB_PIN 18
#define BUZZER_PIN 17
#define ILM_PIN 8

#define SW_A_PIN 2
#define BTN_A_PIN 9
#define BTN_B_PIN 10
#define BTN_C_PIN 21
#define EMS_PIN 16

#define CAN_TX_PIN 12
#define CAN_RX_PIN 11
#define CAN_STATUS_PIN 37

#define SEL_0_PIN 7
#define SEL_1_PIN 6
#define SEL_2_PIN 5
```
