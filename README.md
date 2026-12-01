# Toonstruck Archipelago Tracker

Toonstruck [Archipelago](https://archipelago.gg/) tracker pack for [PopTracker](https://github.com/black-sliver/PopTracker/).

<img width="1737" height="978" alt="poptracker_ujBPPpeA5R" src="https://github.com/user-attachments/assets/2f1d228a-087a-40e9-ad38-c21473ce94e2" />

## Installation

Download this folder from GitHub and place it into your poptracker/packs folder.


## Detail-map prototype

This prototype adds a **Cutopia Town** tab. Its map image is currently a temporary copy of the Overworld image (`images/maps/Cutopia-Town-PLACEHOLDER.png`). Replace that file with your chosen detailed Cutopia Town map, then reposition the eleven sample markers to the correct pixel coordinates. The coordinates are placeholders.

The Overworld's Cutopia Town marker references the same individual check sections used by the detail-map markers, so each check should retain a single tracking state.


## Cutopia Town grouped-map prototype

The Cutopia Town detail map now displays five grouped markers: Tavern, Town Center, Bakery, Costume Shop, and Arcade. Each group contains the original individual checks as child locations. The group marker aggregates its checks; the individual check definitions and access rules are retained. AP location mappings were updated to follow the new hierarchy. Replace `images/maps/Cutopia-Town-PLACEHOLDER.png` with your chosen map image and adjust the five group coordinates in `locations/locations.json`.


King Hugh's Castle prototype: the castle is available as a top-level tab with nested tabs for Castle Front Door, Castle Entrance Hall, King Hugh's Bedroom, and Trophy Room. The room maps currently use placeholder images; replace them with the real room maps and adjust marker coordinates. Group markers reference the original individual check sections, so the AP location mapping remains unchanged.


## Expanded map structure

The tracker now includes individual detail maps for the listed regions. Every check is represented by its own marker on the corresponding map. The Overworld map configuration and its existing marker coordinates are preserved. `Scarecrow's Field: Corn Cob` intentionally has two separate markers on the Scarecrow's Field map. All newly added map images are placeholders and should be replaced with the appropriate room/area artwork; marker coordinates are provisional.
