# CNFX Dev ESP32S3 1

Dev esp32s3 based main board for the cnfx series

## IC List

- ESP32-S3FH4R2 (Main MCU)
- LDL212 (MCU 3v3 LDO)
- SN65HVD230DR (CAN transceiver)
- WS2812B (RGB addressable led)
- TPS259472 (+5V input efuse)
- MLT-5020 (buzzer)

## Top preview

<img width="1095" height="854" alt="image" src="https://github.com/user-attachments/assets/8796b0a1-41a9-4a05-bac7-73d39ae0dc8a" />

## Preview 3d render

<img width="1304" height="867" alt="image" src="https://github.com/user-attachments/assets/8140622a-873e-4739-898e-3253af279e5f" />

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
