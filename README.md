# EventMirage simulator

An interactive 3D simulator of a display (an LED TV or a DLP projector) seen by an event camera (Prophesee EVK4 or GENX320): the display's flicker, the events it makes, and passing street traffic.

Online: https://ambient-intelligence-lab-umich-eecs.github.io/EventMirage-Page/sim/

- `sim/`: the simulator, built files only. Open `sim/index.html` in desktop Chrome; it also runs from disk without a server.
- The display's events come from models fitted to recordings. The street traffic's events come from a generic event-camera pixel model that is assumed, not fitted to any recording; the page says so.
- Made for a desktop screen and a dedicated GPU; busy traffic on the EVK4 is the heaviest setting.
