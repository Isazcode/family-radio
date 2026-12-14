# Family Radio

A map of Florida ham radio repeaters, plus ready-to-load CHIRP channel files for the family's radios.

**Live map:** https://isazcode.github.io/family-radio/
**Downloads:** https://isazcode.github.io/family-radio/#downloads

## What the map does

- **Tap a repeater:** frequency, offset, tone, channel number in each file, and its **Reach**: handheld range (solid circle), car/rooftop range (dashed), and every repeater it's linked to (SARnet links show statewide).
- **Tap a family pin:** what that radio can reach, and the best way to talk to each family member (direct, shared repeater, or SARnet).
- **Weather:** blue squares are NOAA Weather Radio transmitters. Type a city or county in the search box (e.g. "Fort Lauderdale", "Orange Park", "Clay") to see its weather channels, best first, with the channel number on each family radio and the county SAME code.
- **Buttons:** South FL / Jacksonville / All Florida views; **Reach** and **Weather** turn those layers on and off.

Ranges are estimates. Terrain, buildings, antenna and power change real-world range.

## Which file do I need?

| Area | Radio | File | Channels |
|---|---|---|---|
| South Florida | UV-5R and other 128-channel radios | [SouthFL_UV-5R_126ch.csv](files/SouthFL_UV-5R_126ch.csv) · [Setup guide](files/UV5R_Setup_Guide.pdf) · [Cheat sheet](files/UV5R_Cheat_Sheet.pdf) | 126 |
| South Florida | UV-17R and other large-memory radios | [SouthFL_Full_706ch.csv](files/SouthFL_Full_706ch.csv) | 706 |
| South Florida | UV-9G (GMRS) | [UV-9G_GMRS_117ch.csv](files/UV-9G_GMRS_117ch.csv) | 117 |
| Jacksonville | UV-5R and other 128-channel radios | [Jacksonville_UV-5R_108ch.csv](files/Jacksonville_UV-5R_108ch.csv) · [Setup guide](files/UV5R_Setup_Guide.pdf) · [Cheat sheet](files/UV5R_Cheat_Sheet.pdf) | 108 |
| Jacksonville | UV-17R and other large-memory radios | [Jacksonville_Full_754ch.csv](files/Jacksonville_Full_754ch.csv) | 754 |
| All Florida | UV-98 Plus / Radtel RT-880G (RT-880 software, not CHIRP) | [UV98_Florida_Channels.csv](files/UV98_Florida_Channels.csv) · [Setup guide](files/UV98_Setup_Guide.pdf) | 734 |

The model name is on the label under the radio's battery.

## UV-5R guides

- [UV-5R Setup Guide](files/UV5R_Setup_Guide.pdf): CHIRP programming step by step, menu settings, family channels, daily use, troubleshooting.
- [UV-5R Cheat Sheet](files/UV5R_Cheat_Sheet.pdf): fold-in-half card to keep with the radio. Page 1 South Florida, page 2 Jacksonville.

## How to load a file

1. Install [CHIRP](https://chirpmyradio.com/projects/chirp/wiki/Download) (free). Get the "CHIRP-next" build.
2. Download the file for your radio from the table above.
3. Plug the radio in with its programming cable and turn it on.
4. In CHIRP, choose **Radio → Download from Radio**, then **File → Save As** to keep a backup of what was on the radio.
5. On the **Memories** tab, press **Ctrl+A**, then **Delete**, to clear the old channels.
6. Choose **File → Import**, pick the CSV file, then **Radio → Upload to Radio**.

## UV-98 Plus (Radtel RT-880G)

CHIRP doesn't support this radio. Use Radtel's RT-880 programming software from <https://www.radtels.com/pages/software-download> (the RT-880 and RT-880G share it).

1. **Read** the radio, then **Save** a backup.
2. Channel tab → **Import CSV** → `UV98_Florida_Channels.csv`.
3. Set the other tabs from the [setup guide](files/UV98_Setup_Guide.pdf), then **Write**.

The UV-98 file uses its own channel numbers: ch 1 FAM 2M, ch 3 N4RQY, ch 4 W4MOT, ch 5 W4AB (statewide link). Listen-only services (aviation, marine, NOAA, CB, public-safety interop) are set to receive only.

## Family channels

| | South Florida files | Jacksonville files |
|---|---|---|
| Main family repeater | ch 5, N4RQY 147.210 (tone 131.8) | — |
| Backup family repeater | ch 6, W4MOT 146.790 (tone 88.5) | — |
| Family simplex (radio to radio) | ch 1, 146.550 (tone 100.0) | ch 4, 146.550 (tone 100.0) |
| **Statewide link between South Florida and Jacksonville (SARnet)** | **ch 26**, W4AB 442.850 (tone 110.9) | **ch 1**, N4FCU 444.700 (tone 127.3) |
| Backup statewide link | ch 25, N0LO 442.825 | ch 2, St Augustine 442.800 |

SARnet is shared with the whole state and with emergency nets. Keep calls short: make contact, then switch to a phone call or a local repeater for longer conversations. After you key up, wait a second or two before talking so the link can connect.

## Good to know

- An amateur radio license is required to transmit on the ham channels.
- Repeaters are set to **Tone**: your radio sends the tone the repeater needs, and you hear everything the repeater sends.
- In the large files, FRS, GMRS and MURS channels transmit and receive. Marine and business channels are receive only.
- Repeater status comes from RepeaterBook (November 2026). The first part of each file lists repeaters that were checked as on the air. Later channels came from a statewide list and may include some that are off the air.
- Family locations on the map are general areas only, not addresses.

Map data: Natural Earth (roads), US Census via us-atlas (counties and state outlines).
