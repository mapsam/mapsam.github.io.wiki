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

### Britta Ricker, Education in a changing GIS landscape

* How did she get into the mapping world? She didn't know about it as a younger kid/adult. When she was deciding what to do she sought out a skill - not a specific one, but a trade. She wanted to do international development, but found mapping through an academic mentor.
* GIS is an exciting realm to be teaching in because the landscape is constantly changing. This means we will always need more people to help us map it.
* The technology in the mapping world is constantly changing. Now more and more people have access to these technologies
* The thing that remains constant: gathering an inventory of spatial information to reveal "unknowns" or patterns in the world and make decisions
* Another constant: the challenge of teaching GIS.
* We love OSM because of the invitation to participate in the process. Everyone has an opportunity to participate in the entire spectrum of spatial data.
* OSM can be used as a tool to learn about the GIS process, but also to involve them in the creation of data in the world, which make them understand the tool.

How do we develop curriculum to prepare students to get jobs?

* build on what the student already knows, but how do you do this with so many different backgrounds in the GIS world
* * "I was afraid to get out of my GIS toolbox" and was intimidated to enter the programming world, but found that entering through her understanding of maps (changing a `lat`/`lng` pair in javascript) was helpful
* Users of GIS as a pyramid:
* * base: Basic user: comfortable with using a map and getting information from it
* * middle: Traditional GIS students: can make maps, gather data, do analyses
* * top: CyberGIS Experts: those with the programming knowledge to continue to build
* But maybe instead of a pyramid, we are a merry-go-round. We are all helping and contributing to a larger entity

**Goal: attract new (and more) mappers!**

* we need all of the different actors in the mapping world to make sure it keeps moving forward. But we aren't always sure that the others exist - *we need to remember!* - recognize that each person has a unique role in the mapping world
* if we don't recognize the entirety of the mapping world, the map becomes just a reflection of ourselves
* how can we get more mappers? Engage students, listen to them, understand what makes them excited, and point them into the right resources for continued education
* don't build a curriculum on strict, immovable examples and data - you need to be able to learn to structure a project on your own, find data on your own

### Drishtie Patel, Missing Maps

* What is missing maps? Mapping the most vulnerable places in the world. Starting in areas where they already have projects through their partners (Red Cross, HOT
* Core ethics: open, respectful, building local capacity. Want to prioritize people over data
* 