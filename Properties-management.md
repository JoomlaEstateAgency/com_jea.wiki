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
* **Zip code:**
* **Department:**
* **Town:**
* **Area:**
* **Latitude:**
* **Longitude:**






## Pictures

## Contact form

## Permissions

## Publication




