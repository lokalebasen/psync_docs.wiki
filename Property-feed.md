The property feed should contain an array of properties, matching our specification.

- If new properties are found in the feed, they'll be created in our database and activated.
- If existing properties change their attributes, they'll be updated in our database.
- If properties are no longer present in the feed, they will be deactivated in our database.

To see a full example of what we need, have a look at [the feed samples](https://github.com/lokalebasen/psync_docs/tree/master/samples) in the samples directory of this wikis repository.

Notice: As of this writing, Lokalebasen only offers a property section on the [Danish site](https://www.lokalebasen.dk/kob).

Below is an explanation of the attributes.

### Mandatory attributes

##### id [string]
A unique and never changing key that identifies the property, typically a uuid or a database auto-incrementing id. We need it to reliably tell properties apart.

##### category [string]
Should be either `investment`, `user` or `lot` and works as the first level of our two level grouping system. Lots are used for construction lots, user is for properties intended for occupation by the owner and investment is intended for properties intended for occupation by tenants paying a rent to the owner.

##### kind [string]
The type of property. The permitted kinds depend on the specified category.

| category | permitted kinds |
| -------- | --------------- |
| investment | housing, office, store and warehouse |
| user | office, store and warehouse |
| lot | commercial_lot and residential_lot |

##### title [string]
The title for the presentation of the property. E.g. "Brand new office complex with a spectacular ocean view"

##### description [string]
The full description of the property. You may use HTML if you do it gracefully, but otherwise plain text with appropriate newlines will do just fine. We'll run it through a markdown processor either way to produce paragraph tags.

##### address_line_1 [string]
The full street address, e.g. "Lærkevej 54, 2. th"

##### postal_code [string]
The postal code for the property. E.g. "5700".

##### postal_name [string]
The district/city name for the postal code, e.g. "Svendborg" 

##### floor_area [integer]
The floor area specified in square meters.

##### price [integer]
The listed sales price for the property, specified in the currency used for the sales section.

##### yearly_operational_cost [integer]
The annual costs associated with operating the property (taxes, maintenance, administration, e.g.). There is no universal definition of what expenses this number should include.

##### yearly_rental_income [integer]
The annual rental income from tenants occupying the property. This attribute is only mandatory and relevant for properties in the investment category.

##### deposit_and_prepaid_rent [integer]
Deposits and prepaid rents owed to current tenants. This attribute is only mandatory and relevant for properties in the investment category.

##### primary_contact [contact object]
The primary contact for the property. If a client orders information about the property, these contact details will be shared with the client and an e-mail will be sent to the contact with information about the client.

The contact object is described on [[this wiki page|Contact object]].

### Optional attributes

##### photos [array of strings]
A list of urls with photos of the property. Psync will download an encounted image only once, so if you edit an existing photo, Psync won't sync the changes unless you change the url of that image as well, in which case it will remove the old version and add the new version. The order of the urls control the display order on our website, so if you have a particular good photo, put it first and we will use it as the thumbnail whenever we display the property!

Don't worry about scaling, just provide us a sufficiently high resolution image url and we'll handle the rest. We support both JPEG, GIF and PNG images. 

##### floor_plans [array of strings]
Same thing as with photos, except we won't display them anywhere other than the floor plan tab on the property page.

##### prospectuses [array of strings]
Same thing as floor plans, with the additional constraints that we only provide the last one to the user, so for now there should only be one prospectus url in the array. In the future this could be subject to change. Prospectuses are made available to clients when they order information on the particular property.

##### coordinates [coordinates object]
Read more about [[coordinates here|Coordinates object]].

##### is_built [boolean]
You should set this to false for properties under construction. Defaults to true.

##### year_built [integer]
The construction year of the property.

##### lot_area [integer]
The size of the lot on which the property resides. Specified in square meters.

##### energy_rating [string]
The energy rating of the property, it must be one of the following values: `["A", "B", "C", "D", "E", "F", "G"]`

##### provider_website_link [string]
A url to the property on your own website. Depending your plan with Lokalebasen, the link may be included on the description page for your property on our website.

##### return_rate [numeric]
The return rate - only relevant for investment properties. For a 5% return rate, the value should be `0.05`. If you omit the return_rate, we'll compute it based on the rental income, deposits and the price.

### That's it!

Send us the URL of a JSON feed containing a list of your properties matching this specification, and we'll set up the rest!