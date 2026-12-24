<p align="center"><img src="images/dash-tpms.gif" alt="The Dash screen of UDA Drive on the central display: tyre pressures, gear, shift lights and temperatures" width="960"></p>

# UDA: Useful Driver Apps

UDA is a family of apps for the factory screen of a BMW with iDrive 6 (ID6) on the NBT EVO head unit. No phone, no extra display, one style across every app.

**Coming soon. There is nothing to download yet.** The first beta will appear on this page, free of charge. To hear about it, click **Watch > Custom > Releases** at the top, or follow [@THMS_F80](https://www.instagram.com/THMS_F80/) on Instagram.

> UDA is an independent project. It is not affiliated with BMW AG.

| App | What it does | Status |
|---|---|---|
| **[UDA Drive](UDA-DRIVE.md)** | Live data while you drive | Early build runs in our F80 M3 |
| **[UDA Tools](#uda-tools)** | Your car in the UDA apps, effects and accent colour in iDrive | Early build runs in our F80 M3 |
| [UDA Service](#in-development), [UDA Garage](#in-development), [UDA Drag](#in-development), [UDA Dyno](#in-development), [UDA Drift](#in-development), [UDA Lights](#in-development) | See below | In development, not tested in a car yet |

## UDA Drive

**Everything you want. One screen.** Gear, shift lights, boost, temperatures, tyres and oil pressure, in the places you choose. The Track screen has larger numbers.

<a href="UDA-DRIVE.md"><img src="images/drive-track.png" alt="The Track screen of UDA Drive with four temperatures, tyre pressures and oil pressure" width="960"></a>

**[More about UDA Drive](UDA-DRIVE.md)**

## UDA Tools

**Make it yours.** Four things you can do from the iDrive screen:

<table>
<tr>
<td width="50%" valign="top"><img src="images/tools-car.png" alt="UDA Tools with an M4 F82 in San Marino Blue and its tyre pressures"><br><b>Your car</b><br>Pick your M2 F87, M3 F80 or M4 F82 in its factory colour. That car appears in the UDA apps.</td>
<td width="50%" valign="top"><img src="images/tools-accent.png" alt="UDA Tools with violet selected as the accent colour and an example of an iDrive menu in violet"><br><b>iDrive colour</b><br>Choose the accent colour of the iDrive menus, or mix your own. The example on the left shows a menu in that colour.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/tools-snow.png" alt="UDA Tools with the snow effect switched on"><br><b>Effects</b><br>Snow, fireworks, falling leaves and 11 more, moving over the iDrive menus.</td>
<td width="50%" valign="top"><img src="images/tools-report.png" alt="UDA Tools with SAVE REPORT selected"><br><b>Save a report</b><br>The versions and logs of the UDA apps in one file, without your VIN or location. Handy when something does not work.</td>
</tr>
</table>

## In development

These apps run on our PC. We have not tested them in a car yet, so they can still change, and we give no dates.

<table>
<tr>
<td width="50%" valign="top"><img src="images/service.png" alt="UDA Service with fault codes per control unit"><br><b>UDA Service</b><br>Fault codes per control unit, what service is due, and the service history.</td>
<td width="50%" valign="top"><img src="images/garage.png" alt="UDA Garage with a picture of an M3 F80, mileage and last drive"><br><b>UDA Garage</b><br>A show screen for when you are parked, with a picture of your own car.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/drag.png" alt="UDA Drag with times for 0-100, 100-200 and 402 m"><br><b>UDA Drag</b><br>0-100, 100-200, 402 m and 100-0, timed without pressing a button. For the track.</td>
<td width="50%" valign="top"><img src="images/dyno.png" alt="UDA Dyno comparing the power curves of two maps"><br><b>UDA Dyno</b><br>An estimate of power and torque at the wheels, always shown with its margin.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/drift.png" alt="UDA Drift with an estimated angle of 35 degrees and a score"><br><b>UDA Drift</b><br>Estimated drift angle and a score per run. For the track.</td>
<td width="50%" valign="top"><img src="images/lights.png" alt="UDA Lights with a pattern for the rear fog lights"><br><b>UDA Lights</b><br>Light patterns for shows and the track, not for public roads.</td>
</tr>
</table>

*All screens on this page are drawn by the apps themselves, with demo values. They show the versions we are building now, so details can still change.*

## Will it run on my car?

| Head unit firmware | Status |
|---|---|
| `NBTevo_K17052I` | Early builds of UDA Drive and UDA Tools run in our F80 M3 |
| Other NBT EVO firmware | Not tested yet |

You need a car with the NBT EVO head unit and the iDrive 6 (ID6) menu. Our F80 came with ID5 and was coded to the ID6 menu (`id6_light`). We have not tested UDA on ID5. Is your firmware not in the list, or don't you know it? [Tell us about your car](../../issues/new/choose), so we know which cars to test next.

## How it treats your car

- UDA Drive only reads from the control units. It does no coding and no flashing.
- UDA Tools changes how the iDrive screen looks, not how the car drives.
- The apps are built to step aside for the reversing camera and the parking sensors. We keep testing this before the beta.
- The beta will come with an installer that can put back the previous version.
- UDA sends nothing to the internet.

UDA is a display, not a safety system. Set it up while parked, keep your eyes on the road, and trust the instrument cluster and the car's own warnings.

## Questions

Found a mistake or have an idea? [Open an issue](../../issues/new/choose). Never post your VIN, passwords or files from your head unit. For a security problem, see [SECURITY.md](SECURITY.md).

## Legal

UDA is not affiliated with, endorsed by or sponsored by BMW AG or BMW M GmbH. BMW, M, iDrive and NBT are used only to describe the cars and head units it is made for, and belong to their owners. UDA is free to use but not open source. See [TERMS.md](TERMS.md) and [THIRD-PARTY.md](THIRD-PARTY.md).

© 2026 UDA. All rights reserved.
