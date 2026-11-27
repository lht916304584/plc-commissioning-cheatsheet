# Industrial PLC Field Commissioning Cheat Sheet

Practical equations, register bit-mask truth tables, and byte-order lookup references for **Allen-Bradley (Studio 5000 / RSLogix 500)**, **Siemens TIA Portal**, and **Modbus RTU / TCP** field commissioning.

- **Interactive Web Suite:** [PLCCalcs.com – Industrial PLC Engineering Calculators](https://plccalcs.com/)
- **Printable Web Cheat Sheet:** [https://lht916304584.github.io/plc-commissioning-cheatsheet/](https://lht916304584.github.io/plc-commissioning-cheatsheet/)

---

## 1. Masked Move (`MVM`) Bitwise Truth Table (`INT` / `DINT`)

In Allen-Bradley Studio 5000 and RSLogix 500, the **Masked Move (`MVM`)** instruction transfers selected bits from `Source` through `Mask` into `Destination` while preserving unmasked bits already stored in `Destination`:

```text
Dest_new = (Source AND Mask) OR (Dest_old AND (NOT Mask))
```

| `Mask` Bit | `Source` Bit | `Dest` (Before) | `Dest` (After `MVM`) | Field Behavior |
| :---: | :---: | :---: | :---: | :--- |
| `1` | `0` | `X` | `0` | Overwritten by `Source` (`0`) |
| `1` | `1` | `X` | `1` | Overwritten by `Source` (`1`) |
| `0` | `X` | `0` | `0` | Protected — retains prior `0` |
| `0` | `X` | `1` | `1` | Protected — retains prior `1` |

- Verify 16-bit (`INT`) and 32-bit (`DINT`) hex masks bit-by-bit with the [16/32-Bit Masked Move (MVM) Visualizer](https://plccalcs.com/).

---

## 2. Modbus 32-Bit IEEE-754 Float Byte & Word Order (`ABCD` vs `CDAB`)

Modbus holding registers (`4xxxx`) are strictly **16-bit words**, so transmitting a 32-bit `REAL` (`FLOAT32`) splits four bytes across two consecutive registers (`Reg[N]` and `Reg[N+1]`). Take decimal **`123.45`** (`0x42F6E666`):

| Endianness Format | Register `N` (`Hi` Word) | Register `N+1` (`Lo` Word) | Typical Vendor / Protocol |
| :--- | :---: | :---: | :--- |
| **Big-Endian (`ABCD`)** | `0x42F6` | `0xE666` | Standard Modbus TCP, Schneider, Siemens `REAL` |
| **Word-Swapped (`CDAB`)** | `0xE666` | `0x42F6` | Emerson / Rosemount, Honeywell, Modicon legacy |
| **Byte-Swapped (`BADC`)** | `0xF642` | `0x66E6` | Select byte-swapped serial gateways |
| **Little-Endian (`DCBA`)** | `0x66E6` | `0xF642` | Little-endian x86 / ARM raw memory buffers |

- Decode raw hex words across all four byte orders simultaneously using the [IEEE-754 Float Word-Swap Calculator](https://plccalcs.com/ieee-754-float-word-swap-calculator).

---

## 3. 4–20 mA Analog Input Linear Scaling (`SCP` / `NORM_X` + `SCALE_X`)

```text
EU = EU_min + ((Raw - Raw_min) / (Raw_max - Raw_min)) * (EU_max - EU_min)
mA = 4.0 + ((Raw - Raw_min) / (Raw_max - Raw_min)) * 16.0
```

| PLC Platform / Card | `4.00 mA` (`Raw_min`) | `20.00 mA` (`Raw_max`) | Namur Fault Low (`3.6 mA`) |
| :--- | :---: | :---: | :---: |
| **Siemens S7-1200 / S7-1500** | `0` | `27648` | `-691` |
| **Allen-Bradley 1769-IF8 (Engineering)** | `4000` | `20000` | `3600` |
| **Allen-Bradley Raw/Proportional (`INT`)** | `-32767` | `32767` | — |
| **16-Bit Unipolar (`0–65535` over `4–20 mA`)** | `13107` | `65535` | `11796` |

- Test live `Raw ↔ mA ↔ Engineering Units` clamping and loop-fault thresholds in the [4–20 mA PLC Scaling Calculator](https://plccalcs.com/plc-scaling-calculator).

---

## 4. IEC 60751 PT100 RTD Resistance (`α = 0.00385 °C⁻¹`)

For `0 °C ≤ T ≤ 850 °C`:

```text
R(T) = R0 * (1 + A*T + B*T^2)
R0 = 100.00 Ω,  A = 3.9083e-3 °C⁻¹,  B = -5.775e-7 °C⁻²
```

Quick field checkpoints:
- `0 °C` → **`100.00 Ω`**
- `25 °C` → **`109.73 Ω`**
- `100 °C` → **`138.51 Ω`**
- `200 °C` → **`175.86 Ω`**

- Convert measured ohms (including 2-wire lead resistance offset) to temperature with the [PT100 RTD Resistance Calculator](https://plccalcs.com/pt100-rtd-resistance-calculator).

---

## 5. Companion Field Commissioning Calculators

- [BCD to Decimal & Hex Converter](https://plccalcs.com/bcd-to-decimal-converter) — Thumbwheel switches & legacy S5/SLC timers
- [Modbus RTU CRC-16 Frame Calculator](https://plccalcs.com/modbus-crc16-calculator) — Polynomial `0xA001` low-byte-first frame verification
- [RS-485 Baud Rate vs. Cable Length Calculator](https://plccalcs.com/rs485-baud-rate-cable-length-calculator) — TIA/EIA-485-A termination & stub rules
- [VFD Hz to Motor RPM & Slip Calculator](https://plccalcs.com/vfd-hz-to-rpm-calculator) — Synchronous vs. loaded shaft speed
- [Incremental Encoder PPR / RPM / Max kHz Calculator](https://plccalcs.com/encoder-ppr-rpm-frequency-calculator) — High-speed counter (`HSC`) sizing
- [Control Panel Enclosure Heat Load Calculator](https://plccalcs.com/panel-enclosure-heat-load-calculator) — NEMA / IEC cabinet ΔT & fan sizing
- [PLC PID Tuning (`Kp`, `Ti`, `Td`) Calculator](https://plccalcs.com/plc-pid-tuning-calculator) — Ziegler–Nichols & Lambda rules for `PIDE` / `PID_Compact`

## License

MIT — Free for field engineers, system integrators, and industrial automation technicians.
