# tagdynamics.org

## Background on OpenStreetMap data

The raw data for [OpenStreetMap](https://openstreetmap.org) is a database containing three types of objects: nodes, ways, and relations.

- A **node** (or a point) describes a (latitude, longitude)-point on the map. This can eg. be used to model a lampost.

- A **way** is a list of nodes forming a line or a closed polygon (area). Used eg. to model a road or a building outline.

- A **relation** describes a relationship between objects (nodes, ways, relations). A relation can eg. be used to describe that turning from one road to another is not possible.

The meaning of map elements are described using key-value **tags**. For example, the tags  `{"amenity": "bench", "backrest": "yes"}` could specify that a node is a bench. 

All map elements on the OSM are **versioned** and **timestamped**. So each edit creates a new version of a map element with updated data. Similarly, objects are **deleted** by creating a new version with a visible flag set to false. Thus, any changes or deletes can be reverted.

## Tags on the OpenStreetMap

Tags like `{"amenity": "bench", "backrest": "yes"}` can be entered free-form and are not enforced by any standard or UI. The OSM wiki does list common tags and their intended use. For an example directory, see eg. [OSM-wiki](https://wiki.openstreetmap.org/wiki/Key:amenity). However, such documentation may not exist for all tags. Or it may be dated, incomplete or unclear when compared to how tags are actually used. 

The [TagInfo](https://taginfo.openstreetmap.org/) website gives various tag statistics based on the latest snapshot of OpenStreetMap. However, as demonstrated in my 12/2015 [blog post](http://matiasdahl.iki.fi/2015/finding-related-amenity-tags-on-the-openstreetmap), much more refined analyses can be done if one use the full history of the OSM data. In this blog post I studied tag transitions among `amentiy` tags. For example, if an  `amenity=cafe`-tag is edited into an `amenity=bar`-tag this likely implies that there is some relation between the tags. By mining all the transitions in the OSM history one can find the most common tag transitions and draw graphs like this:

![](http://matiasdahl.iki.fi/assets/2015/finding-related-amenity-tags-on-the-openstreetmap/osm-strong-crop.png)

(Image from above blog post using data from the OpenStreetMap project as of 8/2015, © OpenStreetMap contributors. The OSM data is available under the ODbL. The codes for drawing this graph is linked from the blog post.)