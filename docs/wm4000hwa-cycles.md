# LG WM4000HWA Cycle Reference

Ground-truth cycle defaults and selectable ranges for LG `WM4000HWA` (`F3P2CYUBE__`, `US_Victor2_Refresh_Better_Steam(TN)`, modem `clip_hna_v2.9.244`), extracted from the washer's Home Assistant `smartthinq_sensors` `model_info` diagnostics.

Note: `model_info` defines exact default and selectable control options, while physical tub fill depth and drum agitation behavior come from washer firmware (with `Bedding`, `Delicates`, and `Hand Wash/Wool` known for deeper fills and no TurboWash jet spray).

## Built-in Panel Courses (12 + Downloaded Slot)

| Cycle | API ID | Default Temp (Selectable) | Default Spin (Selectable) | Default Soil (Selectable) | TurboWash | Steam | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Normal | `NORMAL` | Warm (Tap Cold..Extra Hot) | High (Low..Extra High) | Normal (Light..Heavy) | On | Off | - |
| Heavy Duty | `HEAVYDUTY` | Warm (Tap Cold..Extra Hot) | Extra High (Low..Extra High) | Heavy (Light..Heavy) | On | Off | - |
| Bedding | `BULKY_LARGE` | Warm (Tap Cold..Hot) | Medium (Drain Only..Medium) | Normal (Light..Heavy) | Off | Off | - |
| Sanitary | `SANITARY` | Extra Hot (fixed) | High (Drain Only..Extra High) | Normal (Light..Heavy) | Off | Off | - |
| Allergiene | `ALLERGYCARE` | Auto (`NO_TEMP`) | High (Drain Only..Extra High) | Auto | Off | On | - |
| Perm.Press | `PERM_PRESS` | Warm (Tap Cold..Hot) | Medium (Low..High) | Normal (Light..Heavy) | On | Off | - |
| Bright Whites | `WHITE` | Hot (Tap Cold..Hot) | High (Low..Extra High) | Normal (Light..Heavy) | On | Off | - |
| Delicates | `DELICATES` | Cold (Tap Cold..Warm) | Medium (Drain Only..Medium) | Normal (Light..Heavy) | Off | Off | - |
| Speed Wash | `SPEEDWASH` | Hot (Tap Cold..Hot) | Extra High (Drain Only..Extra High) | Light (Light..Heavy) | Off | Off | - |
| Towels | `TOWELS` | Warm (Tap Cold..Hot) | Extra High (Drain Only..Extra High) | Normal (Light..Heavy) | Off | Off | - |
| Tub Clean | `TUB_CLEAN` | Auto | Medium (fixed) | Auto | Off | On | `freshCare` unavailable |
| Spin Only | `SPIN_ONLY` | None | High (Drain Only..Extra High) | None | Off | Off | - |

Notes for built-in courses:
- All 12 built-in courses default to `Rinse: Normal`, `PreWash: Off`, `ColdWash: Off`, and `FreshCare: Off` (`freshCare` is selectable on all except `Tub Clean`).
- The 13th dial position (`DOWNLOAD`) runs whichever single ThinQ SmartCourse is loaded in the washer's download slot (`maxDownloadCourseNum: 1`, currently `NEW_CLOTHES`).

## ThinQ Downloaded SmartCourses (17)

SmartCourses define fixed defaults in `model_info` (only `freshCare` is marked selectable).

| Category | SmartCourse | API ID | Base Course | Temp | Spin | Soil | Rinse | TurboWash | Other Defaults |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Size | Small Load | `SMALL_LOAD` | `SMALL_LOAD` | Warm | High | Normal | Normal | Off | - |
| Size | Single Garments | `SINGLE_GARMENTS` | `SPEEDWASH` | Hot | High | Light | Normal | Off | - |
| Size | Half Load Wash | `HALF_LOAD_WASH` | `NORMAL` | Warm | High | Normal | Normal | Off | - |
| Size | Full Load Wash | `FULL_LOAD_WASH` | `NORMAL` | Warm | High | Heavy | Extra Rinse (+1) | Off | - |
| Stain | Gym Clothes | `GYM_CLOTHES` | `SPORTS_WEARS` | Warm | Medium | Light | Normal | Off | - |
| Stain | Sweat Stains | `SWEAT_STAIN` | `NORMAL` | Warm | High | Light | Normal | On | - |
| Stain | Baby Clothes | `BABY_WEAR` | `NORMAL` | Hot | High | Normal | Extra Rinse (+1) | Off | PreWash On |
| Fabric Care | Color Care | `COLOR_CARE` | `NORMAL` | Cold | Medium | Normal | Normal | On | - |
| Fabric Care | Beachwear | `BEACH_WEAR` | `DELICATES` | Cold | Medium | Light | Normal | Off | - |
| Fabric Care | New Clothes | `NEW_CLOTHES` | `NORMAL` | Cold | Low | Light | Normal | On | Currently loaded |
| Fabric Care | Denim | `DENIM` | `NORMAL` | Cold | Medium | Normal | Normal | On | - |
| Fabric Care | Swimwear | `SWIMMING_WEAR` | `DELICATES` | Cold | Low | Light | Normal | Off | - |
| Fabric Care | Delicate Dresses | `DELICATE_DRESSES` | `DELICATES` | Cold | Low | Light | Normal | Off | - |
| Fabric Care | Hand Wash/Wool | `HANDWASH_WOOL` | `HANDWASH_WOOL` | Warm | Low | Normal | Normal | Off | - |
| Environment | Rainy Day | `RAINY_DAY` | `NORMAL` | Warm | Extra High | Normal | Normal | On | - |
| Environment | Overnight Wash | `OVERNIGHT` | `NORMAL` | Warm | Low | Normal | Normal | Off | FreshCare On |
| Environment | EconoWash | `ECONOWASH` | `NORMAL` | Cold | High | Normal | Normal | Off | ColdWash On |

## Spa Day Cycle Picks (Quick Reference)

- **Phase 1 soak (high water, Warm, TurboWash Off):** `Bedding` (dial, bump Soil to `Heavy` for longer wash headroom), `Hand Wash/Wool` (ThinQ Download slot, gentler agitation), or `Towels` (dial, sturdy cottons only due to `Extra High` default spin).
- **Phase 3 flush / Rehab Wash (thorough wash + rinse):** `Heavy Duty` or `Normal` with `Extra Rinse` enabled on the panel, or `Full Load Wash` SmartCourse (which bakes in `Heavy` soil, `Extra Rinse (+1)`, and `TurboWash Off`).
- **Overnight wash headroom check:** Prefer `Heavy` soil (or `Soak` panel option) for Phase 1 so cumulative agitation bursts do not exhaust the wash phase and advance into Rinse before morning.

## Firmware Run States

States reported by `MonitoringValue.state` (and `preState`) in the washer's `model_info`:

### Active Cycle & User States

| State | Meaning |
| :--- | :--- |
| `POWEROFF` | Washer is powered off |
| `INITIAL` | Powered on and waiting in standby |
| `DETECTING` | Sensing load weight before filling |
| `PREWASH` | Running pre-wash before the main wash |
| `RUNNING` | Active main wash tumbling |
| `PAUSE` | Cycle paused mid-run |
| `RINSING` | Draining wash water and rinsing |
| `RINSEHOLD` | Paused holding final rinse water |
| `SPINNING` | High-speed spin extraction |
| `END` | Cycle finished |
| `REFRESHING` | Post-cycle FreshCare periodic tumbling |
| `ADD_DRAIN` | Running an extra drain step |
| `RESERVED` | Delay Wash countdown active |

### Error & Shared Platform States

| State | Meaning |
| :--- | :--- |
| `ERROR_AUTO_OFF` | Washer shut off automatically after a fault |
| `DRYING` | Drying phase (shared LG schema; washer/dryer combos only) |
| `FROZEN_PREVENT_INITIAL` / `_PAUSE` / `_RUNNING` | Freeze-protection standby, pause, or anti-freeze cycle |
| `DETERGENT_AMOUNT` | Displaying load/auto-dispense detergent estimate |
| `AUTO_DT_OPEN_PAUSE` | Paused because the ezDispense detergent drawer is open |
| `AUDIBLE_DIAGNOSIS` | SmartDiagnosis tone mode active |
| `CONFIRM_START_FOR_CONTROL` | Internal remote-control handshake state |
