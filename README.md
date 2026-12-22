<p align="center"><img src="docs/images/dash.gif" alt="The Dash screen of UDA Drive on the central display: gear, shift lights, boost and temperatures" width="960"></p>

# UDA: Useful Driver Apps

UDA is a family of apps for the factory screen of a BMW with iDrive 6 (ID6) on the NBT EVO head unit. **UDA Drive** is the first one: your car's live data while you drive, with no phone and no extra display.

**Coming soon. There is nothing to download yet.** An early build of UDA Drive runs in our own F80 M3. The first beta will appear on this page, free of charge. To hear about it, click **Watch > Custom > Releases** at the top, or follow [@THMS_F80](https://www.instagram.com/THMS_F80/) on Instagram.

> UDA is an independent project. It is not affiliated with BMW AG.

## UDA Drive

One app with two screens, Dash and Track.

### Dash

**Everything you want. One screen.** Gear and shift lights in the middle, the values you care about around them. The shift lights flash at the shift point, and the shift point stays lower until the oil is warm.

<img src="docs/images/dash.png" alt="Dash with boost on the left, gear in the middle and oil, water and gearbox temperature on the right" width="960">

### Track

**Less distraction. More focus.** Three columns with larger numbers and more of them, one press away from Dash.

<img src="docs/images/track.png" alt="Track with four temperatures, tyre pressures and oil pressure" width="960">

### Build your own

You choose what goes in each zone from the iDrive menu: boost, G-force, tyres, oil pressure, speed, battery, intake air, or a list of temperatures.

<img src="docs/images/custom.png" alt="Dash with tyre pressures on the left and oil pressure on the right" width="960">

*All screens on this page are drawn by the app itself, with demo values. They show the version we are testing now, so details can still change.*

## Will it run on my car?

| Head unit firmware | Status |
|---|---|
| `NBTevo_K17052I` | An early build runs in our F80 M3 |
| Other NBT EVO firmware | Not tested yet |

You need a car with the NBT EVO head unit and the iDrive 6 (ID6) menu. Our F80 came with ID5 and was coded to the ID6 menu (`id6_light`). We have not tested UDA Drive on ID5. Is your firmware not in the list, or don't you know it? [Tell us about your car](../../issues/new/choose), so we know which cars to test next.

## How it treats your car

- UDA Drive only reads from the control units. It does no coding and no flashing.
- The reversing camera and the parking sensors always come first.
- The beta will come with an installer that can put back the previous version.
- UDA Drive sends nothing to the internet.

UDA Drive is a display, not a safety system. Set it up while parked, keep your eyes on the road, and trust the instrument cluster and the car's own warnings.

## Questions

Found a mistake or have an idea? [Open an issue](../../issues/new/choose). Never post your VIN, passwords or files from your head unit. For a security problem, see [SECURITY.md](SECURITY.md).

## Legal

UDA is not affiliated with, endorsed by or sponsored by BMW AG or BMW M GmbH. BMW, M, iDrive and NBT are used only to describe the cars and head units it is made for, and belong to their owners. UDA is free to use but not open source. See [TERMS.md](TERMS.md) and [THIRD-PARTY.md](THIRD-PARTY.md).

© 2026 UDA. All rights reserved.
