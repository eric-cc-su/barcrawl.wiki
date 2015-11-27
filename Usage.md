Web Application
===
1. Input starting address
2. 
    - Input the names of cities to travel to OR 
    - leave the field blank, press `skip` and input the number of bars to visit
3. View route


Python Program
===
In terminal/command console:
`python barcrawl.py`

## Process - Python Application
1. The user inputs the origin city
2. The origin city coordinates are looked up via Google Geocode API and saved in a list (AKA `locations`)
3. The user inputs a list of cities to visit (AKA `cities`)
4. For every city in `cities` the Yelp API is called to find the top bar in each city
5. Pairs are generated in numerical order and Google Directions API is used to find the distance and route duration between cities. Direction is not taken into account, therefore 0 -> 1 and 1 -> 0 will only be queried once.
6. Each pair is saved in a dictionary (AKA `pairings`) in the format:

    `{'0-1': {'distance': int (meters), 'duration': int (seconds)}}`

7. Optimal path algorithm is implemented