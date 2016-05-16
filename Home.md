#Welcome to Location Comparison

###Introduction
Location comparison is, as the title suggests, an application for comparing locations based on: travel mode, distance and duration of travel. The application also simultaneously displays multiple locations and directions (optional) on a map.

###Usage
1. Create text files of 1 address/line for source and destination locations. Alternatively, addresses can be entered manually into the table. 
1. Upload text files by clicking the up arrow beside Source and Destination column headers.
1. Select the desired travel mode (Car, Bike, Walk, Transit). 
1. Select which routes should be displayed on the map.
1. Click Submit.
1. Analyse results in table or export table to excel via "Download" button.

###Use Case
As a student, I am constantly moving. An important consideration when finding a place to live (source) is the travel time to frequently visited places (destination) e.g. school, work, grocery store, laundry room, gym, friends... Location comparison allows you to compare how N potential sources compare to M destinations, without doing N*M individual google maps searches. Instead, upload a list of M destinations (constant) and for each source (N); enter the source and click submit. This operation has complexity O(N) instead of O(NM).

###Other Uses
Some other examples for how Location Comparison could be use:
* Given a list of rinks, which are within a 15 min ride from home?
* How does driving, biking, busing, walking to work compare? (on the same map)
* You need to go to the grocery store and an electronics store, which set of grocery and electronics stores are closest together?