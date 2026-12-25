# ERP The Game

**Run a transport company before your first job.** A game by Dumitru Batrinescu.

![The title screen: a red container above the yard in Hamburg](images/title.jpg)

A free learning simulation for Windows. It is your first day as a transport engineer at Hafenmöwe, a small warehouse on the Hamburg waterfront. Orders come in, trucks wait at the dock, and your boss, Albert Dinkelhaus, expects every figure on every paper to match.

In a textbook, orders, stock, trucks, papers and customers each get a chapter. Here they all arrive on the same morning. An ERP is the software that holds them together, and you learn how it works by using one.

**[Download the latest version](../../releases/latest)** · no installation · no account · works offline · English, French, Romanian

## Who it is for

- Students of logistics, transport, business or IT
- People at the start of their career, before the first real order lands on their desk
- Teachers and trainers who want something their class can try
- Anyone who learns complex things by doing them

## What you do

1. **Read the order.** What, how much, where to, by when.
2. **Plan the trip.** Your own truck, or a carrier by road, rail, sea or air.
3. **Load the truck.** Weight, balance, what may stand next to what, who gets unloaded first.
4. **Check the papers.** 240 boxes on the order, 204 on the delivery note: one swapped digit stops a truck.
5. **Send it off.** Then the phone rings: a blocked road, a rail strike, a closed canal, a pallet that tipped over.

If something goes wrong, the game shows you what it was and why it matters. Every mission ends with three things worth remembering.

| | |
|---|---|
| ![The yard with trucks at the docks](images/yard.jpg) | ![A purchase order and what it brings](images/orders.jpg) |
| ![Planning board with a long trip and the driver's breaks](images/planning.jpg) | ![Loading plan with the centre of gravity](images/loading-plan.jpg) |
| ![Two papers compared: 240 boxes and 204 boxes](images/papers.jpg) | ![A blocked road on the map and the two ways out](images/map.jpg) |
| ![Offers by train, truck, ship and plane](images/carriers.jpg) | ![Emissions by means of transport](images/emissions.jpg) |

## What is in it

- 25 missions on three levels, a generated order of the day, and a free mode with new orders every morning
- 118 cities and 112 customers, from Hamburg to a station in Antarctica
- A company that grows: more vehicles, trained drivers, new regions, a bigger yard
- CO₂, NOx, fine dust and SO₂ for every trip, with reports you can print or open in Excel
- A glossary of 60 terms, seasons, weather and a Christmas mode

## How to play

1. Download `ERP-The-Game-1.0-Windows.zip` from the [releases page](../../releases/latest) and unzip it.
2. Double-click `ERP The Game.exe`.
3. Windows may show "Windows protected your PC", because the file has no paid certificate. Click **More info**, then **Run anyway**. If you want to be sure the file is the original one, compare its SHA-256 code with the one on the release page. On Windows 11 computers where Smart App Control is on, that button is missing and the game cannot start.
4. Start with **Your first day**. Albert shows you around.

You need Windows 10 or 11 (64-bit), 4 GB of memory, graphics with OpenGL 3.3 or Direct3D 11 (most computers from about 2012 on) and about 150 MB of space. There is no version for Mac, Linux or phones. On a slow computer the game lowers its graphics by itself.

| Key | |
|---|---|
| Esc | Menu: save, settings, language |
| Space | Pause |
| 1, 2, 3 | Time at 1×, 10×, 60× |
| N | Skip to the next event |
| C, H | Computer, map |

## For teachers and trainers

You can use the game in class for free. In **Settings**, set the missions to **All open** and jump straight to the topic you need: first documents, groupage, dangerous goods, customs, CO₂ limits, a closed Suez Canal. The Junior level explains every step, the Manager level keeps quiet.

## What is real and what is not

Driving times, weight limits, licences, axle loads and emission factors come from public sources: German and European law, published standards and environmental agencies. Some things are simpler than in real life, so that the game stays playable. It is a teaching aid, not legal or professional advice.

All companies, customers and people in the game are invented. So is Hafenpult, the software on your office computer: it was designed for this game and is not affiliated with, or modelled on, any commercial product.

## How it is built

![The same yard, half as you see it in the game, half as wireframe](images/wireframe.jpg)

Godot 4.8 and about 51,000 lines of GDScript. There are no imported 3D models: trucks, cranes and people are built by code. Before a release, a robot plays every mission on all three levels.

## Privacy

The game does not go online and collects nothing. Your progress stays in `%APPDATA%\Godot\app_userdata\ERP The Game`. Reports you export go to `Documents\ERP The Game`.

## Licence

© 2026 Dumitru Batrinescu. Free to play, to share and to use in teaching. Not for sale. The details are in [LICENSE](LICENSE); the engine, fonts, icons, sounds and map data are listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

Found a mistake? Please open an [issue](../../issues) and say what you were doing when it happened.
