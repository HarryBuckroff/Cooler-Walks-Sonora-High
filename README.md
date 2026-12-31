# Cooler Walks to Sonora High School
**South Palm Street is the first priority for shade trees. It runs along the school front, and tree canopy covers only 0.6% of the area within 30 ft of its centerline.**


<img src="cooler_walks_final_map.png" alt="Map of tree canopy near Sonora High School" width="700">

## Which streets near Sonora High School need shade trees first?

**The question:** Good urban design starts with the people who walk. [Designing Streets for Kids](https://globaldesigningcities.org/publication/designing-streets-for-kids/) (Global Designing Cities Initiative) asks cities to plan streets around children, and I wanted to bring that idea to a high school, where I saw fewer examples. Students at Sonora High walk along wide, busy streets with little shade. Which of those streets should get trees first? The answer is for La Habra Public Works, which decides where to plant.

**The data:** Canopy height from Meta and World Resources Institute (2020 imagery) and streets from OpenStreetMap (October 2026), within one mile of the school.

**What I did, and what the AI did:** I prepared the data in QGIS, chose the corridors, measured their canopy and designed the map. Claude, an AI assistant, guided me, calculated the first street ranking and helped write this text.

**What I found:** The main streets beside the school have almost no shade where students walk. Within 30 ft of the centerline, canopy covers just 0.1% of East Lambert Road and 0.6% of South Palm Street. Palm looks greener at 82 ft (15.11%), but nearly all of that canopy is set back from the street. Lambert is lowest at both distances. I still put Palm first, because it runs along the school front, where students arrive and leave. Lambert comes second. East La Habra Boulevard comes third, because it has more canopy than Lambert at both distances (2.8% within 30 ft and 11.21% within 82 ft).

### What the streets look like

<img src="photo_south_palm.jpg" alt="South Palm Street in front of Sonora High School, lined with tall palms" width="550">

*1. South Palm Street, along the school front. The tall palms give people walking very little shade.*

<img src="photo_lambert.jpg" alt="Wide intersection at Lambert Road with little shade on the corners" width="550">

*2. Lambert Road at Palm Street. The street is wide, and there is little shade on the corners where students wait to cross.*

<img src="photo_la_habra_blvd.jpg" alt="Corner of Palm Street and La Habra Boulevard with palms and yellow crosswalks" width="550">

*3. La Habra Boulevard at Palm Street. There are palms near the corner, but they give little shade to students waiting on the sidewalk.*

Photos by Harry Buckroff. License plates are blurred.

### Checks and limits

**What I checked:** Street counts, units, projection and buffer width. Study-area canopy was 8.9%, against Tree Equity Score's 4% for one nearby block group. Both are low, but cover different areas.

**The limits:** The imagery is from 2020, and about 5% of the area has no canopy data. I measured trees, not heat or student numbers. Putting Palm first is my judgment, not only the ranking.

## Methodology

**1. Data.** Tree canopy height comes from Meta and World Resources Institute, High Resolution Canopy Height Maps v2 (2020 imagery, CC BY 4.0). Streets come from OpenStreetMap (accessed October 29, 2026, ODbL). I worked in QGIS 3.44 using NAD83 / California zone 6 (EPSG:2230).

**2. Preparing the streets.** I clipped the streets to one mile around the school, which took them from 2,849 segments to 1,620. I kept public streets people can walk along (589) and left out separate sidewalk lines to avoid double counting. Then I kept the main streets (268). That step dropped Palm Street, which OpenStreetMap labels as residential, so I added it back (280).

**3. First ranking.** Claude, an AI assistant, calculated canopy within 30 ft of the centerline for each main street inside the study area. This shows shade close to the street.

**4. Choosing the corridors.** I kept the corridors short and close to the school, because a city has a limited budget and the school is the focus. Students come from different directions, but their routes meet near campus, so trees there can shade more students. South Palm Street runs along the school front and connects East La Habra Boulevard to the north with East Lambert Road to the south, so new shade could form one connected route. Short corridors also give the city a realistic first phase that it could extend later.

I chose these streets from the map and from what I have seen as someone who knows the area, not from student counts.

**5. Measuring the corridors.** In QGIS, I drew a buffer of 25 m (82 ft) on each side of each corridor. I counted canopy 3 m (about 10 ft) or taller as tree cover, then used Zonal Statistics to find the percent covered. This wider distance also includes trees set back from the street.

<img src="method_buffer_south_palm.png" alt="QGIS view of the corridor buffers around Sonora High School, drawn over tree canopy" width="550">

*How I measured: the dark outlines are the 25 m buffers around each corridor, and green shows tree canopy (darker green is taller). Canopy: Meta & World Resources Institute, High Resolution Canopy Height Maps v2 (imagery 2020), CC BY 4.0. Streets: © OpenStreetMap contributors, ODbL. Basemap: OpenFreeMap © OpenMapTiles, data from OpenStreetMap.*

| Corridor | Within 30 ft (whole street in study area) | Within 82 ft (corridor) | Priority |
| --- | --- | --- | --- |
| South Palm Street | 0.6% | 15.11% | 1 |
| East Lambert Road | 0.1% | 5.78% | 2 |
| East La Habra Boulevard | 2.8% | 11.21% | 3 |

East La Habra Boulevard comes third because it has more canopy than Lambert at both distances. From what I have seen, its south side has some canopy and its north side has much less. I did not measure the two sides separately.

I also measured two short pieces of Palm Street beyond these corridors. All five results are in [final_corridor_canopy.csv](final_corridor_canopy.csv).

**6. Quality checks**
- Checked two gaps in the canopy data. Neither overlaps a street in the analysis.
- Found that Palm Street had been dropped by the main-street filter, and added it back.
- Checked street counts, units and projection.
- Measured the final buffer on the map to confirm 25 m on each side.
