### State of the Geocoder

**Harish Krishna**, Mapzen [@harizh](http://twitter.com/harizh)

* nodes without names: many of them exist and they aren't terribly helpful. There isn't a real workaround, other than prompting the user at node creation time to "guess the park name"
* there are 7,000,000 + non-unique nodes in the database (shared geography). The solution here is to dedup the data by consolodating tags into one node. This is expensive but pretty necessary. *Solution*: make sure there are warnings at node creation time if geometry is shared
* consistency: misspelled tags, misused key/values, more than one way of expressing a feature. *Solutions*: add maproulette task, mapping parties, bots to fix typos in tags
* address tags add structure to street names, they are important for address parsing - [these are the key counts](http://taginfo.openstreetmap.org/search?q=addr) for the `addr` tag - they should hypothetically all be matching but that's not realistic
* `addr:interpolation` is critical for address geocoding, but very low coverage at present

**Rahul Maddimsetty**, Foursquare [@rahulpratapm](http://twitter.com/rahulpratapm)

* What will it take to make OSM more competitive with proprietary mapping data?
* data quality/quantity comes with the developed world
* "anyone can build an 80% geocoder" - unambiguous, fully-qualified, boring queries. The last 20% takes a lot longer
* building features into engine: fuzzy matching, hacks around regional/special cases
* what makes a geocoder weep? distinct address ranges for each name, 3 x 2 city/postal code context, some of this is poorly modeled in TIGER import
* the ease of tagging in OSM is great, but it has implications on the geocoder - makes the map great for rendering and routing the visual world. Geocoding requires **unseen address ranges**, city/postal code contexts. The problem with the unseen features is that they are established by authority, which means it is all based on bureaucracy
* current import guidelines actively discourage anything that is non survey-able. Parcels are "not useful on a map" because they aren't visible, but this would help geocoding
* separate the core from meta data to make sure geocoders can fuzzy search
* he doesn't buy the argument "it's hard to get mappers to care about relations" - there are no returns on creating data for geocoding. We shouldn't even try to get the community to start caring about this, and instead write bots to start editing our data!
* geocoders have a tough time because they directly expose the underlying data