# Psync

Psync makes integrating with Lokalebasen a breeze. As a dev, you have only one task: Provide a JSON feed that conforms to our specification and you are good to go. We'll read the feed once a day and do the work.

The feed should contain an array of locations, matching our specification.

- If new locations are found in the feed, they'll be created in our database and activated.
- If existing locations change their attributes, they'll be updated in our database.
- If locations are no longer present in the feed, they will be deactivated in our database.

To see a full example of what we need, have a look at sample_data.json.

Below is an explanation of the attributes.

## Mandatory attributes

### id [string]
A unique and never changing key that identifies the location, typically a uuid or a database autoincrementing id. We need it to reliably tell locations apart.

### kind [string]
The kind of location. Can be "office", "warehouse", "store" and "business_center". It's important to set this value correctly, as it affects where the location will show up on our website and it affects the kind of leads you'll receive. If it doesn't match any of these, we'll ignore it! :-(

### title [string]
The title for the presentation of the location. E.g. "Newly-renovated offices with a great ocean view"

### description [string]
The full description of the location. You may use HTML if you do it gracefully, but otherwise plain text with appropriate newlines will do just fine. We'll run it through a markdown processor either way to produce paragraph tags.

### address_line_1 [string]
The full street address, e.g. "Lærkevej 54, 2. th"

### postal_code [string]
The postal code for the location. You do not need to provide the city/district name - we resolve it automatically based on the postal code.

### area [area interval object]
An object describing how much space is available for rent, specified in squaremeters. The object should have a "from" attribute and optionally a "to" attribute, holding a numeric value. If it's possible to rent part of the advertised location, think of "to" as being the entire lease for rent and "from" as being the smallest available section for rent. If, however, it's not possible to rent part of the location, put the same value in both attributes.

```json
{
  "from": 310,
  "to": 950
}
````

### primary_contact [contact object]
The primary contact for the location. If a client orders information about the location, these contact details will be shared with the client and an e-mail will be sent to the contact with information about the client.

```json
{
  "name": "Anders Andersen",
  "email": "anders@andersen.dk",
  "phone": "12345678"
}
```

#### Important
Due to the internal structure of our system, contacts are stored as seperate entities with a uniqueness constraint on the e-mail address. Because of that you cannot have multiple contacts through out your list of locations with the same e-mail address. Psync will process the list of locations from top to bottom and will update the contact entity everytime a diff is detected. So if "salg@company.dk" appears on three different locations with three different names, the third and last occurence will decide the contact information.

In our system, contact entities are also users of our provider backend (which is why we enforce a uniqueness constraint on e-mail). When creating new contacts, a default password is set, but it's possible to log in and change it. 

## Optional attributes

### photos [array of strings]
A list of urls with photos of the location. Psync will download an encounted image only once, so if you edit an existing photo, Psync won't sync the changes unless you change the url of that image as well, in which case it will remove the old version and add the new version. The order of the urls control the display order on our website, so if you have a particular good photo, put it first and we will use it as the thumbnail whenever we display the location!

Don't worry about scaling, just provide us a sufficiently high resolution image url and we'll handle the rest. We support both JPEG, GIF and PNG images. 

### floorplans [array of strings]
Same thing as with photos, except we won't display them anywhere other than the floor plan tab on the location page.

### prospectus_url [string]
A url where we can download the prospectus. Like with images, we won't reload a prospectus once we've already downloaded it, but if you change the url, Psync will delete the old prospectus and download the new one.

### facilities [array of strings]
A list of facilities, features or distinguishing qualities that the location offers. While you can add anything you want to the list, the strings need manual approval from us before we'll display them. You can grab an up-to-date list of already approved facilities here:

https://www.lokalebasen.dk/lease/api/facilities

Please constrain yourself to less than 10 facilities. While you can add more, it might make your location page appear clunky.

### coordinates [coordinates object]
If possible, please include the coordinates so we can display the location on our maps. The object should contain a latitude and a longitude attribute, both holding a numeric value. If you omit the coordinates, we are going to do an automatic look up of the coordinates from Google Maps (or something else) based on the supplied address. This is error prone because it can return an inaccurate position. Even worse, it might return no result at all, and in that case your location won't appear on our site! :-(

```json
{
  "latitude": 55.7112585,
  "longitude": 12.5642073
}
```
For the technically minded amongst you, we expect the coordinates to be WGS 84 format.

### yearly_rent_per_m2 [money interval object]
The yearly rent per square meter of space. It should contain a "from" attribute and optionally a "to" attribute, both holding numeric values. The rent is assumed to be specified in official currency used on the site, e.g. DKK.

### yearly_operational_cost_per_m2 [money interval object]
Self-explanatory. Same format as yearly_rent_per_m2.

### yearly_heating_cost_per_m2 [money interval object]
Self-explanatory. Same format as yearly_rent_per_m2.

### yearly_water_cost_per_m2 [money interval object]
Self-explanatory. Same format as yearly_rent_per_m2.

### yearly_electricity_cost_per_m2 [money interval object]
Self-explanatory. Same format as yearly_rent_per_m2.

### energy_rating [string]
The energy rating of the location, it must be one of the following values: ["A", "B", "C", "D", "E", "F", "G"]

## That's it!

Send us the URL of a JSON feed containing a list of your locations matching this specification, and we'll set up the rest!

## Questions?

Contact nb@lokalebasen.dk or call us at 70 20 08 14 and ask for Niels Buus.
