# AMAN for EPWA

Config for [aman-dman](https://github.com/EvenAR/aman-dman) 1.2.0, the new AMAN by EvenAR. It is a separate program from the old plugin in `EPWW/Plugins/AMAN`.

1. Download `aman-dman-v1.2.0.zip` from the [releases page](https://github.com/EvenAR/aman-dman/releases) and unzip it. Java 21 is needed.
2. Copy the `config` folder from here over the `config` folder from the zip.
3. In EuroScope load `Aman.dll` from the zip, then start the jar.
4. Right-click the AMAN window title, start a timeline group and pick WA33, WA11, WA29, WA15, WA ALL or one of the feeder timelines.

Change the runway and STAR in EuroScope, not in the AMAN runway dialog. The plugin only swaps the runway in the route, so the old STAR stays and the profile no longer fits.

The expected altitudes and speeds come from the AIP STAR and RNP coding tables (AIRAC 2612). The order freezes when an aircraft is in the director sector of its runway below 11500 ft. `aircraft-performance.yaml` is the release file plus E75L, E75S, E290, E295 and AT76, which AMAN would otherwise skip.
