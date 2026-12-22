# Battery safety checklist for the AI wrist cuff

Checked on 22 December 2026, against the 3D files and build steps published that day.

**Nobody should wire or wear this cuff until someone qualified in lithium batteries has settled these nine points.** This is an AI check of the files, not an expert's review. No physical part was tested.

The points are in order of risk, highest first.

1. **Side fit:** the largest allowed battery has 0.2 mm free on each side. It is taped to the cover, which can shift about as much, so closing the cuff could pinch it. The build's drop-in test tries the battery in the shell alone.
2. **Heat sensing:** nothing measures the battery's temperature. The charger chip supports a sensor, but the design has none.
3. **Charging on the wrist:** only a written warning prevents it.
4. **Certification:** the parts list accepts IEC 62133 or UL 1642. UL 1642 mainly covers the bare cell, so ask for an IEC 62133-2 report on the battery with its protection circuit.
5. **Charge rate:** future firmware could switch from 50 to 100 mA, about 0.9C for this 110 mAh battery. Check the exact battery's limit.
6. **Skin temperature:** only 1.5 to 2.4 mm of plastic separates the battery and the wrist, and nobody has estimated the heat. The IEC 62368-1 limit is reported as 43 to 48 °C for wear over 8 hours.
7. **Sweat:** it can get in through the sound holes, the key gap and the USB opening.
8. **Wiring:** the battery wires have as little as 0.02 mm to spare, and the spare lead, the diode and the resistors were never checked for space.
9. **Backup protection:** the battery's own circuit is the only cutoff shown, with no fuse or switch. Drops, repeated bending and heat are untested.

## What matched

The 0.9 mm of room above the battery matches the design's claim when measured in the 3D files.

## What was not checked

The board maker's schematic and the full text of the standards could not be opened. The expert should confirm the polarity of the battery pads and the limits in points 4 and 6.

## Sources

- [Renata 401230 battery data sheet](https://static.rapidonline.com/pdf/12-8369_v1.pdf)
- [Seeed Studio XIAO nRF52840 guide](https://wiki.seeedstudio.com/XIAO_BLE/)
- [TI BQ25100 charger data sheet](https://ti.com/lit/gpn/BQ25100)
- [IEC 62133-2:2017 sample pages](https://cdn.standards.iteh.ai/samples/21479/64165776fdae47ef8668043df988b073/IEC-62133-2-2017.pdf)
- [UL 1642 overview](https://www.batterydesign.net/legislation-rules-and-regulations/ul-1642/)
- [Thermal design for wearables, with the IEC 62368-1 limits](https://www.electronics-cooling.com/2025/07/thermal-design-for-externally-worn-wearable-electronics/)
