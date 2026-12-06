# Cut Content - RAM-7 9mm Drums

## Information
The Ram-7 has an unused magazine attachment for 60-round 9mm drum magazines.
It reduces damage, but increases fire rate & reduces recoil.

## Internal Data
* **Codename:** `calsmgdrums`
* **Localised Name:** `9mm Para 60-Round Drums` (ATTACHMENTS/DRUMS_TANGO21)
* **Localised Description:** Unknown
* **Attachment Icons:**
- Gunsmith: `icon_attachment_ar_tango21_drummag`
- Dynamic: `icon_dyn_attachment_ar_tango21_drummag`
* **Attachment Models:**
- Worldmodel: `attachment_wm_ar_tango21_drummag`
- Viewmodel: `attachment_vm_ar_tango21_drummag`
* **Attachment Id:** `10367`

## Notes
* Tested in Version 1.20.4 Offline
* The magazine still *exists* on the other versions but server validation removes it when spawning.
* I couldn't find a localised description made *specifically* for this attachment, but it's likely that it used the M4A1's 9mm conversion's description, or the drum mag description

## Possible Descriptions
- **ATTACHMENTS/DESC_DRUMS**  : `Drum magazines maximize ammunition capacity at the expense of mobility.`
- **ATTACHMENTS/DESC_CALSMG** : `Converts weapon to use 9mm ammunition.`

## Stat Changes
| Stat Name | Default | 9mm Drums | Change |
| :--- | :---: | :---: | :---: |
| Base Damage | 28 | 25 | -3 |
| Minimum Damage | 18 | 16 | -2 |
| Max Ammo | 180 | 360 | +180 |
| Mag Size | 30 | 60 | +30 |
| Starting Ammo | 90 | 180 | +90 |
| Ammo Type | WEAPON/AMMO_5_56_NATO | WEAPON/AMMO_9_MM_PARA | N/A |
| Ammo Type (Localised) | 5.56 NATO | 9mm Parabellum | N/A |

TODO: add more stat changes, confirm base ammo type.

## Media
[Showcase YouTube Video](https://youtu.be/XEW0XEWIOMo) - A video showing the 9mm Drums, with both normal & sleight of hand reloads.
Note that the suppressed firing sound is glitched. this is likely due to a wrongly configured weapon soundbank.
TODO: find which soundbank has the 9mm sounds & add in what causes the loudened sfx when suppressed.

<table>
  <tr>
    <td valign="middle" align="center">
      <img width="798" height="563" alt="Screenshot 2026-12-06 215030" src="https://github.com/user-attachments/assets/982ff2a7-ed22-40cd-b32d-0fae4537e9b1" />
    </td>
    <td valign="middle" align="center">
      <img width="1195" height="613" alt="Screenshot 2026-12-06 215006" src="https://github.com/user-attachments/assets/25ec32c5-141a-4fd0-930d-4d081c8a00f4" />
    </td>
  </tr>
</table>
