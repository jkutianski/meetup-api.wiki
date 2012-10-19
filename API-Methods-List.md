## Categories

`MeetupOBJ.getCategories(callback);`

Returns a list of Meetup group categories

### Request Parameters
   No parameters [required].

### Ordering
      shortname    (default order) ascending

### Response
              id    Numeric identifier of the category

            name    Display name of the category

       shortname    String identifier of the category

## Checkins

`MeetupOBJ.getCheckins(req,callback);`
 
This method returns checkins for an event. To post checkins, see postCheckin.

### Request Parameters
   At least one of the [required] parameter(s) must be supplied with the request.

       [event_id]    Return checkins for these events, separated by commas

       [group_id]    Return checkins in groups with these ID numbers, separated by commas

      [member_id]    Return checkins for the given member_ids, separated by commas

### Ordering
             name    the name of the member

             time    the date and time of the checkin

### Response
For private groups, the authenticated user must be a member to see checkins.

           checker    Member who performed the checkin, if not the same as the one who checked in

                      member_city       Optional field

                      member_country    Optional field

                      member_id         Member's ID

                      member_state      Optional field

                      name              Name of the member

        heckin_id    Unique identifier for this checkin

          comment    Text of the checkin comment if one was supplied

         event_id    String ID of the event checked into

         group_id    Group ID of the event

              lat    Latitude reported, if any. Hidden from non-members of the group if the venue is hidden from non-members.

              lon    Longitude reported, if any. Hidden from non-members of the group if the venue is hidden from non-members.

        member_id   Member who checked in

      member_name   Name of the member who checked in

             time   The time and date of the checkin, in milliseconds since the epoch


postCheckin 
getCities 
getOpenEvents 
getConcierge 
getEvents 
postEvent 
getEventComments
postEventComment
postEventCommentFlag
getEventCommentLikes
getEventRatings
postEventRating
getEverywhereComments
postEverywhereComment
getEverywhereCommunities
postEverywhereCommunity
getEverywhereFollows
getEverywhereFollowers
postEverywhereFollow
postEverywhereContainer
getEverywhereContainers
postEverywhereSeed
postEverywhereEvent
getEverywhereEvents
postEverywhereRsvp
getEverywhereRsvps
getEverywhereSeeds
getActivity
getGroups
getComments
getMembers
postMemberPhoto
postMessage
getOEMBed
getOEMBed
getPhotoComments
postPhotoComment
getPhotoAlbums
getPhoto
getPhotos
postPhotoAlbum
postPhoto
getProfiles
postProfiles
postRVSP
getRVSPs
getOpenVenues
getVenues
getTopics

### ToDo: Create the API commands documentation