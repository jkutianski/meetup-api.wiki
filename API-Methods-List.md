_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## RSVP Get
Retrieve a single RSVP
```Javascript
meetup.getRSVP(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed.</i>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

> <p><b>venue:</b> Venue, if selected and not hidden</p>
>> <p><b>zip:</b> ZIP code if, venue is in US or Canada</p>
>> <p><b>lat, lon:</b> Geographic coordinates of venue</p>
>> <p><b>phone:</b> Phone number of venue</p>
>> <p><b>address_1:</b> Line 1 of venue address</p>
>> <p><b>city, state, country:</b> City, Country and if in US state of venue</p>
>> <p><b>address_2:</b> Line 2 of venue address</p>
>> <p><b>address_3:</b> Line 3 of venue address</p>
>> <p><b>name:</b> Venue name</p>
>> <p><b>id:</b> Venue id</p>
>> <p><b>repinned:</b> true if the editor of the event altered the original venues pin location, false otherwise</p>
>
> <p><b>comments:</b> The message that the member provided when RSVP was made</p>
> <p><b>created:</b> Creation time of the RSVP, in milliseconds since the epoch.</p>
> <p><b>member_photo:</b> The RSVPing member's photo if available</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail of the photo</p>
>
> <p><b>answers:</b> List of answers to event survey questions asked when the member RSVP'd in the order asked, only available to organizers and assistant organizers. By default, this field returns a list of strings answers. You can request more structured answer info including the time the answer was updated, by setting fields=answer_info in the request</p>
>> <p><b>question:</b> The text of the question asked of the member</p>
>> <p><b>answer:</b> The members provided answer to the question</p>
>> <p><b>question_id:</b> The unique id of the question answered</p>
>> <p><b>updated:</b> The time the answer was last modified in milliseconds since the epoch</p>
>
> <p><b>rsvp_id:</b> The RSVP id</p>
> <p><b>mtime:</b> Last modified time of the RSVP, in milliseconds since the epoch.</p>
> <p><b>watching:</b> if the current member choose to watch and event for open spot notifications, their response will be waitlist and watching will be true</p>
> <p><b>pay_status:</b> The RSVPer's payment status if the event has an associated fee. Returned only for organizers when 'pay_status' is requested with the fields parameter. This may be one of 'none', 'paid', 'partially_paid', 'payment_pending', 'echeck_pending', 'refund_pending', 'partially_refunded', 'refunded'.</p>
> <p><b>response:</b> "yes", "no", "waitlist" or "yes_pending_payment" which is the response returned after RSVPing "yes" to an event that requires payment.</p>
> <p><b>guests:</b> Number of guests the RSVP'd member will be bringing</p>
> <p><b>host:</b> Optional field, `true` if RSVP is for an event host</p>
> <p><b>member:</b> Member who RSVP'd</p>
>> <p><b>member_id:</b> Member's ID</p>
>> <p><b>other_services:</b> Third-party services associated with the member account,[object Object]</p>
>> <p><b>member_state:</b> Optional field</p>
>> <p><b>member_city:</b> Optional field</p>
>> <p><b>name:</b> Name of the member</p>
>> <p><b>bio:</b> Optional field returned when appending "member_bio" to the "fields" parameter. Contains the member's group "introduction"</p>
>> <p><b>member_country:</b> Optional field</p>
>
> <p><b>event:</b> The event associated with the RSVP</p>
>> <p><b>name:</b> Name of the event</p>
>> <p><b>id:</b> String ID of the event</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
>
> <p><b>group:</b> Group hosting the event</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Categories
Returns a list of Meetup group categories
```Javascript
meetup.getCategories(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>No parameters required parameters</i>
> <p><b>fields:</b> Parameter for requesting optional response properties</p>

<b>Ordering</b>

> <p><b>member:</b> order by recommendations for authorized member (deprecated)</p>
> <p><b>shortname:</b> (default order) ascending</p>


<b>Response</b>

> <p><b>name:</b> Display name of the category</p>
> <p><b>id:</b> Numeric identifier of the category</p>
> <p><b>shortname:</b> String identifier of the category</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Discussion Posts
Listing Group discussion posts
```Javascript
meetup.getDiscussion(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The urlname parameter may be any valid group urlname or domain name. The bid parameter maybe any valid board ID for this group. The :did may be any valid discussion ID for this board</i>
> <p><b>*urlname:</b> Group URL Name</p>
> <p><b>*bid:</b> Board ID</p>
> <p><b>*did:</b> Discussion ID</p>



<b>Response</b>

> <p><b>subject:</b> subject of the post</p>
> <p><b>created:</b> Time post was created in milliseconds since the epoch</p>
> <p><b>member:</b> The member that started this discussion</p>
>> <p><b>country:</b> Country, if provided, for the member</p>
>> <p><b>city:</b> City, if provided, for the member</p>
>> <p><b>name:</b> Member name</p>
>> <p><b>photo:</b> Photo object for active member,[object Object]</p>
>> <p><b>state:</b> State if in the US</p>
>> <p><b>id:</b> Member ID</p>
>
> <p><b>id:</b> Numeric post ID</p>
> <p><b>discussion:</b> The discussion this was posted in</p>
>> <p><b>id:</b> Numeric discussion ID</p>
>
> <p><b>body:</b> content of the post</p>
> <p><b>updated:</b> Time post was updated in milliseconds since the epoch</p>
> <p><b>in_reply_to:</b> ID of the post this was in reply to</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Discussions
Listings of Group discussions
```Javascript
meetup.getDiscussions(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The urlname parameter may be any valid group urlname or domain name. The bid parameter may be any valid board ID for this group.</i>
> <p><b>*urlname:</b> Group URL Name</p>
> <p><b>*bid:</b> Board ID</p>

<b>Ordering</b>

> <p><b>thread_reply_count:</b> by the threads reply count</p>
> <p><b>member_name:</b> by posting member's name</p>
> <p><b>last_post_date:</b> (default) by post date</p>
> <p><b>thread_view_count:</b> by the number of views a thread has</p>


<b>Response</b>

> <p><b>subject:</b> The subject of the first post in this discussion</p>
> <p><b>created:</b> Time board was created in milliseconds since the epoch</p>
> <p><b>last_post:</b> The last post made in this discussion</p>
>> <p><b>member:</b> The posting member,[object Object]</p>
>> <p><b>created:</b> Time post was made in milliseconds since the epoch</p>
>
> <p><b>id:</b> Numeric discussion ID</p>
> <p><b>body:</b> The contents of the first post in this discussion</p>
> <p><b>reply_count:</b> Number of replies this discussion has</p>
> <p><b>started_by:</b> The member that started this discussion</p>
>> <p><b>name:</b> Member name</p>
>
> <p><b>updated:</b> Time board was updated in milliseconds since the epoch</p>
> <p><b>board:</b> The board this discussion belongs to</p>
>> <p><b>id:</b> Numeric ID of this discussion's board</p>
>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Discussion Boards
Listings of Group discussion boards
```Javascript
meetup.getBoards(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The urlname parameter may be any valid group urlname or domain name</i>
> <p><b>*urlname:</b> Group URL Name</p>



<b>Response</b>

> <p><b>created:</b> Time board was created in milliseconds since the epoch</p>
> <p><b>name:</b> Discussion board name</p>
> <p><b>post_count:</b> Number of posts in discussions on this board</p>
> <p><b>id:</b> Numeric ID of discussion board</p>
> <p><b>updated:</b> Time board was updated in milliseconds since the epoch</p>
> <p><b>discussion_count:</b> Number of discussions on this board</p>
> <p><b>latest_reply:</b> The latest reply on this board</p>
>> <p><b>member:</b> The posting member,[object Object]</p>
>> <p><b>created:</b> Time reply was posted in milliseconds since the epoch</p>
>
> <p><b>group:</b> The group associated with this board</p>
>> <p><b>id:</b> Numeric ID of group</p>
>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## ActivityFeed
API method for retrieving the activity feed for a member's groups
```Javascript
meetup.getActivity(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

> <p><b>member_id:</b> Returns activity from this member's groups. Must be authenticated as this member</p>
> <p><b>page_start:</b> Starting timestamp for item to return.</p>



<b>Response</b>

> <p><b>member_id:</b> ID of member who performed the action.</p>
> <p><b>group_name:</b> Name of the group where the action took place.</p>
> <p><b>group_id:</b> Unique ID of the group where the action took place.</p>
> <p><b>item_type:</b> Type of activity that occurred. One of: new_member, photo_upload, new_discussion, new_reply, new_rsvp, edit_rsvp, photo_tag, photo_comment, new_checkin</p>
> <p><b>link:</b> URL to the content represented in the action.</p>
> <p><b>published:</b> Date and time of when the action occurred.</p>
> <p><b>id:</b> Unique identifier for the feed item.</p>
> <p><b>photo_url:</b> Link to the profile photo of the member represented (except in the case of photo actions, where the photo URL is used instead).</p>
> <p><b>title:</b> A short description of the action that occurred.</p>
> <p><b>member_name:</b> Member who performed the action.</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Cities
Returns Meetup cities. This method supports search by latitude/longitude/radius, by country/state, by query term/zip, or a combination of all of these. Location-only searches by lat and lon return all cities within a radius of the provided coordinates. Searches with a query return up to 10 cities matching the term, and can be sorted by size or distance to a given coordinate. 'smart' ordering can be used to return the match(es) with the highest member_count, unless a smaller size match exists nearby the given coordinates. Query searches are supported for country but not country and state
```Javascript
meetup.getCities(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>This method requires no authentication but is subject to [request limiting](http://www.meetup.com/meetup_api/docs/#limits) based on client IP . This search is location based. A lat and lon must be supplied together or a query or the search will be based on your geo-located ip</i>
> <p><b>country:</b> A valid country code</p>
> <p><b>query:</b> Search term and/or zip to look for (if this is specified, max result size limited to 10)</p>
> <p><b>lon:</b> Longitude to search</p>
> <p><b>state:</b> A valid state code for the given country, if the country has states</p>
> <p><b>radius:</b> When searching by lat/lon only, specify a radius to search (default 50 miles)</p>
> <p><b>lat:</b> Latitude to search</p>

<b>Ordering</b>

> <p><b>distance:</b> When lat/lon/query provided, sort matches by distance to coordinates</p>
> <p><b>size:</b> (default order) number of members in the city: descending</p>
> <p><b>smart:</b> Sort by size, but if a match is close to given lat/lon, float to top. Only works when query provided</p>


<b>Response</b>

> <p><b>zip:</b> The zip code of the city. For cities in countries without ZIP codes, a placeholder will be returned</p>
> <p><b>country:</b> The ISO_3166-1 country code for the country which contains the city</p>
> <p><b>distance:</b> The distance away from the provided coordinates, if applicable</p>
> <p><b>city:</b> The name of the city</p>
> <p><b>lon:</b> The longitude of the city</p>
> <p><b>ranking:</b> Indicates the best-match ranking of this result</p>
> <p><b>id:</b> Numeric identifier of the city</p>
> <p><b>state:</b> The state which contains the city, if applicable</p>
> <p><b>member_count:</b> The number of Meetup members in the city</p>
> <p><b>name_string:</b> The full name of the city, as returned by query search, if applicable</p>
> <p><b>lat:</b> The latitude of the city</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Message Create
This method allows messaging-authorized requests to send messages between members
```Javascript
meetup.postMessage(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>This method requires an HTTP POST and OAuth authorization in combination with the messaging [permission scope](http://www.meetup.com/meetup_api/auth/#oauth2-scopes). All required parameters must be supplied. You can call this method with dryrun set to true if you wish to test the validation logic before sending the actual request</i>
> <p><b>*message:</b> Text of message to body</p>
> <p><b>dryrun:</b> Performs request without sending message. Useful for pre-testing error conditions.</p>
> <p><b>group_id:</b> ID of group that sender has relationship with member in</p>
> <p><b>*subject:</b> Text of message subject</p>
> <p><b>*member_id:</b> ID of member to message.</p>
> <p><b>hide_email:</b> Hides sender's email from receiving member, defaults to false</p>
> <p><b>cc_sender:</b> Sends a copy of the message to the sender, defaults to true.</p>



<b>Response</b>

<i>If successful, this method returns a 202 Accepted response.

400 Bad requests may be returned under certain conditions along with a response object containing information about the failure. The code property of this may be one of

bad_member: the sender or the receiver was not an active member

bad_group: the provided group_id was invalid

limit: limit of 12 messages a day exceeded

msg_too_long: message was longer than 5000 characters

pref_conflict: the recipient's preferences disallow the sender from sending message

recip_not_affiliated: request was made with a group_id the recipient is not a member of

self_send: attempt made to send a message the sender

sender_not_affiliated: request made with group_id the sender is not a member of

sender_not_member: sender is not a member of any groups

subject_too_long: subject was too long

blocked: this member blocked you

spam: message was flagged as spam

transport: error sending message</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Dashboard
A dashboard of aggregated Meetup information for the authorized member
```Javascript
meetup.dashboard(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>no parameters are required</i>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p>



<b>Response</b>

> <p><b>stats:</b> A map of statistics for the current member</p>
>> <p><b>fb_friend_events:</b> Number of upcoming events Facebook friends of the current member are attending returned when there are no upcoming events</p>
>> <p><b>upcoming_events:</b> Number of upcoming Meetup events in member's groups</p>
>> <p><b>city_top_groups:</b> Number of top groups in the member's city</p>
>> <p><b>global_top_groups:</b> Number of top groups globally</p>
>> <p><b>memberships:</b> Number of Meetup groups member is in</p>
>> <p><b>nearby_events:</b> Number of upcoming events in the member's local area, returned when there are no upcoming events</p>
>
> <p><b>last_event:</b> The last meetup the current member RSVP'd to</p>
>> <p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p>
>> <p><b>comment_count:</b> Returned when fields request parameter contains "comment_count" and represents number of comments posted to the event</p>
>> <p><b>rsvp_limit:</b> The number of "yes" RSVPs an event can have before members will be added to the waiting list</p>
>> <p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p>
>> <p><b>featured:</b> Returned when fields request parameter contains "featured" and returns "true" if the event is featured and "false" otherwise</p>
>> <p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p>
>> <p><b>survey_questions:</b> Returned when fields request parameter contains "survey_questions" for events with surveys,[object Object]</p>
>> <p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p>
>> <p><b>distance:</b> Distance in miles from the search location, if one was specified</p>
>> <p><b>venue_visibility:</b> Set to "members" or "public". The "venue" element will not be present if the visibility is "members" and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p>
>> <p><b>timezone:</b> Returned when fields request parameter contains "timezone". This represents the universal timezone identifier for the host group</p>
>> <p><b>fee:</b> Fee info returned when payment is defined,[object Object]</p>
>> <p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings,[object Object]</p>
>> <p><b>why:</b> We should do this because...</p>
>> <p><b>description:</b> Description of the event.</p>
>> <p><b>is_simplehtml:</b> Optional field, "true" when the event has been saved in a simplified HTML format, "false" otherwise.</p>
>> <p><b>short_link:</b> Returned when fields request parameter contains "short_link". If hosting group is private, this will return the group's short_link</p>
>> <p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p>
>> <p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p>
>> <p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.,[object Object]</p>
>> <p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p>
>> <p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p>
>> <p><b>photo_url:</b> URL of the event photo, if one exists</p>
>> <p><b>publish_status:</b> "published" or "draft" only visible to organizers</p>
>> <p><b>group:</b> Group that is hosting the event,[object Object]</p>
>> <p><b>rsvp_alerts:</b> Returned when fields request parameter contains "rsvp_alerts" and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p>
>> <p><b>email_reminders:</b> Returned when fields request parameter contains "email_reminders" and is limited to organizers and event hosts, if false, event reminders are disabled</p>
>> <p><b>photo_album_id:</b> Returned when fields request parameter contains "photo_album_id" and returns the ID of the photo album for this event, if one exists</p>
>> <p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.,[object Object]</p>
>> <p><b>visibility:</b> Event visibility: "public", "members" or "public_limited". Events in private groups that do not expose limited information are visible only to that group's members and should not be made public.</p>
>> <p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p>
>> <p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p>
>> <p><b>how_to_find_us:</b> The information provided by the event host for "How will members find you there?". Visible when location is visible to the authenticated member</p>
>> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
>> <p><b>announced:</b> Organizers and hosts can see if the event was announced</p>
>> <p><b>photo_count:</b> Returned when fields request parameter contains "photo_count" and represents number of photos posted to the event</p>
>> <p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p>
>> <p><b>name:</b> The name of the event</p>
>> <p><b>self:</b> Returned when fields request parameter contains "self" and represents details particular to the authorized user, only present if requested and user is a member of the hosting group,[object Object]</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>> <p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p>
>> <p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less "trending". This value is only returned if requested in the fields parameter</p>
>> <p><b>status:</b> "cancelled", "upcoming", "past", "proposed", "suggested" or "draft"</p>
>
> <p><b>service_status:</b> An optional field which represents the current API service status</p>
>> <p><b>message:</b> A human displayable message</p>
>> <p><b>status:</b> May be one of 'ok', 'notice', or 'unavailable'</p>
>
> <p><b>ongoing_event:</b> The meetup event the current member has RSVP'd to that's currently happening</p>
>> <p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p>
>> <p><b>comment_count:</b> Returned when fields request parameter contains "comment_count" and represents number of comments posted to the event</p>
>> <p><b>rsvp_limit:</b> The number of "yes" RSVPs an event can have before members will be added to the waiting list</p>
>> <p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p>
>> <p><b>featured:</b> Returned when fields request parameter contains "featured" and returns "true" if the event is featured and "false" otherwise</p>
>> <p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p>
>> <p><b>survey_questions:</b> Returned when fields request parameter contains "survey_questions" for events with surveys,[object Object]</p>
>> <p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p>
>> <p><b>distance:</b> Distance in miles from the search location, if one was specified</p>
>> <p><b>venue_visibility:</b> Set to "members" or "public". The "venue" element will not be present if the visibility is "members" and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p>
>> <p><b>timezone:</b> Returned when fields request parameter contains "timezone". This represents the universal timezone identifier for the host group</p>
>> <p><b>fee:</b> Fee info returned when payment is defined,[object Object]</p>
>> <p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings,[object Object]</p>
>> <p><b>why:</b> We should do this because...</p>
>> <p><b>description:</b> Description of the event.</p>
>> <p><b>is_simplehtml:</b> Optional field, "true" when the event has been saved in a simplified HTML format, "false" otherwise.</p>
>> <p><b>short_link:</b> Returned when fields request parameter contains "short_link". If hosting group is private, this will return the group's short_link</p>
>> <p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p>
>> <p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p>
>> <p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.,[object Object]</p>
>> <p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p>
>> <p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p>
>> <p><b>photo_url:</b> URL of the event photo, if one exists</p>
>> <p><b>publish_status:</b> "published" or "draft" only visible to organizers</p>
>> <p><b>group:</b> Group that is hosting the event,[object Object]</p>
>> <p><b>rsvp_alerts:</b> Returned when fields request parameter contains "rsvp_alerts" and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p>
>> <p><b>email_reminders:</b> Returned when fields request parameter contains "email_reminders" and is limited to organizers and event hosts, if false, event reminders are disabled</p>
>> <p><b>photo_album_id:</b> Returned when fields request parameter contains "photo_album_id" and returns the ID of the photo album for this event, if one exists</p>
>> <p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.,[object Object]</p>
>> <p><b>visibility:</b> Event visibility: "public", "members" or "public_limited". Events in private groups that do not expose limited information are visible only to that group's members and should not be made public.</p>
>> <p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p>
>> <p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p>
>> <p><b>how_to_find_us:</b> The information provided by the event host for "How will members find you there?". Visible when location is visible to the authenticated member</p>
>> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
>> <p><b>announced:</b> Organizers and hosts can see if the event was announced</p>
>> <p><b>photo_count:</b> Returned when fields request parameter contains "photo_count" and represents number of photos posted to the event</p>
>> <p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p>
>> <p><b>name:</b> The name of the event</p>
>> <p><b>self:</b> Returned when fields request parameter contains "self" and represents details particular to the authorized user, only present if requested and user is a member of the hosting group,[object Object]</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>> <p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p>
>> <p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less "trending". This value is only returned if requested in the fields parameter</p>
>> <p><b>status:</b> "cancelled", "upcoming", "past", "proposed", "suggested" or "draft"</p>
>
> <p><b>notifications:</b> Optional field for including a list of member notifications</p>
>> <p><b>read:</b> True or False indicating whether a notification has been read by the person it was sent to</p>
>> <p><b>kind:</b> Identifier indicating the kind of notification. These may be one of comment, custom, donation_expire_notice, donation_potential_payment, dues, dues_confirm, dues_trial_notice, event_announce, event_announce_to_orgs, event_announce_untrusted, event_cancel, event_change, event_reminder, external_url, group_announce, group_announce_push, host_ping, join, like, org_approve, photo, photo_tag, reply, rsvp, rsvp_confirm, spot_open, webview_url</p>
>> <p><b>link:</b> Link to resource notification was triggered by</p>
>> <p><b>photo:</b> A photo related to the notifications. Potentially absent,[object Object]</p>
>> <p><b>setting:</b> The setting that controls the member's preference for receiving sendings of this kind of notification,[object Object]</p>
>> <p><b>target:</b> kind specific properties which may be used to navigate back to the source of the notification,[object Object]</p>
>> <p><b>important:</b> True or False indicating a notification's level of importance</p>
>> <p><b>photo_type:</b> Type of photo, event or member</p>
>> <p><b>self:</b> Information pertaining the authorized member associated with this notification,[object Object]</p>
>> <p><b>text:</b> Notification content as text</p>
>> <p><b>id:</b> A unique identifier for a notification</p>
>> <p><b>updated:</b> The last time the notification was modified, indicated as the time in milliseconds since the epoch</p>
>
> <p><b>next_event:</b> The next meetup event the current member has RSVP'd to</p>
>> <p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p>
>> <p><b>comment_count:</b> Returned when fields request parameter contains "comment_count" and represents number of comments posted to the event</p>
>> <p><b>rsvp_limit:</b> The number of "yes" RSVPs an event can have before members will be added to the waiting list</p>
>> <p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p>
>> <p><b>featured:</b> Returned when fields request parameter contains "featured" and returns "true" if the event is featured and "false" otherwise</p>
>> <p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p>
>> <p><b>survey_questions:</b> Returned when fields request parameter contains "survey_questions" for events with surveys,[object Object]</p>
>> <p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p>
>> <p><b>distance:</b> Distance in miles from the search location, if one was specified</p>
>> <p><b>venue_visibility:</b> Set to "members" or "public". The "venue" element will not be present if the visibility is "members" and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p>
>> <p><b>timezone:</b> Returned when fields request parameter contains "timezone". This represents the universal timezone identifier for the host group</p>
>> <p><b>fee:</b> Fee info returned when payment is defined,[object Object]</p>
>> <p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings,[object Object]</p>
>> <p><b>why:</b> We should do this because...</p>
>> <p><b>description:</b> Description of the event.</p>
>> <p><b>is_simplehtml:</b> Optional field, "true" when the event has been saved in a simplified HTML format, "false" otherwise.</p>
>> <p><b>short_link:</b> Returned when fields request parameter contains "short_link". If hosting group is private, this will return the group's short_link</p>
>> <p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p>
>> <p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p>
>> <p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.,[object Object]</p>
>> <p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p>
>> <p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p>
>> <p><b>photo_url:</b> URL of the event photo, if one exists</p>
>> <p><b>publish_status:</b> "published" or "draft" only visible to organizers</p>
>> <p><b>group:</b> Group that is hosting the event,[object Object]</p>
>> <p><b>rsvp_alerts:</b> Returned when fields request parameter contains "rsvp_alerts" and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p>
>> <p><b>email_reminders:</b> Returned when fields request parameter contains "email_reminders" and is limited to organizers and event hosts, if false, event reminders are disabled</p>
>> <p><b>photo_album_id:</b> Returned when fields request parameter contains "photo_album_id" and returns the ID of the photo album for this event, if one exists</p>
>> <p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.,[object Object]</p>
>> <p><b>visibility:</b> Event visibility: "public", "members" or "public_limited". Events in private groups that do not expose limited information are visible only to that group's members and should not be made public.</p>
>> <p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p>
>> <p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p>
>> <p><b>how_to_find_us:</b> The information provided by the event host for "How will members find you there?". Visible when location is visible to the authenticated member</p>
>> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
>> <p><b>announced:</b> Organizers and hosts can see if the event was announced</p>
>> <p><b>photo_count:</b> Returned when fields request parameter contains "photo_count" and represents number of photos posted to the event</p>
>> <p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p>
>> <p><b>name:</b> The name of the event</p>
>> <p><b>self:</b> Returned when fields request parameter contains "self" and represents details particular to the authorized user, only present if requested and user is a member of the hosting group,[object Object]</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>> <p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p>
>> <p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less "trending". This value is only returned if requested in the fields parameter</p>
>> <p><b>status:</b> "cancelled", "upcoming", "past", "proposed", "suggested" or "draft"</p>
>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Chunked HTTP RSVP Stream

Live HTTP stream of RSVPs within public Meetup groups. This method uses [chunked 
transfer encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding) 
to maintain a persistent connection with the client. This connection will only be 
terminated for server maintenance or a connection error.
    
```Javascript
meetup.getRSVPs(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>This method does not require authentication, or any parameters. Applications should
                           only need a single connection to the stream, and at most 10 connections are allowed
                           per client IP address.</i>
> <p><b>since_mtime:</b> Return recent RSVP with an mtime greater than the supplied time, in milliseconds since the epoch</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>
This stream includes the same JSON notification objects as its long-polling
[counterpart](#polling). These are served one per HTTP chunk and terminated
by newlines.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Watchlist remove
Remove yourself from an event watch list
```Javascript
meetup.deleteEventsWatchlist(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>No parameters are required. You should only call this method if you request the fields parameter 'self' in any events methods and get back a self.actions field containing 'unwatch'</i>
> <p><b>*urlname:</b> Group URL Name</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>A successful watchlist removal will result in the json message {"status":"not_watching"}. You may optionally send a fields parameter with the value of "self" to fetch rsvp_actions for the authenticated member</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Watchlist add
Add yourself to an event watch list to get notified when a spot becomes available
```Javascript
meetup.postEventsWatchlist(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>No parameters are required. You should only call this method if you request the fields parameter 'self' in any events methods and get back a self.actions field containing 'watch'</i>
> <p><b>*urlname:</b> Group URL Name</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>A successful add will result in the json message {"status":"watching"}</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Comments
This method returns messages that appear under "Talk about this Meetup". To post messages, see the corresponding write method.
```Javascript
meetup.getEventComments(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameters must be supplied with the request.</i>
> <p><b>*comment_id:</b> Return comments for a given set of comment IDs, separated by commas</p>
> <p><b>*member_id:</b> Return comments for the given member_ids, separated by commas</p>
> <p><b>fields:</b> Optionally accepts the value "member_photo" or "notifications"</p>
> <p><b>*group_id:</b> Return comments in groups with these ID numbers, separated by commas</p>
> <p><b>*event_id:</b> Return comments on these events, separated by commas.</p>

<b>Ordering</b>

> <p><b>name:</b> Order by the name of the member</p>
> <p><b>thread:</b> Order by comment threads, those with the most recent activity are listed first. Only one event may be provided and desc not supported. Also note that with this ordering, *replies* are excluded from pagination accounting. Only top-level comments will be capped at the page size.</p>
> <p><b>time:</b> Order by the time that each rating was posted (default: descending)</p>


<b>Response</b>

> <p><b>member_id:</b> The ID of the member that posted the comment. May be 0 for former members</p>
> <p><b>like_count:</b> optional fields parameter which adds the number of likes this comment has received</p>
> <p><b>member_photo:</b> If the optional "fields" parameter contains "member_photo", the member photo associated with the comment</p>
>> <p><b>photo_id:</b> ID of the photo</p>
>> <p><b>photo_link:</b> URL for the standard sized photo</p>
>> <p><b>thumb_link:</b> URL for the thumbnail sized photo</p>
>> <p><b>hires_link:</b> URL for the original sized photo</p>
>
> <p><b>comment_url:</b> URL for the event comment on meetup.com</p>
> <p><b>member_name:</b> The name of the member that posted the comment. May be "Former Member" for former members</p>
> <p><b>in_reply_to:</b> If this is a reply, the ID of the comment replied to</p>
> <p><b>event_comment_id:</b> The ID of this comment</p>
> <p><b>event_id:</b> The string ID of the event the comment belongs to</p>
> <p><b>group_id:</b> The ID of the group that the event belongs to</p>
> <p><b>self:</b> Optional field with details particular to the authorized user, only present if requested and user is a member of the hosting group</p>
>> <p><b>actions:</b> list of actions the current user may perform on this comment, potentially: 'flag_spam', 'delete', 'like' or 'unlike'</p>
>
> <p><b>comment:</b> The comment the member left for the event</p>
> <p><b>event:</b> Optional field, basic info on event associated with comment</p>
>> <p><b>name:</b> Name of the event</p>
>> <p><b>id:</b> String ID of the event</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
>
> <p><b>notifications:</b> optional fields parameter to append the authorized member's current notification preference for the given comment</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Comment
This method posts messages that appear under "Talk about this Meetup".
```Javascript
meetup.postEventComment(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>All of the required parameters must be supplied with the request, which must be an HTTP POST. The currently authenticated user must be a member of the group hosting the event</i>
> <p><b>*comment:</b> The comment text</p>
> <p><b>*in_reply_to:</b> If this comment is a reply, the ID of the comment being replied to</p>
> <p><b>notifications:</b> Notification control for authorized member on this comment thread. "on" will result in notifications being sent. "off" will opt the member out of notifications for this comment thread. Defaults to "on" unless the member previous opted out of notifications on the thread.</p>
> <p><b>*event_id:</b> The event related to this comment.</p>



<b>Response</b>

<i>If successful, this method responds with a "201 Created" status and a JSON or XML body consisting of the posted comment in the same fields as the response items of the [Event Comment Get](http://www.meetup.com/meetup_api/docs/2/event_comment/#get) method.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Comment Get
Retrieve a single event comment or reply
```Javascript
meetup.getEventComment(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed.</i>
> <p><b>fields:</b> comma-separate list of optional fields</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

> <p><b>member_id:</b> The ID of the member that posted the comment. May be 0 for former members</p>
> <p><b>like_count:</b> optional fields parameter which adds the number of likes this comment has received</p>
> <p><b>member_photo:</b> If the optional "fields" parameter contains "member_photo", the member photo associated with the comment</p>
>> <p><b>photo_id:</b> ID of the photo</p>
>> <p><b>photo_link:</b> URL for the standard sized photo</p>
>> <p><b>thumb_link:</b> URL for the thumbnail sized photo</p>
>> <p><b>hires_link:</b> URL for the original sized photo</p>
>
> <p><b>comment_url:</b> URL for the event comment on meetup.com</p>
> <p><b>member_name:</b> The name of the member that posted the comment. May be "Former Member" for former members</p>
> <p><b>in_reply_to:</b> If this is a reply, the ID of the comment replied to</p>
> <p><b>event_comment_id:</b> The ID of this comment</p>
> <p><b>event_id:</b> The string ID of the event the comment belongs to</p>
> <p><b>replies:</b> Optional fields parameter returning array of the last 20 replies to comment</p>
> <p><b>group_id:</b> The ID of the group that the event belongs to</p>
> <p><b>self:</b> Optional field with details particular to the authorized user, only present if requested and user is a member of the hosting group</p>
>> <p><b>actions:</b> list of actions the current user may perform on this comment, potentially: 'flag_spam', 'delete', 'like' or 'unlike'</p>
>
> <p><b>comment:</b> The comment the member left for the event</p>
> <p><b>event:</b> Optional field, basic info on event associated with comment</p>
>> <p><b>name:</b> Name of the event</p>
>> <p><b>id:</b> String ID of the event</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
>
> <p><b>notifications:</b> optional fields parameter to append the authorized member's current notification preference for the given comment</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Comment Delete
Delete a single event comment or reply
```Javascript
meetup.deleteEventComment(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed.</i>
> <p><b>fields:</b> comma-separate list of optional fields</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>Returns an HTTP 200 response if delete was successful, 401 if unauthorized.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Comment Flag
This method creates a spam report for comment content
```Javascript
meetup.postEventCommentFlag(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>All required parameters must be supplied.</i>
> <p><b>*comment_id:</b> The id of the comment</p>
> <p><b>reason:</b> Reason for flagging the comment. May be one of inappropriate, spam</p>



<b>Response</b>

<i>If successful, this method returns a 202 Accepted response.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Comment Unsubscribe
Unsubscribe to notifications for updates to a given comment thread
```Javascript
meetup.deleteEventCommentSubscribe(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed. :id in the path should be the id of comment being replied to which you are unsubscribing to notifications from</i>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>Returns an HTTP 200 response if delete was successful, 401 if unauthorized.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Comment Subscribe
Subscribe to notifications on updates to a given comment thread
```Javascript
meetup.postEventCommentSubscribe(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed. :id in the path should be id of comment being replied to which you are subscribing to notifications for</i>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>Returns an HTTP 200 response if delete was successful, 401 if unauthorized.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Comment Like
Like a given Event comment
```Javascript
meetup.postEventCommentLike(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed. :id in the path should be the id of the comment you are liking</i>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>Returns an HTTP 200 response if delete was successful, 401 if unauthorized.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Comment Unlike
Unlike a given Event comment
```Javascript
meetup.deleteEventCommentLike(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed. :id in the path should be the id of the comment you are unliking</i>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>Returns an HTTP 200 response if delete was successful, 401 if unauthorized.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Comment Likes
Api for listing likes of a given event comment
```Javascript
meetup.getEventCommentLikes(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameters must be supplied with the request.</i>
> <p><b>*comment_id:</b> Return likes for a given comment_id</p>

<b>Ordering</b>

> <p><b>created:</b> Order by the time the member liked like comment (default: descending)</p>


<b>Response</b>

> <p><b>member:</b> member who liked the comment</p>
>> <p><b>member_id:</b> Member's ID</p>
>> <p><b>member_state:</b> Optional field</p>
>> <p><b>member_city:</b> Optional field</p>
>> <p><b>name:</b> Name of the member</p>
>> <p><b>photo:</b> if available, the member's photo,[object Object]</p>
>> <p><b>member_country:</b> Optional field</p>
>
> <p><b>event_comment_id:</b> ID of the comment liked</p>
> <p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## OpenEvents
Searches for recent and upcoming public events hosted by Meetup groups. Its search window  is the past one month through the next three months, and is subject to change. Open Events is optimized to search for current events by location, category, topic, or text, and only lists Meetups that have **3 or more RSVPs**. The number or results returned with each request is not guaranteed to be the same as the page size due to secondary filtering. If you're looking for a particular event or events within a particular group, use the standard [Events](http://www.meetup.com/meetup_api/docs/2/events/) method.
```Javascript
meetup.getStreamOpenEvents(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request.

For geo-based requests, you may provide a location in one of three ways. By `lat` and `lon`, by `zip`, or by `country`, `city`, and optionally a `state`, if the provided country has states.

Some groups, while remaining private, still wish to show some information about their events. You can include these events in results using the `limited_events` request parameter.</i>
> <p><b>and_text:</b> Changes the interpretation of the "text" field from OR'd terms to AND'd terms</p>
> <p><b>*lat:</b> A valid latitude, limits the returned group events to those within radius miles</p>
> <p><b>*zip:</b> A valid US zip code, limits the returned groups to those within radius miles</p>
> <p><b>*country:</b> A valid country code</p>
> <p><b>*topic:</b> Return events in the specified topic or topics specified by commas. This is the topic "urlkey" returned by the Topics method. If all supplied topics are unknown, a 400 error response is returned with the code "badtopic".</p>
> <p><b>*city:</b> A valid city</p>
> <p><b>limited_events:</b> Include limited event information for private groups that wish to expose only a small amount of information about their events. This includes just: id, name, utc_offset, time, duration, yes_rsvp_count, waitlist_count, group, visibility, timezone. Value must be true or false.</p>
> <p><b>text_format:</b> Format of the description text, "html" or "plain". Defaults to "html"</p>
> <p><b>*state:</b> If searching in a country with states, a valid 2 character state code</p>
> <p><b>*text:</b> Events that contain the given term or terms somewhere in their content. The terms are OR'd by default. Separate terms with " AND " for events that have combined terms. To have terms automatically AND'd, set the "and_text" to true</p>
> <p><b>*category:</b> Return events in the specified category or categories specified by commas. This is the category id returned by the Categories method.</p>
> <p><b>*lon:</b> A valid longitude, limits the returned group events to those within radius miles</p>
> <p><b>time:</b> Return events scheduled within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as "1m" for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above). Note: to retrieve past events you must also update status value</p>
> <p><b>radius:</b> Radius, in miles for geographic requests, default 25.0 -- maximum 100. May also be specified as "smart", a dynamic radius based on the number of active groups in the area</p>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p>
> <p><b>status:</b> Status may be "upcoming", "past" or both separated by a comma. The default is "upcoming" only</p>

<b>Ordering</b>

> <p><b>trending:</b> you will likely want to specify "desc=true" to get the best trending results first.</p>
> <p><b>time:</b> (default order) ascending</p>
> <p><b>distance:</b> ordering is approximate and will not exactly match the values in the "distance" field.</p>


<b>Response</b>

> <p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p>
> <p><b>comment_count:</b> Returned when fields request parameter contains "comment_count" and represents number of comments posted to the event</p>
> <p><b>rsvp_limit:</b> The number of "yes" RSVPs an event can have before members will be added to the waiting list</p>
> <p><b>venue:</b> Venue, if selected and not hidden</p>
>> <p><b>zip:</b> ZIP code if, venue is in US or Canada</p>
>> <p><b>lat, lon:</b> Geographic coordinates of venue</p>
>> <p><b>phone:</b> Phone number of venue</p>
>> <p><b>address_1:</b> Line 1 of venue address</p>
>> <p><b>city, state, country:</b> City, Country and if in US state of venue</p>
>> <p><b>address_2:</b> Line 2 of venue address</p>
>> <p><b>address_3:</b> Line 3 of venue address</p>
>> <p><b>name:</b> Venue name</p>
>> <p><b>id:</b> Venue id</p>
>> <p><b>repinned:</b> true if the editor of the event altered the original venues pin location, false otherwise</p>
>
> <p><b>featured:</b> Returned when fields request parameter contains "featured" and returns "true" if the event is featured and "false" otherwise</p>
> <p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p>
> <p><b>survey_questions:</b> Returned when fields request parameter contains "survey_questions" for events with surveys</p>
>> <p><b>id:</b> Question identifier</p>
>> <p><b>question:</b> Question text</p>
>> <p><b>required:</b> Flag indicating if a response to this question is required to RSVP. Currently always false.</p>
>
> <p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p>
> <p><b>distance:</b> Distance in miles from the search location, if one was specified</p>
> <p><b>venue_visibility:</b> Set to "members" or "public". The "venue" element will not be present if the visibility is "members" and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p>
> <p><b>timezone:</b> Returned when fields request parameter contains "timezone". This represents the universal timezone identifier for the host group</p>
> <p><b>fee:</b> Fee info returned when payment is defined</p>
>> <p><b>amount:</b> Amount of the fee</p>
>> <p><b>accepts:</b> Accepted method of payment. Can be one of "paypal", "amazon", or "cash"</p>
>> <p><b>description:</b> Fee description, typically "per person"</p>
>> <p><b>currency:</b> Currency accepted for fee</p>
>> <p><b>label:</b> Fee label, typically "Price"</p>
>> <p><b>required:</b> "1" if payment is required to RSVP, "0" otherwise</p>
>
> <p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings</p>
>> <p><b>count:</b> Number of ratings been collected</p>
>> <p><b>average:</b> Average of collected ratings</p>
>
> <p><b>why:</b> We should do this because...</p>
> <p><b>description:</b> Description of the event.</p>
> <p><b>is_simplehtml:</b> Optional field, "true" when the event has been saved in a simplified HTML format, "false" otherwise.</p>
> <p><b>short_link:</b> Returned when fields request parameter contains "short_link". If hosting group is private, this will return the group's short_link</p>
> <p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p>
> <p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p>
> <p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.</p>
>> <p><b>member_id:</b> The host's member id</p>
>> <p><b>member_name:</b> The host's member name</p>
>
> <p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p>
> <p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p>
> <p><b>photo_url:</b> URL of the event photo, if one exists</p>
> <p><b>publish_status:</b> "published" or "draft" only visible to organizers</p>
> <p><b>group:</b> Group that is hosting the event</p>
>> <p><b>topics:</b> Optional field. Topics related to this group,[object Object]</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>group_photo:</b> Returned when fields request parameter contains "group_photo" and represents photo for the group hosting the event,[object Object]</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>approved:</b> Returned when fields request parameter contains "group_approved". True if this group has been approved. New groups are generally approved (or removed) soon after creation.</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>self:</b> Returned when fields request parameter contains 'self_membership_dues' or 'group_status',[object Object]</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>category:</b> Optional field. Category of this group,[object Object]</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>membership_dues:</b> Returned when fields request parameter contains "group_membership_dues",[object Object]</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>
> <p><b>rsvp_alerts:</b> Returned when fields request parameter contains "rsvp_alerts" and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p>
> <p><b>email_reminders:</b> Returned when fields request parameter contains "email_reminders" and is limited to organizers and event hosts, if false, event reminders are disabled</p>
> <p><b>photo_album_id:</b> Returned when fields request parameter contains "photo_album_id" and returns the ID of the photo album for this event, if one exists</p>
> <p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.</p>
>> <p><b>refund_policy:</b> The organizer-defined terms for refunds. If this is defined, you must provide the authenticated member a way to access this information before they can RSVP. They will need to agree to these terms before they RSVP,[object Object]</p>
>> <p><b>open_time:</b> UTC time that members may begin to RSVP</p>
>> <p><b>closed:</b> Flag indicating that RSVPing is closed for the event. 1 is true 0 is false</p>
>> <p><b>guest_limit:</b> Number of guests members may include in their RSVP, 0 or more</p>
>> <p><b>waitlisting:</b> Wait list handling when RSVP limit is reached. Value may be one of "auto", "manual" or "off"</p>
>> <p><b>close_time:</b> UTC time that RSVPs will no longer be accepted, though organizers may close RSVPs earlier</p>
>
> <p><b>visibility:</b> Event visibility: "public", "members" or "public_limited". Events in private groups that do not expose limited information are visible only to that group's members and should not be made public.</p>
> <p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p>
> <p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p>
> <p><b>how_to_find_us:</b> The information provided by the event host for "How will members find you there?". Visible when location is visible to the authenticated member</p>
> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
> <p><b>announced:</b> Organizers and hosts can see if the event was announced</p>
> <p><b>photo_count:</b> Returned when fields request parameter contains "photo_count" and represents number of photos posted to the event</p>
> <p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p>
> <p><b>name:</b> The name of the event</p>
> <p><b>self:</b> Returned when fields request parameter contains "self" and represents details particular to the authorized user, only present if requested and user is a member of the hosting group</p>
>> <p><b>rated:</b> Boolean indicator of whether the current member rated the event or not</p>
>> <p><b>pay_status:</b> The authenticated member's payment status. This may be one of 'none', 'paid', 'partially_paid', 'payment_pending', 'echeck_pending', 'refund_pending', 'partially_refunded', 'refunded'.</p>
>> <p><b>role:</b> The authenticated member's role in within the group, if any. This may be one of: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>watching:</b> For events without waitlist you may check your watchlist status with this property. Values may either be true of false.</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially: "announce" to announce the event to the group's members, "attendance" to view or take attendance for the event, "payments" to mark members as paid if the event is a paid event, "publish" to publish a draft event, "edit" to edit the event information, "edit_hosts" to edit the hosts for the event, "delete" to delete the event, "rsvp" to RSVP yes or no to the event, or "wait" to get on the waiting list (using the same RSVP methods). For events without a waitlist, you may see either "watch" or "unwatch" to watch for opening spots for the event when the event is full. If an organizer requires membership dues to rsvp and the authorized member has not paid theirs, "dues" will be included</p>
>> <p><b>rsvp:</b> Member's RSVP, if any,[object Object]</p>
>
> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
> <p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p>
> <p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less "trending". This value is only returned if requested in the fields parameter</p>
> <p><b>status:</b> "cancelled", "upcoming", "past", "proposed", "suggested" or "draft"</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Attendance Taking
Takes Member attendance for an Event. Limited for use by administrative members.
```Javascript
meetup.takeEventAttendance(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The urlname parameter may be any valid group urlname or domain name. The id parameter must be a valid alphanumeric Meetup event identifier. Highlighted fields are required.</i>
> <p><b>guests:</b> The number of guests accompanying member. Maximum of 99 is allowed. When providing multiple values in the `member` field, this value is ignored</p>
> <p><b>headcount:</b> Sets the overall headcount for the event. This may not necessarily correlate with the list of attendees in this group if the event is part of a joint Meetup event. When providing multiple values in the `member` field, this value is ignored</p>
> <p><b>*member:</b> A valid IDs of members of the group hosting the event</p>
> <p><b>*status:</b> An attendance status for the provided members. Must be one of: noshow, absent, attended</p>
> <p><b>*urlname:</b> Group URL Name</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>If successful, this method will return a 200 response with a JSON-encoded success message, otherwise failures will result a 400 response</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Ratings
API method for accessing Meetup comments
```Javascript
meetup.getEventRatings(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameters must be supplied with the request.</i>
> <p><b>member_id:</b> The ID of a member to filter ratings on</p>
> <p><b>*event_id:</b> The ID of the event to fetch ratings data for</p>

<b>Ordering</b>

> <p><b>rating:</b> Order by the value for each rating posted</p>
> <p><b>time:</b> Order by the time that each rating was posted</p>


<b>Response</b>

> <p><b>member_id:</b> id of the member leaving the review</p>
> <p><b>event_id:</b> The string ID of the event</p>
> <p><b>group_id:</b> The ID of the group that the event belongs to</p>
> <p><b>rating:</b> Only present if the authenticated member is the reviewer; number of stars given</p>
> <p><b>time:</b> The date/time that the review was created</p>
> <p><b>member_name:</b> name of member leaving th review</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Rating
This method allows members to posts rating for an event after it's occurred. Only permitted for members who rsvp'd "yes" or "maybe" to the event
```Javascript
meetup.postEventRating(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

> <p><b>attendee_count:</b> The number of attendees for the event (organizers/assistant organizers/co-organizers/event organizers/event hosts only)</p>
> <p><b>*rating:</b> The member's rating (either 1, 2, 3, 4, or 5)</p>
> <p><b>*event_id:</b> The ID of the event to fetch ratings data for</p>



<b>Response</b>

> <p><b>rating:</b> The overall average rating of the event</p>
> <p><b>event_id:</b> The string ID of the event</p>
> <p><b>time:</b> The time that the event was created</p>
> <p><b>group_id:</b> The ID of the group</p>
> <p><b>rating_count:</b> The number of reviews posted for the event</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Attendance
Lists attendance records for Meetup events. Limited for use by administrative members.
```Javascript
meetup.getEventAttendance(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The urlname parameter may be any valid group urlname or domain name. The id parameter must be a valid alphanumeric Meetup event identifier</i>
> <p><b>filter:</b> A named filter to apply to the attendance list. These are roughly equivalent to the set of filters you will see in the attendance tool on the site. These filters correspond with attendance records as well as each member's original RSVP status. The filter value be one of: maybe, waitlist, yes, absent, all, attended, noshow, excused, no. The default is 'attended'. The 'absent' filter represents all members not in attendance including members with a 'noshow' status. An 'excused' absence is an absent member marked as such by an administrative member</p>
> <p><b>member:</b> Raw text used to search for member by name. This may only be applied when the filter parameter is set to 'all'. The provided text must consist of at least 2 characters.</p>
> <p><b>*urlname:</b> Group URL Name</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

> <p><b>member:</b> Member in or not in attendance</p>
>> <p><b>name:</b> Name of the member</p>
>> <p><b>photo:</b> Member's photo, if available,[object Object]</p>
>> <p><b>id:</b> Numeric member ID</p>
>
> <p><b>rsvp:</b> RSVP, if member originally RSVP'd</p>
>> <p><b>guests:</b> number of guests</p>
>> <p><b>response:</b> Member's original RSVP response. May be one of: maybe, waitlist, yes, no, havent</p>
>
> <p><b>status:</b> The member's attendance status. May be one of: noshow, absent, attended</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Concierge
Recommends upcoming meetups for the authorized member in a given location and in thier groups
```Javascript
meetup.getConcierge(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>For geo-based requests, you may provide a location in one of three ways. By `lat` and `lon`, by `zip`, or by `country`, `city`, and optionally a `state`, if the provided country has states.

If the server is unable to produce recommendations in a suitable amount of time, a 503 error will be returned. If no parameters are specified, Meetups are recommended for the upcoming week in the member's default location.

Pagination works a little differently in this method than in others. Rather than using "offset" and "page" request parameters, this method uses an opaque "page_token" request parameter to determine the page of results returned. If there are more results, the "next" property of the [meta section](http://www.meetup.com/meetup_api/docs/#meta) of the response will contain the next page's page_token. The number of results returned is not deterministic but a best-effort attempt will be made to return at least some.
</i>
> <p><b>zip:</b> A valid US zip code, limits the returned groups to those within radius miles</p>
> <p><b>country:</b> A valid country code</p>
> <p><b>city:</b> A valid city</p>
> <p><b>lon:</b> A valid longitude, limits the returned group events to those within radius miles</p>
> <p><b>text_format:</b> Format of the description text, "html", "plain", or "simplehtml". Defaults to "html"</p>
> <p><b>category_id:</b> Comma delimited list of category ids to limit recommendations to</p>
> <p><b>page_token:</b> An opaque string used to page through results. This can be found appended to the 'next' link in the meta section of the response.</p>
> <p><b>state:</b> If searching in a country with states, a valid 2 character state code</p>
> <p><b>time:</b> Return events scheduled within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as "1m" for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above). Note: to retrieve past events you must also update status value</p>
> <p><b>topic_id:</b> Comma delimited list of topics to help inform recommendation</p>
> <p><b>radius:</b> Radius, in miles for geographic requests, defaults to the member's preferred radius or 0.5 -- maximum 100. May also be specified as "smart", a dynamic radius based on the number of active groups in the area</p>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p>
> <p><b>with_friends:</b> Boolean parameter. When set to true, events hosted by groups you have friends in will be recommended</p>
> <p><b>self_groups:</b> set to "include" or "exclude" groups the authorized member belongs to. The default is "include". This includes groups in locations that may differ than the provided location</p>
> <p><b>lat:</b> A valid latitude, limits the returned group events to those within radius miles</p>

<b>Ordering</b>

> <p><b>time:</b> ascending time is the default and only ordering</p>


<b>Response</b>

> <p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p>
> <p><b>comment_count:</b> Returned when fields request parameter contains "comment_count" and represents number of comments posted to the event</p>
> <p><b>rsvp_limit:</b> The number of "yes" RSVPs an event can have before members will be added to the waiting list</p>
> <p><b>venue:</b> Venue, if selected and not hidden</p>
>> <p><b>zip:</b> ZIP code if, venue is in US or Canada</p>
>> <p><b>lat, lon:</b> Geographic coordinates of venue</p>
>> <p><b>phone:</b> Phone number of venue</p>
>> <p><b>address_1:</b> Line 1 of venue address</p>
>> <p><b>city, state, country:</b> City, Country and if in US state of venue</p>
>> <p><b>address_2:</b> Line 2 of venue address</p>
>> <p><b>address_3:</b> Line 3 of venue address</p>
>> <p><b>name:</b> Venue name</p>
>> <p><b>id:</b> Venue id</p>
>> <p><b>repinned:</b> true if the editor of the event altered the original venues pin location, false otherwise</p>
>
> <p><b>featured:</b> Returned when fields request parameter contains "featured" and returns "true" if the event is featured and "false" otherwise</p>
> <p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p>
> <p><b>survey_questions:</b> Returned when fields request parameter contains "survey_questions" for events with surveys</p>
>> <p><b>id:</b> Question identifier</p>
>> <p><b>question:</b> Question text</p>
>> <p><b>required:</b> Flag indicating if a response to this question is required to RSVP. Currently always false.</p>
>
> <p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p>
> <p><b>distance:</b> Distance in miles from the search location, if one was specified</p>
> <p><b>venue_visibility:</b> Set to "members" or "public". The "venue" element will not be present if the visibility is "members" and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p>
> <p><b>timezone:</b> Returned when fields request parameter contains "timezone". This represents the universal timezone identifier for the host group</p>
> <p><b>fee:</b> Fee info returned when payment is defined</p>
>> <p><b>amount:</b> Amount of the fee</p>
>> <p><b>accepts:</b> Accepted method of payment. Can be one of "paypal", "amazon", or "cash"</p>
>> <p><b>description:</b> Fee description, typically "per person"</p>
>> <p><b>currency:</b> Currency accepted for fee</p>
>> <p><b>label:</b> Fee label, typically "Price"</p>
>> <p><b>required:</b> "1" if payment is required to RSVP, "0" otherwise</p>
>
> <p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings</p>
>> <p><b>count:</b> Number of ratings been collected</p>
>> <p><b>average:</b> Average of collected ratings</p>
>
> <p><b>why:</b> We should do this because...</p>
> <p><b>description:</b> Description of the event.</p>
> <p><b>is_simplehtml:</b> Optional field, "true" when the event has been saved in a simplified HTML format, "false" otherwise.</p>
> <p><b>short_link:</b> Returned when fields request parameter contains "short_link". If hosting group is private, this will return the group's short_link</p>
> <p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p>
> <p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p>
> <p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.</p>
>> <p><b>member_id:</b> The host's member id</p>
>> <p><b>member_name:</b> The host's member name</p>
>
> <p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p>
> <p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p>
> <p><b>photo_url:</b> URL of the event photo, if one exists</p>
> <p><b>publish_status:</b> "published" or "draft" only visible to organizers</p>
> <p><b>group:</b> Group that is hosting the event</p>
>> <p><b>topics:</b> Optional field. Topics related to this group,[object Object]</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>group_photo:</b> Returned when fields request parameter contains "group_photo" and represents photo for the group hosting the event,[object Object]</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>approved:</b> Returned when fields request parameter contains "group_approved". True if this group has been approved. New groups are generally approved (or removed) soon after creation.</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>self:</b> Returned when fields request parameter contains 'self_membership_dues' or 'group_status',[object Object]</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>category:</b> Optional field. Category of this group,[object Object]</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>membership_dues:</b> Returned when fields request parameter contains "group_membership_dues",[object Object]</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>
> <p><b>rsvp_alerts:</b> Returned when fields request parameter contains "rsvp_alerts" and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p>
> <p><b>email_reminders:</b> Returned when fields request parameter contains "email_reminders" and is limited to organizers and event hosts, if false, event reminders are disabled</p>
> <p><b>photo_album_id:</b> Returned when fields request parameter contains "photo_album_id" and returns the ID of the photo album for this event, if one exists</p>
> <p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.</p>
>> <p><b>refund_policy:</b> The organizer-defined terms for refunds. If this is defined, you must provide the authenticated member a way to access this information before they can RSVP. They will need to agree to these terms before they RSVP,[object Object]</p>
>> <p><b>open_time:</b> UTC time that members may begin to RSVP</p>
>> <p><b>closed:</b> Flag indicating that RSVPing is closed for the event. 1 is true 0 is false</p>
>> <p><b>guest_limit:</b> Number of guests members may include in their RSVP, 0 or more</p>
>> <p><b>waitlisting:</b> Wait list handling when RSVP limit is reached. Value may be one of "auto", "manual" or "off"</p>
>> <p><b>close_time:</b> UTC time that RSVPs will no longer be accepted, though organizers may close RSVPs earlier</p>
>
> <p><b>visibility:</b> Event visibility: "public", "members" or "public_limited". Events in private groups that do not expose limited information are visible only to that group's members and should not be made public.</p>
> <p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p>
> <p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p>
> <p><b>how_to_find_us:</b> The information provided by the event host for "How will members find you there?". Visible when location is visible to the authenticated member</p>
> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
> <p><b>announced:</b> Organizers and hosts can see if the event was announced</p>
> <p><b>photo_count:</b> Returned when fields request parameter contains "photo_count" and represents number of photos posted to the event</p>
> <p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p>
> <p><b>name:</b> The name of the event</p>
> <p><b>self:</b> Returned when fields request parameter contains "self" and represents details particular to the authorized user, only present if requested and user is a member of the hosting group</p>
>> <p><b>rated:</b> Boolean indicator of whether the current member rated the event or not</p>
>> <p><b>pay_status:</b> The authenticated member's payment status. This may be one of 'none', 'paid', 'partially_paid', 'payment_pending', 'echeck_pending', 'refund_pending', 'partially_refunded', 'refunded'.</p>
>> <p><b>role:</b> The authenticated member's role in within the group, if any. This may be one of: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>watching:</b> For events without waitlist you may check your watchlist status with this property. Values may either be true of false.</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially: "announce" to announce the event to the group's members, "attendance" to view or take attendance for the event, "payments" to mark members as paid if the event is a paid event, "publish" to publish a draft event, "edit" to edit the event information, "edit_hosts" to edit the hosts for the event, "delete" to delete the event, "rsvp" to RSVP yes or no to the event, or "wait" to get on the waiting list (using the same RSVP methods). For events without a waitlist, you may see either "watch" or "unwatch" to watch for opening spots for the event when the event is full. If an organizer requires membership dues to rsvp and the authorized member has not paid theirs, "dues" will be included</p>
>> <p><b>rsvp:</b> Member's RSVP, if any,[object Object]</p>
>
> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
> <p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p>
> <p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less "trending". This value is only returned if requested in the fields parameter</p>
> <p><b>status:</b> "cancelled", "upcoming", "past", "proposed", "suggested" or "draft"</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Events
Access Meetup events using a group, member, or event id. Events in private groups are available only to authenticated members of those groups. To search events by topic or location, see [Open Events](http://www.meetup.com/meetup_api/docs/2/open_events).
```Javascript
meetup.getEvents(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request. Some groups, while remaining private, still wish to show some information about their events. You can include these events in results using the `limited_events` request parameter.</i>
> <p><b>*rsvp:</b> Filters events by the currently authenticated member's RSVP status. May be a comma delimited list of "yes", "no", "waitlist", "maybe" or "none"</p>
> <p><b>*group_urlname:</b> Path to group from meetup.com, no slashes</p>
> <p><b>*event_id:</b> Multiple ids may be separated with commas</p>
> <p><b>*group_id:</b> Multiple ids may be separated with commas</p>
> <p><b>limited_events:</b> Include limited event information for private groups that wish to expose only a small amount of information about their events. This includes just: id, name, utc_offset, time, duration, yes_rsvp_count, waitlist_count, group, visibility, timezone. Value must be true or false.</p>
> <p><b>text_format:</b> Format of the description text, "html" or "plain". Defaults to "html"</p>
> <p><b>*group_domain:</b> Group custom domain</p>
> <p><b>*venue_id:</b> Multiple ids may be separated with commas</p>
> <p><b>*member_id:</b> Single member id, to find events in this member's groups</p>
> <p><b>time:</b> Return events scheduled within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as "1m" for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above). Note: to retrieve past events you must also update status value</p>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p>
> <p><b>status:</b> Status may be "upcoming", "past", "proposed", "suggested", "cancelled", "draft" or multiple separated by a comma. The default is "upcoming", which includes Meetups that are happening now according to their **duration**. Meetups that are "proposed" or "suggested" do not have a date assigned; the former are listed on the site as <i>official</i> while the latter appear as <i>in the making</i>. Drafts are only visible to organizers of groups hosting the events.</p>

<b>Ordering</b>

> <p><b>time:</b> (default order) ascending</p>


<b>Response</b>

> <p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p>
> <p><b>comment_count:</b> Returned when fields request parameter contains "comment_count" and represents number of comments posted to the event</p>
> <p><b>rsvp_limit:</b> The number of "yes" RSVPs an event can have before members will be added to the waiting list</p>
> <p><b>venue:</b> Venue, if selected and not hidden</p>
>> <p><b>zip:</b> ZIP code if, venue is in US or Canada</p>
>> <p><b>lat, lon:</b> Geographic coordinates of venue</p>
>> <p><b>phone:</b> Phone number of venue</p>
>> <p><b>address_1:</b> Line 1 of venue address</p>
>> <p><b>city, state, country:</b> City, Country and if in US state of venue</p>
>> <p><b>address_2:</b> Line 2 of venue address</p>
>> <p><b>address_3:</b> Line 3 of venue address</p>
>> <p><b>name:</b> Venue name</p>
>> <p><b>id:</b> Venue id</p>
>> <p><b>repinned:</b> true if the editor of the event altered the original venues pin location, false otherwise</p>
>
> <p><b>featured:</b> Returned when fields request parameter contains "featured" and returns "true" if the event is featured and "false" otherwise</p>
> <p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p>
> <p><b>survey_questions:</b> Returned when fields request parameter contains "survey_questions" for events with surveys</p>
>> <p><b>id:</b> Question identifier</p>
>> <p><b>question:</b> Question text</p>
>> <p><b>required:</b> Flag indicating if a response to this question is required to RSVP. Currently always false.</p>
>
> <p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p>
> <p><b>distance:</b> Distance in miles from the search location, if one was specified</p>
> <p><b>venue_visibility:</b> Set to "members" or "public". The "venue" element will not be present if the visibility is "members" and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p>
> <p><b>timezone:</b> Returned when fields request parameter contains "timezone". This represents the universal timezone identifier for the host group</p>
> <p><b>fee:</b> Fee info returned when payment is defined</p>
>> <p><b>amount:</b> Amount of the fee</p>
>> <p><b>accepts:</b> Accepted method of payment. Can be one of "paypal", "amazon", or "cash"</p>
>> <p><b>description:</b> Fee description, typically "per person"</p>
>> <p><b>currency:</b> Currency accepted for fee</p>
>> <p><b>label:</b> Fee label, typically "Price"</p>
>> <p><b>required:</b> "1" if payment is required to RSVP, "0" otherwise</p>
>
> <p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings</p>
>> <p><b>count:</b> Number of ratings been collected</p>
>> <p><b>average:</b> Average of collected ratings</p>
>
> <p><b>why:</b> We should do this because...</p>
> <p><b>description:</b> Description of the event.</p>
> <p><b>is_simplehtml:</b> Optional field, "true" when the event has been saved in a simplified HTML format, "false" otherwise.</p>
> <p><b>short_link:</b> Returned when fields request parameter contains "short_link". If hosting group is private, this will return the group's short_link</p>
> <p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p>
> <p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p>
> <p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.</p>
>> <p><b>member_id:</b> The host's member id</p>
>> <p><b>member_name:</b> The host's member name</p>
>
> <p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p>
> <p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p>
> <p><b>photo_url:</b> URL of the event photo, if one exists</p>
> <p><b>publish_status:</b> "published" or "draft" only visible to organizers</p>
> <p><b>group:</b> Group that is hosting the event</p>
>> <p><b>topics:</b> Optional field. Topics related to this group,[object Object]</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>group_photo:</b> Returned when fields request parameter contains "group_photo" and represents photo for the group hosting the event,[object Object]</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>approved:</b> Returned when fields request parameter contains "group_approved". True if this group has been approved. New groups are generally approved (or removed) soon after creation.</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>self:</b> Returned when fields request parameter contains 'self_membership_dues' or 'group_status',[object Object]</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>category:</b> Optional field. Category of this group,[object Object]</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>membership_dues:</b> Returned when fields request parameter contains "group_membership_dues",[object Object]</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>
> <p><b>rsvp_alerts:</b> Returned when fields request parameter contains "rsvp_alerts" and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p>
> <p><b>email_reminders:</b> Returned when fields request parameter contains "email_reminders" and is limited to organizers and event hosts, if false, event reminders are disabled</p>
> <p><b>photo_album_id:</b> Returned when fields request parameter contains "photo_album_id" and returns the ID of the photo album for this event, if one exists</p>
> <p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.</p>
>> <p><b>refund_policy:</b> The organizer-defined terms for refunds. If this is defined, you must provide the authenticated member a way to access this information before they can RSVP. They will need to agree to these terms before they RSVP,[object Object]</p>
>> <p><b>open_time:</b> UTC time that members may begin to RSVP</p>
>> <p><b>closed:</b> Flag indicating that RSVPing is closed for the event. 1 is true 0 is false</p>
>> <p><b>guest_limit:</b> Number of guests members may include in their RSVP, 0 or more</p>
>> <p><b>waitlisting:</b> Wait list handling when RSVP limit is reached. Value may be one of "auto", "manual" or "off"</p>
>> <p><b>close_time:</b> UTC time that RSVPs will no longer be accepted, though organizers may close RSVPs earlier</p>
>
> <p><b>visibility:</b> Event visibility: "public", "members" or "public_limited". Events in private groups that do not expose limited information are visible only to that group's members and should not be made public.</p>
> <p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p>
> <p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p>
> <p><b>how_to_find_us:</b> The information provided by the event host for "How will members find you there?". Visible when location is visible to the authenticated member</p>
> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
> <p><b>announced:</b> Organizers and hosts can see if the event was announced</p>
> <p><b>photo_count:</b> Returned when fields request parameter contains "photo_count" and represents number of photos posted to the event</p>
> <p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p>
> <p><b>name:</b> The name of the event</p>
> <p><b>self:</b> Returned when fields request parameter contains "self" and represents details particular to the authorized user, only present if requested and user is a member of the hosting group</p>
>> <p><b>rated:</b> Boolean indicator of whether the current member rated the event or not</p>
>> <p><b>pay_status:</b> The authenticated member's payment status. This may be one of 'none', 'paid', 'partially_paid', 'payment_pending', 'echeck_pending', 'refund_pending', 'partially_refunded', 'refunded'.</p>
>> <p><b>role:</b> The authenticated member's role in within the group, if any. This may be one of: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>watching:</b> For events without waitlist you may check your watchlist status with this property. Values may either be true of false.</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially: "announce" to announce the event to the group's members, "attendance" to view or take attendance for the event, "payments" to mark members as paid if the event is a paid event, "publish" to publish a draft event, "edit" to edit the event information, "edit_hosts" to edit the hosts for the event, "delete" to delete the event, "rsvp" to RSVP yes or no to the event, or "wait" to get on the waiting list (using the same RSVP methods). For events without a waitlist, you may see either "watch" or "unwatch" to watch for opening spots for the event when the event is full. If an organizer requires membership dues to rsvp and the authorized member has not paid theirs, "dues" will be included</p>
>> <p><b>rsvp:</b> Member's RSVP, if any,[object Object]</p>
>
> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
> <p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p>
> <p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less "trending". This value is only returned if requested in the fields parameter</p>
> <p><b>status:</b> "cancelled", "upcoming", "past", "proposed", "suggested" or "draft"</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Create

```Javascript
meetup.postEvent(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>All required parameters must be supplied. This method requires parameters encoded in application/x-www-form-urlencoded format as an HTTP POST.

Survey questions may be submitted in the format "question_{index}=questiontext" where "index" is an integer representing the order the questions should be presented in. e.g. question_0=question1&question_1=question2.

Organizers of the hosting group may optionally save this event as a draft by setting "publish_status" to "draft". Drafts are then discoverable using the [/2/events](http://www.meetup.com/meetup_api/docs/2/events) API setting the "status" request parameter to "draft"</i>
> <p><b>rsvp_alerts:</b> Limited to organizers and event hosts: if false, disables member RSVP alerts</p>
> <p><b>rsvp_limit:</b> Total number of RSVPs available for the event</p>
> <p><b>rsvp_open:</b> Users with permission may set the RSVP open time for the event. The time may be specified in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p>
> <p><b>venue_visibility:</b> Controls the visibility of the event venue for non members of the hosting group. May be one of "public" or "members"</p>
> <p><b>hosts:</b> Up to 5 comma-separated valid member ids to be hosts for the event. If hosts is not provided, the authorized member is the default host</p>
> <p><b>question_{index}:</b> Those with permission may include up to 6 survey questions for the event with each being up to 250 characters. See the parameter notes section for more information</p>
> <p><b>*group_urlname:</b> URL name of the Group hosting the event</p>
> <p><b>why:</b> We should do this because... May not be longer than 250 characters.</p>
> <p><b>description:</b> Longer description of the event, in HTML. May not be longer than 50000 characters.</p>
> <p><b>host_instructions:</b> optional set of instructions to provide to hosts, only used when hosts are provided</p>
> <p><b>how_to_find_us:</b> The information provided by the event host for "How will members find you there?". Visible when location is visible to the authenticated member</p>
> <p><b>rsvp_close:</b> Users with permission may set the RSVP close time for the event. The time may be specified in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p>
> <p><b>*group_id:</b> Group hosting the event</p>
> <p><b>duration:</b> Event duration in milliseconds. When not specified, a default of 3 hours may be assumed by applications. To clear event duration, set this to 0</p>
> <p><b>*name:</b> Name of the event. May not be longer than 80 characters.</p>
> <p><b>guest_limit:</b> Number of guests members may include in their RSVP, 0 or more</p>
> <p><b>waitlisting:</b> Waiting list status may be one of: auto, manual, off</p>
> <p><b>simple_html_description:</b> Description of the event, in simple HTML format. This value is translated to HTML to update the description. May not be longer than 50000 characters.</p>
> <p><b>time:</b> Event start time in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p>
> <p><b>venue_id:</b> Numeric identifier of a venue</p>
> <p><b>publish_status:</b> If you are an organizer of the group, you may set this to "draft" to save the event as a draft. Doing so will require a status=draft filter on /2/event queries.</p>



<b>Response</b>

<i>If successful, this method returns an HTTP 201 Created response with a Location header containing the Event Get method for this event. 401 Unauthorized is returned if the currently authenticated member can not create meetups in the specified group. A 400 error response with a code field set to "spam_error" may be returned if any of the provided event content appears to contain spam. The content body is the same as that returned by [Event Get](#get).</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Edit
Update an existing Meetup
```Javascript
meetup.editEvent(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>All parameters are optional. This method requires an HTTP POST.

If a lat & lon are provided, the event's venue will be updated accordingly.

Survey questions may be submitted in the format "question_{index}=questiontext" where "index" is an integer representing the order the questions should be presented in. e.g. question_0=question1&question_1=question2.

To view existing survey questions supply the request parameter fields=survey_questions with the [Event Get](#get) To edit questions you may submit questions in the format "question_edit_{id}=updatedquestion" where id is the id of the question. To clear an existing question for the event survey, just submit question_edit_{id} with an empty value.

Organizers may publish a draft event by posting with the "publish_status" request parameter set to "published". Organizers and hosts of the event may also optionally announce an unannounced event by posting with the "announce" request parameter set to "true"</i>
> <p><b>rsvp_limit:</b> Total number of RSVPs available for the event. To remove this limit, set this to 0</p>
> <p><b>rsvp_open:</b> Users with permission may set the RSVP open time for the event. The time may be specified in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p>
> <p><b>venue_visibility:</b> Controls the visibility of venue. May be one of "public" or "members"</p>
> <p><b>why:</b> We should do this because... May not be longer than 250 characters.</p>
> <p><b>description:</b> Longer description of the event, in HTML. May not be longer than 50000 characters.</p>
> <p><b>host_instructions:</b> optional set of instructions to provide to hosts, only used when hosts are provided</p>
> <p><b>rsvp_close:</b> Users with permission may set the RSVP close time for the event. The time may be specified in milliseconds since the epoch, or relative to the current time in the d/w/m format. To unset rsvp_close, set this to 0</p>
> <p><b>announce_message:</b> Organizers and hosts may provide an optional message in this field when announcing a Meetup. May not be longer than 500 characters.</p>
> <p><b>duration:</b> Event duration in milliseconds. When not specified, a default of 3 hours may be assumed by applications. To clear event duration, set this to 0</p>
> <p><b>guest_limit:</b> number of guests members may include in their RSVP, 0 or more</p>
> <p><b>simple_html_description:</b> Description of the event, in simple HTML format. This value is translated to HTML to update the description. May not be longer than 50000 characters.</p>
> <p><b>question_edit_{id}:</b> Those with permission may include up to 6 survey questions with each being up to 250 characters, including new questions. To delete a question submit this parameter with an empty value</p>
> <p><b>venue_id:</b> Numeric identifier of a venue. To unset the event's venue, set this to 0</p>
> <p><b>publish_status:</b> If you are an organizer of the group, you may set this to "draft" or "published". Setting state to "draft" will require a status=draft filter on /2/event queries.</p>
> <p><b>rsvp_alerts:</b> Limited to organizers and event hosts: if false, disables member RSVP alerts</p>
> <p><b>lat,lon:</b> Updates to the venue's latitude and longitude. When present, both must be provided</p>
> <p><b>hosts:</b> Up to 5 valid member ids to be hosts for the event.</p>
> <p><b>question_{index}:</b> Those with permission may include up to 6 survey questions with each being up to 250 characters, including edited questions, for the event. See the parameter notes section for more information</p>
> <p><b>how_to_find_us:</b> The information provided by the event host for "How will members find you there?". Visible when location is visible to the authenticated member</p>
> <p><b>announce:</b> Organizers and hosts may set this to true to announce a Meetup.</p>
> <p><b>group_id:</b> Group to hold the event</p>
> <p><b>name:</b> Event name. May not be longer than 80 characters.</p>
> <p><b>waitlisting:</b> Waiting list status may be one of: auto, manual, off</p>
> <p><b>time:</b> event start time in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>If successful, this method returns an HTTP 200 OK response. 401 Unauthorized is returned if the currently authenticated member can not edit the specified Meetup. A 400 error response with a code field set to "spam_error" may be returned if any of the provided event content appears to contain spam. The content body is the same as that returned by [Event Get](#get).</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Get
Retrieve a single meetup
```Javascript
meetup.getEvent(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed. Some groups, while remaining private, still wish to show some information about their events. You can include these events in results using the `limited_events` request parameter.</i>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p>
> <p><b>limited_events:</b> Include limited event information for private groups that wish to expose only a small amount of information about their events. This includes just: id, name, utc_offset, time, duration, yes_rsvp_count, waitlist_count, group, visibility, timezone. Value must be true or false.</p>
> <p><b>text_format:</b> Format of the description in the response, "html" or "plain". Defaults to "html"</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

> <p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p>
> <p><b>comment_count:</b> Returned when fields request parameter contains "comment_count" and represents number of comments posted to the event</p>
> <p><b>rsvp_limit:</b> The number of "yes" RSVPs an event can have before members will be added to the waiting list</p>
> <p><b>venue:</b> Venue, if selected and not hidden</p>
>> <p><b>zip:</b> ZIP code if, venue is in US or Canada</p>
>> <p><b>lat, lon:</b> Geographic coordinates of venue</p>
>> <p><b>phone:</b> Phone number of venue</p>
>> <p><b>address_1:</b> Line 1 of venue address</p>
>> <p><b>city, state, country:</b> City, Country and if in US state of venue</p>
>> <p><b>address_2:</b> Line 2 of venue address</p>
>> <p><b>address_3:</b> Line 3 of venue address</p>
>> <p><b>name:</b> Venue name</p>
>> <p><b>id:</b> Venue id</p>
>> <p><b>repinned:</b> true if the editor of the event altered the original venues pin location, false otherwise</p>
>
> <p><b>featured:</b> Returned when fields request parameter contains "featured" and returns "true" if the event is featured and "false" otherwise</p>
> <p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p>
> <p><b>survey_questions:</b> Returned when fields request parameter contains "survey_questions" for events with surveys</p>
>> <p><b>id:</b> Question identifier</p>
>> <p><b>question:</b> Question text</p>
>> <p><b>required:</b> Flag indicating if a response to this question is required to RSVP. Currently always false.</p>
>
> <p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p>
> <p><b>distance:</b> Distance in miles from the search location, if one was specified</p>
> <p><b>venue_visibility:</b> Set to "members" or "public". The "venue" element will not be present if the visibility is "members" and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p>
> <p><b>timezone:</b> Returned when fields request parameter contains "timezone". This represents the universal timezone identifier for the host group</p>
> <p><b>fee:</b> Fee info returned when payment is defined</p>
>> <p><b>amount:</b> Amount of the fee</p>
>> <p><b>accepts:</b> Accepted method of payment. Can be one of "paypal", "amazon", or "cash"</p>
>> <p><b>description:</b> Fee description, typically "per person"</p>
>> <p><b>currency:</b> Currency accepted for fee</p>
>> <p><b>label:</b> Fee label, typically "Price"</p>
>> <p><b>required:</b> "1" if payment is required to RSVP, "0" otherwise</p>
>
> <p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings</p>
>> <p><b>count:</b> Number of ratings been collected</p>
>> <p><b>average:</b> Average of collected ratings</p>
>
> <p><b>why:</b> We should do this because...</p>
> <p><b>description:</b> Description of the event.</p>
> <p><b>is_simplehtml:</b> Optional field, "true" when the event has been saved in a simplified HTML format, "false" otherwise.</p>
> <p><b>short_link:</b> Returned when fields request parameter contains "short_link". If hosting group is private, this will return the group's short_link</p>
> <p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p>
> <p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p>
> <p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.</p>
>> <p><b>member_id:</b> The host's member id</p>
>> <p><b>member_name:</b> The host's member name</p>
>
> <p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p>
> <p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p>
> <p><b>photo_url:</b> URL of the event photo, if one exists</p>
> <p><b>publish_status:</b> "published" or "draft" only visible to organizers</p>
> <p><b>group:</b> Group that is hosting the event</p>
>> <p><b>topics:</b> Optional field. Topics related to this group,[object Object]</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>group_photo:</b> Returned when fields request parameter contains "group_photo" and represents photo for the group hosting the event,[object Object]</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>approved:</b> Returned when fields request parameter contains "group_approved". True if this group has been approved. New groups are generally approved (or removed) soon after creation.</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>self:</b> Returned when fields request parameter contains 'self_membership_dues' or 'group_status',[object Object]</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>category:</b> Optional field. Category of this group,[object Object]</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>membership_dues:</b> Returned when fields request parameter contains "group_membership_dues",[object Object]</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>
> <p><b>rsvp_alerts:</b> Returned when fields request parameter contains "rsvp_alerts" and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p>
> <p><b>email_reminders:</b> Returned when fields request parameter contains "email_reminders" and is limited to organizers and event hosts, if false, event reminders are disabled</p>
> <p><b>photo_album_id:</b> Returned when fields request parameter contains "photo_album_id" and returns the ID of the photo album for this event, if one exists</p>
> <p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.</p>
>> <p><b>refund_policy:</b> The organizer-defined terms for refunds. If this is defined, you must provide the authenticated member a way to access this information before they can RSVP. They will need to agree to these terms before they RSVP,[object Object]</p>
>> <p><b>open_time:</b> UTC time that members may begin to RSVP</p>
>> <p><b>closed:</b> Flag indicating that RSVPing is closed for the event. 1 is true 0 is false</p>
>> <p><b>guest_limit:</b> Number of guests members may include in their RSVP, 0 or more</p>
>> <p><b>waitlisting:</b> Wait list handling when RSVP limit is reached. Value may be one of "auto", "manual" or "off"</p>
>> <p><b>close_time:</b> UTC time that RSVPs will no longer be accepted, though organizers may close RSVPs earlier</p>
>
> <p><b>visibility:</b> Event visibility: "public", "members" or "public_limited". Events in private groups that do not expose limited information are visible only to that group's members and should not be made public.</p>
> <p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p>
> <p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p>
> <p><b>how_to_find_us:</b> The information provided by the event host for "How will members find you there?". Visible when location is visible to the authenticated member</p>
> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
> <p><b>announced:</b> Organizers and hosts can see if the event was announced</p>
> <p><b>photo_count:</b> Returned when fields request parameter contains "photo_count" and represents number of photos posted to the event</p>
> <p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p>
> <p><b>name:</b> The name of the event</p>
> <p><b>self:</b> Returned when fields request parameter contains "self" and represents details particular to the authorized user, only present if requested and user is a member of the hosting group</p>
>> <p><b>rated:</b> Boolean indicator of whether the current member rated the event or not</p>
>> <p><b>pay_status:</b> The authenticated member's payment status. This may be one of 'none', 'paid', 'partially_paid', 'payment_pending', 'echeck_pending', 'refund_pending', 'partially_refunded', 'refunded'.</p>
>> <p><b>role:</b> The authenticated member's role in within the group, if any. This may be one of: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>watching:</b> For events without waitlist you may check your watchlist status with this property. Values may either be true of false.</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially: "announce" to announce the event to the group's members, "attendance" to view or take attendance for the event, "payments" to mark members as paid if the event is a paid event, "publish" to publish a draft event, "edit" to edit the event information, "edit_hosts" to edit the hosts for the event, "delete" to delete the event, "rsvp" to RSVP yes or no to the event, or "wait" to get on the waiting list (using the same RSVP methods). For events without a waitlist, you may see either "watch" or "unwatch" to watch for opening spots for the event when the event is full. If an organizer requires membership dues to rsvp and the authorized member has not paid theirs, "dues" will be included</p>
>> <p><b>rsvp:</b> Member's RSVP, if any,[object Object]</p>
>
> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
> <p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p>
> <p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less "trending". This value is only returned if requested in the fields parameter</p>
> <p><b>status:</b> "cancelled", "upcoming", "past", "proposed", "suggested" or "draft"</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Delete
Deletes a specified meetup
```Javascript
meetup.deleteEvent(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed.</i>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>Returns an HTTP 200 response if delete was successful, 401 if unauthorized.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Groups
Fetch information about Meetup Groups.
```Javascript
meetup.getGroups(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request. Answers to questions are expected to follow the naming convention: answer_{question_id}=myanswer when joining with the [Profile Create](http://www.meetup.com/meetup_api/docs/2/profile) method.</i>
> <p><b>*topic, groupnum:</b> Return the group with this topic and number</p>
> <p><b>*zip:</b> A valid US zip code, limits the returned groups to those within radius miles.</p>
> <p><b>*lat,lon:</b> A valid latitude and longitude, limits the returned groups to those within radius miles</p>
> <p><b>*group_urlname:</b> one or more separated by commas, includes no slashes</p>
> <p><b>*topic:</b> Only return groups in the specified topic [one topic allowed]</p>
> <p><b>*group_id:</b> one or more separated by commas</p>
> <p><b>*organizer_id:</b> one or more organizer IDs, separated by commas</p>
> <p><b>*domain:</b> one or more custom group domains, separated by commas</p>
> <p><b>*member_id:</b> one or more separated by commas, for groups this member belongs to</p>
> <p><b>radius:</b> Radius, in miles for geographic requests, default 25 -- maximum 100</p>
> <p><b>fields:</b> optional result fields, separated by commas.</p>
> <p><b>*category_id:</b> Only return groups in the specified category. [one category allowed]</p>
> <p><b>*country, city, state:</b> A valid country code, city and for the US, State. limits the returned groups to those within radius miles</p>

<b>Ordering</b>

> <p><b>name:</b> the name of the group</p>
> <p><b>location:</b> group location, country, state [if present], city</p>
> <p><b>id:</b> group creation time [newest first]</p>
> <p><b>members:</b> number of members [largest first]</p>


<b>Response</b>

> <p><b>utc_offset:</b> This represents the utc time offset of the group's local time</p>
> <p><b>country:</b> Country of the group</p>
> <p><b>pending_members:</b> Optional fields parameter, visible only to the organizers, that represents the number of pending members for groups that require membership approval</p>
> <p><b>similar_groups:</b> List of similar groups, adjusted for the authorized member</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>photos:</b> Optional field, a small set of photos from the group. See documentation for "photos" above.</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>
> <p><b>city:</b> City of the group</p>
> <p><b>timezone:</b> This represents the universal timezone identifier for the group</p>
> <p><b>primary_topic:</b> The groups primary topic</p>
> <p><b>rating:</b> 0 to 5, average of group reviews</p>
> <p><b>link:</b> URL of group home</p>
> <p><b>description:</b> Group description</p>
> <p><b>lon:</b> Longitude</p>
> <p><b>welcome_message:</b> Optional fields parameter. Returns the Group's default welcome message if the authenticated member is the organizer of the group</p>
> <p><b>is_simplehtml:</b> Optional field, "true" when the group description has been saved in a simplified HTML format, "false" otherwise.</p>
> <p><b>group_photo:</b> Main photo associated with the group</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> -</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for the thumbnail sized photo</p>
>
> <p><b>photos:</b> Optional field, a small set of photos from the group</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> -</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for the thumbnail sized photo</p>
>
> <p><b>short_link:</b> Optional field, a shorted URL for the group</p>
> <p><b>other_services:</b> Optional fields parameter for linked services</p>
>> <p><b>[service-name]:</b> This element is flickr, tumblr, twitter, or linkedin,[object Object]</p>
>
> <p><b>join_mode:</b> "open", "closed", or "approval"</p>
> <p><b>approved:</b> Optional field, true if this group has been approved. New groups are generally approved (or removed) soon after creation.</p>
> <p><b>contributions:</b> Optional field containing the contribution details of the group</p>
>> <p><b>thanks:</b> The 'thank you' message to be given when a contribution is made</p>
>> <p><b>reason:</b> The reason a member might consider contributing</p>
>> <p><b>potential:</b> Boolean stating that potential contributions are enabled for the group</p>
>> <p><b>enabled:</b> Boolean stating if contributions are enabled for the group</p>
>
> <p><b>sponsors:</b> Optional field, sponsors of this group</p>
>> <p><b>image_url:</b> Image representing the sponsorship</p>
>> <p><b>name:</b> Name of the sponsor</p>
>> <p><b>details:</b> Longer information about the sponsorship, may include HTML</p>
>> <p><b>redeem:</b> If the sponsorship is a perk and the authorized user belongs to the group, instructions for redeeming the perk</p>
>> <p><b>url:</b> Link to sponsor's site</p>
>> <p><b>info:</b> Short description of the sponsorship</p>
>
> <p><b>members:</b> Current number of members in the group</p>
> <p><b>id:</b> Group ID</p>
> <p><b>state:</b> State of the group, if in US or Canada</p>
> <p><b>simple_html_description:</b> Description of the group, in simple HTML format. This value is translated to HTML to update the description.</p>
> <p><b>urlname:</b> Unique group name as it appears in the URL, no slashes</p>
> <p><b>membership_dues:</b> Optional fields parameter. Returns the Group's membership dues info</p>
>> <p><b>refund_policy:</b> Array of payment refund policies. May be one or more of "none", "member_leaves", "group_closes", "member_banned", or "custom"</p>
>> <p><b>reasons:</b> Array of reasons types in the following values compensate_organizer, cover_costs, encourage_engagement, improve_meetups, other, provide_supplies, reserve_fund</p>
>> <p><b>methods:</b> Array of acceptable payment methods. May be one or more of "amazon_payments", "paypal", "credit_card" or "other"</p>
>> <p><b>fee:</b> Numeric fee value</p>
>> <p><b>currency:</b> Currency fee is declared as</p>
>> <p><b>fee_desc:</b> Description of fee</p>
>> <p><b>trial_days:</b> When present, returns the number of days the group is offering a free trial period for to new members. When not present, this indicates that the group does not offer a trial membership period</p>
>> <p><b>reasons_other:</b> An additional reason if specified.</p>
>> <p><b>required:</b> "2" if dues are required to join, "1" if dues are required to RSVP, "0" otherwise</p>
>> <p><b>self_payment_required:</b> Returns true if the authorized user is prevented from participating in the group until a payment is made</p>
>
> <p><b>lat:</b> Latitude</p>
> <p><b>next_event:</b> Optional fields parameter. the next upcoming event, if the group has one</p>
>> <p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p>
>> <p><b>name:</b> Name of event</p>
>> <p><b>id:</b> Alphanumeric event ID</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>
> <p><b>list_mode:</b> Defines policy for who can post to the group mailing list. May be one of 'open' meaning any Member can post, 'off' meaning no one can post, 'moderated' meaning messages must be approved, or 'orgs_only' meaning only organizers may post to the list</p>
> <p><b>ga_code:</b> Optional field return the google analytics code for the group. Only members that can edit group settings can see this</p>
> <p><b>visibility:</b> "public", "public_limited", or "members" only</p>
> <p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields</p>
>> <p><b>questions:</b> List of questions asked by organizer,[object Object]</p>
>> <p><b>photo_req:</b> "1" if required, "0" otherwise</p>
>> <p><b>questions_req:</b> "1" if required, "0" otherwise</p>
>
> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
> <p><b>topics:</b> Topics related to this group</p>
>> <p><b>urlkey:</b> Unique keyword used to identify this topic</p>
>> <p><b>name:</b> Topic name</p>
>> <p><b>id:</b> Topic ID</p>
>
> <p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p>
> <p><b>organizer:</b> Group's primary organizer</p>
>> <p><b>member_id:</b> Member's ID</p>
>> <p><b>name:</b> Name of the member</p>
>> <p><b>member_country:</b> Optional field</p>
>> <p><b>member_state:</b> Optional field</p>
>> <p><b>member_city:</b> Optional field</p>
>
> <p><b>name:</b> Group name</p>
> <p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group</p>
>> <p><b>visited:</b> Member's last visit to the group site, in milliseconds since the epoch</p>
>> <p><b>role:</b> Member's role in group, if any: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially "event_create": the ability to create new events, "event_draft": the ability to save new events as drafts, "role_assign": the ability to assign member roles, or "edit": the ability to edit group settings</p>
>> <p><b>membership_dues:</b> If the group requires membership dues, this field will include the authenticated member's dues info,[object Object]</p>
>> <p><b>status:</b> Optional fields property returned when 'self_status' is provided. Indicates the authorized user's membership with this group. Value may be one of pending, active, blocked, pending_payment or none</p>
>
> <p><b>category:</b> Category associated with this group</p>
>> <p><b>name:</b> Display name of the category</p>
>> <p><b>id:</b> Numeric identifier of the category</p>
>> <p><b>shortname:</b> String identifier of the category</p>
>
> <p><b>who:</b> what the group calls its members</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Profile Delete (Leave Group)
Deletes a member's group profile
```Javascript
meetup.deleteProfile(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>All parameters are optional. Only the authorized member is permitted leave groups they do not organize. This method may not be used by organizers to remove members.</i>
> <p><b>exit_comment:</b> Optional message to the organizer when leaving</p>
> <p><b>*gid:</b> Group ID</p>
> <p><b>*mid:</b> Member ID</p>



<b>Response</b>

<i>If successful, this method responds with 200 OK, otherwise a 400 Bad request is returned or 401 if the profile being deleted does not belong to the authorized member. This method requires HTTP DELETE.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Profile Create (Group Join)
This method allows an authenticated member to join a group by creating a profile
```Javascript
meetup.postProfile(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>This method requires an HTTP POST. All required parameters must be supplied. An intro and answers may be required based on the group the member is joining. To find out if a group requires an intro or answers to questions, query for the group through one of the [Groups methods](http://www.meetup.com/meetup_api/docs/2/groups) providing setting the fields parameter to join_info and inspecting the join_info in the results. Answers to the questions must be named using the convention answer_{question_id}.</i>
> <p><b>site_name:</b> Name of member's site. Max length is 32</p>
> <p><b>photo_id:</b> photo_id of the photo to use for this profile</p>
> <p><b>site_url:</b> Link to member's site. Max length is 80</p>
> <p><b>*group_urlname:</b> Urlname of group to join</p>
> <p><b>intro:</b> Provides a Member an opportunity to tell the group about themselves</p>
> <p><b>new_photo:</b> file upload for a new member photo</p>
> <p><b>*group_id:</b> Id of group to join</p>
> <p><b>answer_{qid}:</b> Answers to questions from groups API join_info question fields</p>



<b>Response</b>

<i>If successful, this method returns a 201 Created response with a Location header containing the [Profile Get](http://www.meetup.com/meetup_api/docs/2/profile/#get) URI to access this profile.

400 Bad requests may be returned under certain conditions along with a response object containing information about the failure. The code property of this may be one of

 * bad_group: an invalid group was provided
 * bad_member: an invalid member was provided
 * invalid_photo: an invalid photo_id was provided
 * missing_photo: a photo was required to join but one could not be resolved
 * member_exists: this member has already joined the group
 * member_banned: this member has been banned from the group
 * unjoinable_group: this group is no longer joinable
 * pending_payment: this member is pending a payment for the group
 * member_email: Meetup is not able to successfully send email to this member
 * member_unapproved: a previous membership request was declined
 * member_removed: this member was previously removed from the group
 * join_closed: this group is not allowing new members
 * join_viaweb: this join is not supported in the API, try joining via the website
 * membership_pending: this membership awaiting organizer approval
 * missing_intro: the request required a valid intro
 * missing_answer: the request was missing an answer to a required question
 * invalid_answer: the request contained invalid question answer
 * invalid_url: the invalid site_url
 * invalid_site_name: the site name was too long
 * unknown_error: a generic error

The details property of this object will contain additional information. The content body of a successful request is the same of that returned by the [Profile Get](http://www.meetup.com/meetup_api/docs/2/profile/#getresponse) query method.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Group Photo Upload
Uploads a new Meetup Group photo. To change other Group settings use the [Group Edit](http://www.meetup.com/meetup_api/docs/:urlname/#edit) endpoint
```Javascript
meetup.postGroupPhoto(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The request must be a POST of content-type multipart/form-data. The supplied photo will be added to the provided groups general photo album. If authenticating with OAuth, no parameters in the multipart form data should be included in the signature base string. You must be an organizer of the group in order to load a photo.</i>
> <p><b>await:</b> If true, this ensures a response will not be returned until the upload is accessible</p>
> <p><b>main:</b> Set to 'true' to have this photo become the group's main photo. Set it to 'false' otherwise. Defaults to true</p>
> <p><b>*group_id:</b> Group ID for the target group. This may be used as an alternative to group_urlname</p>
> <p><b>*photo:</b> The photo, encoded as multipart/form-data. The maximum file size allowed is 10MB</p>
> <p><b>*group_urlname:</b> Group urlname. This may be used as an alternative to group_id</p>



<b>Response</b>

<i>When successful, this method responds with a status of "201 Created" and a Location header with the uploaded photo's URL. The response body contains the following elements in JSON or XML. Upon recieving the response, some photos may not be immediately accesible. If this is desirable, use the "await" request parameter</i>
> <p><b>photo_url:</b> Link to the uploaded group photo (same as in the Location header).</p>
> <p><b>title:</b> Request Completed</p>
> <p><b>group_photo_id:</b> Unique identifier of this photo </p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Member Photo Upload
Uploads a photo to be associated with a Member
```Javascript
meetup.postMemberPhoto(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The request must be a POST of content-type multipart/form-data. The supplied photo will be added to the currently authenticated user's member profile. If authenticating with OAuth, no parameters in the multipart form data should be included in the signature base string.</i>
> <p><b>await:</b> If true, this ensures a response will not be returned until the upload is accessible</p>
> <p><b>main:</b> Set to "true" to have this photo become the member's main profile photo. Otherwise, it will become the main photo only when none other is selected. If the authenticated member does not already have a main profile photo set it will remain so.</p>
> <p><b>sync_matching_photo:</b> When set to true and main is set to true, this will replace all group profile photos matching the current photo with the provided replacement</p>
> <p><b>*photo:</b> The photo, encoded as multipart/form-data. The maximum file size allowed is 10MB</p>
> <p><b>sync_photo:</b> When set to true, this parameter will sync all of the group profile photos for the member with the provided photo_id</p>



<b>Response</b>

<i>When successful, this method responds with a status of "201 Created" and a Location header with the uploaded photo's URL. The response body contains the following elements in JSON or XML. Upon receiving the response, some photos may not be immediately accessible. If this is desirable, use the "await" request parameter</i>
> <p><b>photo_url:</b> Link to the uploaded member photo (same as in the Location header).</p>
> <p><b>title:</b> Request Completed</p>
> <p><b>member_photo_id:</b> Unique identifier of this photo </p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Event Photo Upload
Uploads a photo for a given event
```Javascript
meetup.postPhoto(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>A photo album or event ID must be supplied with the request, which must be a POST of content-type `multipart/form-data`. The currently authenticated user must be a member of the group that is hosting the event. Parameters other than photo may be passed in as a query string or within the posted content. If authenticating with OAuth, no parameters in the multipart form data should be included in the signature base string</i>
> <p><b>await:</b> If true, this ensures a response will not be returned until the upload is accessible</p>
> <p><b>caption:</b> Caption for the photo</p>
> <p><b>*photo_album_id:</b> Identifier of an existing photo album, which may be an event or group album</p>
> <p><b>*photo:</b> The photo, encoded as multipart/form-data. The maximum file size allowed is 10MB</p>
> <p><b>*event_id:</b> Identifier of an event. If there is no album for this event, one will be created.</p>



<b>Response</b>

<i>When successful, this method responds with a status of "201 Created" and a Location header with the uploaded photo's URL. The response body contains the following elements in JSON or XML. Upon recieving the response, some photos may not be immediately accesible. If this is desirable, use the "await" request parameter</i>
> <p><b>site_link:</b> URL for photo in photo album on meetup.com</p>
> <p><b>event_photo_id:</b> Unique identifier of this photo</p>
> <p><b>created:</b> Created time in milliseconds since the epoch</p>
> <p><b>member:</b> Member that uploaded the photo</p>
>> <p><b>member_id:</b> Identifier of member</p>
>> <p><b>name:</b> Name of member</p>
>
> <p><b>album_id:</b> Identifier of the photo's  album</p>
> <p><b>photo_url:</b> Link to the uploaded event photo (same as in the Location header).</p>
> <p><b>title:</b> Request Completed</p>
> <p><b>updated:</b> Last updated time in milliseconds since the epoch</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Profiles
This method returns member *profiles* associated with a particular group. Meetup members have separate profiles for each group they join.
```Javascript
meetup.getProfiles(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request. If any of the groups you specify are private, you will not see its members listed in the result set unless you are a member of that group. If querying for member_id alone, the member's 'hide groups' preference will be honored. 'Interesting' ordered searches only support searching by group_urlname or group_id. Only one of those may be supplied. </i>
> <p><b>*topic, groupnum:</b> Group identification by topic, deprecated</p>
> <p><b>role:</b> if "leads", only profiles for members of the leadership team are included</p>
> <p><b>*group_urlname:</b> Return profiles for the group with the given custom URL path</p>
> <p><b>*member_id:</b> Return the profiles for members with these IDs, separated by commas</p>
> <p><b>fields:</b> comma delimited list of optional response properties. A value of "membership_dues" will populate membership dues for the authorized user or members of the groups the authorized user organizes</p>
> <p><b>*group_id:</b> Return profiles in the group with this ID</p>
> <p><b>status:</b> Status filter for members. Only organizers may see pending. Request must also contain a `group_id` or `group_urlname`. Status may be one of active, pending</p>

<b>Ordering</b>

> <p><b>member_id:</b> the id of the member</p>
> <p><b>joined:</b> time member joined this group</p>
> <p><b>interesting:</b> Order which may be interesting to the authorized member</p>
> <p><b>name:</b> the name of the member</p>
> <p><b>visited:</b> last visit to group pages (default order)</p>
> <p><b>updated:</b> profile updated field</p>


<b>Response</b>

> <p><b>member_id:</b> The member's id</p>
> <p><b>created, updated:</b> When this member profile was created and last updated, in milliseconds since the epoch.</p>
> <p><b>role:</b> If applicable, the member's role in the group (Organizer, Assistant Organizer, Co-organizer, or Event Organizer)</p>
> <p><b>profile_url:</b> Link to the member's group profile page</p>
> <p><b>member_city:</b> Optional fields parameter for the Member's city</p>
> <p><b>additional:</b> Additional information supplied by the member</p>
> <p><b>answers:</b> Array of answers to group profile questions. Unanswered questions are returned without the answer field</p>
>> <p><b>question:</b> Text of the question</p>
>> <p><b>answer:</b> Text of the answer if answered</p>
>> <p><b>question_id:</b> Unique ID of the question this answers</p>
>
> <p><b>bio:</b> Member's 'introduction' to the group</p>
> <p><b>photo:</b> The member's photo if available</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail of the photo</p>
>
> <p><b>title:</b> Title assigned to the member in this group</p>
> <p><b>other_services:</b> Third-party services associated with the member account</p>
>> <p><b>[service-name]:</b> This element is flickr, tumblr, twitter, or linkedin,[object Object]</p>
>
> <p><b>site_url, site_name:</b> External site listed by the member</p>
> <p><b>member_state:</b> Optional fields parameter for the Member's state (when country is us)</p>
> <p><b>name:</b> The member's name</p>
> <p><b>visited:</b> Member's last visit to the group site, in milliseconds since the epoch</p>
> <p><b>comment:</b> What this member says about this group</p>
> <p><b>member_country:</b> Optional fields parameter for the Member's country code</p>
> <p><b>photo_url:</b> Link to the group profile photo of the member</p>
> <p><b>membership_dues:</b> Optional fields parameter for the last payment received for the Group's membership dues and optionally, the status of the member's dues for the current billing period if the group has set up recurring membership dues payments. This field is only visible only to the organizer of the group and to the member themselves. Members can not see other member's membership dues</p>
>> <p><b>paid_until:</b> For groups with recurring billing periods, this returns the time in milliseconds since the epoch that the member's next payment is due</p>
>> <p><b>total_amount:</b> Total amount paid</p>
>> <p><b>transaction_time:</b> Time the transaction was made in milliseconds since the epoch</p>
>> <p><b>cancelled:</b> For groups with recurring billing periods, this Boolean field indicates that membership dues were cancelled</p>
>> <p><b>exempt:</b> For groups with recurring billing periods, this Boolean field indicates that the member is exempt from payment.</p>
>> <p><b>trial:</b> If the group offers a trial membership, this indicates information for unpaid members.,[object Object]</p>
>> <p><b>period_status:</b> For groups with recurring billing periods, this returns one of the following values grace, paid, pending, unpaid</p>
>
> <p><b>group:</b> The group this profile belongs to</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>
> <p><b>status:</b> Value may be one of pending, active, blocked, pending_payment</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Member Edit
Edit the authorized member's attributes
```Javascript
meetup.editMember(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>This method requires tls. Only the authorized user may edit their own properties. A city may be provided by either a city_id or a combination of lat and lon</i>
> <p><b>birthday:</b> Day you were born. Format should be in the form of yyyy or mmddyyyy. A value of -1 indicates that birthday data should be cleared.</p>
> <p><b>zip:</b> Valid zip code for city</p>
> <p><b>country:</b> Valid country code for your location</p>
> <p><b>hometown:</b> Hometown of member. Can not be longer than 64 characters</p>
> <p><b>remove_topics:</b> Comma-delimited list of topic ids to remove from your alert list</p>
> <p><b>gender:</b> Your gender (used for better recommendations). Valid values are be one of other, none, female, male</p>
> <p><b>photo_id:</b> A valid photo_id from the member's photos to set as the main profile photo. A value of 0 will unset the current photo</p>
> <p><b>city:</b> City name for your location</p>
> <p><b>topics_privacy:</b> Controls the visibility of the member's topics. May be one of visible, hidden</p>
> <p><b>facebook_privacy:</b> Controls the visibility of the member's facebook connection. May be one of visible, hidden. If the member has not connected their Facebook account, attempts to set this preference will do nothing.</p>
> <p><b>bio:</b> Free form text passage about you. must be less than 250 characters</p>
> <p><b>lon:</b> longitude of city</p>
> <p><b>groups_privacy:</b> Controls the visibility of the member's groups. May be one of visible, hidden</p>
> <p><b>add_topics:</b> Comma-delimited list of topics ids to add to your alert list</p>
> <p><b>sync_photo:</b> When set to true, this parameter will sync all of the group profile photos for the member with the provided photo_id</p>
> <p><b>name:</b> The name of the current member</p>
> <p><b>bio_privacy:</b> Controls the visibility of the member's bio. May be one of visible, hidden</p>
> <p><b>photos_privacy:</b> Controls the visibility of the member's photos. May be one of visible, hidden</p>
> <p><b>lang:</b> Language preference used on the site. Valid values are en_US, it, es, fr, de, pt</p>
> <p><b>radius:</b> radius, in miles to search for city given a lat and lon. default 25.0, max 100.0</p>
> <p><b>lat:</b> latitude of city</p>
> <p><b>messaging_pref:</b> This specifies the member's preference for being contacted from members on the site. Possible values are "orgs_only" meaning only group organizers can contact you, "groups_only" meaning only members of your group can contact you, or "all_members" meaning all members may contact you.</p>
> <p><b>city_id:</b> Valid city id from /2/cities method</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

> <p><b>birthday:</b> If the authorized is the current member, the member's birthday based on provided information</p>
>> <p><b>month:</b> Month of birth</p>
>> <p><b>year:</b> Year of birth</p>
>> <p><b>day:</b> Day of birth</p>
>
> <p><b>gender:</b> Optional fields parameter. Members can only see their own gender. May be one of other, none, female, male</p>
> <p><b>link:</b> URL to the member's profile page on meetup.com</p>
> <p><b>bio:</b> A description of the member</p>
> <p><b>privacy:</b> Optional fields parameter. Defines preferences for visibility of certain attributes only returned for the authenticated member</p>
>> <p><b>groups:</b> may be 'hidden' or 'visible'</p>
>> <p><b>bio:</b> may be 'hidden' or 'visible'</p>
>> <p><b>photos:</b> may be 'hidden' or 'visible'</p>
>> <p><b>topics:</b> may be 'hidden' or 'visible'</p>
>> <p><b>facebook:</b> may be 'hidden' or 'visible'. If absent, the member has not connected their Facebook account to Meetup</p>
>
> <p><b>photos:</b> List of all the member's photos returned as an array of the representation of the photo property</p>
> <p><b>messagable:</b> Returned when the "fields" parameter is set to "messaging_pref". Returns "true" if the authenticated member can message them, "false" otherwise.</p>
> <p><b>other_services:</b> Third-party services associated with the member account</p>
>> <p><b>[service-name]:</b> This element is flickr, tumblr, twitter, or linkedin,[object Object]</p>
>
> <p><b>id:</b> The member's id</p>
> <p><b>photo_url:</b> Link to the profile photo of the member</p>
> <p><b>lang:</b> The member's current language preference. Returned only when the member in the response matches the authenticated member</p>
> <p><b>hometown:</b> Hometown of member</p>
> <p><b>topics:</b> A sampling of 50 topics this member has subscribed to. Only appears if the queried user has not hidden them, or if the authenticated and queried user are the same</p>
>> <p><b>urlkey:</b> Unique keyword used to identify this topic</p>
>> <p><b>name:</b> Topic name</p>
>> <p><b>id:</b> Topic ID</p>
>
> <p><b>joined:</b> Date and time a member joined in milliseconds since the epoch</p>
> <p><b>photo:</b> The member's photo if available</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail of the photo</p>
>
> <p><b>reachable:</b> Optional fields parameter. If querying by group and the authorized member is an organizer the member's group, this will return false when the member's email address is known to bounce and true otherwise</p>
> <p><b>lat, lon:</b> Latitude and longitude coordinates of the members reported city</p>
> <p><b>membership_count:</b> Optional field indicating the number of active memberships this member has. If the member has a hidden group preference, this will return 0.</p>
> <p><b>facebook_connection:</b> Optional response field. Only returned for the members matching the authenticated member if the authenticated member has connected their Facebook account to their Meetup account</p>
>> <p><b>status:</b> The current status of the member's Facebook connection. Status may be one of: 'active', if you have an active Facebook connection or 'inactive', if your previous active connection was deactivated.</p>
>
> <p><b>name:</b> The member's name</p>
> <p><b>visited:</b> Date and time of member's last activity in milliseconds since the epoch</p>
> <p><b>self:</b> Optional field, details particular to the authorized user.</p>
>> <p><b>common:</b> What the authorized user and queried member have in common,[object Object]</p>
>> <p><b>blocks:</b> Boolean indicator of whether or not the authorized member has blocked this member. Only returned if fields is set to self_blocks</p>
>
> <p><b>country, city, state:</b> Country, City, (and for the US, State) the member has provided</p>
> <p><b>messaging_pref:</b> Returned when the "fields" parameter is set to "messaging_pref". This specifies the members preference for being contacted from members on the site. Possible values are "orgs_only", "groups_only", "all_members"</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Member Get
Retrieve a single member
```Javascript
meetup.getMember(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed.</i>
> <p><b>fields:</b> comma-separate list of optional fields</p>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

> <p><b>birthday:</b> If the authorized is the current member, the member's birthday based on provided information</p>
>> <p><b>month:</b> Month of birth</p>
>> <p><b>year:</b> Year of birth</p>
>> <p><b>day:</b> Day of birth</p>
>
> <p><b>gender:</b> Optional fields parameter. Members can only see their own gender. May be one of other, none, female, male</p>
> <p><b>link:</b> URL to the member's profile page on meetup.com</p>
> <p><b>bio:</b> A description of the member</p>
> <p><b>privacy:</b> Optional fields parameter. Defines preferences for visibility of certain attributes only returned for the authenticated member</p>
>> <p><b>groups:</b> may be 'hidden' or 'visible'</p>
>> <p><b>bio:</b> may be 'hidden' or 'visible'</p>
>> <p><b>photos:</b> may be 'hidden' or 'visible'</p>
>> <p><b>topics:</b> may be 'hidden' or 'visible'</p>
>> <p><b>facebook:</b> may be 'hidden' or 'visible'. If absent, the member has not connected their Facebook account to Meetup</p>
>
> <p><b>photos:</b> List of all the member's photos returned as an array of the representation of the photo property</p>
> <p><b>messagable:</b> Returned when the "fields" parameter is set to "messaging_pref". Returns "true" if the authenticated member can message them, "false" otherwise.</p>
> <p><b>other_services:</b> Third-party services associated with the member account</p>
>> <p><b>[service-name]:</b> This element is flickr, tumblr, twitter, or linkedin,[object Object]</p>
>
> <p><b>id:</b> The member's id</p>
> <p><b>photo_url:</b> Link to the profile photo of the member</p>
> <p><b>lang:</b> The member's current language preference. Returned only when the member in the response matches the authenticated member</p>
> <p><b>hometown:</b> Hometown of member</p>
> <p><b>topics:</b> A sampling of 50 topics this member has subscribed to. Only appears if the queried user has not hidden them, or if the authenticated and queried user are the same</p>
>> <p><b>urlkey:</b> Unique keyword used to identify this topic</p>
>> <p><b>name:</b> Topic name</p>
>> <p><b>id:</b> Topic ID</p>
>
> <p><b>joined:</b> Date and time a member joined in milliseconds since the epoch</p>
> <p><b>photo:</b> The member's photo if available</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail of the photo</p>
>
> <p><b>reachable:</b> Optional fields parameter. If querying by group and the authorized member is an organizer the member's group, this will return false when the member's email address is known to bounce and true otherwise</p>
> <p><b>lat, lon:</b> Latitude and longitude coordinates of the members reported city</p>
> <p><b>membership_count:</b> Optional field indicating the number of active memberships this member has. If the member has a hidden group preference, this will return 0.</p>
> <p><b>facebook_connection:</b> Optional response field. Only returned for the members matching the authenticated member if the authenticated member has connected their Facebook account to their Meetup account</p>
>> <p><b>status:</b> The current status of the member's Facebook connection. Status may be one of: 'active', if you have an active Facebook connection or 'inactive', if your previous active connection was deactivated.</p>
>
> <p><b>name:</b> The member's name</p>
> <p><b>visited:</b> Date and time of member's last activity in milliseconds since the epoch</p>
> <p><b>self:</b> Optional field, details particular to the authorized user.</p>
>> <p><b>common:</b> What the authorized user and queried member have in common,[object Object]</p>
>> <p><b>blocks:</b> Boolean indicator of whether or not the authorized member has blocked this member. Only returned if fields is set to self_blocks</p>
>
> <p><b>country, city, state:</b> Country, City, (and for the US, State) the member has provided</p>
> <p><b>messaging_pref:</b> Returned when the "fields" parameter is set to "messaging_pref". This specifies the members preference for being contacted from members on the site. Possible values are "orgs_only", "groups_only", "all_members"</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Profile Edit
Update a member's group profile
```Javascript
meetup.editProfile(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The `gid` and `mid` in this method's path are group and member IDs, both needed to uniquely identify the member profile to be edited. An authenticated user may update their own profile by substituting "self" for the `mid`. All POST parameters are optional unless required by the group. Only the organizer of the group may edit the member's `title` and `role` within the group. Those are the only things the organizer may edit. When requesting to set a role with `add_role` the member's previous role will be cleared. Members may edit all other fields of their own profiles with the exception of `title`, `add_role`, and `remove_role`. This method requires an HTTP POST.</i>
> <p><b>site_name:</b> Name of member's site. Max length is 32</p>
> <p><b>add_role:</b> Allows those with permission to assign one of the following roles: coorganizer, event_organizer, assistant_organizer</p>
> <p><b>photo_id:</b> photo_id of the photo to use for this profile. set to 0 to unset the current photo</p>
> <p><b>site_url:</b> Link to member's site. Max length is 80</p>
> <p><b>intro:</b> Provides a Member an opportunity to tell the group about themselves</p>
> <p><b>new_photo:</b> file upload for a new member photo</p>
> <p><b>title:</b> An organizer-defined member title.</p>
> <p><b>remove_role:</b> Allows those with permission to remove one of the following roles: coorganizer, event_organizer, assistant_organizer</p>
> <p><b>answer_{qid}:</b> Answers to questions from groups API join_info question fields</p>
> <p><b>*gid:</b> Group ID</p>
> <p><b>*mid:</b> Member ID</p>



<b>Response</b>

<i>If successful, this method responds with 200 OK. 401 Unauthorized is returned if the currently authenticated member can not edit the specified profile. The content body is the same as  that returned by the [Profile Get](http://www.meetup.com/meetup_api/docs/2/profile/#getresponse) query method. 400 responses may also contain the error codes listed in the [Profile Create](http://www.meetup.com/meetup_api/docs/2/profile/#createresponse) method with the addition of `invalid_role` which is returned when the role adjustment was failed to be applied.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Profile Get
Retrieves a single group profile
```Javascript
meetup.getProfile(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed.</i>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p>
> <p><b>*gid:</b> Group ID</p>
> <p><b>*mid:</b> Member ID</p>



<b>Response</b>

> <p><b>member_id:</b> The member's id</p>
> <p><b>created, updated:</b> When this member profile was created and last updated, in milliseconds since the epoch.</p>
> <p><b>role:</b> If applicable, the member's role in the group (Organizer, Assistant Organizer, Co-organizer, or Event Organizer)</p>
> <p><b>profile_url:</b> Link to the member's group profile page</p>
> <p><b>member_city:</b> Optional fields parameter for the Member's city</p>
> <p><b>additional:</b> Additional information supplied by the member</p>
> <p><b>answers:</b> Array of answers to group profile questions. Unanswered questions are returned without the answer field</p>
>> <p><b>question:</b> Text of the question</p>
>> <p><b>answer:</b> Text of the answer if answered</p>
>> <p><b>question_id:</b> Unique ID of the question this answers</p>
>
> <p><b>bio:</b> Member's 'introduction' to the group</p>
> <p><b>photo:</b> The member's photo if available</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail of the photo</p>
>
> <p><b>title:</b> Title assigned to the member in this group</p>
> <p><b>other_services:</b> Third-party services associated with the member account</p>
>> <p><b>[service-name]:</b> This element is flickr, tumblr, twitter, or linkedin,[object Object]</p>
>
> <p><b>site_url, site_name:</b> External site listed by the member</p>
> <p><b>member_state:</b> Optional fields parameter for the Member's state (when country is us)</p>
> <p><b>name:</b> The member's name</p>
> <p><b>visited:</b> Member's last visit to the group site, in milliseconds since the epoch</p>
> <p><b>comment:</b> What this member says about this group</p>
> <p><b>member_country:</b> Optional fields parameter for the Member's country code</p>
> <p><b>photo_url:</b> Link to the group profile photo of the member</p>
> <p><b>membership_dues:</b> Optional fields parameter for the last payment received for the Group's membership dues and optionally, the status of the member's dues for the current billing period if the group has set up recurring membership dues payments. This field is only visible only to the organizer of the group and to the member themselves. Members can not see other member's membership dues</p>
>> <p><b>paid_until:</b> For groups with recurring billing periods, this returns the time in milliseconds since the epoch that the member's next payment is due</p>
>> <p><b>total_amount:</b> Total amount paid</p>
>> <p><b>transaction_time:</b> Time the transaction was made in milliseconds since the epoch</p>
>> <p><b>cancelled:</b> For groups with recurring billing periods, this Boolean field indicates that membership dues were cancelled</p>
>> <p><b>exempt:</b> For groups with recurring billing periods, this Boolean field indicates that the member is exempt from payment.</p>
>> <p><b>trial:</b> If the group offers a trial membership, this indicates information for unpaid members.,[object Object]</p>
>> <p><b>period_status:</b> For groups with recurring billing periods, this returns one of the following values grace, paid, pending, unpaid</p>
>
> <p><b>group:</b> The group this profile belongs to</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>
> <p><b>status:</b> Value may be one of pending, active, blocked, pending_payment</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## oEmbed
oEmbed implementation
```Javascript
meetup.getOEMBed(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>
This method does not require authentication. It requires only a url parameter and responds according to the [OEmbed specification](http://www.oembed.com/). Any of the following base URLs may refer to embeddable content:

* http://www.meetup.com/
* http://meetup.com/
* http://meetu.ps/

An optional maxwidth parameter may be provided.
</i>
> <p><b>*url:</b> url of resource to be embedded</p>
> <p><b>maxwidth:</b> maximum width to display</p>



<b>Response</b>

<i>
Returns the `rich` type of oEmbed resources defined in [section 2](http://www.oembed.com/#section2) of the oEmbed specification in JSON format.


Sending the `X-Meta-Photo-Host` header set to `secure` or making the omebed request over https will result in https photo links in the embedded content.
</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Member Photo Delete
Delete the specified member photo
```Javascript
meetup.deleteMemberPhoto(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed. Authorized user must be the member owning the photo</i>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>Returns a HTTP 200 response if the delete was successful, 401 if unauthorized</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Similar groups
Renders a list of similar groups
```Javascript
meetup.getSimilarGroups(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The urlname parameter may be any valid group urlname or domain name.</i>
> <p><b>*urlname:</b> Group URL Name</p>



<b>Response</b>

<i>The response includes a JSON-encoded list of similar groups.</i>
> <p><b>country:</b> Country of the group</p>
> <p><b>city:</b> City of the group</p>
> <p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups</p>
>> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
>> <p><b>name:</b> Name of the group</p>
>> <p><b>lon:</b> Longitude</p>
>> <p><b>id:</b> Id of the group</p>
>> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
>> <p><b>photos:</b> Optional fields parameter. A small set of photos from the group,[object Object]</p>
>> <p><b>lat:</b> Latitude</p>
>> <p><b>who:</b> What this group calls it's members</p>
>
> <p><b>timezone:</b> This represents the universal timezone identifier for the group</p>
> <p><b>link:</b> Link to group on meetup.com</p>
> <p><b>description:</b> Short description of group</p>
> <p><b>lon:</b> Longitude</p>
> <p><b>welcome_message:</b> Optional fields parameter. Returns the Group's default welcome message if the authenticated member is the organizer of the group</p>
> <p><b>is_simplehtml:</b> Optional field, 'true' when the group description has been saved in a simplified HTML format, 'false' otherwise.</p>
> <p><b>group_photo:</b> Group photo</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>photos:</b> A small set of photos from the group</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>short_link:</b> Optional field, a shorted URL for the group</p>
> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
> <p><b>contributions:</b> Optional field containing the contribution details of the group</p>
>> <p><b>thanks:</b> The 'thank you' message to be given when a contribution is made</p>
>> <p><b>reason:</b> The reason a member might consider contributing</p>
>> <p><b>potential:</b> Boolean stating that potential contributions are enabled for the group</p>
>> <p><b>enabled:</b> Boolean stating if contributions are enabled for the group</p>
>
> <p><b>members:</b> Number of Meetup members in this group</p>
> <p><b>state:</b> State of the group, if in US or Canada</p>
> <p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group's description was saved in simple HTML format, the description field will be an HTML translation of this source</p>
> <p><b>id:</b> Numeric group ID</p>
> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
> <p><b>membership_dues:</b> Optional field, returns membership dues for group if any</p>
>> <p><b>refund_policy:</b> Conditions for refunds,[object Object]</p>
>> <p><b>reasons:</b> Array of reasons containing one or more of the following values compensate_organizer, cover_costs, encourage_engagement, improve_meetups, other, provide_supplies, reserve_fund</p>
>> <p><b>methods:</b> Methods of payments,[object Object]</p>
>> <p><b>fee:</b> Numeric fee value</p>
>> <p><b>fee_desc:</b> Description of fee</p>
>> <p><b>currency:</b> Currency fee is declared as</p>
>> <p><b>reasons_other:</b> An additional reason if specified.</p>
>> <p><b>trial_days:</b> When present, returns the number of days the group is offering a free trial period for to new members. When not present, this indicates that the group does not offer a trial membership period</p>
>> <p><b>self_payment_required:</b> Returns true if the authorized user is prevented from participating in the group until a payment is made</p>
>> <p><b>required:</b> true if dues are required</p>
>> <p><b>required_to:</b> If the dues are required this indicates what they are required for. May be one of 'join' or 'rsvp'</p>
>
> <p><b>lat:</b> Latitude</p>
> <p><b>next_event:</b> The next upcoming event, if the group has one</p>
>> <p><b>name:</b> Name of event</p>
>> <p><b>id:</b> Alphanumeric event ID</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>
> <p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p>
> <p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p>
> <p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields</p>
>> <p><b>questions:</b> List of questions asked by organizer,[object Object]</p>
>> <p><b>questions_req:</b> true if required, false otherwise</p>
>> <p><b>photo_required:</b> true if required, false otherwise</p>
>
> <p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p>
> <p><b>topics:</b> Optional fields parameter. Returns the group's topics</p>
>> <p><b>name:</b> Display name of the topic</p>
>> <p><b>urlkey:</b> The unique keyword used to identify this topic</p>
>> <p><b>id:</b> Numeric topic id</p>
>> <p><b>lang:</b> Language topic originates from</p>
>
> <p><b>created:</b> Time the group was created in milliseconds since the epoch</p>
> <p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p>
> <p><b>organizer:</b> Group's primary organizer</p>
>> <p><b>name:</b> Name of member</p>
>> <p><b>bio:</b> Bio of member</p>
>> <p><b>id:</b> Numeric member ID</p>
>
> <p><b>name:</b> Name of the group</p>
> <p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group</p>
>> <p><b>visited:</b> Member's last visit to the group site, in milliseconds since the epoch</p>
>> <p><b>role:</b> Member's role in group, if any: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>membership_dues:</b> Member's membership dues if the group has membership dues,[object Object]</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially "event_create": the ability to create new events, "event_draft": the ability to save new events as drafts, "role_assign": the ability to assign member roles, or "edit": the ability to edit group settings</p>
>> <p><b>status:</b> Optional fields property returned when 'self_status' is provided. Indicates the authorized user's membership with this group. Value may be one of pending, pending_payment, active, blocked or none</p>
>
> <p><b>category:</b> The primary category of the group, if the group has one</p>
>> <p><b>name:</b> Display name of the category</p>
>> <p><b>id:</b> Numeric category id</p>
>> <p><b>shortname:</b> String identifier of the category</p>
>
> <p><b>who:</b> What the group calls its members</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Photo Delete
Delete specified event photo
```Javascript
meetup.deletePhoto(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only authorization parameters are needed. Authorized user must be the original poster of the photo or the organizer of the group the photo was posted in</i>
> <p><b>*id:</b> Resource ID</p>



<b>Response</b>

<i>Returns a HTTP 200 response if the delete was successful, 401 if unauthorized.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Read Notifications
Marks groups of [notifications](http://www.meetup.com/meetup_api/docs/notifications/) as read.
```Javascript
meetup.setNotificationsRead(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p>
> <p><b>since_id:</b> The id of the newest notification item, typically the first in the list returned by the notifications endpoint</p>



<b>Response</b>

<i>The response includes a JSON-encoded list of current notification items</i>
> <p><b>read:</b> True or False indicating whether a notification has been read by the person it was sent to</p>
> <p><b>kind:</b> Identifier indicating the kind of notification. These may be one of comment, custom, donation_expire_notice, donation_potential_payment, dues, dues_confirm, dues_trial_notice, event_announce, event_announce_to_orgs, event_announce_untrusted, event_cancel, event_change, event_reminder, external_url, group_announce, group_announce_push, host_ping, join, like, org_approve, photo, photo_tag, reply, rsvp, rsvp_confirm, spot_open, webview_url</p>
> <p><b>link:</b> Link to resource notification was triggered by</p>
> <p><b>photo:</b> A photo related to the notifications. Potentially absent</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>setting:</b> The setting that controls the member's preference for receiving sendings of this kind of notification</p>
>> <p><b>email:</b> A push setting if available,[object Object]</p>
>> <p><b>push:</b> An email setting if available,[object Object]</p>
>
> <p><b>target:</b> kind specific properties which may be used to navigate back to the source of the notification</p>
>> <p><b>event_id:</b> If needed, the alphanumeric ID of the event which relates to this notification</p>
>> <p><b>group_id:</b> If needed, the numeric ID of the group which relates to this notification</p>
>> <p><b>comment_parent_id:</b> If needed, the numeric ID of the top-level comment which relates to this notification</p>
>> <p><b>comment_id:</b> If needed, the numeric ID of the comment which relates to this notification</p>
>> <p><b>type:</b> Identifier indicating the view that should be navigated to. These may be one of: group, event, topic_picker, calendar, group_list, event_photos, event_comments, friends_calendar, friends_groups, start_group, external_url, event_location</p>
>> <p><b>group_urlname:</b> If needed, the alpha numeric urlname of the group which relates to this notification</p>
>
> <p><b>important:</b> True or False indicating a notification's level of importance</p>
> <p><b>photo_type:</b> Type of photo, event or member</p>
> <p><b>self:</b> Information pertaining the authorized member associated with this notification</p>
>> <p><b>action:</b> An action that may be performed on this notification.

For `group_announce` notifications this may be 'instant_join', meaning the group associated with the notification may be joined without filling out profile information, or 'form_join', meaning the group associated with the notification requires some join information.

For `event_announce` and `spot_open` notifications this may be 'instant_rsvp', meaning the event may be RSVP'd to without requiring additional input, or 'form_rsvp', meaning the event may require some input on the current member's behalf before RSVPing</p>
>
> <p><b>text:</b> Notification content as text</p>
> <p><b>id:</b> A unique identifier for a notification</p>
> <p><b>updated:</b> The last time the notification was modified, indicated as the time in milliseconds since the epoch</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Notifications
Returns all recent Meetup notifications for the authorized member. To mark notifications read use [/notifications/read](http://www.meetup.com/meetup_api/docs/notifications/read/) endpoint. To get the authenticated Member's current unread count, request it in an [HTTP header](http://www.meetup.com/meetup_api/docs/#meta-headers).
```Javascript
meetup.getNotifications(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>No parameters are required</i>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p>



<b>Response</b>

<i>The response includes a JSON-encoded list of current notification items.</i>
> <p><b>read:</b> True or False indicating whether a notification has been read by the person it was sent to</p>
> <p><b>kind:</b> Identifier indicating the kind of notification. These may be one of comment, custom, donation_expire_notice, donation_potential_payment, dues, dues_confirm, dues_trial_notice, event_announce, event_announce_to_orgs, event_announce_untrusted, event_cancel, event_change, event_reminder, external_url, group_announce, group_announce_push, host_ping, join, like, org_approve, photo, photo_tag, reply, rsvp, rsvp_confirm, spot_open, webview_url</p>
> <p><b>link:</b> Link to resource notification was triggered by</p>
> <p><b>photo:</b> A photo related to the notifications. Potentially absent</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>setting:</b> The setting that controls the member's preference for receiving sendings of this kind of notification</p>
>> <p><b>email:</b> A push setting if available,[object Object]</p>
>> <p><b>push:</b> An email setting if available,[object Object]</p>
>
> <p><b>target:</b> kind specific properties which may be used to navigate back to the source of the notification</p>
>> <p><b>event_id:</b> If needed, the alphanumeric ID of the event which relates to this notification</p>
>> <p><b>group_id:</b> If needed, the numeric ID of the group which relates to this notification</p>
>> <p><b>comment_parent_id:</b> If needed, the numeric ID of the top-level comment which relates to this notification</p>
>> <p><b>comment_id:</b> If needed, the numeric ID of the comment which relates to this notification</p>
>> <p><b>type:</b> Identifier indicating the view that should be navigated to. These may be one of: group, event, topic_picker, calendar, group_list, event_photos, event_comments, friends_calendar, friends_groups, start_group, external_url, event_location</p>
>> <p><b>group_urlname:</b> If needed, the alpha numeric urlname of the group which relates to this notification</p>
>
> <p><b>important:</b> True or False indicating a notification's level of importance</p>
> <p><b>photo_type:</b> Type of photo, event or member</p>
> <p><b>self:</b> Information pertaining the authorized member associated with this notification</p>
>> <p><b>action:</b> An action that may be performed on this notification.

For `group_announce` notifications this may be 'instant_join', meaning the group associated with the notification may be joined without filling out profile information, or 'form_join', meaning the group associated with the notification requires some join information.

For `event_announce` and `spot_open` notifications this may be 'instant_rsvp', meaning the event may be RSVP'd to without requiring additional input, or 'form_rsvp', meaning the event may require some input on the current member's behalf before RSVPing</p>
>
> <p><b>text:</b> Notification content as text</p>
> <p><b>id:</b> A unique identifier for a notification</p>
> <p><b>updated:</b> The last time the notification was modified, indicated as the time in milliseconds since the epoch</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Group Topics Remove
Disassociates topics with a given Meetup Group. Limited to organizers of the group. OAuth authenticated requests require an additional [group_edit](http://www.meetup.com/meetup_api/auth/#oauth2-scopes) permission.
```Javascript
meetup.deleteTopics(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Groups must have at one topic. Attempts to remove all topics will result in a failed request</i>
> <p><b>*topic_id:</b> Comma-delimited list of topic ids to disassociate with group</p>
> <p><b>*urlname:</b> Group URL Name</p>



<b>Response</b>

<i>A successful response will include a representation of the group topics were removed from</i>
> <p><b>country:</b> Country of the group</p>
> <p><b>city:</b> City of the group</p>
> <p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups</p>
>> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
>> <p><b>name:</b> Name of the group</p>
>> <p><b>lon:</b> Longitude</p>
>> <p><b>id:</b> Id of the group</p>
>> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
>> <p><b>photos:</b> Optional fields parameter. A small set of photos from the group,[object Object]</p>
>> <p><b>lat:</b> Latitude</p>
>> <p><b>who:</b> What this group calls it's members</p>
>
> <p><b>timezone:</b> This represents the universal timezone identifier for the group</p>
> <p><b>link:</b> Link to group on meetup.com</p>
> <p><b>description:</b> Short description of group</p>
> <p><b>lon:</b> Longitude</p>
> <p><b>welcome_message:</b> Optional fields parameter. Returns the Group's default welcome message if the authenticated member is the organizer of the group</p>
> <p><b>is_simplehtml:</b> Optional field, 'true' when the group description has been saved in a simplified HTML format, 'false' otherwise.</p>
> <p><b>group_photo:</b> Group photo</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>photos:</b> A small set of photos from the group</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>short_link:</b> Optional field, a shorted URL for the group</p>
> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
> <p><b>contributions:</b> Optional field containing the contribution details of the group</p>
>> <p><b>thanks:</b> The 'thank you' message to be given when a contribution is made</p>
>> <p><b>reason:</b> The reason a member might consider contributing</p>
>> <p><b>potential:</b> Boolean stating that potential contributions are enabled for the group</p>
>> <p><b>enabled:</b> Boolean stating if contributions are enabled for the group</p>
>
> <p><b>members:</b> Number of Meetup members in this group</p>
> <p><b>state:</b> State of the group, if in US or Canada</p>
> <p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group's description was saved in simple HTML format, the description field will be an HTML translation of this source</p>
> <p><b>id:</b> Numeric group ID</p>
> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
> <p><b>membership_dues:</b> Optional field, returns membership dues for group if any</p>
>> <p><b>refund_policy:</b> Conditions for refunds,[object Object]</p>
>> <p><b>reasons:</b> Array of reasons containing one or more of the following values compensate_organizer, cover_costs, encourage_engagement, improve_meetups, other, provide_supplies, reserve_fund</p>
>> <p><b>methods:</b> Methods of payments,[object Object]</p>
>> <p><b>fee:</b> Numeric fee value</p>
>> <p><b>fee_desc:</b> Description of fee</p>
>> <p><b>currency:</b> Currency fee is declared as</p>
>> <p><b>reasons_other:</b> An additional reason if specified.</p>
>> <p><b>trial_days:</b> When present, returns the number of days the group is offering a free trial period for to new members. When not present, this indicates that the group does not offer a trial membership period</p>
>> <p><b>self_payment_required:</b> Returns true if the authorized user is prevented from participating in the group until a payment is made</p>
>> <p><b>required:</b> true if dues are required</p>
>> <p><b>required_to:</b> If the dues are required this indicates what they are required for. May be one of 'join' or 'rsvp'</p>
>
> <p><b>lat:</b> Latitude</p>
> <p><b>next_event:</b> The next upcoming event, if the group has one</p>
>> <p><b>name:</b> Name of event</p>
>> <p><b>id:</b> Alphanumeric event ID</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>
> <p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p>
> <p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p>
> <p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields</p>
>> <p><b>questions:</b> List of questions asked by organizer,[object Object]</p>
>> <p><b>questions_req:</b> true if required, false otherwise</p>
>> <p><b>photo_required:</b> true if required, false otherwise</p>
>
> <p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p>
> <p><b>topics:</b> Optional fields parameter. Returns the group's topics</p>
>> <p><b>name:</b> Display name of the topic</p>
>> <p><b>urlkey:</b> The unique keyword used to identify this topic</p>
>> <p><b>id:</b> Numeric topic id</p>
>> <p><b>lang:</b> Language topic originates from</p>
>
> <p><b>created:</b> Time the group was created in milliseconds since the epoch</p>
> <p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p>
> <p><b>organizer:</b> Group's primary organizer</p>
>> <p><b>name:</b> Name of member</p>
>> <p><b>bio:</b> Bio of member</p>
>> <p><b>id:</b> Numeric member ID</p>
>
> <p><b>name:</b> Name of the group</p>
> <p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group</p>
>> <p><b>visited:</b> Member's last visit to the group site, in milliseconds since the epoch</p>
>> <p><b>role:</b> Member's role in group, if any: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>membership_dues:</b> Member's membership dues if the group has membership dues,[object Object]</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially "event_create": the ability to create new events, "event_draft": the ability to save new events as drafts, "role_assign": the ability to assign member roles, or "edit": the ability to edit group settings</p>
>> <p><b>status:</b> Optional fields property returned when 'self_status' is provided. Indicates the authorized user's membership with this group. Value may be one of pending, pending_payment, active, blocked or none</p>
>
> <p><b>category:</b> The primary category of the group, if the group has one</p>
>> <p><b>name:</b> Display name of the category</p>
>> <p><b>id:</b> Numeric category id</p>
>> <p><b>shortname:</b> String identifier of the category</p>
>
> <p><b>who:</b> What the group calls its members</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Group Topics Add
Associates topics with a given Meetup Group. Limited to organizers of the group. OAuth authenticated requests require an additional [group_edit](http://www.meetup.com/meetup_api/auth/#oauth2-scopes) permission.
```Javascript
meetup.postTopics(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>A group can have at most 15 topics</i>
> <p><b>*topic_id:</b> Comma-delimited list of topic ids to associate with group</p>
> <p><b>*urlname:</b> Group URL Name</p>



<b>Response</b>

<i>A successful response will include a representation of the group topics were added to</i>
> <p><b>country:</b> Country of the group</p>
> <p><b>city:</b> City of the group</p>
> <p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups</p>
>> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
>> <p><b>name:</b> Name of the group</p>
>> <p><b>lon:</b> Longitude</p>
>> <p><b>id:</b> Id of the group</p>
>> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
>> <p><b>photos:</b> Optional fields parameter. A small set of photos from the group,[object Object]</p>
>> <p><b>lat:</b> Latitude</p>
>> <p><b>who:</b> What this group calls it's members</p>
>
> <p><b>timezone:</b> This represents the universal timezone identifier for the group</p>
> <p><b>link:</b> Link to group on meetup.com</p>
> <p><b>description:</b> Short description of group</p>
> <p><b>lon:</b> Longitude</p>
> <p><b>welcome_message:</b> Optional fields parameter. Returns the Group's default welcome message if the authenticated member is the organizer of the group</p>
> <p><b>is_simplehtml:</b> Optional field, 'true' when the group description has been saved in a simplified HTML format, 'false' otherwise.</p>
> <p><b>group_photo:</b> Group photo</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>photos:</b> A small set of photos from the group</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>short_link:</b> Optional field, a shorted URL for the group</p>
> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
> <p><b>contributions:</b> Optional field containing the contribution details of the group</p>
>> <p><b>thanks:</b> The 'thank you' message to be given when a contribution is made</p>
>> <p><b>reason:</b> The reason a member might consider contributing</p>
>> <p><b>potential:</b> Boolean stating that potential contributions are enabled for the group</p>
>> <p><b>enabled:</b> Boolean stating if contributions are enabled for the group</p>
>
> <p><b>members:</b> Number of Meetup members in this group</p>
> <p><b>state:</b> State of the group, if in US or Canada</p>
> <p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group's description was saved in simple HTML format, the description field will be an HTML translation of this source</p>
> <p><b>id:</b> Numeric group ID</p>
> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
> <p><b>membership_dues:</b> Optional field, returns membership dues for group if any</p>
>> <p><b>refund_policy:</b> Conditions for refunds,[object Object]</p>
>> <p><b>reasons:</b> Array of reasons containing one or more of the following values compensate_organizer, cover_costs, encourage_engagement, improve_meetups, other, provide_supplies, reserve_fund</p>
>> <p><b>methods:</b> Methods of payments,[object Object]</p>
>> <p><b>fee:</b> Numeric fee value</p>
>> <p><b>fee_desc:</b> Description of fee</p>
>> <p><b>currency:</b> Currency fee is declared as</p>
>> <p><b>reasons_other:</b> An additional reason if specified.</p>
>> <p><b>trial_days:</b> When present, returns the number of days the group is offering a free trial period for to new members. When not present, this indicates that the group does not offer a trial membership period</p>
>> <p><b>self_payment_required:</b> Returns true if the authorized user is prevented from participating in the group until a payment is made</p>
>> <p><b>required:</b> true if dues are required</p>
>> <p><b>required_to:</b> If the dues are required this indicates what they are required for. May be one of 'join' or 'rsvp'</p>
>
> <p><b>lat:</b> Latitude</p>
> <p><b>next_event:</b> The next upcoming event, if the group has one</p>
>> <p><b>name:</b> Name of event</p>
>> <p><b>id:</b> Alphanumeric event ID</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>
> <p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p>
> <p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p>
> <p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields</p>
>> <p><b>questions:</b> List of questions asked by organizer,[object Object]</p>
>> <p><b>questions_req:</b> true if required, false otherwise</p>
>> <p><b>photo_required:</b> true if required, false otherwise</p>
>
> <p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p>
> <p><b>topics:</b> Optional fields parameter. Returns the group's topics</p>
>> <p><b>name:</b> Display name of the topic</p>
>> <p><b>urlkey:</b> The unique keyword used to identify this topic</p>
>> <p><b>id:</b> Numeric topic id</p>
>> <p><b>lang:</b> Language topic originates from</p>
>
> <p><b>created:</b> Time the group was created in milliseconds since the epoch</p>
> <p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p>
> <p><b>organizer:</b> Group's primary organizer</p>
>> <p><b>name:</b> Name of member</p>
>> <p><b>bio:</b> Bio of member</p>
>> <p><b>id:</b> Numeric member ID</p>
>
> <p><b>name:</b> Name of the group</p>
> <p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group</p>
>> <p><b>visited:</b> Member's last visit to the group site, in milliseconds since the epoch</p>
>> <p><b>role:</b> Member's role in group, if any: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>membership_dues:</b> Member's membership dues if the group has membership dues,[object Object]</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially "event_create": the ability to create new events, "event_draft": the ability to save new events as drafts, "role_assign": the ability to assign member roles, or "edit": the ability to edit group settings</p>
>> <p><b>status:</b> Optional fields property returned when 'self_status' is provided. Indicates the authorized user's membership with this group. Value may be one of pending, pending_payment, active, blocked or none</p>
>
> <p><b>category:</b> The primary category of the group, if the group has one</p>
>> <p><b>name:</b> Display name of the category</p>
>> <p><b>id:</b> Numeric category id</p>
>> <p><b>shortname:</b> String identifier of the category</p>
>
> <p><b>who:</b> What the group calls its members</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Group Edit
Allows organizers to edit their Meetup group information. To change group topics, see the [add](http://www.meetup.com/meetup_api/docs/:urlname/topics/#add) and [remove](http://www.meetup.com/meetup_api/docs/:urlname/topics/#remove) topics endpoints. To change group photo use the [Group photo upload](http://www.meetup.com/meetup_api/docs/2/group_photo/#create) endpoint. OAuth authenticated requests require an additional [group_edit](http://www.meetup.com/meetup_api/auth/#oauth2-scopes) permission.
```Javascript
meetup.editGroup(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>All parameters are optional.</i>
> <p><b>zip:</b> The ZIP code of the city</p>
> <p><b>country:</b> The ISO_3166-1 country code for the country which contains the city</p>
> <p><b>list_mode:</b> Defines policy for who can post to the group mailing list. May be one of 'open' meaning any Member can post, 'off' meaning no one can post, 'moderated' meaning messages must be approved, or 'orgs_only' meaning only organizers may post to the list</p>
> <p><b>dryrun:</b> Boolean parameter that will cause this endpoint to apply all validation rules without actually saving changes in which case the response will only reflect the group's current attributes</p>
> <p><b>ga_code:</b> Google Analytics code for group</p>
> <p><b>remove_topics:</b> Comma-delimited list of topic ids to disassociate with group</p>
> <p><b>visibility:</b> Restricts group visibility for non-members. May be one of 'public', 'public_limited' or 'members'. Note, the 'members' option is only available to groups that already have 'members' visibility</p>
> <p><b>question_{index}:</b> A new profile question defined in the order of index provided in the request parameter name</p>
> <p><b>photo_req:</b> Indicates that a member must provide a photo before joining. Expects true or false values</p>
> <p><b>description:</b> Summary of what the Meetup group is about in simple HTML format</p>
> <p><b>questions_req:</b> Indicates that provide questions are required before joining. Expects true or false values</p>
> <p><b>welcome_message:</b> Message sent to members after they join. Can be at most 2000 characters</p>
> <p><b>join_mode:</b> Controls how member's are let into the group. May be one of 'open' meaning any Meetup member my join, 'closed' meaning group is not currently accepting new members, or 'approval' meaning members must be approved by an organizer. Note, the 'closed' options is only available to groups that already have a 'closed' join_mode</p>
> <p><b>list_addr:</b> Mailing list prefix. By default this is the Group's urlname.</p>
> <p><b>add_topics:</b> Comma-delimited list of topic ids to associate with group</p>
> <p><b>{service}_uri:</b> A URI for a social network service. Service must be one of facebook, flickr, linkedin, other, tumblr, twitter</p>
> <p><b>name:</b> Display name of the group. Can be at most 60 characters</p>
> <p><b>question_edit_{id}:</b> Edits a current profile question identified by an id in the parameter name. The index updated index should also be encoded in the parameter name. To delete a question, set this to an empty string. Groups that require profile questions must have at least one question</p>
> <p><b>urlname:</b> Name used for the groups web address on meetup.com. Must be between 6 and 60 characters</p>
> <p><b>who:</b> What members of the group will be called. Can be at most 32 characters</p>
> <p><b>*urlname:</b> Group URL Name</p>



<b>Response</b>

<i>A successful response will include a representation of the updated group as a JSON object</i>
> <p><b>country:</b> Country of the group</p>
> <p><b>city:</b> City of the group</p>
> <p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups</p>
>> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
>> <p><b>name:</b> Name of the group</p>
>> <p><b>lon:</b> Longitude</p>
>> <p><b>id:</b> Id of the group</p>
>> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
>> <p><b>photos:</b> Optional fields parameter. A small set of photos from the group,[object Object]</p>
>> <p><b>lat:</b> Latitude</p>
>> <p><b>who:</b> What this group calls it's members</p>
>
> <p><b>timezone:</b> This represents the universal timezone identifier for the group</p>
> <p><b>link:</b> Link to group on meetup.com</p>
> <p><b>description:</b> Short description of group</p>
> <p><b>lon:</b> Longitude</p>
> <p><b>welcome_message:</b> Optional fields parameter. Returns the Group's default welcome message if the authenticated member is the organizer of the group</p>
> <p><b>is_simplehtml:</b> Optional field, 'true' when the group description has been saved in a simplified HTML format, 'false' otherwise.</p>
> <p><b>group_photo:</b> Group photo</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>photos:</b> A small set of photos from the group</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>short_link:</b> Optional field, a shorted URL for the group</p>
> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
> <p><b>contributions:</b> Optional field containing the contribution details of the group</p>
>> <p><b>thanks:</b> The 'thank you' message to be given when a contribution is made</p>
>> <p><b>reason:</b> The reason a member might consider contributing</p>
>> <p><b>potential:</b> Boolean stating that potential contributions are enabled for the group</p>
>> <p><b>enabled:</b> Boolean stating if contributions are enabled for the group</p>
>
> <p><b>members:</b> Number of Meetup members in this group</p>
> <p><b>state:</b> State of the group, if in US or Canada</p>
> <p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group's description was saved in simple HTML format, the description field will be an HTML translation of this source</p>
> <p><b>id:</b> Numeric group ID</p>
> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
> <p><b>membership_dues:</b> Optional field, returns membership dues for group if any</p>
>> <p><b>refund_policy:</b> Conditions for refunds,[object Object]</p>
>> <p><b>reasons:</b> Array of reasons containing one or more of the following values compensate_organizer, cover_costs, encourage_engagement, improve_meetups, other, provide_supplies, reserve_fund</p>
>> <p><b>methods:</b> Methods of payments,[object Object]</p>
>> <p><b>fee:</b> Numeric fee value</p>
>> <p><b>fee_desc:</b> Description of fee</p>
>> <p><b>currency:</b> Currency fee is declared as</p>
>> <p><b>reasons_other:</b> An additional reason if specified.</p>
>> <p><b>trial_days:</b> When present, returns the number of days the group is offering a free trial period for to new members. When not present, this indicates that the group does not offer a trial membership period</p>
>> <p><b>self_payment_required:</b> Returns true if the authorized user is prevented from participating in the group until a payment is made</p>
>> <p><b>required:</b> true if dues are required</p>
>> <p><b>required_to:</b> If the dues are required this indicates what they are required for. May be one of 'join' or 'rsvp'</p>
>
> <p><b>lat:</b> Latitude</p>
> <p><b>next_event:</b> The next upcoming event, if the group has one</p>
>> <p><b>name:</b> Name of event</p>
>> <p><b>id:</b> Alphanumeric event ID</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>
> <p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p>
> <p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p>
> <p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields</p>
>> <p><b>questions:</b> List of questions asked by organizer,[object Object]</p>
>> <p><b>questions_req:</b> true if required, false otherwise</p>
>> <p><b>photo_required:</b> true if required, false otherwise</p>
>
> <p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p>
> <p><b>topics:</b> Optional fields parameter. Returns the group's topics</p>
>> <p><b>name:</b> Display name of the topic</p>
>> <p><b>urlkey:</b> The unique keyword used to identify this topic</p>
>> <p><b>id:</b> Numeric topic id</p>
>> <p><b>lang:</b> Language topic originates from</p>
>
> <p><b>created:</b> Time the group was created in milliseconds since the epoch</p>
> <p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p>
> <p><b>organizer:</b> Group's primary organizer</p>
>> <p><b>name:</b> Name of member</p>
>> <p><b>bio:</b> Bio of member</p>
>> <p><b>id:</b> Numeric member ID</p>
>
> <p><b>name:</b> Name of the group</p>
> <p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group</p>
>> <p><b>visited:</b> Member's last visit to the group site, in milliseconds since the epoch</p>
>> <p><b>role:</b> Member's role in group, if any: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>membership_dues:</b> Member's membership dues if the group has membership dues,[object Object]</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially "event_create": the ability to create new events, "event_draft": the ability to save new events as drafts, "role_assign": the ability to assign member roles, or "edit": the ability to edit group settings</p>
>> <p><b>status:</b> Optional fields property returned when 'self_status' is provided. Indicates the authorized user's membership with this group. Value may be one of pending, pending_payment, active, blocked or none</p>
>
> <p><b>category:</b> The primary category of the group, if the group has one</p>
>> <p><b>name:</b> Display name of the category</p>
>> <p><b>id:</b> Numeric category id</p>
>> <p><b>shortname:</b> String identifier of the category</p>
>
> <p><b>who:</b> What the group calls its members</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Get Group
Fetches a Meetup Group by urlname
```Javascript
meetup.getGroup(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>Only the path param :urlname is required</i>
> <p><b>fields:</b> A comma-delimited list of optional fields to append to the response</p>
> <p><b>*urlname:</b> Group URL Name</p>



<b>Response</b>

<i>A successful response will include a representation of the group as a JSON object</i>
> <p><b>country:</b> Country of the group</p>
> <p><b>city:</b> City of the group</p>
> <p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups</p>
>> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
>> <p><b>name:</b> Name of the group</p>
>> <p><b>lon:</b> Longitude</p>
>> <p><b>id:</b> Id of the group</p>
>> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
>> <p><b>photos:</b> Optional fields parameter. A small set of photos from the group,[object Object]</p>
>> <p><b>lat:</b> Latitude</p>
>> <p><b>who:</b> What this group calls it's members</p>
>
> <p><b>timezone:</b> This represents the universal timezone identifier for the group</p>
> <p><b>link:</b> Link to group on meetup.com</p>
> <p><b>description:</b> Short description of group</p>
> <p><b>lon:</b> Longitude</p>
> <p><b>welcome_message:</b> Optional fields parameter. Returns the Group's default welcome message if the authenticated member is the organizer of the group</p>
> <p><b>is_simplehtml:</b> Optional field, 'true' when the group description has been saved in a simplified HTML format, 'false' otherwise.</p>
> <p><b>group_photo:</b> Group photo</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>photos:</b> A small set of photos from the group</p>
>> <p><b>id:</b> Numeric photo ID</p>
>> <p><b>highres_link:</b> Link for full sized photo</p>
>> <p><b>photo_link:</b> Link for standard sized photo</p>
>> <p><b>thumb_link:</b> Link for thumbnail sized photo</p>
>
> <p><b>short_link:</b> Optional field, a shorted URL for the group</p>
> <p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p>
> <p><b>contributions:</b> Optional field containing the contribution details of the group</p>
>> <p><b>thanks:</b> The 'thank you' message to be given when a contribution is made</p>
>> <p><b>reason:</b> The reason a member might consider contributing</p>
>> <p><b>potential:</b> Boolean stating that potential contributions are enabled for the group</p>
>> <p><b>enabled:</b> Boolean stating if contributions are enabled for the group</p>
>
> <p><b>members:</b> Number of Meetup members in this group</p>
> <p><b>state:</b> State of the group, if in US or Canada</p>
> <p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group's description was saved in simple HTML format, the description field will be an HTML translation of this source</p>
> <p><b>id:</b> Numeric group ID</p>
> <p><b>urlname:</b> Urlname used to identify the group on meetup.com</p>
> <p><b>membership_dues:</b> Optional field, returns membership dues for group if any</p>
>> <p><b>refund_policy:</b> Conditions for refunds,[object Object]</p>
>> <p><b>reasons:</b> Array of reasons containing one or more of the following values compensate_organizer, cover_costs, encourage_engagement, improve_meetups, other, provide_supplies, reserve_fund</p>
>> <p><b>methods:</b> Methods of payments,[object Object]</p>
>> <p><b>fee:</b> Numeric fee value</p>
>> <p><b>fee_desc:</b> Description of fee</p>
>> <p><b>currency:</b> Currency fee is declared as</p>
>> <p><b>reasons_other:</b> An additional reason if specified.</p>
>> <p><b>trial_days:</b> When present, returns the number of days the group is offering a free trial period for to new members. When not present, this indicates that the group does not offer a trial membership period</p>
>> <p><b>self_payment_required:</b> Returns true if the authorized user is prevented from participating in the group until a payment is made</p>
>> <p><b>required:</b> true if dues are required</p>
>> <p><b>required_to:</b> If the dues are required this indicates what they are required for. May be one of 'join' or 'rsvp'</p>
>
> <p><b>lat:</b> Latitude</p>
> <p><b>next_event:</b> The next upcoming event, if the group has one</p>
>> <p><b>name:</b> Name of event</p>
>> <p><b>id:</b> Alphanumeric event ID</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>
> <p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p>
> <p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p>
> <p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields</p>
>> <p><b>questions:</b> List of questions asked by organizer,[object Object]</p>
>> <p><b>questions_req:</b> true if required, false otherwise</p>
>> <p><b>photo_required:</b> true if required, false otherwise</p>
>
> <p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p>
> <p><b>topics:</b> Optional fields parameter. Returns the group's topics</p>
>> <p><b>name:</b> Display name of the topic</p>
>> <p><b>urlkey:</b> The unique keyword used to identify this topic</p>
>> <p><b>id:</b> Numeric topic id</p>
>> <p><b>lang:</b> Language topic originates from</p>
>
> <p><b>created:</b> Time the group was created in milliseconds since the epoch</p>
> <p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p>
> <p><b>organizer:</b> Group's primary organizer</p>
>> <p><b>name:</b> Name of member</p>
>> <p><b>bio:</b> Bio of member</p>
>> <p><b>id:</b> Numeric member ID</p>
>
> <p><b>name:</b> Name of the group</p>
> <p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group</p>
>> <p><b>visited:</b> Member's last visit to the group site, in milliseconds since the epoch</p>
>> <p><b>role:</b> Member's role in group, if any: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>> <p><b>membership_dues:</b> Member's membership dues if the group has membership dues,[object Object]</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially "event_create": the ability to create new events, "event_draft": the ability to save new events as drafts, "role_assign": the ability to assign member roles, or "edit": the ability to edit group settings</p>
>> <p><b>status:</b> Optional fields property returned when 'self_status' is provided. Indicates the authorized user's membership with this group. Value may be one of pending, pending_payment, active, blocked or none</p>
>
> <p><b>category:</b> The primary category of the group, if the group has one</p>
>> <p><b>name:</b> Display name of the category</p>
>> <p><b>id:</b> Numeric category id</p>
>> <p><b>shortname:</b> String identifier of the category</p>
>
> <p><b>who:</b> What the group calls its members</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## API Status
Returns the current API service status
```Javascript
meetup.getStatus(function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

> <p>No parameters required.</p>



<b>Response</b>

<i>Returns a JSON-encoded object reprsenting the current API service status</i>
> <p><b>message:</b> A human displayable message</p>
> <p><b>status:</b> May be one of 'ok', 'notice', or 'unavailable'</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Comments
API method for accessing meetup group comments
```Javascript
meetup.getComments(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request.</i>
> <p><b>*topic, groupnum:</b> Return comments for the group with given topic and number</p>
> <p><b>*group_id:</b> Return comments in groups with these ID numbers [separated by commas]</p>
> <p><b>*group_urlname:</b> Return comments for the group with this custom URL path</p>

<b>Ordering</b>

> <p><b>ctime:</b> the date the comment was posted</p>


<b>Response</b>

> <p><b>lat,lon:</b> Latitude and longitude coordinates of the members reported city</p>
> <p><b>country,city,state:</b> Country, City, (and for the US, State) the member has provided</p>
> <p><b>created:</b> The time and date that the comment was created</p>
> <p><b>link:</b> Link to the members profile page</p>
> <p><b>name:</b> The name of the member that posted the comment</p>
> <p><b>comment:</b> Text of the comment that was posted</p>
> <p><b>photo_url:</b> Link to the profile photo of the member</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Photo Album2
This method creates photo albums within a Meetup group
```Javascript
meetup.postPhotoAlbum(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>All of the required parameters must be supplied with the request, which must be an HTTP POST. The currently authenticated user must be an organizer (main, assistant, or co-) of the specified group</i>
> <p><b>*group_id:</b> Group to create the album in</p>
> <p><b>*title:</b>  Title of the new album</p>



<b>Response</b>

<i>If successful, this method responds with a "201 Created" status and a json or XML body consisting of the album data in the same fields as the response items of the Photo Albums method.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Membership Decline
Declines one or more requests for group membership
```Javascript
meetup.membershipDecline(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The urlname parameter may be any valid group urlname or domain name. To get a list of pending members, as an organizer, you can request the status `pending` in the [/2/profiles](http://www.meetup.com/meetup_api/docs/2/profiles/#params) method.</i>
> <p><b>member:</b> Comma-delimited numeric pending member IDs. The maximum allowed is 200</p>
> <p><b>anon:</b> Optional Boolean value indicating whether your email should be revealed to the members. Default is false.</p>
> <p><b>send_copy:</b> Optional Boolean value indicating whether or to send a copy to the member issuing the decline. Default is true</p>
> <p><b>explanation:</b> Optional explanation to send to the members being declined. Max message size is 2000</p>
> <p><b>ban:</b> Optional Boolean value indicating whether or not to ban the member in the future. Default is false</p>
> <p><b>*urlname:</b> Group URL Name</p>



<b>Response</b>

<i>A successful request will result in a simple JSON-encoded message with an HTTP 200 response</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Photos
This method returns photos by member, group, album, event, photo ID, or tagged member.
```Javascript
meetup.getStreamPhotos(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request.</i>
> <p><b>*photo_id:</b> Photo IDs, separated by commas</p>
> <p><b>*group_urlname:</b> Group urlnames, separated by commas</p>
> <p><b>*event_id:</b> Event ids, separated by commas. These may contain alphanumeric autoscheduled event ids, only photos of reified events will be returned</p>
> <p><b>*tagged:</b> Tagged with members with these IDs, separated by commas</p>
> <p><b>*photo_album_id:</b> Photo Album IDs, separated by commas</p>
> <p><b>*member_id:</b> Uploaded by members with these IDs, separated by commas</p>
> <p><b>time:</b> Return photos uploaded within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as "1m" for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above).</p>
> <p><b>fields:</b> comma-delimited optional response properties such as member_country, member_city, member_state, and self</p>
> <p><b>*group_id:</b> Group IDs, separated by commas</p>

<b>Ordering</b>

> <p><b>time:</b> creation date and time</p>


<b>Response</b>

> <p><b>comment_count:</b> Optional fields parameter. When requested, this returns the number of comments made about this photo</p>
> <p><b>site_link:</b> URL for photo in photo album on meetup.com, available when requested in the fields parameter</p>
> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
> <p><b>photo_id:</b> Unique identifier of the photo</p>
> <p><b>created:</b> Created time in milliseconds since the epoch</p>
> <p><b>member_photo:</b> Optional member photo of the uploading member</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail of the photo</p>
>
> <p><b>caption:</b> Photo caption</p>
> <p><b>thumb_link:</b> URL for a thumbnail the photo</p>
> <p><b>photo_album:</b> -</p>
>> <p><b>photo_album_id:</b> Unique identifier of the album</p>
>> <p><b>event_id:</b> Event ID if this is an event photo album</p>
>> <p><b>event:</b> Extra event info returned when requested in the "fields" parameter,[object Object]</p>
>> <p><b>group_id:</b> ID of the group that created the album</p>
>
> <p><b>member:</b> Member that uploaded the photo</p>
>> <p><b>member_id:</b> Member's ID</p>
>> <p><b>name:</b> Name of the member</p>
>> <p><b>member_country:</b> Optional field</p>
>> <p><b>member_state:</b> Optional field</p>
>> <p><b>member_city:</b> Optional field</p>
>
> <p><b>self:</b> Optional field, contains details specific to the authorized user</p>
>> <p><b>actions:</b> list of actions the current user may perform, potentially "delete"</p>
>> <p><b>role:</b> Member's role in group, if any: Organizer, Assistant Organizer, Event Organizer, etc.</p>
>
> <p><b>photo_link:</b> URL for a standard size of the photo</p>
> <p><b>updated:</b> Last updated time in milliseconds since the epoch</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Membership Approval
Approves one or more requests for group membership
```Javascript
meetup.membershipApproval(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>The urlname parameter may be any valid group urlname or domain name. If you need access to your group's welcome message, you can access it from the [/2/groups](http://www.meetup.com/meetup_api/docs/2/groups/#response) method, providing a value of `welcome_message` for the fields parameter. To get a list of pending members, as an organizer, you can request the status `pending` in the [/2/profiles](http://www.meetup.com/meetup_api/docs/2/profiles/#params) method.</i>
> <p><b>member:</b> Comma-delimited numeric pending member IDs. The maximum allowed is 200</p>
> <p><b>welcome_message:</b> Optional message to send to the members being approved. If not provided, the groups default welcome message will be sent. Max message size is 2000</p>
> <p><b>send_copy:</b> Optional Boolean value indicating whether or not the org should receive a copy of the message sent to the approved members</p>
> <p><b>*urlname:</b> Group URL Name</p>



<b>Response</b>

<i>A successful request will result in a simple JSON-encoded message with an HTTP 200 response.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Photo Albums
This method returns photo albums associated with Meetup groups. To create albums, see the corresponding write method.
```Javascript
meetup.getPhotoAlbums(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request.</i>
> <p><b>*photo_album_id:</b> Return albums with these IDs, separated by commas</p>
> <p><b>*group_id:</b> Return albums in groups with these ID, separated by commas</p>
> <p><b>*event_id:</b> Return photo albums for these event ids, separated by commas</p>

<b>Ordering</b>

> <p><b>time:</b> creation date and time</p>
> <p><b>title:</b> title of the album</p>
> <p><b>updated:</b> album updated field</p>


<b>Response</b>

> <p><b>photo_album_id:</b> Unique identifier of the album</p>
> <p><b>photo_count:</b> Number of photos in the album</p>
> <p><b>event_id:</b> Event ID if this is an event photo album</p>
> <p><b>group_id:</b> ID of the group that created the album</p>
> <p><b>ordering:</b> If a custom ordering is defined, a list of photo IDs</p>
> <p><b>created:</b> Created time in milliseconds since the epoch</p>
> <p><b>title:</b> Photo album title</p>
> <p><b>album_photo:</b> Selected photo from the album to display in listings</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> -</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail the photo</p>
>
> <p><b>updated:</b> Last updated time in milliseconds since the epoch</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Photo Comment
This method posts comments that appear below photos
```Javascript
meetup.postPhotoComment(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>All of the required parameters must be supplied with the request, which must be an HTTP POST. The currently authenticated user must be a member of the group hosting the photo</i>
> <p><b>*photo_id:</b> The photo related to this comment.</p>
> <p><b>*comment:</b> The comment text</p>



<b>Response</b>

<i>If successful, this method responds with a "201 Created" status and a JSON or XML body consisting of the posted comment in the same fields as the response items of the Photo Comments method.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Photo Comments
This method returns comments on meetup photos. To post messages, see the corresponding write method
```Javascript
meetup.getPhotoComments(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameters must be supplied by the request.</i>
> <p><b>member_id:</b> Return comments for the given member_ids, separated by commas. The member ids must match up with one of the provided photo ids</p>
> <p><b>*photo_id:</b> Return comments on these photos, separated by commas</p>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p>

<b>Ordering</b>

> <p><b>name:</b> the name of the member</p>
> <p><b>time:</b> Order by the time that each comment was posted</p>


<b>Response</b>

> <p><b>photo_comment_id:</b> Unique identifier for this comment </p>
> <p><b>photo_id:</b> Photo ID where the comment was posted</p>
> <p><b>created:</b>  The time and date that the comment was posted, in milliseconds since the epoch</p>
> <p><b>member_photo:</b> If the optional "fields" parameter contains "member_photo", the member photo associated with the comment</p>
>> <p><b>photo_id:</b> ID of the photo</p>
>> <p><b>photo_link:</b> URL for the standard sized photo</p>
>> <p><b>thumb_link:</b> URL for the thumbnail sized photo</p>
>> <p><b>hires_link:</b> URL for the original sized photo</p>
>
> <p><b>member:</b> Author of comment</p>
>> <p><b>member_id:</b> Member's ID</p>
>> <p><b>name:</b> Name of the member</p>
>> <p><b>member_country:</b> Optional field</p>
>> <p><b>member_state:</b> Optional field</p>
>> <p><b>member_city:</b> Optional field</p>
>
> <p><b>comment:</b> Text of the comment that was posted</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Members
API method for accessing members of Meetup Groups
```Javascript
meetup.getMembers(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request. If any of the groups you specify are private, you will not see its members listed in the result set unless you are a member of that group.</i>
> <p><b>*topic,groupnum:</b> Return members for the group with given topic and number</p>
> <p><b>*group_urlname:</b> Return members for the group with the given custom URL path</p>
> <p><b>*member_id:</b> Return the member with this ID</p>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p>
> <p><b>*group_id:</b> Return members in groups with these ID numbers, separated by commas</p>
> <p><b>*service:</b> Match users by the external services they've linked to their member account, specified as "servicename:identifier". For example, "service=twitter:@MeetupAPI" finds any member account that lists @MeetupAPI as its Twitter name (none, currently). You can query against several at a time by separating them with commas. Facebook identifiers should be provided as numeric values</p>

<b>Ordering</b>

> <p><b>name:</b> the name of the member (default order)</p>
> <p><b>visited:</b> member's most recent activity</p>
> <p><b>joined:</b> time member joined Meetup</p>


<b>Response</b>

> <p><b>birthday:</b> If the authorized is the current member, the member's birthday based on provided information</p>
>> <p><b>month:</b> Month of birth</p>
>> <p><b>year:</b> Year of birth</p>
>> <p><b>day:</b> Day of birth</p>
>
> <p><b>gender:</b> Optional fields parameter. Members can only see their own gender. May be one of other, none, female, male</p>
> <p><b>link:</b> URL to the member's profile page on meetup.com</p>
> <p><b>bio:</b> A description of the member</p>
> <p><b>privacy:</b> Optional fields parameter. Defines preferences for visibility of certain attributes only returned for the authenticated member</p>
>> <p><b>groups:</b> may be 'hidden' or 'visible'</p>
>> <p><b>bio:</b> may be 'hidden' or 'visible'</p>
>> <p><b>photos:</b> may be 'hidden' or 'visible'</p>
>> <p><b>topics:</b> may be 'hidden' or 'visible'</p>
>> <p><b>facebook:</b> may be 'hidden' or 'visible'. If absent, the member has not connected their Facebook account to Meetup</p>
>
> <p><b>photos:</b> List of all the member's photos returned as an array of the representation of the photo property</p>
> <p><b>messagable:</b> Returned when the "fields" parameter is set to "messaging_pref". Returns "true" if the authenticated member can message them, "false" otherwise.</p>
> <p><b>other_services:</b> Third-party services associated with the member account</p>
>> <p><b>[service-name]:</b> This element is flickr, tumblr, twitter, or linkedin,[object Object]</p>
>
> <p><b>id:</b> The member's id</p>
> <p><b>photo_url:</b> Link to the profile photo of the member</p>
> <p><b>lang:</b> The member's current language preference. Returned only when the member in the response matches the authenticated member</p>
> <p><b>hometown:</b> Hometown of member</p>
> <p><b>topics:</b> A sampling of 50 topics this member has subscribed to. Only appears if the queried user has not hidden them, or if the authenticated and queried user are the same</p>
>> <p><b>urlkey:</b> Unique keyword used to identify this topic</p>
>> <p><b>name:</b> Topic name</p>
>> <p><b>id:</b> Topic ID</p>
>
> <p><b>joined:</b> Date and time a member joined in milliseconds since the epoch</p>
> <p><b>photo:</b> The member's photo if available</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail of the photo</p>
>
> <p><b>reachable:</b> Optional fields parameter. If querying by group and the authorized member is an organizer the member's group, this will return false when the member's email address is known to bounce and true otherwise</p>
> <p><b>lat, lon:</b> Latitude and longitude coordinates of the members reported city</p>
> <p><b>membership_count:</b> Optional field indicating the number of active memberships this member has. If the member has a hidden group preference, this will return 0.</p>
> <p><b>facebook_connection:</b> Optional response field. Only returned for the members matching the authenticated member if the authenticated member has connected their Facebook account to their Meetup account</p>
>> <p><b>status:</b> The current status of the member's Facebook connection. Status may be one of: 'active', if you have an active Facebook connection or 'inactive', if your previous active connection was deactivated.</p>
>
> <p><b>name:</b> The member's name</p>
> <p><b>visited:</b> Date and time of member's last activity in milliseconds since the epoch</p>
> <p><b>self:</b> Optional field, details particular to the authorized user.</p>
>> <p><b>common:</b> What the authorized user and queried member have in common,[object Object]</p>
>> <p><b>blocks:</b> Boolean indicator of whether or not the authorized member has blocked this member. Only returned if fields is set to self_blocks</p>
>
> <p><b>country, city, state:</b> Country, City, (and for the US, State) the member has provided</p>
> <p><b>messaging_pref:</b> Returned when the "fields" parameter is set to "messaging_pref". This specifies the members preference for being contacted from members on the site. Possible values are "orgs_only", "groups_only", "all_members"</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Chunked HTTP Photo Stream

This method serves photo notifications using
[chunked encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding)
to maintian a persistent connection with a client. The connection will only be
terminiated for server maintenance or a connection error. It is suitable for
low-level HTTP clients rather than web browsers.
      
```Javascript
meetup.getStreamPhotos(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

> <p><b>since_mtime:</b> Return recent photos with an mtime greater then the supplied time, in millisends since the epoch</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>
This stream includes the same JSON notification objects as its long-polling
[counterpart](#polling). These are served one per HTTP chunk and terminated
by newlines.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## RSVPs
Query for Event RSVPs by event
```Javascript
meetup.getRSVPs(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request.</i>
> <p><b>fields:</b> Parameter for requesting optional response properties, set to other_services for a list of third party services</p>
> <p><b>rsvp:</b> Filters response on RSVP status. "yes" if member RSVP'd yes otherwise "no"</p>
> <p><b>*event_id:</b> Multiple alphanumeric ids may be separated with commas</p>

<b>Ordering</b>

> <p><b>name:</b> the name of the attendee</p>
> <p><b>event:</b> the id or time of the event</p>
> <p><b>social:</b> social connections of the authenticated member</p>


<b>Response</b>

<i>If the RSVP is for a host of a repeating event that hasn't been RSVP'd to by others, the id in the response will be -1 and the mtime will be that of the recurring event</i>
> <p><b>venue:</b> Venue, if selected and not hidden</p>
>> <p><b>zip:</b> ZIP code if, venue is in US or Canada</p>
>> <p><b>lat, lon:</b> Geographic coordinates of venue</p>
>> <p><b>phone:</b> Phone number of venue</p>
>> <p><b>address_1:</b> Line 1 of venue address</p>
>> <p><b>city, state, country:</b> City, Country and if in US state of venue</p>
>> <p><b>address_2:</b> Line 2 of venue address</p>
>> <p><b>address_3:</b> Line 3 of venue address</p>
>> <p><b>name:</b> Venue name</p>
>> <p><b>id:</b> Venue id</p>
>> <p><b>repinned:</b> true if the editor of the event altered the original venues pin location, false otherwise</p>
>
> <p><b>comments:</b> The message that the member provided when RSVP was made</p>
> <p><b>created:</b> Creation time of the RSVP, in milliseconds since the epoch.</p>
> <p><b>member_photo:</b> The RSVPing member's photo if available</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail of the photo</p>
>
> <p><b>answers:</b> List of answers to event survey questions asked when the member RSVP'd in the order asked, only available to organizers and assistant organizers. By default, this field returns a list of strings answers. You can request more structured answer info including the time the answer was updated, by setting fields=answer_info in the request</p>
>> <p><b>question:</b> The text of the question asked of the member</p>
>> <p><b>answer:</b> The members provided answer to the question</p>
>> <p><b>question_id:</b> The unique id of the question answered</p>
>> <p><b>updated:</b> The time the answer was last modified in milliseconds since the epoch</p>
>
> <p><b>rsvp_id:</b> The RSVP id</p>
> <p><b>mtime:</b> Last modified time of the RSVP, in milliseconds since the epoch.</p>
> <p><b>watching:</b> if the current member choose to watch and event for open spot notifications, their response will be waitlist and watching will be true</p>
> <p><b>pay_status:</b> The RSVPer's payment status if the event has an associated fee. Returned only for organizers when 'pay_status' is requested with the fields parameter. This may be one of 'none', 'paid', 'partially_paid', 'payment_pending', 'echeck_pending', 'refund_pending', 'partially_refunded', 'refunded'.</p>
> <p><b>response:</b> "yes", "no", "waitlist" or "yes_pending_payment" which is the response returned after RSVPing "yes" to an event that requires payment.</p>
> <p><b>guests:</b> Number of guests the RSVP'd member will be bringing</p>
> <p><b>host:</b> Optional field, `true` if RSVP is for an event host</p>
> <p><b>member:</b> Member who RSVP'd</p>
>> <p><b>member_id:</b> Member's ID</p>
>> <p><b>other_services:</b> Third-party services associated with the member account,[object Object]</p>
>> <p><b>member_state:</b> Optional field</p>
>> <p><b>member_city:</b> Optional field</p>
>> <p><b>name:</b> Name of the member</p>
>> <p><b>bio:</b> Optional field returned when appending "member_bio" to the "fields" parameter. Contains the member's group "introduction"</p>
>> <p><b>member_country:</b> Optional field</p>
>
> <p><b>event:</b> The event associated with the RSVP</p>
>> <p><b>name:</b> Name of the event</p>
>> <p><b>id:</b> String ID of the event</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
>
> <p><b>group:</b> Group hosting the event</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## RSVP Create/Update
Creates or updates an existing RSVP
```Javascript
meetup.postRSVP(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request.

The RSVP is recorded for the currently authenticated member account, unless a member_id is supplied, in which case the authenticated member must have permissions to edit the event or a host.

Member's RSVP'ing as themselves may supply answers to a Meetup event's survey questions by supplying answers as request parameters corresponding to question ids in the format `answer_{question_id}`. To discover available Meetup event survey questions, supply the [Events 2](http://www.meetup.com/meetup_api/docs/2/events/) method with the 'fields' parameter set to 'survey_questions'.

Repeated attempts to RSVP to the same event given the same member credentials will result in an update to previous RSVP. The state of the event may or may not allow for this update to occur depending on the organizer-defined constraints and pre-requisites for the event.

Note: waitlist responses may be coerced into yes responses when there is space available and yes responses may be coerced into waitlist response when space is not.

If the event requires payment you are required to send an "agree_to_refund" parameter set to the true or false. This represents the authorized members agreement to understanding the event's refund policy.
</i>
> <p><b>*rsvp:</b> The RSVP setting - value must be either "yes", "no" or "waitlist"</p>
> <p><b>member_id:</b>  Organizers and event hosts may RSVP on behalf of a member by specifying an ID here. As when editing RSVPs on the site, organizers may enter a "yes" for a member even if the event requires payment.</p>
> <p><b>comments:</b> A comment to post along with the RSVP</p>
> <p><b>*event_id:</b> The event that you are RSVP'ing to</p>
> <p><b>guests:</b> Number of guests also coming to the event.</p>
> <p><b>opt_to_pay:</b> For events with fees, the authorized member may opt to pay as part of the RSVP request. This may be set to true or false</p>
> <p><b>answer_{qid}:</b> Answers to event survey questions. Answers may not be longer than 250 characters. Organizers and hosts my not edit or create answers on behalf of members</p>
> <p><b>agree_to_refund:</b> For events with fees, the authorized member must agree to the event's refund policy. This must be set to either true or false</p>



<b>Response</b>

<i>If successful, this method returns a 201 Created response with a Location header containing the [RSVP Get](http://www.meetup.com/meetup_api/docs/2/rsvp/#get) method for this event. A 400 Bad request response will be returned if the currently authenticated member can not attend this Meetup.

In cases where a member successfully RSVP's yes to a ticketed event before the payment is processed, the response will be returned as an HTTP 202 Accepted status. A payment_redirect property will be appended to the response body containing the location of the next step you should take to submit the payment online for the event.

If a validation of Event and RSVP state occurs you may wish to inspect the response body for one of these the following error "codes".

'dues_required': You must pay the group's member dues on the full site before you can RSVP for this event

'event_past': This event has already passed

'invalid_event': Invalid event

'invalid_guest_num': Invalid number or guests

'invalid_response': Invalid RSVP response

'payment_required': Payment required to RSVP

'refund_agreement': Member must agree to refund policy

'rsvp_closed': Sorry. RSVPs are now closed so you can't add any more guests.

'rsvp_error': Error RSVPing to event

'rsvper_not_authorized': You need to be an organizer or an event host to RSVP this member

'too_few_spots': There are not enough spots for your rsvp

'too_many_guests': You have specified too many guests</i>
> <p><b>venue:</b> Venue, if selected and not hidden</p>
>> <p><b>zip:</b> ZIP code if, venue is in US or Canada</p>
>> <p><b>lat, lon:</b> Geographic coordinates of venue</p>
>> <p><b>phone:</b> Phone number of venue</p>
>> <p><b>address_1:</b> Line 1 of venue address</p>
>> <p><b>city, state, country:</b> City, Country and if in US state of venue</p>
>> <p><b>address_2:</b> Line 2 of venue address</p>
>> <p><b>address_3:</b> Line 3 of venue address</p>
>> <p><b>name:</b> Venue name</p>
>> <p><b>id:</b> Venue id</p>
>> <p><b>repinned:</b> true if the editor of the event altered the original venues pin location, false otherwise</p>
>
> <p><b>comments:</b> The message that the member provided when RSVP was made</p>
> <p><b>payment_redirect:</b> If the event RSVP'd to requires online payment and a yes response was accepted, this field will contain a payment URL you should redirect the authenticated member to in order to complete the online payment</p>
> <p><b>created:</b> Creation time of the RSVP, in milliseconds since the epoch.</p>
> <p><b>member_photo:</b> Rsvping Member's photo</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for a thumbnail of the photo</p>
>
> <p><b>answers:</b> List of answers to event survey questions asked when the member RSVP'd in the order asked, only available to organizers and assistant organizers. By default, this field returns a list of strings answers. You can request more structured answer info including the time the answer was updated, by setting fields=answer_info in the request</p>
>> <p><b>question:</b> The text of the question asked of the member</p>
>> <p><b>answer:</b> The members provided answer to the question</p>
>> <p><b>question_id:</b> The unique id of the question answered</p>
>> <p><b>updated:</b> The time the answer was last modified in milliseconds since the epoch</p>
>
> <p><b>rsvp_id:</b> The RSVP id</p>
> <p><b>mtime:</b> Last modified time of the RSVP, in milliseconds since the epoch.</p>
> <p><b>watching:</b> if the current member choose to watch and event for open spot notifications, their response will be waitlist and watching will be true</p>
> <p><b>pay_status:</b> The RSVPer's payment status if the event has an associated fee. Returned only for organizers when 'pay_status' is requested with the fields parameter. This may be one of 'none', 'paid', 'partially_paid', 'payment_pending', 'echeck_pending', 'refund_pending', 'partially_refunded', 'refunded'.</p>
> <p><b>response:</b> "yes", "no", "waitlist" or "yes_pending_payment" which is the response returned after RSVPing "yes" to an event that requires payment.</p>
> <p><b>tallies:</b> The current set of counts for RSVPs</p>
>> <p><b>no:</b> Number of no rsvps</p>
>> <p><b>maybe:</b> Number of maybe rsvps</p>
>> <p><b>yes:</b> Number of yes rsvps</p>
>
> <p><b>host:</b> Optional field, `true` if RSVP is for an event host</p>
> <p><b>member:</b> Member who RSVP'd</p>
>> <p><b>member_id:</b> Member's ID</p>
>> <p><b>other_services:</b> Third-party services associated with the member account,[object Object]</p>
>> <p><b>member_state:</b> Optional field</p>
>> <p><b>member_city:</b> Optional field</p>
>> <p><b>name:</b> Name of the member</p>
>> <p><b>bio:</b> Optional field returned when appending "member_bio" to the "fields" parameter. Contains the member's group "introduction"</p>
>> <p><b>member_country:</b> Optional field</p>
>
> <p><b>guests:</b> Number of guests the RSVP'd member will be bringing</p>
> <p><b>event:</b> The event associated with the RSVP</p>
>> <p><b>name:</b> Name of the event</p>
>> <p><b>id:</b> String ID of the event</p>
>> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
>> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
>
> <p><b>group:</b> Group hosting the event</p>
>> <p><b>join_mode:</b> "open", "approval", or "closed"</p>
>> <p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p>
>> <p><b>name:</b> Group name</p>
>> <p><b>group_lon:</b> Approximate group longitude</p>
>> <p><b>id:</b> Group id</p>
>> <p><b>urlname:</b> Group URL name</p>
>> <p><b>group_lat:</b> Approximate group latitude</p>
>> <p><b>who:</b> What the group calls its members</p>
>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## WebSocket Photo Stream

For browsers that support it, [WebSockets](http://dev.w3.org/html5/websockets/) is a more
efficient alternative to the long-polling stream. This is a **push only** endpoint and will discard
any messages received from the client after the socket is open.

Because browser support for WebSockets is limited, we recommend that you consume this stream
through the [must.js](https://github.com/meetup/must.js#readme) client, which can fallback to long-polling.
    
```Javascript
meetup.getStreamPhotos(parameters)
	.on('data', function(resp) {
		console.log(resp);
	});
	.on('close', function() {
		console.log('done!');
	});
```
<b>Request Parameters</b>

<i>The full url for this method is **`ws://stream.meetup.com/2/photos`**</i>
> <p><b>since_mtime:</b> Return recent photos with an mtime greater then the supplied time, in millisends since the epoch</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>This stream includes the same JSON notification objects as its long-polling
[counterpart](#polling), one per WebSocket frame.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Topic Categories
Returns a list of Meetup topic categories
```Javascript
meetup.getTopicCategories(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>No parameters required parameters</i>
> <p><b>fields:</b> Parameter for requesting optional response properties</p>
> <p><b>lat,lon,radius:</b> Use a given lat/lon/radius (miles) to search best_topics for instead of using the member's lat/lon.  When present, all three are required.</p>

<b>Ordering</b>

> <p><b>shortname:</b> (default order) ascending</p>


<b>Response</b>

> <p><b>best_topics:</b> Optional fields parameter representing the best topic matches for the category</p>
>> <p><b>urlkey:</b> The unique keyword used to identify this topic</p>
>> <p><b>name:</b> The name of the topic</p>
>> <p><b>id:</b> Topic ID</p>
>
> <p><b>icon:</b> An icon representing the category</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for the thumbnail sized photo</p>
>
> <p><b>name:</b> Display name of the category</p>
> <p><b>photo:</b> A photo representing the category</p>
>> <p><b>highres_link:</b> URL for the photo at its maximum size</p>
>> <p><b>photo_id:</b> Photo ID</p>
>> <p><b>photo_link:</b> URL for a standard size of the photo</p>
>> <p><b>thumb_link:</b> URL for the thumbnail sized photo</p>
>
> <p><b>topic:</b> A topic linked to the category</p>
>> <p><b>urlkey:</b> The unique keyword used to identify this topic</p>
>> <p><b>name:</b> The name of the topic</p>
>> <p><b>id:</b> Topic ID</p>
>
> <p><b>category_ids:</b> list of category ids associated with this topic category</p>
> <p><b>shortname:</b> String identifier of the category</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Long-Polling RSVP Stream

This [long-polling](http://en.wikipedia.org/wiki/Comet_%28programming%29#Script_tag_long_polling) 
stream can be easily consumed using JavaScript in any modern browser. RSVP
notifications are received when they happen, or as soon as your script finishes handling its
last notification.
```Javascript
meetup.getRSVPs(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>These parameters are set automatically by Meetup's [must.js](https://github.com/meetup/must.js#readme) client.</i>
> <p><b>*callback:</b> Name of a function to be called with an array of RSVP notification objects. If this 
parameter is not supplied, the chunked stream is joined instead.</p>
> <p><b>since_mtime:</b> Should be supplied for all but the first polling request, so that any missed notifications are can be sent in an immediate response</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>
> <p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>RSVP upload notification objects include these properties. This method's response is 
an array of zero or more of these, while Meetup's JS client calls your callback function
with exactly one object.</i>
> <p><b>venue:</b> Venue, if public</p>
>> <p><b>venue_name:</b> -</p>
>> <p><b>lon:</b> Longitude of the venue</p>
>> <p><b>lat:</b> Latitude of the venue</p>
>> <p><b>venue_id:</b> Unique numeric identifier</p>
>
> <p><b>response:</b> "yes" or "no"</p>
> <p><b>guests:</b> Number of guests the member is bringing</p>
> <p><b>member:</b> Member who RSVP'd</p>
>> <p><b>member_id:</b> Unique numeric id</p>
>> <p><b>other_services:</b> e.g. {"twitter": {"identifier": "MeetupAPI"}}</p>
>> <p><b>photo:</b> Thumbnail URL for member photo if one exists</p>
>> <p><b>member_name:</b> Full name given</p>
>
> <p><b>rsvp_id:</b> Unique numeric identifier</p>
> <p><b>event:</b> Event for the RSVP</p>
>> <p><b>event_name:</b> Name of the event</p>
>> <p><b>event_id:</b> Unique alphanumeric identifier</p>
>> <p><b>time:</b> Event time if set in milliseconds since the epoch</p>
>> <p><b>event_url:</b> URL to the full event page</p>
>
> <p><b>mtime:</b> Last modified time of this RSVP, in milliseconds since the epoch</p>
> <p><b>group:</b> Group hosting the event</p>
>> <p><b>group_topics:</b> Topics associated with this group,[object Object]</p>
>> <p><b>group_city:</b> Group's home city</p>
>> <p><b>group_country:</b> two-letter code of group's home country</p>
>> <p><b>group_id:</b> Numeric identifier of the group</p>
>> <p><b>group_name:</b> -</p>
>> <p><b>group_lon:</b> Longitude of group's approximate location</p>
>> <p><b>group_urlname:</b> Unique portion of group's URL, no slashes</p>
>> <p><b>group_state:</b> two-letter code of group's home state, if in US or CA</p>
>> <p><b>group_lat:</b> Latitude of group's approximate location</p>
>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Chunked HTTP Event Comments Stream

Live HTTP stream of Event Comments  within public meetup groups. This method uses [chunked
transfer encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding)
to maintain a persistent connection with the client. This connection will only be
terminated for server maintenance or a connection error.
    
```Javascript
meetup.getEventComments(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>This method does not require authentication, or any parameters. Applications should
                           only need a single connection to the stream, and at most 10 connections are allowed
                           per client IP address.</i>
> <p><b>since_mtime:</b> Return recent Event Comments with an mtime greater than the supplied time, in milliseconds since the epoch</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>
> <p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>
This stream includes the same JSON notification objects as its long-polling
[counterpart](#polling). These are served one per HTTP chunk and terminated
by newlines.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## WebSockets Event Comments Stream

For browsers that support it, [WebSockets](http://dev.w3.org/html5/websockets/) is a more
efficient alternative to the long-polling stream. This is a **push only** endpoint and will discard
any messages received from the client after the socket is open.

Because browser support for WebSockets is limited, we recommend that you consume this stream
through the [must.js](https://github.com/meetup/must.js#readme) client, which can fallback to long-polling.
    
```Javascript
meetup.getStreamEventComments(parameters)
	.on('data', function(resp) {
		console.log(resp);
	});
	.on('close', function() {
		console.log('done!');
	});
```
<b>Request Parameters</b>

<i>The full URL for this method is **`ws://stream.meetup.com/2/event_comments`**</i>
> <p><b>since_mtime:</b> Return recent Event Comments with an mtime greater than the supplied time, in milliseconds since the epoch</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>
> <p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>This stream includes the same JSON notification objects as its long-polling
[counterpart](#polling), one per WebSocket frame.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Long-Polling Event Comments Stream

This [long-polling](http://en.wikipedia.org/wiki/Comet_%28programming%29#Script_tag_long_polling)
stream can be easily consumed using JavaScript in any modern browser. Event Comment
notifications are received when they happen, or as soon as your script finishes handling its
last notification.
```Javascript
meetup.getEventComments(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>These parameters are set automatically by Meetup's [must.js](https://github.com/meetup/must.js#readme) client.</i>
> <p><b>*callback:</b> Name of a function to be called with an array of Event Comment notification objects. If this
parameter is not supplied, the chunked stream is joined instead.</p>
> <p><b>since_mtime:</b> Should be supplied for all but the first polling request, so that any missed notifications are can be sent in an immediate response</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>
> <p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>Event Comment notification objects include these properties. This method's response is
an array of zero or more of these, while Meetup's JS client calls your callback function
with exactly one object.</i>
> <p><b>member:</b> Member who posted the comment</p>
>> <p><b>member_id:</b> Unique numeric id</p>
>> <p><b>photo:</b> If available, the photo of the member posting the comment</p>
>> <p><b>member_name:</b> Full name given</p>
>
> <p><b>comment:</b> The comment text</p>
> <p><b>id:</b> Unique numeric identifier</p>
> <p><b>event:</b> Event comment was posted in</p>
>> <p><b>event_name:</b> Name of the event</p>
>> <p><b>event_id:</b> Unique numeric id</p>
>
> <p><b>mtime:</b> Last modified time of this event comment, in milliseconds since the epoch</p>
> <p><b>status:</b> Set to 'active' or 'deleted'. Comments are republished to the stream when members delete them, so that apps may update their local comment display.</p>
> <p><b>group:</b> Group hosting the event</p>
>> <p><b>group_city:</b> Group's home city</p>
>> <p><b>group_country:</b> two-letter code of group's home country</p>
>> <p><b>group_id:</b> Numeric identifier of the group</p>
>> <p><b>group_name:</b> -</p>
>> <p><b>group_lon:</b> Longitude of group's approximate location</p>
>> <p><b>group_urlname:</b> Unique portion of group's URL, no slashes</p>
>> <p><b>group_state:</b> two-letter code of group's home state, if in US or CA</p>
>> <p><b>group_lat:</b> Latitude of group's approximate location</p>
>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Chunked HTTP Open Venues Stream

Live HTTP stream of the creation and modification of public Meetup venues using
[chunked encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding)
to maintian a persistent connection with a client. The connection will only be
terminiated for server maintenance or a connection error. It is suitable for
low-level HTTP clients rather than web browsers.
      
```Javascript
meetup.getOpenVenues(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>This method does not require authentication, or any parameters. Applications should
                           only need a single connection to the stream, and at most 10 connections are allowed
                           per client IP address. This method can also be used to download all of Meetup's public venues by passing in the URL request parameter 'trickle'</i>
> <p><b>since_mtime:</b> Return recent open venues with an mtime greater then the supplied time, in milliseconds since the epoch</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>
> <p><b>trickle:</b> When supplied with a request, the Meetup API will push your client the entire Meetup database of public venues in batches of 512</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>Responses will be in the format of JSON notification objects, served one per HTTP chuck terminated by newlines</i>
> <p><b>zip:</b> If available, the venue's zipcode</p>
> <p><b>country:</b> If available, the name of the venue's country code</p>
> <p><b>city:</b> If available, the name of the venue's city</p>
> <p><b>address_1:</b> If available, the first address line of the venue</p>
> <p><b>address_2:</b> If available, the second address line of the venue</p>
> <p><b>address_3:</b> If available, the third address line of the venue</p>
> <p><b>lon:</b> If available, the venue's longitude</p>
> <p><b>phone:</b> If available, the venue's phone number</p>
> <p><b>name:</b> If available, the venue's name</p>
> <p><b>state:</b> If available and the venue's country is within the US or Canada, the venue's state</p>
> <p><b>id:</b> ID of the venue</p>
> <p><b>lat:</b> If available, the venue's latitude</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Topics
API method for accessing meetup topics
```Javascript
meetup.getTopics(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request.</i>
> <p><b>member_id:</b> Return topics a target member is subscribed to</p>
> <p><b>name:</b> Return topics that match the specified name (e.g. 'Digital Photography', 'Classical Music')</p>
> <p><b>topic:</b> Return members that RSVP'd to events with these ID numbers [separated by commas]</p>
> <p><b>search:</b> Return topics related to a list of search terms [separate search keywords with +'s]</p>

<b>Ordering</b>

> <p><b>name:</b> the topic name</p>
> <p><b>topic:</b> the topic key</p>
> <p><b>alertees:</b> total alertees in the topic</p>
> <p><b>members:</b> total members in the topic</p>


<b>Response</b>

> <p><b>urlkey:</b> The unique keyword used to identify this topic</p>
> <p><b>members:</b> The number of members who belong to groups under this topic</p>
> <p><b>link:</b> A URL of the topic's page on meetup.com updated The last date and time that this topic's information changed</p>
> <p><b>name:</b> The name of the topic</p>
> <p><b>description:</b> A description of the topic</p>
> <p><b>id:</b> The ID of the topic</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## WebSockets RSVP Stream

For browsers that support it, [WebSockets](http://dev.w3.org/html5/websockets/) is a more
efficient alternative to the long-polling stream. This is a **push only** endpoint and will discard
any messages received from the client after the socket is open.

Because browser support for WebSockets is limited, we recommend that you consume this stream
through the [must.js](https://github.com/meetup/must.js#readme) client, which can fallback to long-polling.
    
```Javascript
meetup.getStreamRSVPs(parameters)
	.on('data', function(resp) {
		console.log(resp);
	});
	.on('close', function() {
		console.log('done!');
	});
```
<b>Request Parameters</b>

<i>The full URL for this method is **`ws://stream.meetup.com/2/rsvps`**</i>
> <p><b>since_mtime:</b> Return recent RSVPs with an mtime greater than the supplied time, in milliseconds since the epoch</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>
> <p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>This stream includes the same JSON notification objects as its long-polling
[counterpart](#polling), one per WebSocket frame.</i>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Recommend Group Topics
Recommends suggestions for group topics based on a text search or other topics
```Javascript
meetup.getRecommendedGroupTopics(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

> <p><b>page:</b> Target number of recommendations to return. defaults to 36</p>
> <p><b>text:</b> Free form text search</p>
> <p><b>lang:</b> Defines a language preference for ordering results. Valid values are frptitdeesen_us. You may also substitute this with the Accept-Language header</p>
> <p><b>other_topics:</b> A comma-delimited list of topic ids to inform recommendations</p>
> <p><b>exclude_topics:</b> A comma-delimited list of topic ids to exclude from the recommendations</p>



<b>Response</b>

<i>Returns list of topic object</i>
> <p><b>urlkey:</b> The unique keyword used to identify this topic</p>
> <p><b>group_count:</b> The number of groups using this topic</p>
> <p><b>name:</b> Display name of the topic</p>
> <p><b>id:</b> Numeric topic id</p>
> <p><b>member_count:</b> The number of members interested in this topic</p>
> <p><b>lang:</b> Language topic originates from</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Long-Polling Photo Stream

This [long-polling](http://en.wikipedia.org/wiki/Comet_%28programming%29#Script_tag_long_polling) 
stream can be easily consumed using JavaScript in any modern browser. Photo upload
notifications are received when they happen, or as soon as your script finishes handling its
last notification.
      
```Javascript
meetup.getStreamPhotos(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>These parameters are set automatically by Meetup's [must.js](https://github.com/meetup/must.js#readme) client.</i>
> <p><b>*callback:</b> Name of a function to be called with an array of photo notification objects. If this 
parameter is not supplied, the chunked stream is joined instead.</p>
> <p><b>since_mtime:</b> Should be supplied for all but the first polling request, so that any missed notifications are can be sent in an immediate response</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>
> <p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>Photo upload notification objects include these properties. This method's response is 
an array of zero or more of these, while Meetup's JS client calls your callback function
with exactly one object.</i>
> <p><b>photo_album:</b> Photo album this photo belongs to</p>
>> <p><b>photo_album_id:</b> ID for the photo album</p>
>> <p><b>event:</b> Event, when available, associated with the photo album,[object Object]</p>
>> <p><b>group:</b> Group associated with photo album,[object Object]</p>
>
> <p><b>highres_link:</b> URL for the original sized photo</p>
> <p><b>photo_id:</b> ID of the photo</p>
> <p><b>member:</b> Member that uploaded the photo</p>
>> <p><b>member_id:</b> ID of the member</p>
>> <p><b>name:</b> Name of the member</p>
>
> <p><b>caption:</b> Photo caption if available</p>
> <p><b>ctime:</b> Created time in millisseconds since the epoch</p>
> <p><b>photo_link:</b> URL for the standard sized photo</p>
> <p><b>mtime:</b> Last updated time in milliseconds since the epoch</p>
> <p><b>thumb_link:</b> URL for the thumbail sized photo</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## OpenEvents Stream

Live HTTP stream of events within public Meetup groups. This method uses [chunked
transfer encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding)
to maintain a persistent connection with the client. This connection will only be
terminated for server maintenance or a connection error.
      
```Javascript
meetup.getStreamOpenEvents(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>This method does not require authentication, or any parameters. Applications should
                           only need a single connection to the stream, and at most 10 connections are allowed
                           per client IP address.</i>
> <p><b>since_mtime:</b> Return events with an mtime greater than the supplied time, in milliseconds since the epoch</p>
> <p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p>


<b>Errors</b>

> <p><b>connection_limit:</b> the client IP has exceeded its maximum number of connections</p>

<b>Response</b>

<i>
 A response message is one HTTP chunk, the body of which is a single json object,
                           described below, terminated by a newline.

Clients of this method can expect to be pushed events when

  * an event is created
  * a drafted event is published
  * the title, description, time, or venue of the event changes
  * the state of the event changes to or from `canceled`, `deleted`, `upcoming`, etc.

Note that in cases where an event is scheduled to recur over time, changes to that event and future events
will broadcast those changes for any repeated occurrences of those events in the next 20 days.

For example, if a user creates a recurring event, the first instance as well as the next `n` instances of that event
that fall within the next 20 days will be pushed to clients.

If a user chooses to update the title of all upcoming instances of an event, the next `n` instances of that event
that fall within the next 20 days will be pushed to clients.
      </i>
> <p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p>
> <p><b>rsvp_limit:</b> The number of "yes" rsvps an event can have before members will be added to the waiting list</p>
> <p><b>venue:</b> Venue, if selected and not hidden</p>
>> <p><b>zip:</b> if US or Canada</p>
>> <p><b>lat, lon:</b> coordinates of venue</p>
>> <p><b>city, status, country:</b> City, Country and if in US, State of the venue</p>
>> <p><b>phone:</b> phone number of venue</p>
>> <p><b>address_1:</b> line 1 of venue address</p>
>> <p><b>address_2:</b> line 2 of venue address</p>
>> <p><b>name:</b> venue name</p>
>> <p><b>address_3:</b> line 3 of venue address</p>
>> <p><b>id:</b> venue id</p>
>
> <p><b>venue_visibility:</b> Set to "members" or "public". The "venue" element will not be present if the visibility is "members".</p>
> <p><b>fee:</b> fee info returned when payment is required</p>
>> <p><b>description:</b> fee description</p>
>> <p><b>amount:</b> amount of the fee</p>
>> <p><b>currency:</b> currency accepted for fee</p>
>
> <p><b>description:</b> HTML Description of the event</p>
> <p><b>mtime:</b> Last modified time of this event, in milliseconds since the epoch</p>
> <p><b>event_url:</b> URL of the event's page on meetup.com</p>
> <p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p>
> <p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p>
> <p><b>payment_required:</b>  "1" if required "0" otherwise</p>
> <p><b>name:</b> The name of the event</p>
> <p><b>photo_url:</b> URL of the event photo, if any</p>
> <p><b>id:</b> The event id, May be numeric or alphanumeric, always served as a string</p>
> <p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p>
> <p><b>status:</b>  "upcoming", "proposed", "suggested", "canceled" or "deleted" </p>
> <p><b>group:</b> Group that is hosting</p>
>> <p><b>join_mode:</b>  "open", "approval", or "closed" </p>
>> <p><b>name:</b> group name</p>
>> <p><b>id:</b> group id</p>
>> <p><b>group_lon:</b> group longitude, approximate</p>
>> <p><b>urlname:</b> group url name</p>
>> <p><b>category:</b> Group category,[object Object]</p>
>> <p><b>group_photo:</b> Group photo if one is set,[object Object]</p>
>> <p><b>group_lat:</b> group latitude, approximate</p>
>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Recommended Venues
Returns venues Meetup finds relevant to you based on location and category. This method does not yet support sorting or pagination.
```Javascript
meetup.getRecommendedVenues(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>All parameters are optional. If you do not supply a location your request will be based on your IP's geographic location. If the server is unable to produce recommendations in a suitable amount of time, a 503 error will be returned.</i>
> <p><b>zip:</b> Zip code you are searching for recommendations in</p>
> <p><b>country:</b> A valid two character country code, defaults to US</p>
> <p><b>used_between:</b> Return venues that have been used within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as "1m" for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above).</p>
> <p><b>min_groups:</b> The minimum number of groups that have hosted events at this venue</p>
> <p><b>group_id:</b> Comma-delimited list of up to 200 group ids to help inform recommendations</p>
> <p><b>location:</b> Raw text location query</p>
> <p><b>lon:</b> Approximate longitude</p>
> <p><b>radius:</b> Radius in miles</p>
> <p><b>category:</b> Comma-delimited list of up to 200 category ids to help inform recommendations</p>
> <p><b>group_urlname:</b> Comma-delimited list of up to 200 group urlnames to help inform recommendations</p>
> <p><b>lat:</b> Approximate latitude</p>



<b>Response</b>

> <p><b>zip:</b> If available, the venue's zipcode</p>
> <p><b>country:</b> If available, the name of the venue's country code</p>
> <p><b>visibility:</b> 'private' if this venue is a private home, otherwise 'public'</p>
> <p><b>city:</b> If available, the name of the venue's city</p>
> <p><b>address_1:</b> If available, the first address line of the venue</p>
> <p><b>address_2:</b> If available, the second address line of the venue</p>
> <p><b>address_3:</b> If available, the third address line of the venue</p>
> <p><b>lon:</b> If available, the venue's longitude</p>
> <p><b>phone:</b> If available, the venue's photo number</p>
> <p><b>name:</b> If available, the venue's name</p>
> <p><b>state:</b> If available and the venue's country id within the US or Canada, the venue's state</p>
> <p><b>id:</b> ID, of the venue</p>
> <p><b>lat:</b> If available, the venue's latitude</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## OpenVenues
Searches for public venues within a given geo space. To search for specific venues that your group has used, use the [Venues](http://www.meetup.com/meetup_api/docs/2/venues) method
```Javascript
meetup.getOpenVenues(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request. If you are not able to provide a relative location you may supply a group_urlname which this method will use to infer location from. You can perform prefix searching by appending a * character to your query</i>
> <p><b>*lat:</b> A valid latitude, limits the returned venues to those within radius miles</p>
> <p><b>*state:</b> For the US, a valid 2 character state code</p>
> <p><b>*text:</b> Venues that contain the given term or terms somewhere in their content. Separate terms with " AND " for venues that have combined terms. Append a trailing * to treat this as a prefix search</p>
> <p><b>*zip:</b> A valid US zip code, limits the returned venues to those within radius miles</p>
> <p><b>*country:</b> A valid country code.</p>
> <p><b>*lon:</b> A valid longitude, limits the returned venues to those within radius miles</p>
> <p><b>*group_urlname:</b> Returns venues with location relative to the group associated with this urlname</p>
> <p><b>*city:</b> A valid city</p>
> <p><b>radius:</b> Radius, in miles for geographic requests, default 25.0 -- maximum 100.0</p>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p>

<b>Ordering</b>

> <p><b>rating:</b> average member rating</p>
> <p><b>distance:</b> (default order) ordering is approximate and will not exactly match the values in the "distance" field.</p>
> <p><b>rating_count:</b> number of member ratings.</p>


<b>Response</b>

> <p><b>zip:</b> if US or Canada</p>
> <p><b>distance:</b> Distance in miles from the search location, if one was specified</p>
> <p><b>address_1:</b> line 1 of venue address</p>
> <p><b>address_2:</b> line 2 of venue address</p>
> <p><b>address_3:</b> line 3 of venue address</p>
> <p><b>rating:</b> The average member rating</p>
> <p><b>venue_url:</b> URL of the venues's page on meetup.com</p>
> <p><b>rating_count:</b> The number of member ratings</p>
> <p><b>taglist:</b> Optional array of associated tagnames provided when a value of "taglist" is supplied with the "fields" request parameter</p>
> <p><b>lat, lon:</b> coordinates of venue</p>
> <p><b>phone:</b> phone number of venue</p>
> <p><b>city, state, country:</b> City, County and if in US state of venue</p>
> <p><b>name:</b> Name of the venue</p>
> <p><b>id:</b> ID of the venue</p>
> <p><b>fax:</b> fax number of venue</p>
> <p><b>email:</b> email address of venue</p>

_This documentation was **created automatically** from [http://api.meetup.com/docs](http://api.meetup.com/docs)_

## Venues
Search for Meetup venues by one of your groups, events, or venue identifiers. For a full text search on public venues use [OpenVenues](http://www.meetup.com/meetup_api/docs/2/open_venues).
```Javascript
meetup.getVenues(parameters, function(err, resp) {
	console.log(err, resp);
});
```
<b>Request Parameters</b>

<i>At least one of the required parameter(s) must be supplied with the request. You can use either group_urlname or group_id to filter by groups but not both.</i>
> <p><b>*venue_id:</b> multiple ids may be separated with commas</p>
> <p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p>
> <p><b>*group_id:</b> multiple ids may be separated with commas</p>
> <p><b>*group_urlname:</b> path to group from meetup.com, no slashes</p>
> <p><b>*event_id:</b> multiple ids may be separated with commas</p>

<b>Ordering</b>

> <p><b>rating:</b> average member rating</p>
> <p><b>distance:</b> (default order) ordering is approximate and will not exactly match the values in the "distance" field.</p>
> <p><b>rating_count:</b> number of member ratings.</p>


<b>Response</b>

> <p><b>zip:</b> if US or Canada</p>
> <p><b>distance:</b> Distance in miles from the search location, if one was specified</p>
> <p><b>address_1:</b> line 1 of venue address</p>
> <p><b>address_2:</b> line 2 of venue address</p>
> <p><b>address_3:</b> line 3 of venue address</p>
> <p><b>rating:</b> The average member rating</p>
> <p><b>venue_url:</b> URL of the venues's page on meetup.com</p>
> <p><b>rating_count:</b> The number of member ratings</p>
> <p><b>taglist:</b> Optional array of associated tagnames provided when a value of "taglist" is supplied with the "fields" request parameter</p>
> <p><b>lat, lon:</b> coordinates of venue</p>
> <p><b>phone:</b> phone number of venue</p>
> <p><b>city, state, country:</b> City, County and if in US state of venue</p>
> <p><b>name:</b> Name of the venue</p>
> <p><b>id:</b> ID of the venue</p>
> <p><b>fax:</b> fax number of venue</p>
> <p><b>email:</b> email address of venue</p>

