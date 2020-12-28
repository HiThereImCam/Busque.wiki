## Users
* Username
  * string/required
* Email
  * string/required
* Password
  * string/required
* Performer type
  * string/not required
* Bio
  * Text/not required
* ImageURL
  * string/not required
* Venues created
  * type: Schema.Types.ObjectId
  * ref: 'Venues'
* Comments
  * type Schema.Types.ObjectId
  * ref: 'Comments'
* Ratings
  * type: Schema.Types.ObjectId
  * ref: 'Ratings'
***
## Venues
* Latitude
  *  float/required
* Longitude 
  * float/required
* Type
  * string/required
* Available (checked in?)
  * boolean/required
    * default false
* Comments
  * type Schema.Types.ObjectId
  * ref: 'Comments'
* Ratings
  * type: Schema.Types.ObjectId
  ref: 'Ratings'
***
## Comments
* Comments
  * text/required
* Date
  * Date.now
***
## Ratings
* Rating
  * integer/required
* Date
  * Date.now
