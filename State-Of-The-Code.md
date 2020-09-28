### Fork
**This should not be use and will be archived**
Initial port of AE to MC1.9 (from 1.7), includes initial development of core systems. Still contains original AE2 code (or parts of it).
Code as of 🗓7.2017, right before completion of transition of work to/in ReOver.

### ReOver
**Where main development happens**
Basically everything AE3 is now “known” for (if you can say it’s known :D).
We basically decided to “re-start everything over” and write AE3 from ground up.
Main code is on Andromeda branch

Branches:
#### Andromeda
Main branch
Contains only technical, core features and shared “libraries” [util classes]; that is, framework to adding stuff into the game, without anything being added on the branch itself.
* Modules (discovery & loading through annotations)
* Definitions (note: sub-definitions were removed “en-avance” prior to move to 1.13) (**This system is somewhat related to [Things Proc gen](Things Proc gen) porbaly adds too much abstraction to be usefull :( **)
* Configs (note: the config system we implemented was waaaay before Forge re-standardized config and introduced automatic serialization)

Apparently @Elix-x statically linked EXCore utils around 🗓1.2019, as to be able to keep up with MC updates without updating EXCore. ¯\_(ツ)_/¯

#### MIPA
MIcro PArts.
Fully working* micro parts & interfacing framework.
* World subdivision into pixel subgrid (16x16x16 pixels per block)
* The subgrid is grid-unlocked from block grid - a part occupying multiple pixels can be placed to “occupy” multiple block-level cells
* Native support for total quaternion rotation, along grid axis, for all and any part.
* Wavefront voxelization - every part is defined by obj model, which is used to both occupy the sub-voxels, and render; thus there is native direct correlation between “what-you-see” and “what-you-have”
* Voxel-side “interfacing” utils, and wavefront interface configurability
* In-dev, semi-working, confused, item-part rendering
Though fully working, many more features would be needed to be considered complete (survival friendly, other micro-systems friendly, etc…).
Originally, an issue was created to keep track of said necessary features (because github projects didn’t exist back then…):
https://github.com/AEModernMCPort/Applied-Energistics-3-ReOver/issues/2

#### DHCP
Network & Devices implementation on top of MIPA.
A few devices exist for devices & networks testing purposes.
Helped flesh out and point out flaws in the initial network simulation design, as well as develop and bug-proof voxel-level interfacing (through wavefront configuration).
Deprecated, or rather frozen, as of separation into [LANES](LANES).

#### Halley
“Meteorites. That fall from the sky.”
* Procedural [seeded] meteorite generation.
* Falling object physics… but as it turned out, we made the kinematics too accurate, without simulating thermodynamics, which made meteorites bounds. So, objects fall correctly, but ground collision needs a redesign.
* Chunk pre-loading/generation was implemented if i’m not mistaken.
* Synchronization to clients & rendering. But without either VFX, nor LOD, latter hurting the performance. Also, client rendering utilizes EXCore WiW utils.

#### ǝƆ3(SiO₄)
Certus… and not certus.
Bases for in world reactions. And a few was implemented to test.
Development was [temporarily] suspended awaiting MC1.13 recipes & data packs.

#### Static Fire
This brach is @dpeter99's testing brach, only used for testing out features / adding new items
