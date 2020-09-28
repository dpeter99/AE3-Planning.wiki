> This is for now a almoast one to one transcription of what @dpeter99 and @elix-x had planned out

# Storage & IO

Cells store data what ever that data might be. (block / item / entity / world etc.)

IO busses do IO with data, whatever type of data it is.

User Terminal is to execute IO operations with user. Preferably, whatever type of data it is. If it makes GUI too clunky, separate into terminal / type.

# Channel & Bitrate System

Data transfer rate is measured here in bits per tick per channel and will herefrom be referred to with bit/t/c or bitrate.

Each item uses one or more channels and requires an amount of bit/t/c.

This would allow for different tiers of cables thus giving more advancement to the cable side of AE3 and also requiere new ways of making the cables (structures, machines, items etc.). We would also be able to widely use more materials that exist in the base of the game for the different tiers.
Because bitrate is per channel, we can make certain network components use multiple channels with low bitrate/channel while others might use a single channel with high bitrate (or any combination of channels and bitrates).
One other possibility would be to vary the number of channels carried by different cables

Optionally, this would also allow foreffects when a cable is overused such as slowing down or becoming damaged. Though debate still continues where this should be disabled by default in the config.

## Current idea of tiers?
### Channel System
* 8 Channels cable
  * Glass cable
  * Covered cable
  * Smart Cable
* 32 Channel Cable
  * Dense Cable

Tier 01 10 bit/t/c
Tier 02 60 bit/t/c
Tier 03 160 bit/t/c
Tier 04 360 bit/t/c
Tier 05 Unlimted bit/t/c ← to be continued?


# Upgrades
## Speed upgrade
Increases operations speed exponentially.
Increases bitrate required exponentially.
Does not affect required channels.

speed = base_speed * speed_upgrades^2
bitrate = base_bitrate * speed_upgrades^2

## Parallel computing upgrade
Increases operations speed linearly.
Does not affect bitrate.
Increases required channels linearly.

speed = base_speed * (parallel_computing_upgrades + 1)
channels = base_channels * (parallel_computing_upgrades + 1)

## Order of upgrades
Speed
Parallel computing
Thus:
speed = base_speed * speed_upgrades² * (parallel_computing_upgrades + 1)
bitrate = base_bitrate * speed_upgrades²
channels = base_channels * (parallel_computing_upgrades + 1)

