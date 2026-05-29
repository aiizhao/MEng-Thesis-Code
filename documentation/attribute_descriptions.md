
## `build_attributed_dual_graph.ipynb` Road Segment Attributes

### Overview

For a given street network within a certain region, after deriving `G_primal` and `G_dual`, all buildings within the same region are retrieved from OSM. 

1. For each building, we first derive the geospatially closest street edge represented by a directed
edge in `G_primal`, using the shortest geodesic distance from any point on the polygon boundary of the building footprint to any point on the linestring geometry of the street edge.
2. We then assign each buildings to a unique road segment represented by a node in `G_dual`. The difference between one-way and two-way streets is accounted for. For non-residential two-way streets, which are split into two directional segments in the dual graph, buildings are assigned to the directional segment that would logically serve them; we implement a geometric check to determine which specific directional segment u → v or v →
u a building is situated alongside, ensuring that a building is always mapped to a segment
from which it can be accessed.
3. Each road segment in the dual graph is then assigned a set of attributes, either directly from OSM data or derived from surrounding building information. If an attribute cannot be derived for a given road segment, its value is set to `NaN`. 

| Attribute Name | Type       | Short Description                                                                          |
|----------------|------------|--------------------------------------------------------------------------------------------|
| `highway`        | Categorical | Road classification: primary, residential, etc.                                         |
| `maxspeed`       | Numerical  | Maximum speed limit of the road segment in mph.                                           | 
| `width`          | Numerical  | Width of the road segment in meters.                                                      | 
| `is_oneway`      | Categorical | Indicates if the road segment is one-way.                                                 |           
| `building_count` | Numerical  | Number of buildings mapped to the road segment.                                           |                     
| `land_use`       | Categorical | Classification of surrounding land use: commercial, residential, etc.                   | 
| `parking_dist`   | Numerical  | Average distance to closest street parking for mapped buildings in meters.                | 


### Description

- **`highway`** [Categorical]
    *   **Values:** `motorway`, `trunk`, `primary`, `secondary`, `tertiary`, `residential`, `service`, `unclassified`, other less common categories also possible; `NaN` if cannot be determined.
    *   **Details:** Taken directly from OSM's `highway` tag. When converting primal graph edges to unique segments, if a segment has multiple `highway` tags in a list, the first value is typically taken as the primary classification to ensure a single categorical value.

-  **`maxspeed`** [Numerical]
    *   **Values:** Non-negative float; `NaN` if cannot be determined.
    *   **Details:** Derived from OSM's `maxspeed` tag. Extracts the first numerical value found in the retrieved string, e.g., '25 mph' becomes 25. Speeds are converted to mph.

-  **`width`** [Numerical]
    *   **Values:** Non-negative float; `NaN` if cannot be determined.
    *   **Details:** Derived from OSM's `width` tag. Extracts the first numerical value found in the retrieved string, e.g., '20 m' becomes 20. If no `width` data is available, falls back to estimating width using lane count taken from the `lane` tag multiplied by 3.0 meters per lane. Distances are converted to meters.

-   **`is_oneway`** [Binary]
    *   **Values:** `True`, `False`.
    *   **Details:** Derived from OSM's `oneway` tag.
        *   For truly one-way primal edges, `is_oneway` is set to `True`.
        *   For two-way streets classified as **residential** -- `residential`, `living_street`, `unclassified` -- they are merged into a single segment with `is_oneway` set to `False`.
        *   For two-way streets classified as **non-residential**, they are split into two distinct directional segments -- forward and reverse -- and *both* of these resulting dual segments have their `is_oneway` attribute set to `True` because they represent a single direction of travel within the dual graph context.

-   **`building_count`** [Numerical]
    *   **Values:** Non-negative integer.
    *   **Details:** Count of buildings mapped to the road segment. Each building is mapped to the closest road segment from the boundary of its building footprint.

-   **`land_use`** [Categorical]
    *   **Values:** `mixed_use`, `commercial`, `industrial`, `university`, `hospital`, `mall`, `residential`; `NaN` if cannot be determined.
    *   **Details:** Derived from the types and counts of buildings mapped to the road segment. Building types taken directly from the `building` tags from OSM, are aggregated per edge. Common building type tags are mapped to a one of the listed categories.
         ```
        UNIVERSITY_BUILDINGS = {'university', 'college', 'dormitory', 'school'}
        HOSPITAL_BUILDINGS = {'hospital'}
        MALL_BUILDINGS = {'mall'}
        RESIDENTIAL_BUILDINGS = {'house', 'residential', 'apartments', 'detached', 'semidetached', 'terrace'}
        COMMERCIAL_BUILDINGS = {'commercial', 'retail', 'office', 'supermarket', 'shop', 'hotel', 'theater', 'station'}
        INDUSTRIAL_BUILDINGS = {'industrial', 'warehouse', 'factory', 'farm'}
        ```
        1. If at least one university building is mapped, land use is `university`.
        2. Else, if at least one hospital building is mapped, land use is `hospital`.
        3. Else, if at least one mall building is mapped, land use is `mall`.
        4. Else, if the ratio of the count of the most common category to the total number of
        buildings mapped to the road segment is over a set threshold of 0.40, set land use
        accordingly: `residential`, `commercial`, `industrial`.
        5. Else, set land use to `mixed_use`.
        6. As a fallback, if a road segment has no buildings with known building type mapped, but
        the highway type of the road itself is `residential`, also set land use to `residential`.

-   **`parking_dist`** [Numerical]
    *   **Values:** Non-negative float.
    *   **Details:** Average geodesic distance to the closest street parking option for buildings mapped to the road segment. We filter
for edges in the primal graph where parking is explicitly permitted, typically tagged as at least
one of `parking:both=yes`, `parking:left=yes`, or `parking:right=yes` in OSM, or assumed
to be available, as with residential streets. Each building is then associated with the
geospatially closest parking-enabled edge. Due to the lack of consistent tagging for building
entrance locations in OSM, the distance measure used is the shortest geodesic distance from
any point on the polygon boundary of the building footprint to any point on the linestring
geometry of the street edge.
