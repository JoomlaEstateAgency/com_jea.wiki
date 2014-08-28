## Fields explanation
* **Id:** Internal DB key of the property, automatically created and auto-incremented.
* **Ref:** Property reference. Auto-generated if not set. 
* **Title:** Property title. If not set, a title will be generated and displayed like this : _{property type} on {town}_. This generated title is not saved into the database.
* **Alias:** Used to construct SEF urls like /properties/13-nice-house.html. In this example, _nice-house_ is the alias. Auto generated on property title if not set.
* **Description:** Property description.
* **Transaction type:** Determines if a property is for rent or for sale. Display or not some specific fields depends to this choice. Note that, for now in JEA, it's not possible to deal with other transactions type than 'Renting' or selling'. In the future, this behavior could be extended.
* **Property type:** Property type defined as a feature. See [[Features management]].

### Localization

* **Address:** Street address. Not displayed if not set. The Google map on the property layout uses this field to place a marker.
* **Zip code:** Zip code. Not displayed if not set.
* **Department:** Department defined as a feature. See [[Features management]].
* **Town:** Town defined as a feature. See [[Features management]].
* **Area:** Area defined as a feature. See [[Features management]].
* **Latitude:** Used to place Marker on Google Map.
* **Longitude:** Used to place Marker on Google Map.

_Note: By default, Latitude or Longitude are not automatically created. You must use the button «Open the map» below these two fields and place a marker on the map. Then close the map and these fields will be filled with your coordinates. However, if you want to create automatically Latitude or Longitude when saving the property, you can install the plugin [plg_jea_geolocalize](https://github.com/JoomlaEstateAgency/plg_jea_geolocalize)._

### Financial informations

_Note : the currency symbol must be defined in JEA options. By default € is used._

* **Price or Rent:** Appears «Consult us» if not set.
* **Rate frequency:** Only for renting.
* **Charges:** Renting or selling charges. Not displayed if not set.
* **Fees:** Renting or selling Fees. Not displayed if not set.
* **Deposit:** Only for renting. Not displayed if not set.

### Details

* **Living space, Land space:** Surface information in sq. ft. or m² (defined in JEA options)
* **Property availability:** A date where the property is available. Not displayed if not set.
* **Orientation:** Describes the property orientation from a predefined list of choices.
* **Property condition , Hot water type, Heating type:** defined as features. See [[Features management]].
* **Floor, Floors number, Number of rooms, Number of bedrooms, Number of bathrooms, Number of toilets**: Integer values used for the search. Not displayed if not set.
* **Amenities:** multiple choice of amenities used for the search purpose. See [[Features management]].

## Pictures

## Contact form

## Permissions

## Publication




