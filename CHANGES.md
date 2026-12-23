# Design Review 12/22/2026

| Problem / feature change | Solution / fix / implementation | Status |
|---|---|---|
| **GNSS MAX-M10N-10B (U1001):** 1 in stock at JLCPCB, no listing page. | The MAX-M10S-00B (C4153167, 1,457 in stock) has the same footprint, but it has ROM firmware and a single SAW filter. Waiting on a decision: swap to the M10S, or buy the single M10N and pre-order the rest. | **Open** |
| **Crystal load caps (C401, C402) were 10 µF (review C1):** Y401 needs a 10 pF load, so the 25 MHz oscillator wouldn't start and USB wouldn't work. | Now Murata GRM1555C1H120JA01D, 12 pF C0G 0402 (C76948). The value is 2 × (10 pF − about 3–5 pF stray). | Closed |
| **LoRa SPI data lines swapped (review M1):** PE5 is `SPI4_MISO` and PE6 is `SPI4_MOSI` per the STM32F413 datasheet, but they were wired to `LORA_MOSI` and `LORA_MISO`. | Swapped the two stub labels at the MCU. | Closed |
| **I²C lines swapped (review M2):** PC6 is `I2CFMP1_SCL` and PC7 is `I2CFMP1_SDA`, but they were wired as SDA and SCL. | Swapped the two stub labels at the MCU. | Closed |
| **Pyro continuity only worked while armed:** | R329 (330 kΩ) bypasses the arm FET from `VBAT` to `VBAT_ARMED`, about 10 µA per e-match. Disarmed readings are 0 V open and about 0.1 V with all four channels connected, and the armed LED stays off. Set the continuity threshold to about 30 mV and the armed-state threshold to about 1.1 V. | Closed |
| **No pyro overcurrent protection (review M5):** a short on `VBAT_ARMED` could draw about 25 A. | F301, a 3 A hold, 5 A trip resettable PTC (Littelfuse 1812L300MR, C127824), in series with `VBAT_ARMED`. It's self-resetting and protects the pyro path only, not the battery input. | Closed |
| **ADXL375 VS pin (review M4):** a 100 Ω resistor dropped VS about 14 mV below VDD I/O, and no capacitor sat on VS. | Deleted R501 and wired VS to 3V3, so C505 and C506 now sit at the supply pins. | Closed |
| **Sensor interrupts unconnected:** | Wired `IMU_LSM6DSV_INT1/2`, `IMU_BMI088_INT1/3`, `IMU_ADXL375_INT1/2` and `MAG_INT` to MCU pins PE0, PD7, PD5, PD6, PE15, PD8 and PE1. BMI088 INT2 and INT4 are left unconnected because the MCU is out of free pins. | Closed |
| **GNSS antenna short had no MCU readout:** | `GNSS_ANT_SHORT_N` now goes to PB1 as well as the module's EXTINT (global label). The module's antenna supervisor still has to be configured in firmware, and PB1 needs its internal pull-up on. | Closed |
| **No netclasses (review M7):** | Added PowerHigh (1.0 mm), Power (0.5 mm), USB (0.25 mm, gap 0.15 mm) and RF50 (0.35 mm) classes. The impedance values assume a 0.21 mm dielectric (JLC04161H-7628), so confirm them in JLCPCB's impedance calculator. | Closed |
| **Wrong and duplicate LCSC fields (review M6):** an old `LCSC Part` field carried wrong numbers (C318577 on the capacitors, C5188434 on J301–J304). | Removed it from every part and library. `LCSC Part #` is now the only field, matching Pelican's BOM. | Closed |
| **Pyro arming:** the arm FET was a source follower off the 3V3 rail, so `VCC_ARMED` would only reach about 3.3 V minus a threshold, and the gate-level shifter was tabled. | Pyros now run from battery through `VBAT_ARMED`, with active-high arming (`PYRO_ARM`). The gate levels were reviewed and accepted. The pyro diodes and the continuity LEDs moved to the pyro sheet. | Closed |
| **LoRa supply bug:** the module's VCC was on a separate net, so U1301, C1301 and C1302 weren't on 3V3. | Rewired them onto `VCC_3V3` and removed the local VCC labels. C1301 and C1302 are now GRM155 10 µF and 100 nF. | Closed |
| **Buck-boost feedback and pins (review #2, #3):** the divider gave about 2 V instead of 3.3 V, and VINA and VOUT pins were floating. | Reworked in an earlier session. | Closed |
| **R209 (OLIM) was 75K1:** a non-standard value. | The MP2632 datasheet gives I = 1500 / (R_OLIM × R_S1), and 75k sets 2.0 A. It's now 75K, Yageo RC0402FR-0775KL (C137935). | Closed |
| **Charger sense and inductor (R201, L201):** charge current and inductor were wrong for a 2 A charge. | R201 is a 10 mΩ resistor, now Vishay WFCP0402R0100FE66 (C4088849, replacing the unlisted Yageo part). L201 is FHD4020S-2R2MT 2.2 µH. | Closed |
| **BMI088 chip selects swapped (review #7):** | Swapped the CS labels so CSB1 goes to the accelerometer and CSB2 to the gyro. | Closed |
| **IMU U501 VDDIO:** pin 5 was disconnected after a manual edit. | Reconnected with a wire and junction. | Closed |
| **USB ESD (review #8):** none on D+/D−/VBUS. | Added the USBLC6-2SC6 and separate stitching ground. | Closed |
| **Arm jumper (VB):** a jumper was in the pyro supply path. | Removed it. The pyro screw terminals now take `VBAT_ARMED` from a power symbol, and 4.2 V is accepted. | Closed |
| **Buck-boost TPS630242YFFR (U202):** not stocked as the YFFR reel. | Now TPS630252YFFR (C2070606, 451 in stock). It's a fixed 3.3 V, 2 A part in the same 20-ball package with the same pinout. Check the output capacitors against TI's 2 × 22 µF example. | Closed |
| **Out-of-stock MP2632GR-P (U201):** 0 stock. | Now MP2632GR-Z (C5800308), the reel version, minimum order 3. | Closed |
| **Out-of-stock STM32F413VGT6 (U401):** 0 stock. | Now STM32F413VGT6TR (C2055798), the same chip in reel packaging. | Closed |
| **Out-of-stock 25 MHz crystal (Y401):** 0 stock. | Now YXC X322525MMB4SI (C70582, 98,547 in stock), same 10 pF load and 3225 package, 50 Ω ESR. | Closed |
| **1 nF cap C903 not listed at JLCPCB:** | Now Yageo CC0603JRNPO0BN102 (C113793), 100 V C0G, in stock. | Closed |
| **Battery connector Q201:** the XT30PW-M had 0 stock. | Now XT30PW-M30.G.Y (C431092, about 80,000 in stock), kept on the existing XT30PW footprint. Check the M30 variant's pin length before ordering. Q201 still uses the XT60 library symbol. | Closed |
| **Pyro terminals:** J301–J304 were 5 mm pitch parts or a mismatched footprint. | Now KF128-2.54-2P (C474920), 2.54 mm pitch, with its own footprint and STEP model. | Closed |
| **Reserved LSM6DSV320XTR (U501):** 1 in stock at JLCPCB. | You have 2 reserved, so no change. | Closed |
| **Part inconsistencies:** many different resistor, LED and capacitor symbols, and many missing MPNs. | One symbol per exact MPN. Every part has an MPN, manufacturer, LCSC number and datasheet link. Passive values and parts are consistent across the 10 sheets. R1001 is now a zigzag resistor symbol with the standard 1206 footprint. | Closed |
| **Footprints and 3D models:** missing 3D models. | Every part has a model. Real STEPs: BMI088, LSM6DSV, ADXL375, MS5611, LIS3MDL, buzzer, headers, XT30, U.FL, the MAX-M10N and the KF128. Placeholder boxes remain on U201, U202, J201 and the two flash chips. | Closed |
| **USB-only power with no battery (review #4):** | The board needs a battery to run, as designed. | Waived |
| **433 MHz LoRa module vs the page's 900 MHz (review #5):** | Waived. | Waived |
| **256 MB of flash vs the page's 1 GB (review #6):** | Waived. | Waived |
| **VBUS goes directly to PA9 (review M3):** the pin's absolute maximum is VDD + 4 V, so 5 V from USB exceeds it when the board is off and USB is plugged in for charging. Normal operation is within the 5.5 V tolerance. | Accepted as designed. | Waived |
