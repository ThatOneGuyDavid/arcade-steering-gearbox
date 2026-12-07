# The arcade I/O controller in 3D

This is the board I designed to bring the cabinet wiring into one USB controller. The small module in the middle is a Seeed Studio XIAO SAMD21. The surrounding headers give the steering sensors, pedals, switches, and arcade buttons a place to plug in.

![Component-side 3D view of the green PPOR-HID carrier board, with the XIAO module in the center and connector headers around its edges](../photos/ppor-hid-controller.png)

The two games need different things from the same wheel. For *Pole Position*, the controller reports how far the wheel has turned since the last update, so I can keep spinning it. For *OutRun*, it reports the wheel’s position between the steering stops.

I’ve tried the USB controller on the bench. This rendering shows the new carrier PCB, which mounts beside the Raspberry Pi 3 Model A+ underneath the gearbox. The header models show the planned layout. I’m still choosing the connector series.
