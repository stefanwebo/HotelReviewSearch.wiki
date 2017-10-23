# Übersicht über die Daten und was alles drin steckt.
Die Daten liegen im JSON-Format vor. Es wird zwischen 'User' und 'Review' unterschieden. 

## user.json
Die Keys und deren Datentyp sind folgende:
````"username"      : $namestring, 
"contributions" : $numberOfContribs, 
"member_since"  : $datestring, 
"location"      : $locationstring, 
"age"           : $ageRangeString, 
"gender"        : $genderstring, 
"helpfulness"   : $numberOfTotalHelpfulnessVotes,
"miles"         : $numberOfMilesTravelled, 
"percentage"    : $numberOfPercentageOfWorldTravelled, 
"cities"        : $numberOfCitiesVisited, 
"countries"     : $numberOfCountriesVisited
````
Im Verzeichnis [data/user_values](https://github.com/stefanwebo/HotelReviewSearch/tree/master/data/user_values) wurden die Daten der einzelnen Keys für einen Überblick zusammengefasst. Dabei wurden bei age.txt und gender.txt Besonderheiten festgestellt.


## review.json
````
"name": $hotelNameString, 
"location": {"continent": $continentstring, 
             "country": $countrystring, 
             "province": $provincestring, 
             "region": $regionstring, 
             "city": $citystring}, 
"slim_ranking": $floatOfSlimRanking,    -- slim ranking is the value "hotel number x from y hotels"
"user_rating": $floatOfAverageUserRating,
"review_count": $numberOfTotalReviews, 
"detail_rating": {"location": $floatOfAverageLocationRating, 
                  "sleep": $floatOfAverageSleepRating, 
                  "rooms": $floatOfAverageRoomsRating, 
                  "service": $floatOfAverageServiceRating, 
                  "value": $floatOfAverageValueRating, 
                  "cleanliness": $floatOfAverageCleanlinessRating},
"variance": {"excellent": $numberOfExcellentRatings, 
             "very good": $numberOfVeryGoodRatings, 
             "average": $numberOfAverageRatings, 
             "poor": $numberOfPoorRatings, 
             "terrible": $numberOfTerribleRatings}, 
"aka": $alsoKnownAsString, 
"stars": $numberOfStars, 
"description": $descriptionstring, 
"reviews": [{"id": $reviewIDAsNumber, 
             "user": $userstring, 
             "title": $titlestring, 
             "rating": $floatOfReviewRating, 
             "date": $datestring, 
             "text": $reviewstring, 
             "likes": {"liked": $likestring, 
                       "disliked": $dislikestring}, 
             "stay_parameters": $stayParametersAsString,       -- info such as travelled solo on business trip 
             "detail_rating": {"value": $floatOfValueRating, 
                               "location": $floatOfLocationRating, 
                               "desk": $floatOfFrontDeskRating, 
                               "rooms": $floatOfRoomsRating, 
                               "cleanliness": $floatOfCleanlinessRating, 
                               "service": $floatOfServiceRating, 
                               "business": $floatOfBusinessServicesRating, 
                               "sleep": $floatOfSleepRating, 
                               "restaurant": $floatOfRestaurantRating, 
                               "pool": $floatOfPoolRating}, 
             "helpfulness": $numberOfHelpfulnessVotes}
````
Im Verzeichnis [data/reviews_formatted](https://github.com/stefanwebo/HotelReviewSearch/tree/master/data/reviews_formatted) wurden ein paar reviews für eine bessere Lesbarkeit aufbereitet.