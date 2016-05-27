Welcome to the CS325_Project4 wiki!

[nick] 2016/5/26 updates:

Switched program from asking for file name to user specifying filename in a command line parameter. For example, now to run the program for the example text: tsp_example_1.txt, a user would type project04 tsp_example_1.txt. I got tired of typing ‘tsp_example_1.txt’.

Created runRandom() method. This will create a path based on a random algorithm.

I created a struct hierarchy for storing our data It includes:
Struct TourStruct – this includes embedded structs: Cities & Paths. It also includes fields for tracking totalDistance and the lengths of the embedded arrays.

Cities – Embedded struct that holds information from the input file including:
City ID
City x coordinate
City y coordinate

Paths – Embedded struct that holds information on the tsp path. It includes:
cityA – start city
cityB – end city
distance – Distance calculated from cityA to cityB
 
When passing the tour struct into a method like runRandom(), you can access the elemtent like:

Tour ->city[0]->id – this will pull the id of the first city in the city array.