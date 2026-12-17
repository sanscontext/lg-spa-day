# Spa Day Setup Guide (Home Assistant UI)

A single-helper automation using Home Assistant's built-in **LG ThinQ** integration (`laundry_washer_*`) and `notify.mobile_app_<your_device>`. Because [thinq-connect/pythinqconnect#51](https://github.com/thinq-connect/pythinqconnect/issues/51) causes `Operation -> Start` to reset custom cycles to `Normal`, this automation never sends `Start`: it lets the cycle agitate warm for 25 minutes, pauses automatically for an 8-hour soak, and pings your phone to tap **Resume** in the LG app.

## 1. Create 1 Helper

Create a **Toggle** helper under **Settings > Devices & services > Helpers** (Area: `Laundry`, or match your entity prefix):

- **Name:** `Washer Spa Day Active`
- **Entity ID:** `input_boolean.laundry_washer_spa_day_active`

Replace `notify.mobile_app_<your_device>` in [automation.yaml](./automation.yaml) with your mobile notify service, and update `laundry_washer_*` if your washer uses a different entity prefix.

## 2. Install the Automation

Create a new blank automation in **Settings > Automations & scenes**, switch to **Edit in YAML**, paste [automation.yaml](./automation.yaml), and save.

## 3. Add a Laundry Dashboard Card (Optional)

Add a **Manual** card to your Laundry dashboard view with this YAML:

```yaml
type: entities
title: Washer Spa Day
entities:
  - entity: input_boolean.laundry_washer_spa_day_active
    name: Spa Day Active
  - entity: sensor.laundry_washer_current_status
    name: Status
  - entity: binary_sensor.laundry_washer_remote_start
    name: Remote Start
  - entity: sensor.laundry_washer_remaining_time
    name: Est. Finish
```

## 4. Cycle Picks

Keep **TurboWash Off** (deeper fill) and bump Soil to **Heavy** for extra pre-rinse wash-clock headroom (>25 min):

- **`Towels` (dial) or `Heavy Duty` (dial, tap TurboWash off):** Deep fill with **`Extra High`** (or `High`) spin so loads come out ready for the dryer.
- **`Bedding` (dial):** Gentlest agitation for bulky items, but firmware caps Spin at **`Medium`**, which may need a follow-up `Spin Only` pass.

## 5. Run a Load

1. Load laundry and enzymatic cleaner, select your cycle, hold **Remote Start** for 3 seconds, and start the wash from the washer panel or LG ThinQ phone app.
2. Turn **Washer Spa Day Active** ON in Home Assistant. (If you already paused the load first, turning it ON jumps straight to the soak wait.)
3. Home Assistant pauses the washer after 25 minutes (`00:25:00`), confirms via push, waits 8 hours (`08:00:00`), and alerts you when ready to tap **Resume** in the LG app (or press Start on the panel).
4. Leave **Washer Spa Day Active** ON after resuming -- Home Assistant turns it off automatically after sending the completion push. Turn the toggle OFF anytime to cancel early.

:::tip
**Timing tip:** Edit `00:25:00` (warm wash window) or `08:00:00` (soak length) directly in the YAML if you want to shift morning completion to match daytime solar generation (for example, `15:30:00` for an evening start finishing mid-morning).
:::
