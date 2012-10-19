![### Meetup API](http://img2.meetupstatic.com/906521611995523788/img/header/logo.png)

## Categories

`MeetupOBJ.getCategories(callback);`

Returns a list of Meetup group categories

### Request Parameters
No parameters [required].

### Ordering
>shortname `(default order) ascending`

### Response
>id `Numeric identifier of the category`

>name `Display name of the category`

>shortname `String identifier of the category`

## Checkins

`MeetupOBJ.getCheckins(req,callback);`
 
This method returns checkins for an event. To post checkins, see postCheckin.

### Request Parameters
At least one of the [required] parameter(s) must be supplied with the request.

>[event_id] `Return checkins for these events, separated by commas`

>[group_id] `Return checkins in groups with these ID numbers, separated by commas`

>[member_id] `Return checkins for the given member_ids, separated by commas`

### Ordering
>name `the name of the member`

>time `the date and time of the checkin`

### Response
For private groups, the authenticated user must be a member to see checkins.

>checker `Member who performed the checkin, if not the same as the one who checked in`

>>member_city `Optional field`

>>member_country `Optional field`

>>member_id `Member's ID`

>member_state `Optional field`

>name `Name of the member`

>checkin_id `Unique identifier for this checkin`

>comment `Text of the checkin comment if one was supplied`

>event_id `String ID of the event checked into`

>group_id `Group ID of the event`

>lat `Latitude reported, if any. Hidden from non-members of the group if the venue is hidden from non-members.`

>lon `Longitude reported, if any. Hidden from non-members of the group if the venue is hidden from non-members.`

>member_id `Member who checked in`

>member_name `Name of the member who checked in`

>time `The time and date of the checkin, in milliseconds since the epoch`

### ToDo
Create the API documentation for the commands

_postCheckin_
_getCities_
_getOpenEvents_
_getConcierge_
_getEvents_
_postEvent_
_getEventComments_
_postEventComment_
_postEventCommentFlag_
_getEventCommentLikes_
_getEventRatings_
_postEventRating_
_getEverywhereComments_
_postEverywhereComment_
_getEverywhereCommunities_
_postEverywhereCommunity_
_getEverywhereFollows_
_getEverywhereFollowers_
_postEverywhereFollow_
_postEverywhereContainer_
_getEverywhereContainers_
_postEverywhereSeed_
_postEverywhereEvent_
_getEverywhereEvents_
_postEverywhereRsvp_
_getEverywhereRsvps_
_getEverywhereSeeds_
_getActivity_
_getGroups_
_getComments_
_getMembers_
_postMemberPhoto_
_postMessage_
_getOEMBed_
_getOEMBed_
_getPhotoComments_
_postPhotoComment_
_getPhotoAlbums_
_getPhoto_
_getPhotos_
_postPhotoAlbum_
_postPhoto_
_getProfiles_
_postProfiles_
_postRVSP_
_getRVSPs_
_getOpenVenues_
_getVenues_
_getTopics_