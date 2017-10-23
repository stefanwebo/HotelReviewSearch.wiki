# Übersicht über die Daten und was alles drin steckt.
Die Daten liegen im JSON-Format vor. Es wird zwischen 'User' und 'Review' unterschieden. 

## user.json
Die Keys und deren Datentyp sind folgende:
* "username"      : $namestring, 
* "contributions" : $numberOfContribs, 
* "member_since"  : $datestring, 
* "location"      : $locationstring, 
* "age"           : $ageRangeString, 
* "gender"        : $genderstring, 
* "helpfulness"   : $numberOfTotalHelpfulnessVotes,
* "miles"         : $numberOfMilesTravelled, 
* "percentage"    : $numberOfPercentageOfWorldTravelled, 
* "cities"        : $numberOfCitiesVisited, 
* "countries"     : $numberOfCountriesVisited

## review.json
