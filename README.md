# Steering Gearbox

**One wheel for Pole Position and OutRun**

I’m building an emulator-based arcade in my basement, and I want both of my favorite racing games in the same cabinet. In *Pole Position*, I can spin the wheel through a full turn and keep going. In *OutRun*, I need to feel where the wheel stops, and the game needs to know how far I’ve turned from center. Changing an emulator setting only solves half that problem. My goal is to change between those systems with a mode switch and a mechanical clutch.

<a href="https://3dviewer.net/#model=https://raw.githubusercontent.com/ThatOneGuyDavid/arcade-steering-gearbox/main/models/steering-gearbox.glb"><img src="photos/assembly-overlay.gif" width="840" alt="V2 with the original gearbox fading in and out in amber, aligned at the steering wheel. Open the interactive 3D assembly."></a>

*The original gearbox appears in amber over V2, aligned at the steering wheel. Select the image to rotate and zoom the current gearbox assembly in 3D.*

## Project updates

- [A push-push mode switch in the steering wheel](updates/wheel-mode-switch.md)
- [The arcade I/O controller in 3D](updates/io-controller.md)

## Making it fit the cabinet

In V2 I replaced the large spur-gear pairs with timing belts and off-the-shelf pulleys. The bearings sit directly in split walls. I can remove the caps and lift the shafts and belts out together for service.

That brought the modeled gearbox envelope down from **5.23 L to 1.61 L**, about **69%<img src="photos/nice.svg" width="21" height="9" alt="(nice)"> smaller**, measured with the wheel excluded and the protruding shafts included. The next mechanical question is how the clutch feels in hand when those two screws pick up the rear stage.

## How the wheel changes modes

The idea is to leave the encoder connected to the wheel all the time. For *Pole Position*, the rear gear train stays disengaged. The encoder counts movement in either direction, so it makes no difference how many times the wheel has already gone around.

For *OutRun*, I slide the 8 mm center shaft toward the back of the cabinet. Two socket-head screws sit side by side in that shaft. When the slots in the surrounding aluminum tubes line up, the screw heads bridge the slots and lock the tubes together. Now turning the wheel also turns the steering potentiometer and the rear stop. The stop meets a bumper at either end of travel.

<img src="photos/clutch-cycle.gif" width="840" alt="Looping wheel-off CAD animation with a clutch close-up: two free turns each way, engagement, two left-right sweeps, then release at center">

*With the clutch open, the rear stop stays still through two full turns each way. Watch the screw heads slide back at center: the rear stop follows for two left-right sweeps, then the clutch releases and the cycle repeats.*

I can run the wheel, engage the clutch, and steer from stop to stop in the CAD viewer. **I haven’t built or physically tested the clutch yet.** The metal shafts and printed gears in the bench photos are from the earlier assembly.

## Still to design and test

- **Encoder and potentiometer gear ratios** — I want to find off-the-shelf gears that give the encoder enough counts per wheel turn and let the potentiometer use its range between the steering stops without hitting its own end stops.
- **Clutch return and retention** — I still need to design the spring that returns the center shaft to its disengaged position and a way to hold the shaft back when I want the clutch to stay engaged.
- **Automatic mode selection** — The tail of the center shaft might be able to press and hold a momentary switch while the clutch is engaged. I want to test whether that switch can select the USB controller’s steering mode automatically as I engage and release the clutch.
- **Gas and brake pedals** — I still need to design how each pedal moves its potentiometer.

## V1 test prints

<img src="photos/printed-gearbox.jpg" width="300" alt="The printed gearbox viewed from above, with the steering wheel at the front"> <img src="photos/gear-trains.jpg" width="300" alt="Closer view of the original spur gears and shafts behind the wheel">

*The earlier gearbox I printed. The close-up shows the two gear trains behind the wheel.*

## What the emulator sees

I built the controller around a Seeed XIAO M0. It registers as a standard USB HID joystick, so it should work with the built-in drivers on Windows, macOS, and Linux. I’ve confirmed that Linux recognizes the board. On the electronics prototype, I flip a switch by hand to change between Pole Position and OutRun. Its position determines which steering input the controller sends.

- **Pole Position** uses the encoder as a relative USB dial. The game gets the amount and direction of movement since the last report.
- **OutRun** uses the potentiometer as the joystick’s X axis. The game gets a wheel position from 0 to 1023.

The gas and brake each have a potentiometer input. The controller reads the gas in both modes and reports it on the joystick’s Z axis. In OutRun mode it also reads the brake and reports it on the Rz axis.

<img src="photos/usb-controller.jpg" width="660" alt="The USB controller wired to rotary controls, switches and arcade buttons on the bench">

*The controller and cabinet wiring on the bench. The same USB connection carries steering, pedals, and buttons.*
