# Third party asset notices
Bundled original IBM Plex Sans Arabic and Inter font files: SIL OFL 1.1. Full copyright/license texts: app/assets/fonts/Plex-OFL.txt and Inter-OFL.txt. Upstream: https://github.com/google/fonts/tree/main/ofl/ibmplexsansarabic and https://github.com/google/fonts/tree/main/ofl/inter. Lucide 0.257.0 font: ISC (Feather portions MIT), full notice app/assets/fonts/Lucide-LICENSE.txt. Selected codepoint mapping uses standard Flutter IconData. No paid font or remote font fetch at runtime. Transitive dependencies and original launcher art still require full release license review.

## Editorial images in iteration 3
- dining.jpg: Lebanese style hummus, Beyrouthhh, CC BY 3.0, https://commons.wikimedia.org/wiki/File:Lebanese_style_hummus.jpg ; displayed cropped; https://creativecommons.org/licenses/by/3.0/ . Attribution shown in the in-app About & licenses page.
- hero_play.jpg: Scudamore Field at NKU Soccer Stadium 2024, Kithira, CC0 1.0; https://commons.wikimedia.org/wiki/File:Scudamore_Field_at_NKU_Soccer_Stadium_2024.jpg ; resized JPEG.
- National flag images: Saudi Arabia, UAE, Kuwait and Bahrain via Wikimedia Commons national flag files (public-domain/simple national insignia); Oman CIA Factbook 2004 public-domain PNG. Qatar and Jordan rendered from national designs. Flags are country selectors only, not endorsements. National-symbol rules may apply separately from copyright.
- Removed two unused editorial images whose source rights were unverified.

Country geometry: Natural Earth, 1:10m Admin 0 Countries, public domain. Subset of JO, QA, SA, AE, OM, BH and KW from https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_10m_admin_0_countries.geojson. Approximate boundaries for discovery only.

## Maps and public place data
Map data: © OpenStreetMap contributors, ODbL 1.0 (https://www.openstreetmap.org/copyright). Standard tiles: https://operations.osmfoundation.org/policies/tiles/. Overpass public endpoint: https://overpass-api.de/. Free pilot only; outside listings are independently contributed and are not verified or exhaustive. Do not bulk download or prefetch. flutter_map (BSD-3-Clause) and latlong2 (Apache-2.0) license texts are included in Flutter's bundled licenses.

## Regional OSM place/street index
Source extracts: https://download.geofabrik.de/asia/jordan.html and https://download.geofabrik.de/asia/gcc-states.html. The separate derived index is licensed ODbL 1.0, https://opendatacommons.org/licenses/odbl/1-0/; attribution to OpenStreetMap contributors https://www.openstreetmap.org/copyright. Public machine-readable copy: https://al-mukhtar-api.onrender.com/v1/map/dataset . It contains only map features, never Mukhtar user data. The index is a dated snapshot, not a complete business register; exclusions and name requirements apply. See backend/tools/build_osm_index.py to reproduce or refresh it. Maps background tiles remain subject to OSM standard tile policy.

## Additional discovery photography
- cafe.jpg: Cafe interior - San Francisco, CA, Daderot, CC0 1.0. https://commons.wikimedia.org/wiki/File:Cafe_interior_-_San_Francisco,_CA.jpg
- indoor.jpg: Inner sports hall, Jupiter115, CC0 1.0. https://commons.wikimedia.org/wiki/File:Inner_sports_hall.jpg
- market.jpg: Fruit section of a grocery store, Alabama Extension, CC0 1.0. https://commons.wikimedia.org/wiki/File:Fruit_section_of_a_grocery_store.jpg
- equipment.jpg: Basket balls, WXchaser, CC0 1.0. https://commons.wikimedia.org/wiki/File:Basket_balls.jpg
- hashem.jpg: Hashem Restaurant Amman 1, Freedom's Falcon, CC BY-SA 3.0, 2014. https://commons.wikimedia.org/wiki/File:Hashem_Restaurant_Amman_1.jpg ; resized derivative licensed CC BY-SA 3.0: https://creativecommons.org/licenses/by-sa/3.0/
- albidda.jpg: Al Bida Park, Westbay Doha, Qatar - panoramio, Jaseem Hamza, CC BY 3.0, 2013. https://commons.wikimedia.org/wiki/File:Al_Bida_Park,_Westbay_Doha,_Qatar_-_panoramio.jpg ; resized JPEG, https://creativecommons.org/licenses/by/3.0/
CC0 legal text: https://creativecommons.org/publicdomain/zero/1.0/. Category artwork is illustrative, not photography of any specific indexed place; Hashem and Al Bidda photos are archival, not current conditions.
