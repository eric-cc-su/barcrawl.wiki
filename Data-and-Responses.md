## Data Structures
### locations
This is the list of location coordinates. Each item is a tuple where the `bar_id` is the id of the location's database entry. A `bar_id` is only given for locations that have been looked up with the Yelp API. Therefore origin addresses or any custom addresses are given a `bar_id` of 0 to indicate that it is not a bar.

    locations = [
      (bar_id, 'latitude,longitude'),
      (bar_id, 'latitude,longitude'),...
    ]
### prettyLocations
This is the list of user-friendly locations. Each item is a string.

    prettyLocations = [
      'Bar Name, Street Address, City, ZIP',
      'Bar Name, Street Address, City, ZIP',...
    ]

## Sample Responses
### Yelp

    {u'categories': [[u'Dive Bars', u'divebars']],
    u'display_phone': u'+1-617-654-9944',
    u'id': u'biddy-earlys-boston',
    u'image_url': u'http://s3-media2.fl.yelpcdn.com/bphoto/MAI85AyMSV41pGDIRFsHtA/ms.jpg',
    u'is_claimed': True,
    u'is_closed': False,
    u'location': {u'address': [u'141 Pearl St'],
                 u'city': u'Boston',
                 u'coordinate': {u'latitude': 42.3546486,
                                 u'longitude': -71.0537415},
                 u'country_code': u'US',
                 u'cross_streets': u'High St & Purchase St',
                 u'display_address': [u'141 Pearl St',
                                      u'Financial District',
                                      u'Boston, MA 02110'],
                 u'geo_accuracy': 8.0,
                 u'neighborhoods': [u'Financial District'],
                 u'postal_code': u'02110',
                 u'state_code': u'MA'},
    u'mobile_url': u'http://m.yelp.com/biz/biddy-earlys-boston',
    u'name': u"Biddy Early's",
    u'phone': u'6176549944',
    u'rating': 4.5,
    u'rating_img_url': u'http://s3-media2.fl.yelpcdn.com/assets/2/www/img/99493c12711e/ico/stars/v1/stars_4_half.png',
    u'rating_img_url_large': u'http://s3-media4.fl.yelpcdn.com/assets/2/www/img/9f83790ff7f6/ico/stars/v1/stars_large_4_half.png',
    u'rating_img_url_small': u'http://s3-media2.fl.yelpcdn.com/assets/2/www/img/a5221e66bc70/ico/stars/v1/stars_small_4_half.png',
    u'review_count': 162,
    u'reviews': [{u'excerpt': u"You honestly can't go wrong with $2 PBRs and $6 shots. I can't say I remember much of my experience here, but goddamn did they have amazing onion rings. The...",
                 u'id': u'YzznYPDMofGOuLcnNlY1uQ',
                 u'rating': 5,
                 u'rating_image_large_url': u'http://s3-media3.fl.yelpcdn.com/assets/2/www/img/22affc4e6c38/ico/stars/v1/stars_large_5.png',
                 u'rating_image_small_url': u'http://s3-media1.fl.yelpcdn.com/assets/2/www/img/c7623205d5cd/ico/stars/v1/stars_small_5.png',
                 u'rating_image_url': u'http://s3-media1.fl.yelpcdn.com/assets/2/www/img/f1def11e4e79/ico/stars/v1/stars_5.png',
                 u'time_created': 1438553780,
                 u'user': {u'id': u'NIXvVPlvmxorOgZLa0U_hA',
                           u'image_url': u'http://s3-media2.fl.yelpcdn.com/photo/8WDU8alAx7gPz0k7VZV--Q/ms.jpg',
                           u'name': u'Shani T.'}}],
    u'snippet_image_url': u'http://s3-media2.fl.yelpcdn.com/photo/8WDU8alAx7gPz0k7VZV--Q/ms.jpg',
    u'snippet_text': u"You honestly can't go wrong with $2 PBRs and $6 shots. I can't say I remember much of my experience here, but goddamn did they have amazing onion rings. The...",
    u'url': u'http://www.yelp.com/biz/biddy-earlys-boston'}

###Google Maps Geocoding API
(Can also be found at [developers.google.com](https://developers.google.com/maps/documentation/geocoding/intro))

    {
       "results" : [
          {
             "address_components" : [
                {
                   "long_name" : "1600",
                   "short_name" : "1600",
                   "types" : [ "street_number" ]
                },
                {
                   "long_name" : "Amphitheatre Pkwy",
                   "short_name" : "Amphitheatre Pkwy",
                   "types" : [ "route" ]
                },
                {
                   "long_name" : "Mountain View",
                   "short_name" : "Mountain View",
                   "types" : [ "locality", "political" ]
                },
                {
                   "long_name" : "Santa Clara County",
                   "short_name" : "Santa Clara County",
                   "types" : [ "administrative_area_level_2", "political" ]
                },
                {
                   "long_name" : "California",
                   "short_name" : "CA",
                   "types" : [ "administrative_area_level_1", "political" ]
                },
                {
                   "long_name" : "United States",
                   "short_name" : "US",
                   "types" : [ "country", "political" ]
                },
                {
                   "long_name" : "94043",
                   "short_name" : "94043",
                   "types" : [ "postal_code" ]
                }
             ],
             "formatted_address" : "1600 Amphitheatre Parkway, Mountain View, CA 94043, USA",
             "geometry" : {
                "location" : {
                   "lat" : 37.4224764,
                   "lng" : -122.0842499
                },
                "location_type" : "ROOFTOP",
                "viewport" : {
                   "northeast" : {
                      "lat" : 37.4238253802915,
                      "lng" : -122.0829009197085
                   },
                   "southwest" : {
                      "lat" : 37.4211274197085,
                      "lng" : -122.0855988802915
                   }
                }
             },
             "place_id" : "ChIJ2eUgeAK6j4ARbn5u_wAGqWA",
             "types" : [ "street_address" ]
          }
       ],
       "status" : "OK"
    }

###Google Maps Directions API
(Can also be found at [developers.google.com](https://developers.google.com/maps/documentation/directions/intro))

    {
      "status": "OK",
      "geocoded_waypoints" : [
         {
            "geocoder_status" : "OK",
            "place_id" : "ChIJ7cv00DwsDogRAMDACa2m4K8",
            "types" : [ "locality", "political" ]
         },
         {
            "geocoder_status" : "OK",
            "place_id" : "ChIJ69Pk6jdlyIcRDqM1KDY3Fpg",
            "types" : [ "locality", "political" ]
         },
         {
            "geocoder_status" : "OK",
            "place_id" : "ChIJgdL4flSKrYcRnTpP0XQSojM",
            "types" : [ "locality", "political" ]
         },
         {
            "geocoder_status" : "OK",
            "place_id" : "ChIJE9on3F3HwoAR9AhGJW_fL-I",
            "types" : [ "locality", "political" ]
         }
      ],
      "routes": [ {
        "summary": "I-40 W",
        "legs": [ {
          "steps": [ {
            "travel_mode": "DRIVING",
            "start_location": {
              "lat": 41.8507300,
              "lng": -87.6512600
            },
            "end_location": {
              "lat": 41.8525800,
              "lng": -87.6514100
            },
            "polyline": {
              "points": "a~l~Fjk~uOwHJy@P"
            },
            "duration": {
              "value": 19,
              "text": "1 min"
            },
            "html_instructions": "Head \u003cb\u003enorth\u003c/b\u003e on \u003cb\u003eS Morgan St\u003c/b\u003e toward \u003cb\u003eW Cermak Rd\u003c/b\u003e",
            "distance": {
              "value": 207,
              "text": "0.1 mi"
            }
          },
          ...
          ... additional steps of this leg
        ...
        ... additional legs of this route
          "duration": {
            "value": 74384,
            "text": "20 hours 40 mins"
          },
          "distance": {
            "value": 2137146,
            "text": "1,328 mi"
          },
          "start_location": {
            "lat": 35.4675602,
            "lng": -97.5164276
          },
          "end_location": {
            "lat": 34.0522342,
            "lng": -118.2436849
          },
          "start_address": "Oklahoma City, OK, USA",
          "end_address": "Los Angeles, CA, USA"
        } ],
        "copyrights": "Map data ©2010 Google, Sanborn",
        "overview_polyline": {
          "points": "a~l~Fjk~uOnzh@vlbBtc~@tsE`vnApw{A`dw@~w\\|tNtqf@l{Yd_Fblh@rxo@b}@xxSfytAblk@xxaBeJxlcBb~t@zbh@jc|Bx}C`rv@rw|@rlhA~dVzeo@vrSnc}Axf]fjz@xfFbw~@dz{A~d{A|zOxbrBbdUvpo@`cFp~xBc`Hk@nurDznmFfwMbwz@bbl@lq~@loPpxq@bw_@v|{CbtY~jGqeMb{iF|n\\~mbDzeVh_Wr|Efc\\x`Ij{kE}mAb~uF{cNd}xBjp]fulBiwJpgg@|kHntyArpb@bijCk_Kv~eGyqTj_|@`uV`k|DcsNdwxAott@r}q@_gc@nu`CnvHx`k@dse@j|p@zpiAp|gEicy@`omFvaErfo@igQxnlApqGze~AsyRzrjAb__@ftyB}pIlo_BflmA~yQftNboWzoAlzp@mz`@|}_@fda@jakEitAn{fB_a]lexClshBtmqAdmY_hLxiZd~XtaBndgC"
        },
        "warnings": [ ],
        "waypoint_order": [ 0, 1 ],
        "bounds": {
          "southwest": {
            "lat": 34.0523600,
            "lng": -118.2435600
          },
          "northeast": {
            "lat": 41.8781100,
            "lng": -87.6297900
          }
        }
      } ]
    }

### Sample Bar Crawl Response (Python script)

    Enter starting address (Ex: 300 Huntington Avenue, Boston):  300 Huntington Ave, Boston
    Enter cities (Ex: Boston,Cambridge,LA,Philadelphia):  Boston,Cambridge,Philadelphia
    --------------------------------------------------
    Getting bars...

    Querying http://api.yelp.com/v2/search/? ...
    Querying business info for the top result "biddy-earlys-boston" ...
    Querying http://api.yelp.com/v2/business/biddy-earlys-boston? ...
    Result for business "biddy-earlys-boston" found:
    Boston:
    Biddy Early's
    141 Pearl St
    Financial District
    Boston, MA 02110

    Querying http://api.yelp.com/v2/search/? ...
    Querying business info for the top result "the-druid-cambridge" ...
    Querying http://api.yelp.com/v2/business/the-druid-cambridge? ...
    Result for business "the-druid-cambridge" found:
    Cambridge:
    The Druid
    1357 Cambridge St
    Inman Square
    Cambridge, MA 02139

    Querying http://api.yelp.com/v2/search/? ...
    Querying business info for the top result "franky-bradleys-philadelphia" ...
    Querying http://api.yelp.com/v2/business/franky-bradleys-philadelphia? ...
    Result for business "franky-bradleys-philadelphia" found:
    Philadelphia:
    Franky Bradley's
    1320 Chancellor St
    Washington Square West
    Philadelphia, PA 19107
    --------------------------------------------------
    Getting distances...

    FROM: 300 Huntington Ave, Boston
    TO: 141 Pearl St, Financial District, Boston, MA 02110
    Distance: 2.2 mi
    Time: 16 mins

    FROM: 300 Huntington Ave, Boston
    TO: 1357 Cambridge St, Inman Square, Cambridge, MA 02139
    Distance: 2.7 mi
    Time: 17 mins

    FROM: 300 Huntington Ave, Boston
    TO: 1320 Chancellor St, Washington Square West, Philadelphia, PA 19107
    Distance: 308 mi
    Time: 5 hours 12 mins

    FROM: 141 Pearl St, Financial District, Boston, MA 02110
    TO: 1357 Cambridge St, Inman Square, Cambridge, MA 02139
    Distance: 4.4 mi
    Time: 15 mins

    FROM: 141 Pearl St, Financial District, Boston, MA 02110
    TO: 1320 Chancellor St, Washington Square West, Philadelphia, PA 19107
    Distance: 309 mi
    Time: 5 hours 11 mins

    FROM: 1357 Cambridge St, Inman Square, Cambridge, MA 02139
    TO: 1320 Chancellor St, Washington Square West, Philadelphia, PA 19107
    Distance: 307 mi
    Time: 5 hours 13 mins
    --------------------------------------------------
    Calculating shortest route...
    Optimizing solution...

    Route:
    0 miles driven - origin
    300 Huntington Ave, Boston

    2 miles driven - The Druid
    1357 Cambridge St, Inman Square, Cambridge, MA 02139

    309 miles driven - Franky Bradley's
    1320 Chancellor St, Washington Square West, Philadelphia, PA 19107

    619 miles driven - Biddy Early's
    141 Pearl St, Financial District, Boston, MA 02110

    621 miles driven - origin
    300 Huntington Ave, Boston

    Total Distance Travelled: 621 miles

    Done!