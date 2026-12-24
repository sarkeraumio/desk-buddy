# Desk Buddy A0 — engineering hold • 2026-12-16

**Not frozen.** KiCad 10.0.8 native, not 8. 44 by 35 by 1.6 mm FR4, two layers; north antenna overhang; east USB; south display harness; west touch. Four 2.2 mm M2 bores. Protected Adafruit 1578 500 mAh; PH pin 1 positive, verify before mating. J3: 1 GND, 2 +3V3, 3 SCL, 4 SDA. SH1106 128x64, 0x3C assumed. No optional loads.

GPIO 0 ADC1_CH0; 1 /CHG; 2 strap; 3 touch high; 4 SDA; 5 SCL; 6 PWM pad; 7 pixel pad; 8 strap; 9 boot; 10 free; 18 D-; 19 D+; 20 RX; 21 TX. Pull 2/8/9 high. EN 10k/1u. VBAT 1M/1M 100n. USB-C + USBLC6 → BQ24074 USB500 3.6k ISET → AP2112K 3.3 V → ESP32-C3-MINI-1-N4.

## Board register • A0 / budget USD, not supplier quotations
Ref | Value | Footprint | Maker | MPN | LCSC candidate (recheck) | USD | Height budget mm
---|---|---|---|---|---|---|---
J1 | USB4105-GF-A | Buddy:USB4105_A0 | GCT | USB4105-GF-A | C3020560 | 0.65 | 3.4
D1 | USBLC6-2SC6 | Package_TO_SOT_SMD:SOT-23-6 | ST | USBLC6-2SC6 | C7519 | 0.2 | 1.45
U1 | ESP32-C3-MINI-1-N4 | Buddy:C3_MINI | Espressif | ESP32-C3-MINI-1-N4 | C2838502 | 2.9 | 2.6
U2 | BQ24074RGTR | Package_DFN_QFN:VQFN-16-1EP_3x3mm_P0.5mm_EP1.68x1.68mm | TI | BQ24074RGTR | C54313 | 2.1 | 1
U3 | AP2112K-3.3 | Package_TO_SOT_SMD:SOT-23-5 | Diodes Inc. | AP2112K-3.3TRG1 | C51118 | 0.14 | 1.45
U4 | TTP223-BA6 | Package_TO_SOT_SMD:SOT-23-6 | Tontek | TTP223-BA6 | C2757936 | 0.13 | 1.45
J2 | PH-2 | Connector_JST:JST_PH_B2B-PH-K_1x02_P2.00mm_Vertical | JST | B2B-PH-K-S(LF)(SN) | C131337 | 0.22 | 6
J3 | PH-4 | Connector_JST:JST_PH_B4B-PH-K_1x04_P2.00mm_Vertical | JST | B4B-PH-K-S(LF)(SN) | C131334 | 0.22 | 6
SW1 | RESET | Button_Switch_SMD:SW_Push_1P1T_NO_CK_KMR2 | C&K | KMR221GLFS | C72443 | 0.32 | 2
SW2 | BOOT | Button_Switch_SMD:SW_Push_1P1T_NO_CK_KMR2 | C&K | KMR221GLFS | C72443 | 0.32 | 2
R1 | 5k1 | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF5101T5E | C23186 | 0.004 | 0.55
R2 | 5k1 | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF5101T5E | C23186 | 0.004 | 0.55
R3 | 3k6 | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF3601T5E | C22980 | 0.004 | 0.55
R4 | 3k6 | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF3601T5E | C22980 | 0.004 | 0.55
R5 | 10k | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF1002T5E | C25804 | 0.004 | 0.55
R6 | 10k | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF1002T5E | C25804 | 0.004 | 0.55
R7 | 10k | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF1002T5E | C25804 | 0.004 | 0.55
R8 | 10k | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF1002T5E | C25804 | 0.004 | 0.55
R9 | 10k | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF1002T5E | C25804 | 0.004 | 0.55
R10 | 10k | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF1002T5E | C25804 | 0.004 | 0.55
R11 | 4k7 | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF4701T5E | C23162 | 0.004 | 0.55
R12 | 4k7 | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF4701T5E | C23162 | 0.004 | 0.55
R13 | 1M | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF1004T5E | C22935 | 0.004 | 0.55
R14 | 1M | Resistor_SMD:R_0603_1608Metric | Uniroyal | 0603WAF1004T5E | C22935 | 0.004 | 0.55
C1 | 10u | Capacitor_SMD:C_0805_2012Metric | Samsung | CL21A106KAYNNNE | C15850 | 0.095 | 1.45
C2 | 22u | Capacitor_SMD:C_1206_3216Metric | Samsung | CL31A226KAHNNNE | C12891 | 0.095 | 1.8
C3 | 22u | Capacitor_SMD:C_1206_3216Metric | Samsung | CL31A226KAHNNNE | C12891 | 0.095 | 1.8
C4 | 1u | Capacitor_SMD:C_0603_1608Metric | Samsung | CL10A105KB8NNNC | C15849 | 0.012 | 0.9
C5 | 1u | Capacitor_SMD:C_0603_1608Metric | Samsung | CL10A105KB8NNNC | C15849 | 0.012 | 0.9
C6 | 100n | Capacitor_SMD:C_0603_1608Metric | Samsung | CL10B104KB8NNNC | C14663 | 0.012 | 0.9
C7 | 22u | Capacitor_SMD:C_1206_3216Metric | Samsung | CL31A226KAHNNNE | C12891 | 0.095 | 1.8
C8 | 1u | Capacitor_SMD:C_0603_1608Metric | Samsung | CL10A105KB8NNNC | C15849 | 0.012 | 0.9
C9 | 100n | Capacitor_SMD:C_0603_1608Metric | Samsung | CL10B104KB8NNNC | C14663 | 0.012 | 0.9
C10 | 100n | Capacitor_SMD:C_0603_1608Metric | Samsung | CL10B104KB8NNNC | C14663 | 0.012 | 0.9
C11 | 22u | Capacitor_SMD:C_1206_3216Metric | Samsung | CL31A226KAHNNNE | C12891 | 0.095 | 1.8
TP1 | +3V3 | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP2 | VBAT | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP3 | VBUS | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP4 | GND | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP5 | TX0 | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP6 | RX0 | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP7 | SDA | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP8 | SCL | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP9 | EN | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP10 | PWM | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
TP11 | PIX | TestPoint:TestPoint_Pad_D1.0mm |  |  |  | 0 | 0
E1 | TOUCH 9mm | Buddy:Touch_9 |  |  |  | 0 | 0
H1 | M2 | MountingHole:MountingHole_2.2mm_M2 |  |  |  | 0 | 0
H2 | M2 | MountingHole:MountingHole_2.2mm_M2 |  |  |  | 0 | 0
H3 | M2 | MountingHole:MountingHole_2.2mm_M2 |  |  |  | 0 | 0
H4 | M2 | MountingHole:MountingHole_2.2mm_M2 |  |  |  | 0 | 0

## Component origins — top view, mm from NW; positive X east, Y south; CCW degrees

Ref | X | Y | Rotation
---|---|---|---
H1 | 2.8 | 2.8 | 0
H2 | 41.2 | 2.6 | 0
H3 | 41.2 | 32.2 | 0
H4 | 2.8 | 32.2 | 0
U1 | 20 | 5.6 | 0
J1 | 40.325 | 11 | 90
D1 | 32.5 | 9.5 | 0
R1 | 34.05 | 14 | 0
R2 | 33.6 | 6 | 0
TP3 | 40 | 18.5 | 0
TP5 | 28 | 2 | 0
TP6 | 28 | 4.3 | 0
TP10 | 22 | 13 | 0
TP11 | 24.1 | 13 | 0
R8 | 28.5 | 11.7 | 0
R10 | 24.9 | 16 | -90
SW2 | 29.3 | 15 | 0
R9 | 11.6 | 5.7 | 180
C6 | 11.6 | 3.9 | 180
C7 | 10.8 | 1.65 | 180
R7 | 11.6 | 7.5 | 0
C8 | 11.6 | 9.3 | 0
SW1 | 5.8 | 9 | 0
TP9 | 8.6 | 6.2 | 0
U4 | 9.4 | 13.5 | 180
C9 | 6.1 | 13.5 | -90
E1 | 5.7 | 21 | 0
C10 | 14 | 13 | 180
R14 | 14 | 14.7 | 180
R13 | 14 | 16.4 | 0
R6 | 18 | 14 | 90
TP7 | 19.6 | 16.2 | 0
TP8 | 21.9 | 16.2 | 0
J3 | 14 | 31 | 0
R11 | 18 | 26 | 90
R12 | 20 | 26 | 90
U2 | 31.5 | 21 | 0
C1 | 34.6 | 18.1 | 180
R4 | 28.2 | 18.45 | 180
C2 | 28.9 | 24.8 | 0
R5 | 27.6 | 20.1 | 180
C3 | 35.2 | 22.1 | -90
R3 | 37.6 | 21 | -90
J2 | 32 | 31 | 0
TP2 | 29 | 27 | 0
U3 | 22 | 21 | 180
C4 | 25.2 | 23.9 | 90
C5 | 21.6 | 23.7 | 0
C11 | 18.6 | 20 | -90
TP1 | 15.7 | 19 | 0
TP4 | 13.6 | 19 | 0

U2 3D: proxy WQFN-16, 3 × 3 mm, EP 1.68; not a TI mechanical guarantee. PCB land remains VQFN. Affects PCB and STEP.

## Architecture and orientation

```text
J1 5 V ──┬─ U2 BQ24074 (reverse blocking and dynamic load sharing) ── SYS ── U3 3V3
         │            ↕ BAT                               │                  │
         │        J2 protected 1S                         └ EN1 high         ├─ U1 C3
         │            └─ R13:R14, C10 ────────────────────────────── ADC ────┤
         └─ D1 clamp rail        U2 /CHG ────────────────────────── GPIO1 ───┤
J1 USB 2.0 ── D1 USBLC6 ─────────────────────────────── GPIO18/19 native ────┤
E1 masked pad ─ U4 touch Q ───────────────────────────────────── GPIO3 ─────┤
J3 OLED ───────────────────────────────────────────── SDA4/SCL5 ─────────────┤
Optional external drivers only: buzzer PWM6 / pixel data7 ───────── TP10/11 ┘
```

Top view, not to scale; all dimensions mm. KiCad origin of this sketch is (100,75) on the page. X east, Y south. Origin positions in register above are footprint origins, not necessarily body centres.

```text
                   antenna X=13.4..26.6, Y=-5.4..0
                  ┌───────────────┐
  (0,0) ┌─────────┴───────────────┴────────────┐ (44,0)
        │ ○ H1         U1                  H2 ○│
        │ RESET                           J1   ╞══→ cable +X, Y=11
        │                BOOT                  │
 35 mm  │  E1 Ø9            U3       U2         │
        │ (5.7,21)                             │
        │                                      │
        │ ○ H3       J3           J2       H4 ○│
 (0,35) └──────────────────────────────────────┘ (44,35)
        ←────────────── 44 mm ─────────────────→
```

- Four Ø2.2 NPTH: H1 (2.8,2.8), H2 (41.2,2.6), H3 (41.2,32.2), H4 (2.8,32.2). **H2 is offset** for USB courtyard. Nylon M2 near radio. Do not mirror the pattern.
- ESP antenna overhang eliminates copper beneath; no battery, screw, harness, metal coating or display ground in that volume. No physical enclosure clearance is certified. Overall PCB + antenna depth is 40.4 mm. At 45 mm outside, two 1.8 walls leave only 1 mm total depth slack. Review RF detuning in enclosure.
- J1 right-facing, face nominally at X=44, mouth centre Y=11. Verify Z centre and plug shoulder on GCT drawing and actual cable before case release. J2 and J3 vertical; pin 1 origins in table, remaining pins step +2 mm in X. Front tallest budget 6 mm unmated J2/J3; allow ≥15 mm for mated connectors and wire bend as a planning assumption. Bottom: no bodies; reserve 2.5 mm for trimmed leads and solder. All heights are clearance budgets, not toleranced supplier dimensions. E1 is on the **component side**: needs a local nonmetal wall projection close to pad; allow 1.0–1.5 mm PLA over sensor, no intervening air gap if possible. Do not bury it behind the battery.
- External item BAT1: [Adafruit 1578](https://www.adafruit.com/product/1578), [DigiKey listing](https://www.digikey.com/en/products/detail/adafruit-industries-llc/1578/5054539), reported 1528-1841-ND, 500 mAh, protected, approximately 36 × 29 × 4.75 mm. Not a PCB placement. Require lot drawing, wiring, allowable current, temperature range and swelling allowance. Do not infer polarity from wire colour.
- External display: require self-resetting SH1106 I²C four-wire 3.3 V module. No released SKU or harness. Waveshare 10444 is not a drop-in four-wire part; extra strapping/reset and fit unresolved. No raw glass or 2.42-inch panel support. Verify on-module pull-ups; remove R11/R12 if duplicative and update BOM/DNP before release. No unverified display purchase is included.

## Electrical decisions

- ESP pins: 3=3V3, 8=EN; pads 12/13/5/6/18/19/20/21/22/23/16 correspond respectively to GPIO0–10; pads 26/27/30/31 are GPIO18/19/20/21. GPIO10 has no trace. GPIO2/8/9 have 10k pull-ups. Normal 1/1/1 and download 1/1/0; keep stable ≥3 ms after reset release. GPIO3 wake active high, verify wake modes on silicon. TTP223 AHLB and TOG grounded for direct positive output. No Cs initially for maximum sensitivity; tune on case, not from wall thickness alone.
- U2 EN1=SYS, EN2=CE=GND for fixed USB500 mode. ILIM populated because it must not float. Leave TMR and ITERM open for default timers and nominal 10% termination. TS uses R5 10k per TI: **no pack temperature sensing**; protected cell PCM is not a temperature monitor. Require thermal validation and pack NTC or an independently qualified temperature interlock before product release. Use a 5 V source explicitly rated to supply ≥500 mA. Fixed USB500 is not dynamic USB negotiation; check pre-enumeration and suspend current limits before PC use. Independent 5k1 CC sinks; no PD. No separate fuse; charger reverse blocking is not cable overcurrent protection.
- Charge estimate \(I=890/3600=0.247\,A\) or 0.49 C, roughly 219–274 mA including TI factor and 1% resistor spread. At 5 V and 3.3 V cell the charging component alone can dissipate \((5-3.3)0.247=0.42\,W\). Add path losses. 500 mA input cannot sustain full charging plus 400 mA system; dynamic load sharing reduces charge first. CHG_N low indicates charging, high is not proof of full battery.
- LDO 600 mA, nominal 55 µA Iq; 400 mA peak design load. At 4.4 V SYS expect \((4.4-3.3)0.4=0.44\,W\) during peaks. Screening only: at assumed 180 K/W and 40 °C ambient, continuous 0.44 W would imply about 119 °C junction; no thermal signoff. With 250 mV assumed dropout, 100 mV path/sag and 23 mV copper drop, full regulation needs about 3.67 V under burst. At 3.3 V battery expect brownout risk **before** software shutdown. Test loaded cutoff; consider buck-boost if reserve is insufficient. C6 100 nF and C7 22 µF nominal by U1 plus C11 22 µF by U3; check DC bias derating and scope ripple. No IC transient model available.
- Divider \(V_{ADC}=V_{BAT}/2\), 2.1 µA at 4.2 V. Use calibrated ADC1_CH0, highest attenuation (12 dB on current IDF), sample after settling; 1% independent resistors can introduce ~1% gain error before ADC error. \(\tau=(1\,MΩ\parallel1\,MΩ)100\,nF=50\,ms\). EN nominal 10 ms. KiCad ngspice ideal step at 300 ms: ADC 2.095 V at 4.2 V input, EN 3.300 V. Verify ADC leakage physically.

### Battery budget — estimates only, mutually exclusive states

State | Pack mA | Assumption
---|---:|---
Wi-Fi and OLED | 135 | 12 seconds per 900, bursts to 400 mA
OLED on and radio off | 36 | 120 additional seconds per 900, including dim time
Light sleep | 1.5 | 768 seconds, OLED display-off, Wi-Fi stopped
Deep sleep | 0.15 | alternative, not counted; includes optimistic OLED standby

With 70% usable capacity, \(I_{avg}=(135·12+36·120+1.5·768)/900=7.88\,mA\); \(t=350/7.88≈44.4\,h\). 24 h requires ≤14.6 mA. Continuous display would last under 10 h at 36 mA. This closes on paper only, dependent on actual panel leakage, reconnect time, loaded voltage and usage.

## Layout and fabrication review

- KiCad 10.0.8, 2 layers, 1.6 mm FR4, 1 oz assumed. Suggested green mask, white silk, ENIG. Bottom and top GND zones with a deliberate touch cutout. No solid uninterrupted plane claim. 54 vias. Require **resin filled and copper capped vias in pad** including U2 EP, U3/U4 ground, D1 and USB power lands. Confirm 2-layer service and drill mapping in writing; no ordinary open via-in-pad builds. If unavailable reroute and regenerate all outputs. No panel rails or fiducials; discuss antenna overhang, fixture and assembly process.
- [JLC capabilities](https://jlcpcb.com/capabilities) and [POFV](https://jlcpcb.com/help/article/via-in-pad-pofv-guide) screening, not fab acceptance. Measured minimum track/gap 0.18/0.1557 vs 0.10/0.10 mm, drill 0.30 vs 0.15, via ring 0.125 vs assumed 0.10, hole gap 0.4653 vs 0.45, pad-edge 0.30 vs 0.20. 35 µm external copper, IPC-2221 estimate 0.32 mm ≈1.05 A at 10 K rise. U3.5 to U1.3: 33.5 mm, four vias, 57.3 mΩ estimated, 23 mV at 400 mA. SYS narrowed to 0.20 mm only on EN1 leg; clamp VBUS branch 0.25 mm.
- Copper distances: U1.3–C6 2.01 mm, C7 4.11; U2 IN–C1 3.73, BAT–C2 5.01, OUT–C3 2.54; U3 IN–C4 3.60, OUT–C5 1.60; U4 VDD–C9 2.01. U2 relies on reservoir capacitors, no separate 100 nF at input. Review loops and derating. Two thermal vias at EP. U1 central vias in gaps.
- USB full speed 12 Mb/s, 0.23 mm front traces, zero data vias. To J1 A6/A7: 13.96/10.59 mm, mismatch 3.37 mm (~20 ps vs 83 ns); pair widens at protection. **90 Ω not demonstrated**. Return slot at D1 where short VBUS link passes beneath D+; revisit clamp placement, pair geometry and stackup before release. No ADC slot flagged. Other plane crossings include SENSE above 3V3 and I²C; scope touch noise and verify bus margins. No EMI certification. Not every jog has been manually optimized.
- BOM/CPL contain the same 35 fitted references. Prices are unquoted planning estimates. All 19 MPN/SKU pairs and stock require buyer confirmation. No DNP components on board; holes, test pads and E1 are fabricated features. J2/J3 THT hand fit or confirm selective solder. J1 hybrid; JLC placement origin 1.14 mm from pad centroid, **not corrected**. Verify each rotation in preview, especially J1, J2/J3, U1–U4, D1 and SW1/SW2. Fabrication Toolkit installed: run Generate only after clearance for release and recheck preview. Export used page origin, no placement correction table.

## Verification record and change scope

- [Espressif v2.3](https://documentation.espressif.com/esp32-c3-mini-1_datasheet_en.pdf), tables 3-1, 4-3 and Fig 11-1 read. Local footprint: 48 peripheral rectangles, 4 corner grounds and nine shared pad-53 lands on 1.975 mm centres. 0.8 mm perimeter pitch; pin 1 west near north. [Espressif mechanical model](https://www.espressif.com/sites/default/files/3dmodel/ESP32-C3-MINI-1_20210903_0.STEP).
- [TI SLUS810N](https://www.ti.com/lit/ds/symlink/bq24074.pdf) pin functions and programming read. RGT 0.5 pitch; KiCad land 0.825 × 0.25 at 2.925 row spacing, EP 1.68; appended TI RGT0016C example 0.60 × 0.24 at 2.8. Check exact **RGT0016B** orderable drawing and paste before approval. Not an exact verified land match.
- [GCT drawing](https://gct.co/files/drawings/usb4105.pdf): project variant of KiCad USB4105, shortened A1/B12/A12/B1 from 1.15 to 1.11 mm long for 0.2 NPTH clearance. Drawing review pending. SOT pin maps based on library and reported sources for AP2112K, USBLC6, TTP223; supplier package, switch pin pairs, PH orientation, passive cases and all pin-1 marks still require independent signoff. Verify silk legibility, especially J1 pin 1 and J2 polarity, on actual plots.
- A0 changes: J1 local variant and non-purchased feature exclusions affect symbol properties, libraries, PCB, reports, BOM, CPL, plots, STEP and guide. U2 3D substitution affects board model, STEP and image only. Subsequent edits must start here, then update the affected sources, reports and exports. Do not freeze or start firmware on any FAIL.
