# LG Spa Day

Home Assistant automation to help you run an overnight [`r/laundry`](https://www.reddit.com/r/laundry/) style ["Spa Day" soak](https://www.reddit.com/r/laundry/comments/1mqh7zd/a_spa_day_a_trip_to_rehab_getting_your_laundry/) directly inside a front-load washer. (Also LG `WM4000HWA` cycle reference because it's really useful!)

## Why the heck did you build this?

'Cause we're tired of our clothes not getting clean.

To get the full effects of the enzymatic cleaner you need a prolonged warm-water soak from 6-10 hours long. Front load washers absolutely _do not_ accommodate this in their cycle catalog which generally optimize for speed, and further, some modern washers emergency-drain after one hour.

The LG `WM4000HWA` thankfully allows you to pause the cycle indefinitely without resetting the selected cycle and options, so you _can_ start the cycle and just pause it. But if you do this manually you have to carefully watch the cycle to see it fill and agitate, and then catch and pause it before it hits the first tub drain. You don't want to just let it fill and sit there because it won't get the cleaning agents evenly throughout the laundry, and agitation _greatly_ improves the loosening of the dirt.

**Could we get a computer to do this annoying part for us? Yes, we can.**

The main thing you need there, for an LG washer at least, is a platform to send commands from, and `Remote start` selected on the washer. My household runs a Home Assistant instance, which I've used in the past to monitor cycles, but not start them.

Thankfully the `WM4000HWA` both holds its drum water **and** keeps `Remote start` active for 15+ hours without auto-draining or powering off.

## Parts and prerequisites

You will need:

- A Home Assistant instance of your own that can talk to your washer. I can't help you with that part but the internet can.

- The **Official** LG ThinQ integration (`lg_thinq`) for Home Assistant. The unofficial `smartthinq_sensors` won't work here because LG blocks its control calls with `UseOfficialAPIError`, and LG seems to be progressively blocking more and more of it.

- An LG ThinQ Personal Access Token from [connect-pat.lgthinq.com](https://connect-pat.lgthinq.com/).
  If you signed in to LG's ecosystem using third party auth, you'll need to register an email-based account to create a PAT.  
  Select the `Device List`, `Device Status`, `Device Control`, `Device Event`, and `Push Notification` scopes if prompted. Save it somewhere safe.

- **Home Assistant Companion App:** This is optional, but allows you to `notify.mobile_app_<your_device>` when it pauses, when it's time for the morning resume, and to alert on completion.

## How is it supposed to work?

Right now it only really half-works.

Because of [a bug in the LG ThinQ official API](https://github.com/thinq-connect/pythinqconnect/issues/51), the Home Assistant API integration can `Stop` and `Start` a cycle, and `Power Off`, but it can't `Resume`. Thankfully `Stop` is read as `Pause`. If you use `Start` from the HA integration, the API sends a command to start a _new_ wash using the default settings (in my case `Normal`, for others it's often `Cotton`). This _overrides any useful settings you selected_ - a cycle that uses more water/not Turbo, the water temperature, soil level, spin, extra rinses, etc - that would improve the efficacy of the wash.

It's not the end of the world but it's real annoying. (It's also a [bug that's been open for most of a year if you want to go weigh in](https://github.com/thinq-connect/pythinqconnect/issues/51).)

The LG ThinQ _app_ however, is able to pause and resume _without_ blowing away all your settings. So we have a backup.

## What this does

Instead of having Home Assistant do the whole routine, HA currently just automates the parts that are easy to mistime. The human sets up the wash manually, selects `Remote Start`, starts the wash, then turns on the Spa Day toggle in HA.

HA then monitors to find the best moment to pause, pauses, and waits a preconfigured number of hours. (Or however long you set it, including my favorite, which is pause overnight and remind when the morning solar generation covers the washer draw.)
After that time, it sends a mobile push message reminding you to unpause the cycle from the app so it can finish.

Alternatively, if you're fine just using your machine's defaults after a long soak, you could change this to have HA send `Start` after your preferred number of hours. It's probably fine.

### Procedure

1. Load your washing machine, add your detergent and enzymatic cleaner, and configure your wash settings. For best results, avoid a Turbo Wash cycle, and use the warmest water your laundry will tolerate.
2. Enable `Remote start` by pushing and holding the button on the physical machine. Consult your washer's instructions 'cause this varies.
3. Press start **on the LG ThinQ mobile app**.
4. Open Home Assistant, go to your Spa Day helper, and turn it on. This tells HA to start watching.
5. HA waits **25 minutes** for the machine to fill and agitate.
6. HA then sends `Operation -> Stop` to pause the wash, so it never gets to the drain or `Rinsing` stage.
7. HA then waits **8 hours** (or your preconfigured time) to send a mobile push alert to tap **Resume** in the LG ThinQ phone app or press Start on the washer.
8. When the wash completes, HA sends another push to tell you the cycle is complete, and turns off the Spa Day helper.

## What's in this repo

- [mvp/automation.yaml](./mvp/automation.yaml): Single-helper Home Assistant automation (`mode: restart`, UI-pasteable).
- [mvp/README.md](./mvp/README.md): Setup guide, higher-spin cycle picks, and Laundry dashboard card YAML.
- [docs/wm4000hwa-cycles.md](./docs/wm4000hwa-cycles.md): Complete 29-cycle defaults table (12 built-in + 17 ThinQ SmartCourses) and firmware state glossary for LG `WM4000HWA`.
- [docs/tdd-spa-day-automation.md](./docs/tdd-spa-day-automation.md): Restart-safe multi-helper design spec for future expansion once upstream course preservation (`pythinqconnect#51`) is fixed.
