## RSVP Get
Retrieve a single RSVP
```Javascript
meetup.getRSVP(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed.)</i></p>
> <pre><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p><p><b>comments:</b> The message that the member provided when RSVP was made</p><p><b>created:</b> Creation time of the RSVP, in milliseconds since the epoch.</p><p><b>member_photo:</b> The RSVPing member&#39;s photo if available,[object Object]</p><p><b>answers:</b> List of answers to event survey questions asked when the member RSVP&#39;d in the order asked, only available to organizers and assistant organizers. By default, this field returns a list of strings answers. You can request more structured answer info including the time the answer was updated, by setting fields=answer_info in the request,[object Object]</p><p><b>rsvp_id:</b> The RSVP id</p><p><b>mtime:</b> Last modified time of the RSVP, in milliseconds since the epoch.</p><p><b>watching:</b> if the current member choose to watch and event for open spot notifications, their response will be waitlist and watching will be true</p><p><b>pay_status:</b> The RSVPer&#39;s payment status if the event has an associated fee. Returned only for organizers when &#39;pay_status&#39; is requested with the fields parameter. This may be one of &#39;none&#39;, &#39;paid&#39;, &#39;partially_paid&#39;, &#39;payment_pending&#39;, &#39;echeck_pending&#39;, &#39;refund_pending&#39;, &#39;partially_refunded&#39;, &#39;refunded&#39;.</p><p><b>response:</b> &#34;yes&#34;, &#34;no&#34;, &#34;waitlist&#34; or &#34;yes_pending_payment&#34; which is the response returned after RSVPing &#34;yes&#34; to an event that requires payment.</p><p><b>guests:</b> Number of guests the RSVP&#39;d member will be bringing</p><p><b>host:</b> Optional field, `true` if RSVP is for an event host</p><p><b>member:</b> Member who RSVP&#39;d,[object Object]</p><p><b>event:</b> The event associated with the RSVP,[object Object]</p><p><b>group:</b> Group hosting the event,[object Object]</p></pre>

&nbsp;
## Categories
Returns a list of Meetup group categories
```Javascript
meetup.getCategories(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(No parameters required parameters)</i></p>
> <pre><p><b>fields:</b> Parameter for requesting optional response properties</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>member:</b> order by recommendations for authorized member (deprecated)</p><p><b>shortname:</b> (default order) ascending</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>name:</b> Display name of the category</p><p><b>id:</b> Numeric identifier of the category</p><p><b>shortname:</b> String identifier of the category</p></pre>

&nbsp;
## Discussion Posts
Listing Group discussion posts
```Javascript
meetup.getDiscussion(callback);
```
<b>Request Parameters</b>
<p><i>(The :urlname path element may be any valid group urlname or domain name. The :bid path element maybe any valid board ID for this group. The :did may be any valid discussion ID for this board)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
<b>Response</b>
> <pre><p><b>subject:</b> subject of the post</p><p><b>created:</b> Time post was created in milliseconds since the epoch</p><p><b>member:</b> The member that started this discussion,[object Object]</p><p><b>id:</b> Numeric post ID</p><p><b>discussion:</b> The discussion this was posted in,[object Object]</p><p><b>body:</b> content of the post</p><p><b>updated:</b> Time post was updated in milliseconds since the epoch</p><p><b>in_reply_to:</b> ID of the post this was in reply to</p></pre>

&nbsp;
## Discussions
Listings of Group discussions
```Javascript
meetup.getDiscussions(callback);
```
<b>Request Parameters</b>
<p><i>(The :urlname path element may be any valid group urlname or domain name. The :bid path element may be any valid board ID for this group.)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
<b>Order</b>
> <pre><p><b>thread_reply_count:</b> by the threads reply count</p><p><b>member_name:</b> by posting member&#39;s name</p><p><b>last_post_date:</b> (default) by post date</p><p><b>thread_view_count:</b> by the number of views a thread has</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>subject:</b> The subject of the first post in this discussion</p><p><b>created:</b> Time board was created in milliseconds since the epoch</p><p><b>last_post:</b> The last post made in this discussion,[object Object]</p><p><b>id:</b> Numeric discussion ID</p><p><b>body:</b> The contents of the first post in this discussion</p><p><b>reply_count:</b> Number of replies this discussion has</p><p><b>started_by:</b> The member that started this discussion,[object Object]</p><p><b>updated:</b> Time board was updated in milliseconds since the epoch</p><p><b>board:</b> The board this discussion belongs to,[object Object]</p></pre>

&nbsp;
## Discussion Boards
Listings of Group discussion boards
```Javascript
meetup.getBoards(callback);
```
<b>Request Parameters</b>
<p><i>(The :urlname path element may be any valid group urlname or domain name)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
<b>Response</b>
> <pre><p><b>created:</b> Time board was created in milliseconds since the epoch</p><p><b>name:</b> Discussion board name</p><p><b>post_count:</b> Number of posts in discussions on this board</p><p><b>id:</b> Numeric ID of discussion board</p><p><b>updated:</b> Time board was updated in milliseconds since the epoch</p><p><b>discussion_count:</b> Number of discussions on this board</p><p><b>latest_reply:</b> The latest reply on this board,[object Object]</p><p><b>group:</b> The group associated with this board,[object Object]</p></pre>

&nbsp;






<b>Response</b>
> <pre><p><b>status:</b> The block status for the target member. This may be one of &#39;blocked&#39; or &#39;none&#39;</p></pre>

&nbsp;
## ActivityFeed
API method for retrieving the activity feed for a member&#39;s groups
```Javascript
meetup.getActivity(parameters, callback);
```
<b>Request Parameters</b>
> <pre><p><b>member_id:</b> Returns activity from this member&#39;s groups. Must be authenticated as this member</p><p><b>page_start:</b> Starting timestamp for item to return.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>member_id:</b> ID of member who performed the action.</p><p><b>group_name:</b> Name of the group where the action took place.</p><p><b>group_id:</b> Unique ID of the group where the action took place.</p><p><b>item_type:</b> Type of activity that occurred. One of: new_member, photo_upload, new_discussion, new_reply, new_rsvp, edit_rsvp, photo_tag, photo_comment, new_checkin</p><p><b>link:</b> URL to the content represented in the action.</p><p><b>published:</b> Date and time of when the action occurred.</p><p><b>id:</b> Unique identifier for the feed item.</p><p><b>photo_url:</b> Link to the profile photo of the member represented (except in the case of photo actions, where the photo URL is used instead).</p><p><b>title:</b> A short description of the action that occurred.</p><p><b>member_name:</b> Member who performed the action.</p></pre>

&nbsp;

<b>Response</b>
> <pre><p><b>descr:</b> A description of the photo</p><p><b>created:</b> The time and date that the photo was created</p><p><b>link:</b> URL where the photo can be viewed</p><p><b>albumtitle:</b> The name of the photo album that the photo belongs to</p><p><b>album_id:</b> Unique identifier of the photo album</p><p><b>captions:</b> An array containing the captions of the photos in the album</p><p><b>member_url:</b> URL of the public profile of the member who posted the photo</p></pre>

&nbsp;
## Cities
Returns Meetup cities. This method supports search by latitude/longitude/radius, by country/state, by query term/zip, or a combination of all of these. Location-only searches by lat and lon return all cities within a radius of the provided coordinates. Searches with a query return up to 10 cities matching the term, and can be sorted by size or distance to a given coordinate. &#39;smart&#39; ordering can be used to return the match(es) with the highest member_count, unless a smaller size match exists nearby the given coordinates. Query searches are supported for country but not country and state
```Javascript
meetup.getCities(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(This method requires no authentication but is subject to [request limiting](/meetup_api/docs/#limits) based on client IP . This search is location based. A lat and lon must be supplied together or a query or the search will be based on your geo-located ip)</i></p>
> <pre><p><b>country:</b> A valid country code</p><p><b>query:</b> Search term and/or zip to look for (if this is specified, max result size limited to 10)</p><p><b>lon:</b> Longitude to search</p><p><b>state:</b> A valid state code for the given country, if the country has states</p><p><b>radius:</b> When searching by lat/lon only, specify a radius to search (default 50 miles)</p><p><b>lat:</b> Latitude to search</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>distance:</b> When lat/lon/query provided, sort matches by distance to coordinates</p><p><b>size:</b> (default order) number of members in the city: descending</p><p><b>smart:</b> Sort by size, but if a match is close to given lat/lon, float to top. Only works when query provided</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>zip:</b> The zip code of the city. For cities in countries without ZIP codes, a placeholder will be returned</p><p><b>country:</b> The ISO_3166-1 country code for the country which contains the city</p><p><b>distance:</b> The distance away from the provided coordinates, if applicable</p><p><b>city:</b> The name of the city</p><p><b>lon:</b> The longitude of the city</p><p><b>ranking:</b> Indicates the best-match ranking of this result</p><p><b>id:</b> Numeric identifier of the city</p><p><b>state:</b> The state which contains the city, if applicable</p><p><b>member_count:</b> The number of Meetup members in the city</p><p><b>name_string:</b> The full name of the city, as returned by query search, if applicable</p><p><b>lat:</b> The latitude of the city</p></pre>

&nbsp;

<b>Response</b>
> <pre><p><b>topics:</b> A sampling of 50 topics this member has subscribed to. Only appears if the queried user has not hidden them, or if the authenticated and queried user are the same,[object Object]</p><p><b>joined:</b> Date and time a member joined</p><p><b>link:</b> URL to the member&#39;s profile page on meetup.com</p><p><b>bio:</b> A description of the member</p><p><b>other_services:</b> Third-party services associated with the member account,[object Object]</p><p><b>lat, lon:</b> Latitude and longitude coordinates of the members reported city</p><p><b>name:</b> </p><p><b>visited:</b> Date and time of member&#39;s last activity</p><p><b>id:</b> The member&#39;s id</p><p><b>photo_url:</b> Link to the profile photo of the member</p><p><b>lang:</b> The member&#39;s current language preference. Returned only when the member in the response matches the authenticated member</p><p><b>country, city, state:</b> Country, City, (and for the US, State) the member has provided</p><p><b>messaging_pref:</b> returned when the &#34;fields&#34; parameter is set to &#34;messaging_pref&#34;. This specifies the members preference for being contacted from members on the site. Possible values are &#34;orgs_only&#34;, &#34;groups_only&#34;, &#34;all_members&#34;</p></pre>

&nbsp;

<b>Response</b>
> <pre><p><b>venue_name:</b> name of venue</p><p><b>venue_visibility:</b> Set to &#34;members&#34; or &#34;public&#34;. All other venue fields will be blank if the visibility is &#34;members&#34; and the current authenticated user is not a member of the group hosting the event.</p><p><b>feedesc:</b> Fee description, or blank if this event has no fee</p><p><b>fee:</b> Fee for this event (or 0.0 if this event has no fee)</p><p><b>rating:</b> The event&#39;s rating. If the event hasn&#39;t happened yet or there are no ratings submitted, this field will default to 0</p><p><b>description:</b> Description of the event, see text_format above</p><p><b>ismeetup:</b> Set to either a &#34;1&#34; or a &#34;0&#34; if this is a Meetup event or just a calendar note, respectively</p><p><b>venue_address1:</b> line 1 of venue address</p><p><b>short_link:</b> Optional field. If hosting group is private, this will return the group&#39;s short_link</p><p><b>venue_address2:</b> line 2 of venue address</p><p><b>attendee_count:</b> Number of attendees at the event</p><p><b>waiting_rsvpcount:</b> Number of waitlist rsvps to this event, including guests, only supplied if fields contains &#34;waiting_rsvpcount&#34;</p><p><b>event_hosts:</b> Members chosen to host this event, may include the organizer,[object Object]</p><p><b>utc_time:</b> The date and time that the event will take place, in milliseconds since the epoch.</p><p><b>member_status:</b> Set to &#34;member&#34; or &#34;nonmember&#34; if member is member of the group hosting the event</p><p><b>organizer_id:</b> Member ID of the organizer of this Meetup group</p><p><b>venue_lat, venue_lon:</b> the latitude and longitude of the venue</p><p><b>guest_limit:</b> Maximum number of guests that a member can RSVP for</p><p><b>id:</b> The ID of the event</p><p><b>photo_url:</b> URL of the event photo</p><p><b>venue_phone:</b> phone number of venue</p><p><b>venue_id:</b> ID of venue</p><p><b>allow_maybe_rsvp:</b> Set to &#34;1&#34; if this meetup allows members to rsvp &#34;Maybe&#34;, or</p><p><b>utc_rsvp_cutoff:</b> The date and time that members can RSVP until, in milliseconds since the epoch</p><p><b>my_waitlist_status:</b> The current waitlist status for this event of the user making the request (could be &#34;waitlist&#34; or blank)</p><p><b>photo_album_id:</b> ID of photo album attached to this event, only supplied if fields contains &#34;photo_album_id&#34;</p><p><b>venue_zip:</b> zipcode of venue</p><p><b>feelabel:</b> Fee label, or blank if this event has no fee or fee label</p><p><b>how_to_find_us:</b> The information provided by the event host for &#34;How will members find you there?&#34;. Visible when location is visible to the authenticated member</p><p><b>venue_city:</b> city of venue</p><p><b>utc_rsvp_open_time:</b> The date and time that members can begin to RSVP, in milliseconds since the epoch</p><p><b>rating_count:</b> The number of ratings that have been submitted for the event. If the event hasn&#39;t happened yet or there are no ratings submitted, this field will default to 0</p><p><b>venue_state:</b> state of venue</p><p><b>lat, lon:</b> Latitude and longitude coordinates of group location</p><p><b>rsvpcount:</b> Number of &#34;yes&#34; or &#34;maybe&#34; rsvps to this event, including guests.</p><p><b>photo_count:</b> Number of photos in an album associated with this event, only supplied if fields contains &#34;photo_album_id&#34;</p><p><b>no_rsvpcount:</b> Number of &#34;no&#34; rsvps to this event</p><p><b>feecurrency:</b> Currency of the fee for this event</p><p><b>name:</b> The name (title) of the event</p><p><b>myrsvp:</b> The current RSVP status for this event of the user making the request (could be &#34;yes&#34;,&#34;no&#34;,&#34;maybe&#34;, or &#34;none&#34;)</p><p><b>time:</b> The date and time that the event will take place</p><p><b>maybe_rsvpcount:</b> Number of &#34;maybe&#34; rsvps to this event, including guests</p><p><b>organizer_name:</b> Name of the organizer of this Meetup group</p><p><b>updated:</b> The last date and time that the event&#39;s information was modified</p><p><b>venue_map:</b> URL of a map indicating the venue location</p><p><b>status:</b> Description of the event, see text_format above</p></pre>

&nbsp;

<b>Response</b>
> <pre><p><b>lat,lon:</b> The latitude and longitude of the city&#39;s location</p><p><b>country, state, zip:</b> The country that the city is in, plus state and zip for cities in the U.S</p><p><b>city:</b> The name of the city</p><p><b>members:</b> The number of members located in the city</p></pre>

&nbsp;

<b>Response</b>
> <pre><p><b>details:</b> photo id: and the Id of the photo</p><p><b>album_id:</b> Id of the album posted to</p><p><b>photo_id:</b> Id of the photo created</p><p><b>title:</b> completed message</p></pre>

&nbsp;
## Message Create
This method allows messaging-authorized requests to send messages between members
```Javascript
meetup.postMessage(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(This method requires an HTTP POST and OAuth authorization in combination with the messaging [permission scope](/meetup_api/auth/#oauth2-scopes). All required parameters must be supplied. You can call this method with dryrun set to true if you wish to test the validation logic before sending the actual request)</i></p>
> <pre><p><b>*message:</b> Text of message to body</p><p><b>dryrun:</b> Performs request without sending message. Useful for pre-testing error conditions.</p><p><b>group_id:</b> ID of group that sender has relationship with member in</p><p><b>*subject:</b> Text of message subject</p><p><b>*member_id:</b> ID of member to message.</p><p><b>hide_email:</b> Hides sender&#39;s email from receiving member, defaults to false</p><p><b>cc_sender:</b> Sends a copy of the message to the sender, defaults to true.</p></pre>

&nbsp;

<b>Response</b>
> <pre><p><b>zip:</b> The zip code where this group is located</p><p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields,[object Object]</p><p><b>visibility:</b> Set to &#34;members&#34; or &#34;public&#34;. Only authenticated group members can retrieve event and membership details for private groups</p><p><b>topics:</b> Topics related to this group,[object Object]</p><p><b>created:</b> The date the group was created</p><p><b>link:</b> Link to the groups page</p><p><b>rating:</b> Group rating</p><p><b>description:</b> Description of the group</p><p><b>lon:</b> Longitude coordinates of group location</p><p><b>daysleft:</b> If this group is in need of an organizer, number of days until it expires (otherwise blank)</p><p><b>name :</b> The groups&#39;s name</p><p><b>group_urlname:</b> The group&#39;s url name</p><p><b>short_link:</b> short version of the group&#39;s link</p><p><b>members:</b> The number of members in the group</p><p><b>organizerName:</b> Name of the group&#39;s organizer</p><p><b>id:</b> The groups&#39;s id</p><p><b>photo_url:</b> Url of the group&#39;s photo</p><p><b>updated:</b> The last date and time that the group was updated</p><p><b>country, city, state:</b> Country, City, (and for the US, State) where this group is located</p><p><b>lat:</b> Latitude coordinates of group location</p><p><b>organizerProfileURL:</b> Profile url of group organizer</p><p><b>who:</b> what the group calls its members</p></pre>

&nbsp;
## Dashboard
A dashboard of aggregated Meetup information for the authorized member
```Javascript
meetup.dashboard(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(no parameters are required)</i></p>
> <pre><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>stats:</b> A map of statistics for the current member,[object Object]</p><p><b>last_event:</b> The last meetup the current member RSVP&#39;d to,[object Object]</p><p><b>service_status:</b> An optional field which represents the current API service status,[object Object]</p><p><b>ongoing_event:</b> The meetup event the current member has RSVP&#39;d to that&#39;s currently happening,[object Object]</p><p><b>notifications:</b> Optional field for including a list of member notifications,[object Object]</p><p><b>next_event:</b> The next meetup event the current member has RSVP&#39;d to,[object Object]</p></pre>

&nbsp;


<b>Response</b>
> <pre><p><b>country:</b> Country the member has provided</p><p><b>city:</b> City the member has provided</p><p><b>created:</b> Timestamps indicating when the RSVP was first set</p><p><b>link:</b> URL to the member&#39;s profile page on meetup.com</p><p><b>answers:</b> Answers to event survey questions provided when the member RSVP&#39;d, only available to organizers and assistant organizers</p><p><b>lon:</b> Longitude coordinates of the members reported city</p><p><b>updated::</b> Timestamps indicating when the RSVP was last updated</p><p><b>event_id:</b> The Event id</p><p><b>member_id :</b> The member&#39;s id</p><p><b>response:</b> &#34;yes&#34;, &#34;no&#34;, &#34;maybe&#34;, or &#34;waitlist&#34;</p><p><b>name:</b> The member&#39;s name</p><p><b>comment:</b> The message that the member provided when RSVP was made</p><p><b>id:</b> RSVP id</p><p><b>state:</b> US State the member has provided</p><p><b>lat:</b> Latitude coordinates of the members reported city</p></pre>

&nbsp;
## Chunked HTTP RSVP Stream

Live HTTP stream of RSVPs within public Meetup groups. This method uses [chunked 
transfer encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding) 
to maintain a persistent connection with the client. This connection will only be 
terminated for server maintenance or a connection error.
    
```Javascript
meetup.getRSVPs(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(This method does not require authentication, or any parameters. Applications should
                           only need a single connection to the stream, and at most 10 connections are allowed
                           per client IP address.)</i></p>
> <pre><p><b>since_mtime:</b> Return recent RSVP with an mtime greater than the supplied time, in milliseconds since the epoch</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p></pre>

&nbsp;
## Watchlist remove
Remove yourself from an event watch list
```Javascript
meetup.deleteEventsWatchlist(callback);
```
<b>Request Parameters</b>
<p><i>(No parameters are required. You should only call this method if you request the fields parameter &#39;self&#39; in any events methods and get back a self.actions field containing &#39;unwatch&#39;)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
## Watchlist add
Add yourself to an event watch list to get notified when a spot becomes available
```Javascript
meetup.postEventsWatchlist(callback);
```
<b>Request Parameters</b>
<p><i>(No parameters are required. You should only call this method if you request the fields parameter &#39;self&#39; in any events methods and get back a self.actions field containing &#39;watch&#39;)</i></p>
> <pre>No parameters required.</pre>

&nbsp;

<b>Response</b>
> <pre><p><b>confirm_code:</b> Confirmation code for the payment</p><p><b>id:</b> Unique identifier for the payment</p></pre>

&nbsp;
## Comments
This method returns messages that appear under &#34;Talk about this Meetup&#34;. To post messages, see the corresponding write method.
```Javascript
meetup.getEventComments(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameters must be supplied with the request.)</i></p>
> <pre><p><b>*comment_id:</b> Return comments for a given set of comment IDs, separated by commas</p><p><b>*member_id:</b> Return comments for the given member_ids, separated by commas</p><p><b>fields:</b> Optionally accepts the value &#34;member_photo&#34; or &#34;notifications&#34;</p><p><b>*group_id:</b> Return comments in groups with these ID numbers, separated by commas</p><p><b>*event_id:</b> Return comments on these events, separated by commas.</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>name:</b> Order by the name of the member</p><p><b>thread:</b> Order by comment threads, those with the most recent activity are listed first. Only one event may be provided and desc not supported. Also note that with this ordering, *replies* are excluded from pagination accounting. Only top-level comments will be capped at the page size.</p><p><b>time:</b> Order by the time that each rating was posted (default: descending)</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>member_id:</b> The ID of the member that posted the comment. May be 0 for former members</p><p><b>like_count:</b> optional fields parameter which adds the number of likes this comment has received</p><p><b>member_photo:</b> If the optional &#34;fields&#34; parameter contains &#34;member_photo&#34;, the member photo associated with the comment,[object Object]</p><p><b>comment_url:</b> URL for the event comment on meetup.com</p><p><b>member_name:</b> The name of the member that posted the comment. May be &#34;Former Member&#34; for former members</p><p><b>in_reply_to:</b> If this is a reply, the ID of the comment replied to</p><p><b>event_comment_id:</b> The ID of this comment</p><p><b>event_id:</b> The string ID of the event the comment belongs to</p><p><b>group_id:</b> The ID of the group that the event belongs to</p><p><b>self:</b> Optional field with details particular to the authorized user, only present if requested and user is a member of the hosting group,[object Object]</p><p><b>comment:</b> The comment the member left for the event</p><p><b>event:</b> Optional field, basic info on event associated with comment,[object Object]</p><p><b>notifications:</b> optional fields parameter to append the authorized member&#39;s current notification preference for the given comment</p></pre>

&nbsp;
## Event Comment
This method posts messages that appear under &#34;Talk about this Meetup&#34;.
```Javascript
meetup.postEventComment(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(All of the required parameters must be supplied with the request, which must be an HTTP POST. The currently authenticated user must be a member of the group hosting the event)</i></p>
> <pre><p><b>*comment:</b> The comment text</p><p><b>*in_reply_to:</b> If this comment is a reply, the ID of the comment being replied to</p><p><b>notifications:</b> Notification control for authorized member on this comment thread. &#34;on&#34; will result in notifications being sent. &#34;off&#34; will opt the member out of notifications for this comment thread. Defaults to &#34;on&#34; unless the member previous opted out of notifications on the thread.</p><p><b>*event_id:</b> The event related to this comment.</p></pre>

&nbsp;
## Event Comment Get
Retrieve a single event comment or reply
```Javascript
meetup.getEventComment(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed.)</i></p>
> <pre><p><b>fields:</b> comma-separate list of optional fields</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>member_id:</b> The ID of the member that posted the comment. May be 0 for former members</p><p><b>like_count:</b> optional fields parameter which adds the number of likes this comment has received</p><p><b>member_photo:</b> If the optional &#34;fields&#34; parameter contains &#34;member_photo&#34;, the member photo associated with the comment,[object Object]</p><p><b>comment_url:</b> URL for the event comment on meetup.com</p><p><b>member_name:</b> The name of the member that posted the comment. May be &#34;Former Member&#34; for former members</p><p><b>in_reply_to:</b> If this is a reply, the ID of the comment replied to</p><p><b>event_comment_id:</b> The ID of this comment</p><p><b>event_id:</b> The string ID of the event the comment belongs to</p><p><b>replies:</b> Optional fields parameter returning array of the last 20 replies to comment</p><p><b>group_id:</b> The ID of the group that the event belongs to</p><p><b>self:</b> Optional field with details particular to the authorized user, only present if requested and user is a member of the hosting group,[object Object]</p><p><b>comment:</b> The comment the member left for the event</p><p><b>event:</b> Optional field, basic info on event associated with comment,[object Object]</p><p><b>notifications:</b> optional fields parameter to append the authorized member&#39;s current notification preference for the given comment</p></pre>

&nbsp;
## Event Comment Delete
Delete a single event comment or reply
```Javascript
meetup.deleteEventComment(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed.)</i></p>
> <pre><p><b>fields:</b> comma-separate list of optional fields</p></pre>

&nbsp;
## Event Comment Flag
This method creates a spam report for comment content
```Javascript
meetup.postEventCommentFlag(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(All required parameters must be supplied.)</i></p>
> <pre><p><b>*comment_id:</b> The id of the comment</p><p><b>reason:</b> Reason for flagging the comment. May be one of inappropriate, spam</p></pre>

&nbsp;
## Event Comment Unsubscribe
Unsubscribe to notifications for updates to a given comment thread
```Javascript
meetup.deleteEventCommentSubscribe(callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed. :id in the path should be the id of comment being replied to which you are unsubscribing to notifications from)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
## Event Comment Subscribe
Subscribe to notifications on updates to a given comment thread
```Javascript
meetup.postEventCommentSubscribe(callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed. :id in the path should be id of comment being replied to which you are subscribing to notifications for)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
## Event Comment Like
Like a given Event comment
```Javascript
meetup.postEventCommentLike(callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed. :id in the path should be the id of the comment you are liking)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
## Event Comment Unlike
Unlike a given Event comment
```Javascript
meetup.deleteEventCommentLike(callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed. :id in the path should be the id of the comment you are unliking)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
## Comment Likes
Api for listing likes of a given event comment
```Javascript
meetup.getEventCommentLikes(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameters must be supplied with the request.)</i></p>
> <pre><p><b>*comment_id:</b> Return likes for a given comment_id</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>created:</b> Order by the time the member liked like comment (default: descending)</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>member:</b> member who liked the comment,[object Object]</p><p><b>event_comment_id:</b> ID of the comment liked</p><p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p></pre>

&nbsp;
## OpenEvents
Searches for recent and upcoming public events hosted by Meetup groups. Its search window  is the past one month through the next three months, and is subject to change. Open Events is optimized to search for current events by location, category, topic, or text, and only lists Meetups that have **3 or more RSVPs**. The number or results returned with each request is not guaranteed to be the same as the page size due to secondary filtering. If you&#39;re looking for a particular event or events within a particular group, use the standard [Events](/meetup_api/docs/2/events/) method.
```Javascript
meetup.getStreamOpenEvents(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request.

For geo-based requests, you may provide a location in one of three ways. By `lat` and `lon`, by `zip`, or by `country`, `city`, and optionally a `state`, if the provided country has states.

Some groups, while remaining private, still wish to show some information about their events. You can include these events in results using the `limited_events` request parameter.)</i></p>
> <pre><p><b>and_text:</b> Changes the interpretation of the &#34;text&#34; field from OR&#39;d terms to AND&#39;d terms</p><p><b>*lat:</b> A valid latitude, limits the returned group events to those within radius miles</p><p><b>*zip:</b> A valid US zip code, limits the returned groups to those within radius miles</p><p><b>*country:</b> A valid country code</p><p><b>*topic:</b> Return events in the specified topic or topics specified by commas. This is the topic &#34;urlkey&#34; returned by the Topics method. If all supplied topics are unknown, a 400 error response is returned with the code &#34;badtopic&#34;.</p><p><b>*city:</b> A valid city</p><p><b>limited_events:</b> Include limited event information for private groups that wish to expose only a small amount of information about their events. This includes just: id, name, utc_offset, time, duration, yes_rsvp_count, waitlist_count, group, visibility, timezone. Value must be true or false.</p><p><b>text_format:</b> Format of the description text, &#34;html&#34; or &#34;plain&#34;. Defaults to &#34;html&#34;</p><p><b>*state:</b> If searching in a country with states, a valid 2 character state code</p><p><b>*text:</b> Events that contain the given term or terms somewhere in their content. The terms are OR&#39;d by default. Separate terms with &#34; AND &#34; for events that have combined terms. To have terms automatically AND&#39;d, set the &#34;and_text&#34; to true</p><p><b>*category:</b> Return events in the specified category or categories specified by commas. This is the category id returned by the Categories method.</p><p><b>*lon:</b> A valid longitude, limits the returned group events to those within radius miles</p><p><b>time:</b> Return events scheduled within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as &#34;1m&#34; for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above). Note: to retrieve past events you must also update status value</p><p><b>radius:</b> Radius, in miles for geographic requests, default 25.0 -- maximum 100. May also be specified as &#34;smart&#34;, a dynamic radius based on the number of active groups in the area</p><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p><p><b>status:</b> Status may be &#34;upcoming&#34;, &#34;past&#34; or both separated by a comma. The default is &#34;upcoming&#34; only</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>trending:</b> you will likely want to specify &#34;desc=true&#34; to get the best trending results first.</p><p><b>time:</b> (default order) ascending</p><p><b>distance:</b> ordering is approximate and will not exactly match the values in the &#34;distance&#34; field.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p><p><b>comment_count:</b> Returned when fields request parameter contains &#34;comment_count&#34; and represents number of comments posted to the event</p><p><b>rsvp_limit:</b> The number of &#34;yes&#34; RSVPs an event can have before members will be added to the waiting list</p><p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p><p><b>featured:</b> Returned when fields request parameter contains &#34;featured&#34; and returns &#34;true&#34; if the event is featured and &#34;false&#34; otherwise</p><p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p><p><b>survey_questions:</b> Returned when fields request parameter contains &#34;survey_questions&#34; for events with surveys,[object Object]</p><p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p><p><b>distance:</b> Distance in miles from the search location, if one was specified</p><p><b>venue_visibility:</b> Set to &#34;members&#34; or &#34;public&#34;. The &#34;venue&#34; element will not be present if the visibility is &#34;members&#34; and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p><p><b>timezone:</b> Returned when fields request parameter contains &#34;timezone&#34;. This represents the universal timezone identifier for the host group</p><p><b>fee:</b> Fee info returned when payment is defined,[object Object]</p><p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings,[object Object]</p><p><b>why:</b> We should do this because...</p><p><b>description:</b> Description of the event.</p><p><b>is_simplehtml:</b> Optional field, &#34;true&#34; when the event has been saved in a simplified HTML format, &#34;false&#34; otherwise.</p><p><b>short_link:</b> Returned when fields request parameter contains &#34;short_link&#34;. If hosting group is private, this will return the group&#39;s short_link</p><p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p><p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p><p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.,[object Object]</p><p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p><p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p><p><b>photo_url:</b> URL of the event photo, if one exists</p><p><b>publish_status:</b> &#34;published&#34; or &#34;draft&#34; only visible to organizers</p><p><b>group:</b> Group that is hosting the event,[object Object]</p><p><b>rsvp_alerts:</b> Returned when fields request parameter contains &#34;rsvp_alerts&#34; and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p><p><b>email_reminders:</b> Returned when fields request parameter contains &#34;email_reminders&#34; and is limited to organizers and event hosts, if false, event reminders are disabled</p><p><b>photo_album_id:</b> Returned when fields request parameter contains &#34;photo_album_id&#34; and returns the ID of the photo album for this event, if one exists</p><p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.,[object Object]</p><p><b>visibility:</b> Event visibility: &#34;public&#34;, &#34;members&#34; or &#34;public_limited&#34;. Events in private groups that do not expose limited information are visible only to that group&#39;s members and should not be made public.</p><p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p><p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p><p><b>how_to_find_us:</b> The information provided by the event host for &#34;How will members find you there?&#34;. Visible when location is visible to the authenticated member</p><p><b>event_url:</b> URL of the event&#39;s page on meetup.com</p><p><b>announced:</b> Organizers and hosts can see if the event was announced</p><p><b>photo_count:</b> Returned when fields request parameter contains &#34;photo_count&#34; and represents number of photos posted to the event</p><p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p><p><b>name:</b> The name of the event</p><p><b>self:</b> Returned when fields request parameter contains &#34;self&#34; and represents details particular to the authorized user, only present if requested and user is a member of the hosting group,[object Object]</p><p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p><p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p><p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less &#34;trending&#34;. This value is only returned if requested in the fields parameter</p><p><b>status:</b> &#34;cancelled&#34;, &#34;upcoming&#34;, &#34;past&#34;, &#34;proposed&#34;, &#34;suggested&#34; or &#34;draft&#34;</p></pre>

&nbsp;
## Attendance Taking
Takes Member attendance for an Event. Limited for use by administrative members.
```Javascript
meetup.takeEventAttendance(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The :urlname path element may be any valid group urlname or domain name. The :id path element must be a valid alphanumeric Meetup event identifier. Highlighted fields are required.)</i></p>
> <pre><p><b>guests:</b> The number of guests accompanying member. Maximum of 99 is allowed. When providing multiple values in the `member` field, this value is ignored</p><p><b>headcount:</b> Sets the overall headcount for the event. This may not necessarily correlate with the list of attendees in this group if the event is part of a joint Meetup event. When providing multiple values in the `member` field, this value is ignored</p><p><b>*member:</b> A valid IDs of members of the group hosting the event</p><p><b>*status:</b> An attendance status for the provided members. Must be one of: noshow, absent, attended</p></pre>

&nbsp;
## Ratings
API method for accessing Meetup comments
```Javascript
meetup.getEventRatings(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameters must be supplied with the request.)</i></p>
> <pre><p><b>member_id:</b> The ID of a member to filter ratings on</p><p><b>*event_id:</b> The ID of the event to fetch ratings data for</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>rating:</b> Order by the value for each rating posted</p><p><b>time:</b> Order by the time that each rating was posted</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>member_id:</b> id of the member leaving the review</p><p><b>event_id:</b> The string ID of the event</p><p><b>group_id:</b> The ID of the group that the event belongs to</p><p><b>rating:</b> Only present if the authenticated member is the reviewer; number of stars given</p><p><b>time:</b> The date/time that the review was created</p><p><b>member_name:</b> name of member leaving th review</p></pre>

&nbsp;
## Event Rating
This method allows members to posts rating for an event after it&#39;s occurred. Only permitted for members who rsvp&#39;d &#34;yes&#34; or &#34;maybe&#34; to the event
```Javascript
meetup.postEventRating(parameters, callback);
```
<b>Request Parameters</b>
> <pre><p><b>attendee_count:</b> The number of attendees for the event (organizers/assistant organizers/co-organizers/event organizers/event hosts only)</p><p><b>*rating:</b> The member&#39;s rating (either 1, 2, 3, 4, or 5)</p><p><b>*event_id:</b> The ID of the event to fetch ratings data for</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>rating:</b> The overall average rating of the event</p><p><b>event_id:</b> The string ID of the event</p><p><b>time:</b> The time that the event was created</p><p><b>group_id:</b> The ID of the group</p><p><b>rating_count:</b> The number of reviews posted for the event</p></pre>

&nbsp;
## Attendance
Lists attendance records for Meetup events. Limited for use by administrative members.
```Javascript
meetup.getEventAttendance(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The :urlname path element may be any valid group urlname or domain name. The :id path element must be a valid alphanumeric Meetup event identifier)</i></p>
> <pre><p><b>filter:</b> A named filter to apply to the attendance list. These are roughly equivalent to the set of filters you will see in the attendance tool on the site. These filters correspond with attendance records as well as each member&#39;s original RSVP status. The filter value be one of: maybe, waitlist, yes, absent, all, attended, noshow, excused, no. The default is &#39;attended&#39;. The &#39;absent&#39; filter represents all members not in attendance including members with a &#39;noshow&#39; status. An &#39;excused&#39; absence is an absent member marked as such by an administrative member</p><p><b>member:</b> Raw text used to search for member by name. This may only be applied when the filter parameter is set to &#39;all&#39;. The provided text must consist of at least 2 characters.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>member:</b> Member in or not in attendance,[object Object]</p><p><b>rsvp:</b> RSVP, if member originally RSVP&#39;d,[object Object]</p><p><b>status:</b> The member&#39;s attendance status. May be one of: noshow, absent, attended</p></pre>

&nbsp;
## Concierge
Recommends upcoming meetups for the authorized member in a given location and in thier groups
```Javascript
meetup.getConcierge(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(For geo-based requests, you may provide a location in one of three ways. By `lat` and `lon`, by `zip`, or by `country`, `city`, and optionally a `state`, if the provided country has states.

If the server is unable to produce recommendations in a suitable amount of time, a 503 error will be returned. If no parameters are specified, Meetups are recommended for the upcoming week in the member&#39;s default location.

Pagination works a little differently in this method than in others. Rather than using &#34;offset&#34; and &#34;page&#34; request parameters, this method uses an opaque &#34;page_token&#34; request parameter to determine the page of results returned. If there are more results, the &#34;next&#34; property of the [meta section](/meetup_api/docs/#meta) of the response will contain the next page&#39;s page_token. The number of results returned is not deterministic but a best-effort attempt will be made to return at least some.
)</i></p>
> <pre><p><b>zip:</b> A valid US zip code, limits the returned groups to those within radius miles</p><p><b>country:</b> A valid country code</p><p><b>city:</b> A valid city</p><p><b>lon:</b> A valid longitude, limits the returned group events to those within radius miles</p><p><b>text_format:</b> Format of the description text, &#34;html&#34;, &#34;plain&#34;, or &#34;simplehtml&#34;. Defaults to &#34;html&#34;</p><p><b>category_id:</b> Comma delimited list of category ids to limit recommendations to</p><p><b>page_token:</b> An opaque string used to page through results. This can be found appended to the &#39;next&#39; link in the meta section of the response.</p><p><b>state:</b> If searching in a country with states, a valid 2 character state code</p><p><b>time:</b> Return events scheduled within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as &#34;1m&#34; for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above). Note: to retrieve past events you must also update status value</p><p><b>topic_id:</b> Comma delimited list of topics to help inform recommendation</p><p><b>radius:</b> Radius, in miles for geographic requests, defaults to the member&#39;s preferred radius or 0.5 -- maximum 100. May also be specified as &#34;smart&#34;, a dynamic radius based on the number of active groups in the area</p><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p><p><b>with_friends:</b> Boolean parameter. When set to true, events hosted by groups you have friends in will be recommended</p><p><b>self_groups:</b> set to &#34;include&#34; or &#34;exclude&#34; groups the authorized member belongs to. The default is &#34;include&#34;. This includes groups in locations that may differ than the provided location</p><p><b>lat:</b> A valid latitude, limits the returned group events to those within radius miles</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>time:</b> ascending time is the default and only ordering</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p><p><b>comment_count:</b> Returned when fields request parameter contains &#34;comment_count&#34; and represents number of comments posted to the event</p><p><b>rsvp_limit:</b> The number of &#34;yes&#34; RSVPs an event can have before members will be added to the waiting list</p><p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p><p><b>featured:</b> Returned when fields request parameter contains &#34;featured&#34; and returns &#34;true&#34; if the event is featured and &#34;false&#34; otherwise</p><p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p><p><b>survey_questions:</b> Returned when fields request parameter contains &#34;survey_questions&#34; for events with surveys,[object Object]</p><p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p><p><b>distance:</b> Distance in miles from the search location, if one was specified</p><p><b>venue_visibility:</b> Set to &#34;members&#34; or &#34;public&#34;. The &#34;venue&#34; element will not be present if the visibility is &#34;members&#34; and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p><p><b>timezone:</b> Returned when fields request parameter contains &#34;timezone&#34;. This represents the universal timezone identifier for the host group</p><p><b>fee:</b> Fee info returned when payment is defined,[object Object]</p><p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings,[object Object]</p><p><b>why:</b> We should do this because...</p><p><b>description:</b> Description of the event.</p><p><b>is_simplehtml:</b> Optional field, &#34;true&#34; when the event has been saved in a simplified HTML format, &#34;false&#34; otherwise.</p><p><b>short_link:</b> Returned when fields request parameter contains &#34;short_link&#34;. If hosting group is private, this will return the group&#39;s short_link</p><p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p><p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p><p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.,[object Object]</p><p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p><p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p><p><b>photo_url:</b> URL of the event photo, if one exists</p><p><b>publish_status:</b> &#34;published&#34; or &#34;draft&#34; only visible to organizers</p><p><b>group:</b> Group that is hosting the event,[object Object]</p><p><b>rsvp_alerts:</b> Returned when fields request parameter contains &#34;rsvp_alerts&#34; and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p><p><b>email_reminders:</b> Returned when fields request parameter contains &#34;email_reminders&#34; and is limited to organizers and event hosts, if false, event reminders are disabled</p><p><b>photo_album_id:</b> Returned when fields request parameter contains &#34;photo_album_id&#34; and returns the ID of the photo album for this event, if one exists</p><p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.,[object Object]</p><p><b>visibility:</b> Event visibility: &#34;public&#34;, &#34;members&#34; or &#34;public_limited&#34;. Events in private groups that do not expose limited information are visible only to that group&#39;s members and should not be made public.</p><p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p><p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p><p><b>how_to_find_us:</b> The information provided by the event host for &#34;How will members find you there?&#34;. Visible when location is visible to the authenticated member</p><p><b>event_url:</b> URL of the event&#39;s page on meetup.com</p><p><b>announced:</b> Organizers and hosts can see if the event was announced</p><p><b>photo_count:</b> Returned when fields request parameter contains &#34;photo_count&#34; and represents number of photos posted to the event</p><p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p><p><b>name:</b> The name of the event</p><p><b>self:</b> Returned when fields request parameter contains &#34;self&#34; and represents details particular to the authorized user, only present if requested and user is a member of the hosting group,[object Object]</p><p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p><p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p><p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less &#34;trending&#34;. This value is only returned if requested in the fields parameter</p><p><b>status:</b> &#34;cancelled&#34;, &#34;upcoming&#34;, &#34;past&#34;, &#34;proposed&#34;, &#34;suggested&#34; or &#34;draft&#34;</p></pre>

&nbsp;
## Events
Access Meetup events using a group, member, or event id. Events in private groups are available only to authenticated members of those groups. To search events by topic or location, see [Open Events](/meetup_api/docs/2/open_events).
```Javascript
meetup.getEvents(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request. Some groups, while remaining private, still wish to show some information about their events. You can include these events in results using the `limited_events` request parameter.)</i></p>
> <pre><p><b>*rsvp:</b> Filters events by the currently authenticated member&#39;s RSVP status. May be a comma delimited list of &#34;yes&#34;, &#34;no&#34;, &#34;waitlist&#34;, &#34;maybe&#34; or &#34;none&#34;</p><p><b>*group_urlname:</b> Path to group from meetup.com, no slashes</p><p><b>*event_id:</b> Multiple ids may be separated with commas</p><p><b>*group_id:</b> Multiple ids may be separated with commas</p><p><b>limited_events:</b> Include limited event information for private groups that wish to expose only a small amount of information about their events. This includes just: id, name, utc_offset, time, duration, yes_rsvp_count, waitlist_count, group, visibility, timezone. Value must be true or false.</p><p><b>text_format:</b> Format of the description text, &#34;html&#34; or &#34;plain&#34;. Defaults to &#34;html&#34;</p><p><b>*group_domain:</b> Group custom domain</p><p><b>*venue_id:</b> Multiple ids may be separated with commas</p><p><b>*member_id:</b> Single member id, to find events in this member&#39;s groups</p><p><b>time:</b> Return events scheduled within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as &#34;1m&#34; for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above). Note: to retrieve past events you must also update status value</p><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p><p><b>status:</b> Status may be &#34;upcoming&#34;, &#34;past&#34;, &#34;proposed&#34;, &#34;suggested&#34;, &#34;cancelled&#34;, &#34;draft&#34; or multiple separated by a comma. The default is &#34;upcoming&#34;, which includes Meetups that are happening now according to their **duration**. Meetups that are &#34;proposed&#34; or &#34;suggested&#34; do not have a date assigned; the former are listed on the site as &lt;i&gt;official&lt;/i&gt; while the latter appear as &lt;i&gt;in the making&lt;/i&gt;. Drafts are only visible to organizers of groups hosting the events.</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>time:</b> (default order) ascending</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p><p><b>comment_count:</b> Returned when fields request parameter contains &#34;comment_count&#34; and represents number of comments posted to the event</p><p><b>rsvp_limit:</b> The number of &#34;yes&#34; RSVPs an event can have before members will be added to the waiting list</p><p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p><p><b>featured:</b> Returned when fields request parameter contains &#34;featured&#34; and returns &#34;true&#34; if the event is featured and &#34;false&#34; otherwise</p><p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p><p><b>survey_questions:</b> Returned when fields request parameter contains &#34;survey_questions&#34; for events with surveys,[object Object]</p><p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p><p><b>distance:</b> Distance in miles from the search location, if one was specified</p><p><b>venue_visibility:</b> Set to &#34;members&#34; or &#34;public&#34;. The &#34;venue&#34; element will not be present if the visibility is &#34;members&#34; and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p><p><b>timezone:</b> Returned when fields request parameter contains &#34;timezone&#34;. This represents the universal timezone identifier for the host group</p><p><b>fee:</b> Fee info returned when payment is defined,[object Object]</p><p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings,[object Object]</p><p><b>why:</b> We should do this because...</p><p><b>description:</b> Description of the event.</p><p><b>is_simplehtml:</b> Optional field, &#34;true&#34; when the event has been saved in a simplified HTML format, &#34;false&#34; otherwise.</p><p><b>short_link:</b> Returned when fields request parameter contains &#34;short_link&#34;. If hosting group is private, this will return the group&#39;s short_link</p><p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p><p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p><p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.,[object Object]</p><p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p><p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p><p><b>photo_url:</b> URL of the event photo, if one exists</p><p><b>publish_status:</b> &#34;published&#34; or &#34;draft&#34; only visible to organizers</p><p><b>group:</b> Group that is hosting the event,[object Object]</p><p><b>rsvp_alerts:</b> Returned when fields request parameter contains &#34;rsvp_alerts&#34; and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p><p><b>email_reminders:</b> Returned when fields request parameter contains &#34;email_reminders&#34; and is limited to organizers and event hosts, if false, event reminders are disabled</p><p><b>photo_album_id:</b> Returned when fields request parameter contains &#34;photo_album_id&#34; and returns the ID of the photo album for this event, if one exists</p><p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.,[object Object]</p><p><b>visibility:</b> Event visibility: &#34;public&#34;, &#34;members&#34; or &#34;public_limited&#34;. Events in private groups that do not expose limited information are visible only to that group&#39;s members and should not be made public.</p><p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p><p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p><p><b>how_to_find_us:</b> The information provided by the event host for &#34;How will members find you there?&#34;. Visible when location is visible to the authenticated member</p><p><b>event_url:</b> URL of the event&#39;s page on meetup.com</p><p><b>announced:</b> Organizers and hosts can see if the event was announced</p><p><b>photo_count:</b> Returned when fields request parameter contains &#34;photo_count&#34; and represents number of photos posted to the event</p><p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p><p><b>name:</b> The name of the event</p><p><b>self:</b> Returned when fields request parameter contains &#34;self&#34; and represents details particular to the authorized user, only present if requested and user is a member of the hosting group,[object Object]</p><p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p><p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p><p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less &#34;trending&#34;. This value is only returned if requested in the fields parameter</p><p><b>status:</b> &#34;cancelled&#34;, &#34;upcoming&#34;, &#34;past&#34;, &#34;proposed&#34;, &#34;suggested&#34; or &#34;draft&#34;</p></pre>

&nbsp;
## Event Create

```Javascript
meetup.postEvent(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(All required parameters must be supplied. This method requires parameters encoded in application/x-www-form-urlencoded format as an HTTP POST.

Survey questions may be submitted in the format &#34;question_{index}=questiontext&#34; where &#34;index&#34; is an integer representing the order the questions should be presented in. e.g. question_0=question1&amp;question_1=question2.

Organizers of the hosting group may optionally save this event as a draft by setting &#34;publish_status&#34; to &#34;draft&#34;. Drafts are then discoverable using the [/2/events](/meetup_api/docs/2/events) API setting the &#34;status&#34; request parameter to &#34;draft&#34;)</i></p>
> <pre><p><b>rsvp_alerts:</b> Limited to organizers and event hosts: if false, disables member RSVP alerts</p><p><b>rsvp_limit:</b> Total number of RSVPs available for the event</p><p><b>rsvp_open:</b> Users with permission may set the RSVP open time for the event. The time may be specified in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p><p><b>venue_visibility:</b> Controls the visibility of the event venue for non members of the hosting group. May be one of &#34;public&#34; or &#34;members&#34;</p><p><b>hosts:</b> Up to 5 comma-separated valid member ids to be hosts for the event. If hosts is not provided, the authorized member is the default host</p><p><b>question_{index}:</b> Those with permission may include up to 6 survey questions for the event with each being up to 250 characters. See the parameter notes section for more information</p><p><b>*group_urlname:</b> URL name of the Group hosting the event</p><p><b>why:</b> We should do this because... May not be longer than 250 characters.</p><p><b>description:</b> Longer description of the event, in HTML. May not be longer than 50000 characters.</p><p><b>host_instructions:</b> optional set of instructions to provide to hosts, only used when hosts are provided</p><p><b>how_to_find_us:</b> The information provided by the event host for &#34;How will members find you there?&#34;. Visible when location is visible to the authenticated member</p><p><b>rsvp_close:</b> Users with permission may set the RSVP close time for the event. The time may be specified in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p><p><b>*group_id:</b> Group hosting the event</p><p><b>duration:</b> Event duration in milliseconds. When not specified, a default of 3 hours may be assumed by applications. To clear event duration, set this to 0</p><p><b>*name:</b> Name of the event. May not be longer than 80 characters.</p><p><b>guest_limit:</b> Number of guests members may include in their RSVP, 0 or more</p><p><b>waitlisting:</b> Waiting list status may be one of: auto, manual, off</p><p><b>simple_html_description:</b> Description of the event, in simple HTML format. This value is translated to HTML to update the description. May not be longer than 50000 characters.</p><p><b>time:</b> Event start time in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p><p><b>venue_id:</b> Numeric identifier of a venue</p><p><b>publish_status:</b> If you are an organizer of the group, you may set this to &#34;draft&#34; to save the event as a draft. Doing so will require a status=draft filter on /2/event queries.</p></pre>

&nbsp;
## Event Edit
Update an existing Meetup
```Javascript
meetup.editEvent(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(All parameters are optional. This method requires an HTTP POST.

If a lat &amp; lon are provided, the event&#39;s venue will be updated accordingly.

Survey questions may be submitted in the format &#34;question_{index}=questiontext&#34; where &#34;index&#34; is an integer representing the order the questions should be presented in. e.g. question_0=question1&amp;question_1=question2.

To view existing survey questions supply the request parameter fields=survey_questions with the [Event Get](#get) To edit questions you may submit questions in the format &#34;question_edit_{id}=updatedquestion&#34; where id is the id of the question. To clear an existing question for the event survey, just submit question_edit_{id} with an empty value.

Organizers may publish a draft event by posting with the &#34;publish_status&#34; request parameter set to &#34;published&#34;. Organizers and hosts of the event may also optionally announce an unannounced event by posting with the &#34;announce&#34; request parameter set to &#34;true&#34;)</i></p>
> <pre><p><b>rsvp_limit:</b> Total number of RSVPs available for the event. To remove this limit, set this to 0</p><p><b>rsvp_open:</b> Users with permission may set the RSVP open time for the event. The time may be specified in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p><p><b>venue_visibility:</b> Controls the visibility of venue. May be one of &#34;public&#34; or &#34;members&#34;</p><p><b>why:</b> We should do this because... May not be longer than 250 characters.</p><p><b>description:</b> Longer description of the event, in HTML. May not be longer than 50000 characters.</p><p><b>host_instructions:</b> optional set of instructions to provide to hosts, only used when hosts are provided</p><p><b>rsvp_close:</b> Users with permission may set the RSVP close time for the event. The time may be specified in milliseconds since the epoch, or relative to the current time in the d/w/m format. To unset rsvp_close, set this to 0</p><p><b>announce_message:</b> Organizers and hosts may provide an optional message in this field when announcing a Meetup. May not be longer than 500 characters.</p><p><b>duration:</b> Event duration in milliseconds. When not specified, a default of 3 hours may be assumed by applications. To clear event duration, set this to 0</p><p><b>guest_limit:</b> number of guests members may include in their RSVP, 0 or more</p><p><b>simple_html_description:</b> Description of the event, in simple HTML format. This value is translated to HTML to update the description. May not be longer than 50000 characters.</p><p><b>question_edit_{id}:</b> Those with permission may include up to 6 survey questions with each being up to 250 characters, including new questions. To delete a question submit this parameter with an empty value</p><p><b>venue_id:</b> Numeric identifier of a venue. To unset the event&#39;s venue, set this to 0</p><p><b>publish_status:</b> If you are an organizer of the group, you may set this to &#34;draft&#34; or &#34;published&#34;. Setting state to &#34;draft&#34; will require a status=draft filter on /2/event queries.</p><p><b>rsvp_alerts:</b> Limited to organizers and event hosts: if false, disables member RSVP alerts</p><p><b>lat,lon:</b> Updates to the venue&#39;s latitude and longitude. When present, both must be provided</p><p><b>hosts:</b> Up to 5 valid member ids to be hosts for the event.</p><p><b>question_{index}:</b> Those with permission may include up to 6 survey questions with each being up to 250 characters, including edited questions, for the event. See the parameter notes section for more information</p><p><b>how_to_find_us:</b> The information provided by the event host for &#34;How will members find you there?&#34;. Visible when location is visible to the authenticated member</p><p><b>announce:</b> Organizers and hosts may set this to true to announce a Meetup.</p><p><b>group_id:</b> Group to hold the event</p><p><b>name:</b> Event name. May not be longer than 80 characters.</p><p><b>waitlisting:</b> Waiting list status may be one of: auto, manual, off</p><p><b>time:</b> event start time in milliseconds since the epoch, or relative to the current time in the d/w/m format.</p></pre>

&nbsp;
## Event Get
Retrieve a single meetup
```Javascript
meetup.getEvent(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed. Some groups, while remaining private, still wish to show some information about their events. You can include these events in results using the `limited_events` request parameter.)</i></p>
> <pre><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p><p><b>limited_events:</b> Include limited event information for private groups that wish to expose only a small amount of information about their events. This includes just: id, name, utc_offset, time, duration, yes_rsvp_count, waitlist_count, group, visibility, timezone. Value must be true or false.</p><p><b>text_format:</b> Format of the description in the response, &#34;html&#34; or &#34;plain&#34;. Defaults to &#34;html&#34;</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p><p><b>comment_count:</b> Returned when fields request parameter contains &#34;comment_count&#34; and represents number of comments posted to the event</p><p><b>rsvp_limit:</b> The number of &#34;yes&#34; RSVPs an event can have before members will be added to the waiting list</p><p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p><p><b>featured:</b> Returned when fields request parameter contains &#34;featured&#34; and returns &#34;true&#34; if the event is featured and &#34;false&#34; otherwise</p><p><b>headcount:</b> The number of members in attendance according to the attendance taker. This may be 0 if attendance has not yet been taken</p><p><b>survey_questions:</b> Returned when fields request parameter contains &#34;survey_questions&#34; for events with surveys,[object Object]</p><p><b>announced_at:</b> Organizers and hosts can see when the event as announced in milliseconds since the epoch</p><p><b>distance:</b> Distance in miles from the search location, if one was specified</p><p><b>venue_visibility:</b> Set to &#34;members&#34; or &#34;public&#34;. The &#34;venue&#34; element will not be present if the visibility is &#34;members&#34; and the current authenticated user is not a member of the group hosting the event. This value is only returned if requested in the fields parameter</p><p><b>timezone:</b> Returned when fields request parameter contains &#34;timezone&#34;. This represents the universal timezone identifier for the host group</p><p><b>fee:</b> Fee info returned when payment is defined,[object Object]</p><p><b>rating:</b> Only past events have this field, an aggregate of anonymous ratings,[object Object]</p><p><b>why:</b> We should do this because...</p><p><b>description:</b> Description of the event.</p><p><b>is_simplehtml:</b> Optional field, &#34;true&#34; when the event has been saved in a simplified HTML format, &#34;false&#34; otherwise.</p><p><b>short_link:</b> Returned when fields request parameter contains &#34;short_link&#34;. If hosting group is private, this will return the group&#39;s short_link</p><p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p><p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p><p><b>event_hosts:</b> List of members hosting the event, only returned if requested in the fields parameter.,[object Object]</p><p><b>id:</b> The event id. May be numeric or alphanumeric, always served as a string</p><p><b>simple_html_description:</b> Optional field, description of the event in simple HTML format.</p><p><b>photo_url:</b> URL of the event photo, if one exists</p><p><b>publish_status:</b> &#34;published&#34; or &#34;draft&#34; only visible to organizers</p><p><b>group:</b> Group that is hosting the event,[object Object]</p><p><b>rsvp_alerts:</b> Returned when fields request parameter contains &#34;rsvp_alerts&#34; and is limited to organizers and event hosts, if false, member RSVP alerts are disabled</p><p><b>email_reminders:</b> Returned when fields request parameter contains &#34;email_reminders&#34; and is limited to organizers and event hosts, if false, event reminders are disabled</p><p><b>photo_album_id:</b> Returned when fields request parameter contains &#34;photo_album_id&#34; and returns the ID of the photo album for this event, if one exists</p><p><b>rsvp_rules:</b> Conditions set by the organizer, only returned if requested in the fields parameter.,[object Object]</p><p><b>visibility:</b> Event visibility: &#34;public&#34;, &#34;members&#34; or &#34;public_limited&#34;. Events in private groups that do not expose limited information are visible only to that group&#39;s members and should not be made public.</p><p><b>created:</b> UTC creation time of the event, in milliseconds since the epoch</p><p><b>maybe_rsvp_count:</b> Number of maybe RSVPs including guests</p><p><b>how_to_find_us:</b> The information provided by the event host for &#34;How will members find you there?&#34;. Visible when location is visible to the authenticated member</p><p><b>event_url:</b> URL of the event&#39;s page on meetup.com</p><p><b>announced:</b> Organizers and hosts can see if the event was announced</p><p><b>photo_count:</b> Returned when fields request parameter contains &#34;photo_count&#34; and represents number of photos posted to the event</p><p><b>rsvpable:</b> Indicates if the currently authenticated member can RSVP or not, only returned if requested in the fields parameter</p><p><b>name:</b> The name of the event</p><p><b>self:</b> Returned when fields request parameter contains &#34;self&#34; and represents details particular to the authorized user, only present if requested and user is a member of the hosting group,[object Object]</p><p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p><p><b>updated:</b> UTC last modified time of the event, in milliseconds since the epoch</p><p><b>trending_rank:</b> Indicates the trending rank within the current result set. The best rank is zero, increasing rank values are less &#34;trending&#34;. This value is only returned if requested in the fields parameter</p><p><b>status:</b> &#34;cancelled&#34;, &#34;upcoming&#34;, &#34;past&#34;, &#34;proposed&#34;, &#34;suggested&#34; or &#34;draft&#34;</p></pre>

&nbsp;
## Event Delete
Deletes a specified meetup
```Javascript
meetup.deleteEvent(callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed.)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
## Groups
Fetch information about Meetup Groups.
```Javascript
meetup.getGroups(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request. Answers to questions are expected to follow the naming convention: answer_{question_id}=myanswer when joining with the [Profile Create](/meetup_api/docs/2/profile) method.)</i></p>
> <pre><p><b>*topic, groupnum:</b> Return the group with this topic and number</p><p><b>*zip:</b> A valid US zip code, limits the returned groups to those within radius miles.</p><p><b>*lat,lon:</b> A valid latitude and longitude, limits the returned groups to those within radius miles</p><p><b>*group_urlname:</b> one or more separated by commas, includes no slashes</p><p><b>*topic:</b> Only return groups in the specified topic [one topic allowed]</p><p><b>*group_id:</b> one or more separated by commas</p><p><b>*organizer_id:</b> one or more organizer IDs, separated by commas</p><p><b>*domain:</b> one or more custom group domains, separated by commas</p><p><b>*member_id:</b> one or more separated by commas, for groups this member belongs to</p><p><b>radius:</b> Radius, in miles for geographic requests, default 25 -- maximum 100</p><p><b>fields:</b> optional result fields, separated by commas.</p><p><b>*category_id:</b> Only return groups in the specified category. [one category allowed]</p><p><b>*country, city, state:</b> A valid country code, city and for the US, State. limits the returned groups to those within radius miles</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>name:</b> the name of the group</p><p><b>location:</b> group location, country, state [if present], city</p><p><b>id:</b> group creation time [newest first]</p><p><b>members:</b> number of members [largest first]</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>utc_offset:</b> This represents the utc time offset of the group&#39;s local time</p><p><b>country:</b> Country of the group</p><p><b>pending_members:</b> Optional fields parameter, visible only to the organizers, that represents the number of pending members for groups that require membership approval</p><p><b>similar_groups:</b> List of similar groups, adjusted for the authorized member,[object Object]</p><p><b>city:</b> City of the group</p><p><b>timezone:</b> This represents the universal timezone identifier for the group</p><p><b>primary_topic:</b> The groups primary topic</p><p><b>rating:</b> 0 to 5, average of group reviews</p><p><b>link:</b> URL of group home</p><p><b>description:</b> Group description</p><p><b>lon:</b> Longitude</p><p><b>welcome_message:</b> Optional fields parameter. Returns the Group&#39;s default welcome message if the authenticated member is the organizer of the group</p><p><b>is_simplehtml:</b> Optional field, &#34;true&#34; when the group description has been saved in a simplified HTML format, &#34;false&#34; otherwise.</p><p><b>group_photo:</b> Main photo associated with the group,[object Object]</p><p><b>photos:</b> Optional field, a small set of photos from the group,[object Object]</p><p><b>short_link:</b> Optional field, a shorted URL for the group</p><p><b>other_services:</b> Optional fields parameter for linked services,[object Object]</p><p><b>join_mode:</b> &#34;open&#34;, &#34;closed&#34;, or &#34;approval&#34;</p><p><b>approved:</b> Optional field, true if this group has been approved. New groups are generally approved (or removed) soon after creation.</p><p><b>contributions:</b> Optional field containing the contribution details of the group,[object Object]</p><p><b>sponsors:</b> Optional field, sponsors of this group,[object Object]</p><p><b>members:</b> Current number of members in the group</p><p><b>id:</b> Group ID</p><p><b>state:</b> State of the group, if in US or Canada</p><p><b>simple_html_description:</b> Description of the group, in simple HTML format. This value is translated to HTML to update the description.</p><p><b>urlname:</b> Unique group name as it appears in the URL, no slashes</p><p><b>membership_dues:</b> Optional fields parameter. Returns the Group&#39;s membership dues info,[object Object]</p><p><b>lat:</b> Latitude</p><p><b>next_event:</b> Optional fields parameter. the next upcoming event, if the group has one,[object Object]</p><p><b>list_mode:</b> Defines policy for who can post to the group mailing list. May be one of &#39;open&#39; meaning any Member can post, &#39;off&#39; meaning no one can post, &#39;moderated&#39; meaning messages must be approved, or &#39;orgs_only&#39; meaning only organizers may post to the list</p><p><b>ga_code:</b> Optional field return the google analytics code for the group. Only members that can edit group settings can see this</p><p><b>visibility:</b> &#34;public&#34;, &#34;public_limited&#34;, or &#34;members&#34; only</p><p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields,[object Object]</p><p><b>created:</b> Date and time that the group was founded, in milliseconds since the epoch</p><p><b>topics:</b> Topics related to this group,[object Object]</p><p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p><p><b>organizer:</b> Group&#39;s primary organizer,[object Object]</p><p><b>name:</b> Group name</p><p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group,[object Object]</p><p><b>category:</b> Category associated with this group,[object Object]</p><p><b>who:</b> what the group calls its members</p></pre>

&nbsp;
## Profile Delete (Leave Group)
Deletes a member&#39;s group profile
```Javascript
meetup.deleteProfile(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(All parameters are optional. Only the authorized member is permitted leave groups they do not organize. This method may not be used by organizers to remove members.)</i></p>
> <pre><p><b>exit_comment:</b> Optional message to the organizer when leaving</p></pre>

&nbsp;
## Profile Create (Group Join)
This method allows an authenticated member to join a group by creating a profile
```Javascript
meetup.postProfile(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(This method requires an HTTP POST. All required parameters must be supplied. An intro and answers may be required based on the group the member is joining. To find out if a group requires an intro or answers to questions, query for the group through one of the [Groups methods](/meetup_api/docs/2/groups) providing setting the fields parameter to join_info and inspecting the join_info in the results. Answers to the questions must be named using the convention answer_{question_id}.)</i></p>
> <pre><p><b>site_name:</b> Name of member&#39;s site. Max length is 32</p><p><b>photo_id:</b> photo_id of the photo to use for this profile</p><p><b>site_url:</b> Link to member&#39;s site. Max length is 80</p><p><b>*group_urlname:</b> Urlname of group to join</p><p><b>intro:</b> Provides a Member an opportunity to tell the group about themselves</p><p><b>new_photo:</b> file upload for a new member photo</p><p><b>*group_id:</b> Id of group to join</p><p><b>answer_{qid}:</b> Answers to questions from groups API join_info question fields</p></pre>

&nbsp;
## Group Photo Upload
Uploads a new Meetup Group photo. To change other Group settings use the [Group Edit](/meetup_api/docs/:urlname/#edit) endpoint
```Javascript
meetup.postGroupPhoto(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The request must be a POST of content-type multipart/form-data. The supplied photo will be added to the provided groups general photo album. If authenticating with OAuth, no parameters in the multipart form data should be included in the signature base string. You must be an organizer of the group in order to load a photo.)</i></p>
> <pre><p><b>await:</b> If true, this ensures a response will not be returned until the upload is accessible</p><p><b>main:</b> Set to &#39;true&#39; to have this photo become the group&#39;s main photo. Set it to &#39;false&#39; otherwise. Defaults to true</p><p><b>*group_id:</b> Group ID for the target group. This may be used as an alternative to group_urlname</p><p><b>*photo:</b> The photo, encoded as multipart/form-data. The maximum file size allowed is 10MB</p><p><b>*group_urlname:</b> Group urlname. This may be used as an alternative to group_id</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>photo_url:</b> Link to the uploaded group photo (same as in the Location header).</p><p><b>title:</b> Request Completed</p><p><b>group_photo_id:</b> Unique identifier of this photo </p></pre>

&nbsp;
## Member Photo Upload
Uploads a photo to be associated with a Member
```Javascript
meetup.postMemberPhoto(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The request must be a POST of content-type multipart/form-data. The supplied photo will be added to the currently authenticated user&#39;s member profile. If authenticating with OAuth, no parameters in the multipart form data should be included in the signature base string.)</i></p>
> <pre><p><b>await:</b> If true, this ensures a response will not be returned until the upload is accessible</p><p><b>main:</b> Set to &#34;true&#34; to have this photo become the member&#39;s main profile photo. Otherwise, it will become the main photo only when none other is selected. If the authenticated member does not already have a main profile photo set it will remain so.</p><p><b>sync_matching_photo:</b> When set to true and main is set to true, this will replace all group profile photos matching the current photo with the provided replacement</p><p><b>*photo:</b> The photo, encoded as multipart/form-data. The maximum file size allowed is 10MB</p><p><b>sync_photo:</b> When set to true, this parameter will sync all of the group profile photos for the member with the provided photo_id</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>photo_url:</b> Link to the uploaded member photo (same as in the Location header).</p><p><b>title:</b> Request Completed</p><p><b>member_photo_id:</b> Unique identifier of this photo </p></pre>

&nbsp;
## Event Photo Upload
Uploads a photo for a given event
```Javascript
meetup.postPhoto(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(A photo album or event ID must be supplied with the request, which must be a POST of content-type `multipart/form-data`. The currently authenticated user must be a member of the group that is hosting the event. Parameters other than photo may be passed in as a query string or within the posted content. If authenticating with OAuth, no parameters in the multipart form data should be included in the signature base string)</i></p>
> <pre><p><b>await:</b> If true, this ensures a response will not be returned until the upload is accessible</p><p><b>caption:</b> Caption for the photo</p><p><b>*photo_album_id:</b> Identifier of an existing photo album, which may be an event or group album</p><p><b>*photo:</b> The photo, encoded as multipart/form-data. The maximum file size allowed is 10MB</p><p><b>*event_id:</b> Identifier of an event. If there is no album for this event, one will be created.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>site_link:</b> URL for photo in photo album on meetup.com</p><p><b>event_photo_id:</b> Unique identifier of this photo</p><p><b>created:</b> Created time in milliseconds since the epoch</p><p><b>member:</b> Member that uploaded the photo,[object Object]</p><p><b>album_id:</b> Identifier of the photo&#39;s  album</p><p><b>photo_url:</b> Link to the uploaded event photo (same as in the Location header).</p><p><b>title:</b> Request Completed</p><p><b>updated:</b> Last updated time in milliseconds since the epoch</p></pre>

&nbsp;
## Profiles
This method returns member *profiles* associated with a particular group. Meetup members have separate profiles for each group they join.
```Javascript
meetup.getProfiles(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request. If any of the groups you specify are private, you will not see its members listed in the result set unless you are a member of that group. If querying for member_id alone, the member&#39;s &#39;hide groups&#39; preference will be honored. &#39;Interesting&#39; ordered searches only support searching by group_urlname or group_id. Only one of those may be supplied. )</i></p>
> <pre><p><b>*topic, groupnum:</b> Group identification by topic, deprecated</p><p><b>role:</b> if &#34;leads&#34;, only profiles for members of the leadership team are included</p><p><b>*group_urlname:</b> Return profiles for the group with the given custom URL path</p><p><b>*member_id:</b> Return the profiles for members with these IDs, separated by commas</p><p><b>fields:</b> comma delimited list of optional response properties. A value of &#34;membership_dues&#34; will populate membership dues for the authorized user or members of the groups the authorized user organizes</p><p><b>*group_id:</b> Return profiles in the group with this ID</p><p><b>status:</b> Status filter for members. Only organizers may see pending. Request must also contain a `group_id` or `group_urlname`. Status may be one of active, pending</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>member_id:</b> the id of the member</p><p><b>joined:</b> time member joined this group</p><p><b>interesting:</b> Order which may be interesting to the authorized member</p><p><b>name:</b> the name of the member</p><p><b>visited:</b> last visit to group pages (default order)</p><p><b>updated:</b> profile updated field</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>member_id:</b> The member&#39;s id</p><p><b>created, updated:</b> When this member profile was created and last updated, in milliseconds since the epoch.</p><p><b>role:</b> If applicable, the member&#39;s role in the group (Organizer, Assistant Organizer, Co-organizer, or Event Organizer)</p><p><b>profile_url:</b> Link to the member&#39;s group profile page</p><p><b>member_city:</b> Optional fields parameter for the Member&#39;s city</p><p><b>additional:</b> Additional information supplied by the member</p><p><b>answers:</b> Array of answers to group profile questions. Unanswered questions are returned without the answer field,[object Object]</p><p><b>bio:</b> Member&#39;s &#39;introduction&#39; to the group</p><p><b>photo:</b> The member&#39;s photo if available,[object Object]</p><p><b>title:</b> Title assigned to the member in this group</p><p><b>other_services:</b> Third-party services associated with the member account,[object Object]</p><p><b>site_url, site_name:</b> External site listed by the member</p><p><b>member_state:</b> Optional fields parameter for the Member&#39;s state (when country is us)</p><p><b>name:</b> The member&#39;s name</p><p><b>visited:</b> Member&#39;s last visit to the group site, in milliseconds since the epoch</p><p><b>comment:</b> What this member says about this group</p><p><b>member_country:</b> Optional fields parameter for the Member&#39;s country code</p><p><b>photo_url:</b> Link to the group profile photo of the member</p><p><b>membership_dues:</b> Optional fields parameter for the last payment received for the Group&#39;s membership dues and optionally, the status of the member&#39;s dues for the current billing period if the group has set up recurring membership dues payments. This field is only visible only to the organizer of the group and to the member themselves. Members can not see other member&#39;s membership dues,[object Object]</p><p><b>group:</b> The group this profile belongs to,[object Object]</p><p><b>status:</b> Value may be one of pending, active, blocked, pending_payment</p></pre>

&nbsp;
## Member Edit
Edit the authorized member&#39;s attributes
```Javascript
meetup.editMember(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(This method requires tls. Only the authorized user may edit their own properties. A city may be provided by either a city_id or a combination of lat and lon)</i></p>
> <pre><p><b>birthday:</b> Day you were born. Format should be in the form of yyyy or mmddyyyy. A value of -1 indicates that birthday data should be cleared.</p><p><b>zip:</b> Valid zip code for city</p><p><b>country:</b> Valid country code for your location</p><p><b>hometown:</b> Hometown of member. Can not be longer than 64 characters</p><p><b>remove_topics:</b> Comma-delimited list of topic ids to remove from your alert list</p><p><b>gender:</b> Your gender (used for better recommendations). Valid values are be one of other, none, female, male</p><p><b>photo_id:</b> A valid photo_id from the member&#39;s photos to set as the main profile photo. A value of 0 will unset the current photo</p><p><b>city:</b> City name for your location</p><p><b>topics_privacy:</b> Controls the visibility of the member&#39;s topics. May be one of visible, hidden</p><p><b>facebook_privacy:</b> Controls the visibility of the member&#39;s facebook connection. May be one of visible, hidden. If the member has not connected their Facebook account, attempts to set this preference will do nothing.</p><p><b>bio:</b> Free form text passage about you. must be less than 250 characters</p><p><b>lon:</b> longitude of city</p><p><b>groups_privacy:</b> Controls the visibility of the member&#39;s groups. May be one of visible, hidden</p><p><b>add_topics:</b> Comma-delimited list of topics ids to add to your alert list</p><p><b>sync_photo:</b> When set to true, this parameter will sync all of the group profile photos for the member with the provided photo_id</p><p><b>name:</b> The name of the current member</p><p><b>bio_privacy:</b> Controls the visibility of the member&#39;s bio. May be one of visible, hidden</p><p><b>photos_privacy:</b> Controls the visibility of the member&#39;s photos. May be one of visible, hidden</p><p><b>lang:</b> Language preference used on the site. Valid values are en_US, it, es, fr, de, pt</p><p><b>radius:</b> radius, in miles to search for city given a lat and lon. default 25.0, max 100.0</p><p><b>lat:</b> latitude of city</p><p><b>messaging_pref:</b> This specifies the member&#39;s preference for being contacted from members on the site. Possible values are &#34;orgs_only&#34; meaning only group organizers can contact you, &#34;groups_only&#34; meaning only members of your group can contact you, or &#34;all_members&#34; meaning all members may contact you.</p><p><b>city_id:</b> Valid city id from /2/cities method</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>birthday:</b> If the authorized is the current member, the member&#39;s birthday based on provided information,[object Object]</p><p><b>gender:</b> Optional fields parameter. Members can only see their own gender. May be one of other, none, female, male</p><p><b>link:</b> URL to the member&#39;s profile page on meetup.com</p><p><b>bio:</b> A description of the member</p><p><b>privacy:</b> Optional fields parameter. Defines preferences for visibility of certain attributes only returned for the authenticated member,[object Object]</p><p><b>photos:</b> List of all the member&#39;s photos returned as an array of the representation of the photo property</p><p><b>messagable:</b> Returned when the &#34;fields&#34; parameter is set to &#34;messaging_pref&#34;. Returns &#34;true&#34; if the authenticated member can message them, &#34;false&#34; otherwise.</p><p><b>other_services:</b> Third-party services associated with the member account,[object Object]</p><p><b>id:</b> The member&#39;s id</p><p><b>photo_url:</b> Link to the profile photo of the member</p><p><b>lang:</b> The member&#39;s current language preference. Returned only when the member in the response matches the authenticated member</p><p><b>hometown:</b> Hometown of member</p><p><b>topics:</b> A sampling of 50 topics this member has subscribed to. Only appears if the queried user has not hidden them, or if the authenticated and queried user are the same,[object Object]</p><p><b>joined:</b> Date and time a member joined in milliseconds since the epoch</p><p><b>photo:</b> The member&#39;s photo if available,[object Object]</p><p><b>reachable:</b> Optional fields parameter. If querying by group and the authorized member is an organizer the member&#39;s group, this will return false when the member&#39;s email address is known to bounce and true otherwise</p><p><b>lat, lon:</b> Latitude and longitude coordinates of the members reported city</p><p><b>membership_count:</b> Optional field indicating the number of active memberships this member has. If the member has a hidden group preference, this will return 0.</p><p><b>facebook_connection:</b> Optional response field. Only returned for the members matching the authenticated member if the authenticated member has connected their Facebook account to their Meetup account,[object Object]</p><p><b>name:</b> The member&#39;s name</p><p><b>visited:</b> Date and time of member&#39;s last activity in milliseconds since the epoch</p><p><b>self:</b> Optional field, details particular to the authorized user.,[object Object]</p><p><b>country, city, state:</b> Country, City, (and for the US, State) the member has provided</p><p><b>messaging_pref:</b> Returned when the &#34;fields&#34; parameter is set to &#34;messaging_pref&#34;. This specifies the members preference for being contacted from members on the site. Possible values are &#34;orgs_only&#34;, &#34;groups_only&#34;, &#34;all_members&#34;</p></pre>

&nbsp;
## Member Get
Retrieve a single member
```Javascript
meetup.getMember(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed.)</i></p>
> <pre><p><b>fields:</b> comma-separate list of optional fields</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>birthday:</b> If the authorized is the current member, the member&#39;s birthday based on provided information,[object Object]</p><p><b>gender:</b> Optional fields parameter. Members can only see their own gender. May be one of other, none, female, male</p><p><b>link:</b> URL to the member&#39;s profile page on meetup.com</p><p><b>bio:</b> A description of the member</p><p><b>privacy:</b> Optional fields parameter. Defines preferences for visibility of certain attributes only returned for the authenticated member,[object Object]</p><p><b>photos:</b> List of all the member&#39;s photos returned as an array of the representation of the photo property</p><p><b>messagable:</b> Returned when the &#34;fields&#34; parameter is set to &#34;messaging_pref&#34;. Returns &#34;true&#34; if the authenticated member can message them, &#34;false&#34; otherwise.</p><p><b>other_services:</b> Third-party services associated with the member account,[object Object]</p><p><b>id:</b> The member&#39;s id</p><p><b>photo_url:</b> Link to the profile photo of the member</p><p><b>lang:</b> The member&#39;s current language preference. Returned only when the member in the response matches the authenticated member</p><p><b>hometown:</b> Hometown of member</p><p><b>topics:</b> A sampling of 50 topics this member has subscribed to. Only appears if the queried user has not hidden them, or if the authenticated and queried user are the same,[object Object]</p><p><b>joined:</b> Date and time a member joined in milliseconds since the epoch</p><p><b>photo:</b> The member&#39;s photo if available,[object Object]</p><p><b>reachable:</b> Optional fields parameter. If querying by group and the authorized member is an organizer the member&#39;s group, this will return false when the member&#39;s email address is known to bounce and true otherwise</p><p><b>lat, lon:</b> Latitude and longitude coordinates of the members reported city</p><p><b>membership_count:</b> Optional field indicating the number of active memberships this member has. If the member has a hidden group preference, this will return 0.</p><p><b>facebook_connection:</b> Optional response field. Only returned for the members matching the authenticated member if the authenticated member has connected their Facebook account to their Meetup account,[object Object]</p><p><b>name:</b> The member&#39;s name</p><p><b>visited:</b> Date and time of member&#39;s last activity in milliseconds since the epoch</p><p><b>self:</b> Optional field, details particular to the authorized user.,[object Object]</p><p><b>country, city, state:</b> Country, City, (and for the US, State) the member has provided</p><p><b>messaging_pref:</b> Returned when the &#34;fields&#34; parameter is set to &#34;messaging_pref&#34;. This specifies the members preference for being contacted from members on the site. Possible values are &#34;orgs_only&#34;, &#34;groups_only&#34;, &#34;all_members&#34;</p></pre>

&nbsp;
## Profile Edit
Update a member&#39;s group profile
```Javascript
meetup.editProfile(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The `gid` and `mid` in this method&#39;s path are group and member IDs, both needed to uniquely identify the member profile to be edited. An authenticated user may update their own profile by substituting &#34;self&#34; for the `mid`. All POST parameters are optional unless required by the group. Only the organizer of the group may edit the member&#39;s `title` and `role` within the group. Those are the only things the organizer may edit. When requesting to set a role with `add_role` the member&#39;s previous role will be cleared. Members may edit all other fields of their own profiles with the exception of `title`, `add_role`, and `remove_role`. This method requires an HTTP POST.)</i></p>
> <pre><p><b>site_name:</b> Name of member&#39;s site. Max length is 32</p><p><b>add_role:</b> Allows those with permission to assign one of the following roles: coorganizer, event_organizer, assistant_organizer</p><p><b>photo_id:</b> photo_id of the photo to use for this profile. set to 0 to unset the current photo</p><p><b>site_url:</b> Link to member&#39;s site. Max length is 80</p><p><b>intro:</b> Provides a Member an opportunity to tell the group about themselves</p><p><b>new_photo:</b> file upload for a new member photo</p><p><b>title:</b> An organizer-defined member title.</p><p><b>remove_role:</b> Allows those with permission to remove one of the following roles: coorganizer, event_organizer, assistant_organizer</p><p><b>answer_{qid}:</b> Answers to questions from groups API join_info question fields</p></pre>

&nbsp;
## Profile Get
Retrieves a single group profile
```Javascript
meetup.getProfile(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed.)</i></p>
> <pre><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>member_id:</b> The member&#39;s id</p><p><b>created, updated:</b> When this member profile was created and last updated, in milliseconds since the epoch.</p><p><b>role:</b> If applicable, the member&#39;s role in the group (Organizer, Assistant Organizer, Co-organizer, or Event Organizer)</p><p><b>profile_url:</b> Link to the member&#39;s group profile page</p><p><b>member_city:</b> Optional fields parameter for the Member&#39;s city</p><p><b>additional:</b> Additional information supplied by the member</p><p><b>answers:</b> Array of answers to group profile questions. Unanswered questions are returned without the answer field,[object Object]</p><p><b>bio:</b> Member&#39;s &#39;introduction&#39; to the group</p><p><b>photo:</b> The member&#39;s photo if available,[object Object]</p><p><b>title:</b> Title assigned to the member in this group</p><p><b>other_services:</b> Third-party services associated with the member account,[object Object]</p><p><b>site_url, site_name:</b> External site listed by the member</p><p><b>member_state:</b> Optional fields parameter for the Member&#39;s state (when country is us)</p><p><b>name:</b> The member&#39;s name</p><p><b>visited:</b> Member&#39;s last visit to the group site, in milliseconds since the epoch</p><p><b>comment:</b> What this member says about this group</p><p><b>member_country:</b> Optional fields parameter for the Member&#39;s country code</p><p><b>photo_url:</b> Link to the group profile photo of the member</p><p><b>membership_dues:</b> Optional fields parameter for the last payment received for the Group&#39;s membership dues and optionally, the status of the member&#39;s dues for the current billing period if the group has set up recurring membership dues payments. This field is only visible only to the organizer of the group and to the member themselves. Members can not see other member&#39;s membership dues,[object Object]</p><p><b>group:</b> The group this profile belongs to,[object Object]</p><p><b>status:</b> Value may be one of pending, active, blocked, pending_payment</p></pre>

&nbsp;
## oEmbed
oEmbed implementation
```Javascript
meetup.getOEMBed(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(
This method does not require authentication. It requires only a url parameter and responds according to the [OEmbed specification](http://www.oembed.com/). Any of the following base URLs may refer to embeddable content:

* http://www.meetup.com/
* http://meetup.com/
* http://meetu.ps/

An optional maxwidth parameter may be provided.
)</i></p>
> <pre><p><b>*url:</b> url of resource to be embedded</p><p><b>maxwidth:</b> maximum width to display</p></pre>

&nbsp;
## Member Photo Delete
Delete the specified member photo
```Javascript
meetup.deleteMemberPhoto(callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed. Authorized user must be the member owning the photo)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
## Similar groups
Renders a list of similar groups
```Javascript
meetup.getSimilarGroups(callback);
```
<b>Request Parameters</b>
<p><i>(The :urlname path element may be any valid group urlname or domain name.)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
<b>Response</b>
> <pre><p><b>country:</b> Country of the group</p><p><b>city:</b> City of the group</p><p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups,[object Object]</p><p><b>timezone:</b> This represents the universal timezone identifier for the group</p><p><b>link:</b> Link to group on meetup.com</p><p><b>description:</b> Short description of group</p><p><b>lon:</b> Longitude</p><p><b>welcome_message:</b> Optional fields parameter. Returns the Group&#39;s default welcome message if the authenticated member is the organizer of the group</p><p><b>is_simplehtml:</b> Optional field, &#39;true&#39; when the group description has been saved in a simplified HTML format, &#39;false&#39; otherwise.</p><p><b>group_photo:</b> Group photo,[object Object]</p><p><b>photos:</b> A small set of photos from the group,[object Object]</p><p><b>short_link:</b> Optional field, a shorted URL for the group</p><p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p><p><b>contributions:</b> Optional field containing the contribution details of the group,[object Object]</p><p><b>members:</b> Number of Meetup members in this group</p><p><b>state:</b> State of the group, if in US or Canada</p><p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group&#39;s description was saved in simple HTML format, the description field will be an HTML translation of this source</p><p><b>id:</b> Numeric group ID</p><p><b>urlname:</b> Urlname used to identify the group on meetup.com</p><p><b>membership_dues:</b> Optional field, returns membership dues for group if any,[object Object]</p><p><b>lat:</b> Latitude</p><p><b>next_event:</b> The next upcoming event, if the group has one,[object Object]</p><p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p><p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p><p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields,[object Object]</p><p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p><p><b>topics:</b> Optional fields parameter. Returns the group&#39;s topics,[object Object]</p><p><b>created:</b> Time the group was created in milliseconds since the epoch</p><p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p><p><b>organizer:</b> Group&#39;s primary organizer,[object Object]</p><p><b>name:</b> Name of the group</p><p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group,[object Object]</p><p><b>category:</b> The primary category of the group, if the group has one,[object Object]</p><p><b>who:</b> What the group calls its members</p></pre>

&nbsp;
## Photo Delete
Delete specified event photo
```Javascript
meetup.deletePhoto(callback);
```
<b>Request Parameters</b>
<p><i>(Only authorization parameters are needed. Authorized user must be the original poster of the photo or the organizer of the group the photo was posted in)</i></p>
> <pre>No parameters required.</pre>

&nbsp;


<b>Response</b>
> <pre><p><b>country:</b> Country of the group</p><p><b>city:</b> City of the group</p><p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups,[object Object]</p><p><b>timezone:</b> This represents the universal timezone identifier for the group</p><p><b>link:</b> Link to group on meetup.com</p><p><b>description:</b> Short description of group</p><p><b>lon:</b> Longitude</p><p><b>welcome_message:</b> Optional fields parameter. Returns the Group&#39;s default welcome message if the authenticated member is the organizer of the group</p><p><b>is_simplehtml:</b> Optional field, &#39;true&#39; when the group description has been saved in a simplified HTML format, &#39;false&#39; otherwise.</p><p><b>group_photo:</b> Group photo,[object Object]</p><p><b>photos:</b> A small set of photos from the group,[object Object]</p><p><b>short_link:</b> Optional field, a shorted URL for the group</p><p><b>score:</b> A numeric value representing how the relevancy of the group in this search context</p><p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p><p><b>contributions:</b> Optional field containing the contribution details of the group,[object Object]</p><p><b>members:</b> Number of Meetup members in this group</p><p><b>state:</b> State of the group, if in US or Canada</p><p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group&#39;s description was saved in simple HTML format, the description field will be an HTML translation of this source</p><p><b>id:</b> Numeric group ID</p><p><b>urlname:</b> Urlname used to identify the group on meetup.com</p><p><b>membership_dues:</b> Optional field, returns membership dues for group if any,[object Object]</p><p><b>lat:</b> Latitude</p><p><b>next_event:</b> The next upcoming event, if the group has one,[object Object]</p><p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p><p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p><p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields,[object Object]</p><p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p><p><b>topics:</b> Optional fields parameter. Returns the group&#39;s topics,[object Object]</p><p><b>created:</b> Time the group was created in milliseconds since the epoch</p><p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p><p><b>organizer:</b> Group&#39;s primary organizer,[object Object]</p><p><b>name:</b> Name of the group</p><p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group,[object Object]</p><p><b>category:</b> The primary category of the group, if the group has one,[object Object]</p><p><b>who:</b> What the group calls its members</p></pre>

&nbsp;
## Read Notifications
Marks groups of [notifications](/meetup_api/docs/notifications/) as read.
```Javascript
meetup.setNotificationsRead(parameters, callback);
```
<b>Request Parameters</b>
> <pre><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p><p><b>since_id:</b> The id of the newest notification item, typically the first in the list returned by the notifications endpoint</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>read:</b> True or False indicating whether a notification has been read by the person it was sent to</p><p><b>kind:</b> Identifier indicating the kind of notification. These may be one of comment, custom, donation_expire_notice, donation_potential_payment, dues, dues_confirm, dues_trial_notice, event_announce, event_announce_to_orgs, event_announce_untrusted, event_cancel, event_change, event_reminder, external_url, group_announce, group_announce_push, host_ping, join, like, org_approve, photo, photo_tag, reply, rsvp, rsvp_confirm, spot_open, webview_url</p><p><b>link:</b> Link to resource notification was triggered by</p><p><b>photo:</b> A photo related to the notifications. Potentially absent,[object Object]</p><p><b>setting:</b> The setting that controls the member&#39;s preference for receiving sendings of this kind of notification,[object Object]</p><p><b>target:</b> kind specific properties which may be used to navigate back to the source of the notification,[object Object]</p><p><b>important:</b> True or False indicating a notification&#39;s level of importance</p><p><b>photo_type:</b> Type of photo, event or member</p><p><b>self:</b> Information pertaining the authorized member associated with this notification,[object Object]</p><p><b>text:</b> Notification content as text</p><p><b>id:</b> A unique identifier for a notification</p><p><b>updated:</b> The last time the notification was modified, indicated as the time in milliseconds since the epoch</p></pre>

&nbsp;
## Notifications
Returns all recent Meetup notifications for the authorized member. To mark notifications read use [/notifications/read](/meetup_api/docs/notifications/read/) endpoint. To get the authenticated Member&#39;s current unread count, request it in an [HTTP header](/meetup_api/docs/#meta-headers).
```Javascript
meetup.getNotifications(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(No parameters are required)</i></p>
> <pre><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>read:</b> True or False indicating whether a notification has been read by the person it was sent to</p><p><b>kind:</b> Identifier indicating the kind of notification. These may be one of comment, custom, donation_expire_notice, donation_potential_payment, dues, dues_confirm, dues_trial_notice, event_announce, event_announce_to_orgs, event_announce_untrusted, event_cancel, event_change, event_reminder, external_url, group_announce, group_announce_push, host_ping, join, like, org_approve, photo, photo_tag, reply, rsvp, rsvp_confirm, spot_open, webview_url</p><p><b>link:</b> Link to resource notification was triggered by</p><p><b>photo:</b> A photo related to the notifications. Potentially absent,[object Object]</p><p><b>setting:</b> The setting that controls the member&#39;s preference for receiving sendings of this kind of notification,[object Object]</p><p><b>target:</b> kind specific properties which may be used to navigate back to the source of the notification,[object Object]</p><p><b>important:</b> True or False indicating a notification&#39;s level of importance</p><p><b>photo_type:</b> Type of photo, event or member</p><p><b>self:</b> Information pertaining the authorized member associated with this notification,[object Object]</p><p><b>text:</b> Notification content as text</p><p><b>id:</b> A unique identifier for a notification</p><p><b>updated:</b> The last time the notification was modified, indicated as the time in milliseconds since the epoch</p></pre>

&nbsp;
## Group Topics Remove
Disassociates topics with a given Meetup Group. Limited to organizers of the group. OAuth authenticated requests require an additional [group_edit](/meetup_api/auth/#oauth2-scopes) permission.
```Javascript
meetup.deleteTopics(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(Groups must have at one topic. Attempts to remove all topics will result in a failed request)</i></p>
> <pre><p><b>*topic_id:</b> Comma-delimited list of topic ids to disassociate with group</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>country:</b> Country of the group</p><p><b>city:</b> City of the group</p><p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups,[object Object]</p><p><b>timezone:</b> This represents the universal timezone identifier for the group</p><p><b>link:</b> Link to group on meetup.com</p><p><b>description:</b> Short description of group</p><p><b>lon:</b> Longitude</p><p><b>welcome_message:</b> Optional fields parameter. Returns the Group&#39;s default welcome message if the authenticated member is the organizer of the group</p><p><b>is_simplehtml:</b> Optional field, &#39;true&#39; when the group description has been saved in a simplified HTML format, &#39;false&#39; otherwise.</p><p><b>group_photo:</b> Group photo,[object Object]</p><p><b>photos:</b> A small set of photos from the group,[object Object]</p><p><b>short_link:</b> Optional field, a shorted URL for the group</p><p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p><p><b>contributions:</b> Optional field containing the contribution details of the group,[object Object]</p><p><b>members:</b> Number of Meetup members in this group</p><p><b>state:</b> State of the group, if in US or Canada</p><p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group&#39;s description was saved in simple HTML format, the description field will be an HTML translation of this source</p><p><b>id:</b> Numeric group ID</p><p><b>urlname:</b> Urlname used to identify the group on meetup.com</p><p><b>membership_dues:</b> Optional field, returns membership dues for group if any,[object Object]</p><p><b>lat:</b> Latitude</p><p><b>next_event:</b> The next upcoming event, if the group has one,[object Object]</p><p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p><p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p><p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields,[object Object]</p><p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p><p><b>topics:</b> Optional fields parameter. Returns the group&#39;s topics,[object Object]</p><p><b>created:</b> Time the group was created in milliseconds since the epoch</p><p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p><p><b>organizer:</b> Group&#39;s primary organizer,[object Object]</p><p><b>name:</b> Name of the group</p><p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group,[object Object]</p><p><b>category:</b> The primary category of the group, if the group has one,[object Object]</p><p><b>who:</b> What the group calls its members</p></pre>

&nbsp;
## Group Topics Add
Associates topics with a given Meetup Group. Limited to organizers of the group. OAuth authenticated requests require an additional [group_edit](/meetup_api/auth/#oauth2-scopes) permission.
```Javascript
meetup.postTopics(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(A group can have at most 15 topics)</i></p>
> <pre><p><b>*topic_id:</b> Comma-delimited list of topic ids to associate with group</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>country:</b> Country of the group</p><p><b>city:</b> City of the group</p><p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups,[object Object]</p><p><b>timezone:</b> This represents the universal timezone identifier for the group</p><p><b>link:</b> Link to group on meetup.com</p><p><b>description:</b> Short description of group</p><p><b>lon:</b> Longitude</p><p><b>welcome_message:</b> Optional fields parameter. Returns the Group&#39;s default welcome message if the authenticated member is the organizer of the group</p><p><b>is_simplehtml:</b> Optional field, &#39;true&#39; when the group description has been saved in a simplified HTML format, &#39;false&#39; otherwise.</p><p><b>group_photo:</b> Group photo,[object Object]</p><p><b>photos:</b> A small set of photos from the group,[object Object]</p><p><b>short_link:</b> Optional field, a shorted URL for the group</p><p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p><p><b>contributions:</b> Optional field containing the contribution details of the group,[object Object]</p><p><b>members:</b> Number of Meetup members in this group</p><p><b>state:</b> State of the group, if in US or Canada</p><p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group&#39;s description was saved in simple HTML format, the description field will be an HTML translation of this source</p><p><b>id:</b> Numeric group ID</p><p><b>urlname:</b> Urlname used to identify the group on meetup.com</p><p><b>membership_dues:</b> Optional field, returns membership dues for group if any,[object Object]</p><p><b>lat:</b> Latitude</p><p><b>next_event:</b> The next upcoming event, if the group has one,[object Object]</p><p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p><p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p><p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields,[object Object]</p><p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p><p><b>topics:</b> Optional fields parameter. Returns the group&#39;s topics,[object Object]</p><p><b>created:</b> Time the group was created in milliseconds since the epoch</p><p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p><p><b>organizer:</b> Group&#39;s primary organizer,[object Object]</p><p><b>name:</b> Name of the group</p><p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group,[object Object]</p><p><b>category:</b> The primary category of the group, if the group has one,[object Object]</p><p><b>who:</b> What the group calls its members</p></pre>

&nbsp;
## Group Edit
Allows organizers to edit their Meetup group information. To change group topics, see the [add](/meetup_api/docs/:urlname/topics/#add) and [remove](/meetup_api/docs/:urlname/topics/#remove) topics endpoints. To change group photo use the [Group photo upload](/meetup_api/docs/2/group_photo/#create) endpoint. OAuth authenticated requests require an additional [group_edit](/meetup_api/auth/#oauth2-scopes) permission.
```Javascript
meetup.editGroup(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(All parameters are optional.)</i></p>
> <pre><p><b>zip:</b> The ZIP code of the city</p><p><b>country:</b> The ISO_3166-1 country code for the country which contains the city</p><p><b>list_mode:</b> Defines policy for who can post to the group mailing list. May be one of &#39;open&#39; meaning any Member can post, &#39;off&#39; meaning no one can post, &#39;moderated&#39; meaning messages must be approved, or &#39;orgs_only&#39; meaning only organizers may post to the list</p><p><b>dryrun:</b> Boolean parameter that will cause this endpoint to apply all validation rules without actually saving changes in which case the response will only reflect the group&#39;s current attributes</p><p><b>ga_code:</b> Google Analytics code for group</p><p><b>remove_topics:</b> Comma-delimited list of topic ids to disassociate with group</p><p><b>visibility:</b> Restricts group visibility for non-members. May be one of &#39;public&#39;, &#39;public_limited&#39; or &#39;members&#39;. Note, the &#39;members&#39; option is only available to groups that already have &#39;members&#39; visibility</p><p><b>question_{index}:</b> A new profile question defined in the order of index provided in the request parameter name</p><p><b>photo_req:</b> Indicates that a member must provide a photo before joining. Expects true or false values</p><p><b>description:</b> Summary of what the Meetup group is about in simple HTML format</p><p><b>questions_req:</b> Indicates that provide questions are required before joining. Expects true or false values</p><p><b>welcome_message:</b> Message sent to members after they join. Can be at most 2000 characters</p><p><b>join_mode:</b> Controls how member&#39;s are let into the group. May be one of &#39;open&#39; meaning any Meetup member my join, &#39;closed&#39; meaning group is not currently accepting new members, or &#39;approval&#39; meaning members must be approved by an organizer. Note, the &#39;closed&#39; options is only available to groups that already have a &#39;closed&#39; join_mode</p><p><b>list_addr:</b> Mailing list prefix. By default this is the Group&#39;s urlname.</p><p><b>add_topics:</b> Comma-delimited list of topic ids to associate with group</p><p><b>{service}_uri:</b> A URI for a social network service. Service must be one of facebook, flickr, linkedin, other, tumblr, twitter</p><p><b>name:</b> Display name of the group. Can be at most 60 characters</p><p><b>question_edit_{id}:</b> Edits a current profile question identified by an id in the parameter name. The index updated index should also be encoded in the parameter name. To delete a question, set this to an empty string. Groups that require profile questions must have at least one question</p><p><b>urlname:</b> Name used for the groups web address on meetup.com. Must be between 6 and 60 characters</p><p><b>who:</b> What members of the group will be called. Can be at most 32 characters</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>country:</b> Country of the group</p><p><b>city:</b> City of the group</p><p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups,[object Object]</p><p><b>timezone:</b> This represents the universal timezone identifier for the group</p><p><b>link:</b> Link to group on meetup.com</p><p><b>description:</b> Short description of group</p><p><b>lon:</b> Longitude</p><p><b>welcome_message:</b> Optional fields parameter. Returns the Group&#39;s default welcome message if the authenticated member is the organizer of the group</p><p><b>is_simplehtml:</b> Optional field, &#39;true&#39; when the group description has been saved in a simplified HTML format, &#39;false&#39; otherwise.</p><p><b>group_photo:</b> Group photo,[object Object]</p><p><b>photos:</b> A small set of photos from the group,[object Object]</p><p><b>short_link:</b> Optional field, a shorted URL for the group</p><p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p><p><b>contributions:</b> Optional field containing the contribution details of the group,[object Object]</p><p><b>members:</b> Number of Meetup members in this group</p><p><b>state:</b> State of the group, if in US or Canada</p><p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group&#39;s description was saved in simple HTML format, the description field will be an HTML translation of this source</p><p><b>id:</b> Numeric group ID</p><p><b>urlname:</b> Urlname used to identify the group on meetup.com</p><p><b>membership_dues:</b> Optional field, returns membership dues for group if any,[object Object]</p><p><b>lat:</b> Latitude</p><p><b>next_event:</b> The next upcoming event, if the group has one,[object Object]</p><p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p><p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p><p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields,[object Object]</p><p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p><p><b>topics:</b> Optional fields parameter. Returns the group&#39;s topics,[object Object]</p><p><b>created:</b> Time the group was created in milliseconds since the epoch</p><p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p><p><b>organizer:</b> Group&#39;s primary organizer,[object Object]</p><p><b>name:</b> Name of the group</p><p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group,[object Object]</p><p><b>category:</b> The primary category of the group, if the group has one,[object Object]</p><p><b>who:</b> What the group calls its members</p></pre>

&nbsp;
## Get Group
Fetches a Meetup Group by urlname
```Javascript
meetup.getGroup(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(Only the path param :urlname is required)</i></p>
> <pre><p><b>fields:</b> A comma-delimited list of optional fields to append to the response</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>country:</b> Country of the group</p><p><b>city:</b> City of the group</p><p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups,[object Object]</p><p><b>timezone:</b> This represents the universal timezone identifier for the group</p><p><b>link:</b> Link to group on meetup.com</p><p><b>description:</b> Short description of group</p><p><b>lon:</b> Longitude</p><p><b>welcome_message:</b> Optional fields parameter. Returns the Group&#39;s default welcome message if the authenticated member is the organizer of the group</p><p><b>is_simplehtml:</b> Optional field, &#39;true&#39; when the group description has been saved in a simplified HTML format, &#39;false&#39; otherwise.</p><p><b>group_photo:</b> Group photo,[object Object]</p><p><b>photos:</b> A small set of photos from the group,[object Object]</p><p><b>short_link:</b> Optional field, a shorted URL for the group</p><p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p><p><b>contributions:</b> Optional field containing the contribution details of the group,[object Object]</p><p><b>members:</b> Number of Meetup members in this group</p><p><b>state:</b> State of the group, if in US or Canada</p><p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group&#39;s description was saved in simple HTML format, the description field will be an HTML translation of this source</p><p><b>id:</b> Numeric group ID</p><p><b>urlname:</b> Urlname used to identify the group on meetup.com</p><p><b>membership_dues:</b> Optional field, returns membership dues for group if any,[object Object]</p><p><b>lat:</b> Latitude</p><p><b>next_event:</b> The next upcoming event, if the group has one,[object Object]</p><p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p><p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p><p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields,[object Object]</p><p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p><p><b>topics:</b> Optional fields parameter. Returns the group&#39;s topics,[object Object]</p><p><b>created:</b> Time the group was created in milliseconds since the epoch</p><p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p><p><b>organizer:</b> Group&#39;s primary organizer,[object Object]</p><p><b>name:</b> Name of the group</p><p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group,[object Object]</p><p><b>category:</b> The primary category of the group, if the group has one,[object Object]</p><p><b>who:</b> What the group calls its members</p></pre>

&nbsp;
## API Status
Returns the current API service status
```Javascript
meetup.getStatus(callback);
```
<b>Request Parameters</b>
<p><i>(No parameters are needed)</i></p>
> <pre>No parameters required.</pre>

&nbsp;
<b>Response</b>
> <pre><p><b>message:</b> A human displayable message</p><p><b>status:</b> May be one of &#39;ok&#39;, &#39;notice&#39;, or &#39;unavailable&#39;</p></pre>

&nbsp;

<b>Response</b>
> <pre><p><b>country:</b> Country of the group</p><p><b>city:</b> City of the group</p><p><b>similar_groups:</b> Optional fields parameter. Returns up to 5 groups similar to this groups,[object Object]</p><p><b>timezone:</b> This represents the universal timezone identifier for the group</p><p><b>link:</b> Link to group on meetup.com</p><p><b>description:</b> Short description of group</p><p><b>lon:</b> Longitude</p><p><b>welcome_message:</b> Optional fields parameter. Returns the Group&#39;s default welcome message if the authenticated member is the organizer of the group</p><p><b>is_simplehtml:</b> Optional field, &#39;true&#39; when the group description has been saved in a simplified HTML format, &#39;false&#39; otherwise.</p><p><b>group_photo:</b> Group photo,[object Object]</p><p><b>photos:</b> A small set of photos from the group,[object Object]</p><p><b>short_link:</b> Optional field, a shorted URL for the group</p><p><b>score:</b> A numeric value representing how the relevancy of the group in this search context</p><p><b>join_mode:</b> Who can join this group and how. One of approval, closed, open</p><p><b>contributions:</b> Optional field containing the contribution details of the group,[object Object]</p><p><b>members:</b> Number of Meetup members in this group</p><p><b>state:</b> State of the group, if in US or Canada</p><p><b>simple_html_description:</b> Description of the group, in simple HTML source format. If this group&#39;s description was saved in simple HTML format, the description field will be an HTML translation of this source</p><p><b>id:</b> Numeric group ID</p><p><b>urlname:</b> Urlname used to identify the group on meetup.com</p><p><b>membership_dues:</b> Optional field, returns membership dues for group if any,[object Object]</p><p><b>lat:</b> Latitude</p><p><b>next_event:</b> The next upcoming event, if the group has one,[object Object]</p><p><b>list_mode:</b> Optional fields parameter representing the policy for who can post the group mailing list. One of moderated, off, open, orgs_only</p><p><b>ga_code:</b> Optional field return the Google Analytics code for the group. Only members that can edit group settings can see this</p><p><b>join_info:</b> Optional field, lists any questions requested when joining and required fields,[object Object]</p><p><b>visibility:</b> Who can see this group. One of members, public or public_limited</p><p><b>topics:</b> Optional fields parameter. Returns the group&#39;s topics,[object Object]</p><p><b>created:</b> Time the group was created in milliseconds since the epoch</p><p><b>list_addr:</b> Optional field returning list address prefix. List mail will be {list_addr}-list@meetup.com. Announce email will be {list_addr}-announce@meetup.com. You must be a member of the group to see this</p><p><b>organizer:</b> Group&#39;s primary organizer,[object Object]</p><p><b>name:</b> Name of the group</p><p><b>self:</b> Optional field, contains details specific to the authorized user if an active member of this group,[object Object]</p><p><b>category:</b> The primary category of the group, if the group has one,[object Object]</p><p><b>who:</b> What the group calls its members</p></pre>

&nbsp;
## Comments
API method for accessing meetup group comments
```Javascript
meetup.getComments(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request.)</i></p>
> <pre><p><b>*topic, groupnum:</b> Return comments for the group with given topic and number</p><p><b>*group_id:</b> Return comments in groups with these ID numbers [separated by commas]</p><p><b>*group_urlname:</b> Return comments for the group with this custom URL path</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>ctime:</b> the date the comment was posted</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>lat,lon:</b> Latitude and longitude coordinates of the members reported city</p><p><b>country,city,state:</b> Country, City, (and for the US, State) the member has provided</p><p><b>created:</b> The time and date that the comment was created</p><p><b>link:</b> Link to the members profile page</p><p><b>name:</b> The name of the member that posted the comment</p><p><b>comment:</b> Text of the comment that was posted</p><p><b>photo_url:</b> Link to the profile photo of the member</p></pre>

&nbsp;
## Photo Album2
This method creates photo albums within a Meetup group
```Javascript
meetup.postPhotoAlbum(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(All of the required parameters must be supplied with the request, which must be an HTTP POST. The currently authenticated user must be an organizer (main, assistant, or co-) of the specified group)</i></p>
> <pre><p><b>*group_id:</b> Group to create the album in</p><p><b>*title:</b>  Title of the new album</p></pre>

&nbsp;
## Membership Decline
Declines one or more requests for group membership
```Javascript
meetup.membershipDecline(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The :urlname path element may be any valid group urlname or domain name. To get a list of pending members, as an organizer, you can request the status `pending` in the [/2/profiles](/meetup_api/docs/2/profiles/#params) method.)</i></p>
> <pre><p><b>member:</b> Comma-delimited numeric pending member IDs. The maximum allowed is 200</p><p><b>anon:</b> Optional Boolean value indicating whether your email should be revealed to the members. Default is false.</p><p><b>send_copy:</b> Optional Boolean value indicating whether or to send a copy to the member issuing the decline. Default is true</p><p><b>explanation:</b> Optional explanation to send to the members being declined. Max message size is 2000</p><p><b>ban:</b> Optional Boolean value indicating whether or not to ban the member in the future. Default is false</p></pre>

&nbsp;
## Photos
This method returns photos by member, group, album, event, photo ID, or tagged member.
```Javascript
meetup.getStreamPhotos(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request.)</i></p>
> <pre><p><b>*photo_id:</b> Photo IDs, separated by commas</p><p><b>*group_urlname:</b> Group urlnames, separated by commas</p><p><b>*event_id:</b> Event ids, separated by commas. These may contain alphanumeric autoscheduled event ids, only photos of reified events will be returned</p><p><b>*tagged:</b> Tagged with members with these IDs, separated by commas</p><p><b>*photo_album_id:</b> Photo Album IDs, separated by commas</p><p><b>*member_id:</b> Uploaded by members with these IDs, separated by commas</p><p><b>time:</b> Return photos uploaded within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as &#34;1m&#34; for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above).</p><p><b>fields:</b> comma-delimited optional response properties such as member_country, member_city, member_state, and self</p><p><b>*group_id:</b> Group IDs, separated by commas</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>time:</b> creation date and time</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>comment_count:</b> Optional fields parameter. When requested, this returns the number of comments made about this photo</p><p><b>site_link:</b> URL for photo in photo album on meetup.com, available when requested in the fields parameter</p><p><b>highres_link:</b> URL for the photo at its maximum size</p><p><b>photo_id:</b> Unique identifier of the photo</p><p><b>created:</b> Created time in milliseconds since the epoch</p><p><b>member_photo:</b> Optional member photo of the uploading member,[object Object]</p><p><b>caption:</b> Photo caption</p><p><b>thumb_link:</b> URL for a thumbnail the photo</p><p><b>photo_album:</b> -,[object Object]</p><p><b>member:</b> Member that uploaded the photo,[object Object]</p><p><b>self:</b> Optional field, contains details specific to the authorized user,[object Object]</p><p><b>photo_link:</b> URL for a standard size of the photo</p><p><b>updated:</b> Last updated time in milliseconds since the epoch</p></pre>

&nbsp;
## Membership Approval
Approves one or more requests for group membership
```Javascript
meetup.membershipApproval(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The :urlname path element may be any valid group urlname or domain name. If you need access to your group&#39;s welcome message, you can access it from the [/2/groups](/meetup_api/docs/2/groups/#response) method, providing a value of `welcome_message` for the fields parameter. To get a list of pending members, as an organizer, you can request the status `pending` in the [/2/profiles](/meetup_api/docs/2/profiles/#params) method.)</i></p>
> <pre><p><b>member:</b> Comma-delimited numeric pending member IDs. The maximum allowed is 200</p><p><b>welcome_message:</b> Optional message to send to the members being approved. If not provided, the groups default welcome message will be sent. Max message size is 2000</p><p><b>send_copy:</b> Optional Boolean value indicating whether or not the org should receive a copy of the message sent to the approved members</p></pre>

&nbsp;
## Photo Albums
This method returns photo albums associated with Meetup groups. To create albums, see the corresponding write method.
```Javascript
meetup.getPhotoAlbums(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request.)</i></p>
> <pre><p><b>*photo_album_id:</b> Return albums with these IDs, separated by commas</p><p><b>*group_id:</b> Return albums in groups with these ID, separated by commas</p><p><b>*event_id:</b> Return photo albums for these event ids, separated by commas</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>time:</b> creation date and time</p><p><b>title:</b> title of the album</p><p><b>updated:</b> album updated field</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>photo_album_id:</b> Unique identifier of the album</p><p><b>photo_count:</b> Number of photos in the album</p><p><b>event_id:</b> Event ID if this is an event photo album</p><p><b>group_id:</b> ID of the group that created the album</p><p><b>ordering:</b> If a custom ordering is defined, a list of photo IDs</p><p><b>created:</b> Created time in milliseconds since the epoch</p><p><b>title:</b> Photo album title</p><p><b>album_photo:</b> Selected photo from the album to display in listings,[object Object]</p><p><b>updated:</b> Last updated time in milliseconds since the epoch</p></pre>

&nbsp;
## Photo Comment
This method posts comments that appear below photos
```Javascript
meetup.postPhotoComment(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(All of the required parameters must be supplied with the request, which must be an HTTP POST. The currently authenticated user must be a member of the group hosting the photo)</i></p>
> <pre><p><b>*photo_id:</b> The photo related to this comment.</p><p><b>*comment:</b> The comment text</p></pre>

&nbsp;
## Photo Comments
This method returns comments on meetup photos. To post messages, see the corresponding write method
```Javascript
meetup.getPhotoComments(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameters must be supplied by the request.)</i></p>
> <pre><p><b>member_id:</b> Return comments for the given member_ids, separated by commas. The member ids must match up with one of the provided photo ids</p><p><b>*photo_id:</b> Return comments on these photos, separated by commas</p><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>name:</b> the name of the member</p><p><b>time:</b> Order by the time that each comment was posted</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>photo_comment_id:</b> Unique identifier for this comment </p><p><b>photo_id:</b> Photo ID where the comment was posted</p><p><b>created:</b>  The time and date that the comment was posted, in milliseconds since the epoch</p><p><b>member_photo:</b> If the optional &#34;fields&#34; parameter contains &#34;member_photo&#34;, the member photo associated with the comment,[object Object]</p><p><b>member:</b> Author of comment,[object Object]</p><p><b>comment:</b> Text of the comment that was posted</p></pre>

&nbsp;
## Members
API method for accessing members of Meetup Groups
```Javascript
meetup.getMembers(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request. If any of the groups you specify are private, you will not see its members listed in the result set unless you are a member of that group.)</i></p>
> <pre><p><b>*topic,groupnum:</b> Return members for the group with given topic and number</p><p><b>*group_urlname:</b> Return members for the group with the given custom URL path</p><p><b>*member_id:</b> Return the member with this ID</p><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output.</p><p><b>*group_id:</b> Return members in groups with these ID numbers, separated by commas</p><p><b>*service:</b> Match users by the external services they&#39;ve linked to their member account, specified as &#34;servicename:identifier&#34;. For example, &#34;service=twitter:@MeetupAPI&#34; finds any member account that lists @MeetupAPI as its Twitter name (none, currently). You can query against several at a time by separating them with commas. Facebook identifiers should be provided as numeric values</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>name:</b> the name of the member (default order)</p><p><b>visited:</b> member&#39;s most recent activity</p><p><b>joined:</b> time member joined Meetup</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>birthday:</b> If the authorized is the current member, the member&#39;s birthday based on provided information,[object Object]</p><p><b>gender:</b> Optional fields parameter. Members can only see their own gender. May be one of other, none, female, male</p><p><b>link:</b> URL to the member&#39;s profile page on meetup.com</p><p><b>bio:</b> A description of the member</p><p><b>privacy:</b> Optional fields parameter. Defines preferences for visibility of certain attributes only returned for the authenticated member,[object Object]</p><p><b>photos:</b> List of all the member&#39;s photos returned as an array of the representation of the photo property</p><p><b>messagable:</b> Returned when the &#34;fields&#34; parameter is set to &#34;messaging_pref&#34;. Returns &#34;true&#34; if the authenticated member can message them, &#34;false&#34; otherwise.</p><p><b>other_services:</b> Third-party services associated with the member account,[object Object]</p><p><b>id:</b> The member&#39;s id</p><p><b>photo_url:</b> Link to the profile photo of the member</p><p><b>lang:</b> The member&#39;s current language preference. Returned only when the member in the response matches the authenticated member</p><p><b>hometown:</b> Hometown of member</p><p><b>topics:</b> A sampling of 50 topics this member has subscribed to. Only appears if the queried user has not hidden them, or if the authenticated and queried user are the same,[object Object]</p><p><b>joined:</b> Date and time a member joined in milliseconds since the epoch</p><p><b>photo:</b> The member&#39;s photo if available,[object Object]</p><p><b>reachable:</b> Optional fields parameter. If querying by group and the authorized member is an organizer the member&#39;s group, this will return false when the member&#39;s email address is known to bounce and true otherwise</p><p><b>lat, lon:</b> Latitude and longitude coordinates of the members reported city</p><p><b>membership_count:</b> Optional field indicating the number of active memberships this member has. If the member has a hidden group preference, this will return 0.</p><p><b>facebook_connection:</b> Optional response field. Only returned for the members matching the authenticated member if the authenticated member has connected their Facebook account to their Meetup account,[object Object]</p><p><b>name:</b> The member&#39;s name</p><p><b>visited:</b> Date and time of member&#39;s last activity in milliseconds since the epoch</p><p><b>self:</b> Optional field, details particular to the authorized user.,[object Object]</p><p><b>country, city, state:</b> Country, City, (and for the US, State) the member has provided</p><p><b>messaging_pref:</b> Returned when the &#34;fields&#34; parameter is set to &#34;messaging_pref&#34;. This specifies the members preference for being contacted from members on the site. Possible values are &#34;orgs_only&#34;, &#34;groups_only&#34;, &#34;all_members&#34;</p></pre>

&nbsp;
## Chunked HTTP Photo Stream

This method serves photo notifications using
[chunked encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding)
to maintian a persistent connection with a client. The connection will only be
terminiated for server maintenance or a connection error. It is suitable for
low-level HTTP clients rather than web browsers.
      
```Javascript
meetup.getStreamPhotos(parameters, callback);
```
<b>Request Parameters</b>
> <pre><p><b>since_mtime:</b> Return recent photos with an mtime greater then the supplied time, in millisends since the epoch</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p></pre>

&nbsp;
## RSVPs
Query for Event RSVPs by event
```Javascript
meetup.getRSVPs(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request.)</i></p>
> <pre><p><b>fields:</b> Parameter for requesting optional response properties, set to other_services for a list of third party services</p><p><b>rsvp:</b> Filters response on RSVP status. &#34;yes&#34; if member RSVP&#39;d yes otherwise &#34;no&#34;</p><p><b>*event_id:</b> Multiple alphanumeric ids may be separated with commas</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>name:</b> the name of the attendee</p><p><b>event:</b> the id or time of the event</p><p><b>social:</b> social connections of the authenticated member</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p><p><b>comments:</b> The message that the member provided when RSVP was made</p><p><b>created:</b> Creation time of the RSVP, in milliseconds since the epoch.</p><p><b>member_photo:</b> The RSVPing member&#39;s photo if available,[object Object]</p><p><b>answers:</b> List of answers to event survey questions asked when the member RSVP&#39;d in the order asked, only available to organizers and assistant organizers. By default, this field returns a list of strings answers. You can request more structured answer info including the time the answer was updated, by setting fields=answer_info in the request,[object Object]</p><p><b>rsvp_id:</b> The RSVP id</p><p><b>mtime:</b> Last modified time of the RSVP, in milliseconds since the epoch.</p><p><b>watching:</b> if the current member choose to watch and event for open spot notifications, their response will be waitlist and watching will be true</p><p><b>pay_status:</b> The RSVPer&#39;s payment status if the event has an associated fee. Returned only for organizers when &#39;pay_status&#39; is requested with the fields parameter. This may be one of &#39;none&#39;, &#39;paid&#39;, &#39;partially_paid&#39;, &#39;payment_pending&#39;, &#39;echeck_pending&#39;, &#39;refund_pending&#39;, &#39;partially_refunded&#39;, &#39;refunded&#39;.</p><p><b>response:</b> &#34;yes&#34;, &#34;no&#34;, &#34;waitlist&#34; or &#34;yes_pending_payment&#34; which is the response returned after RSVPing &#34;yes&#34; to an event that requires payment.</p><p><b>guests:</b> Number of guests the RSVP&#39;d member will be bringing</p><p><b>host:</b> Optional field, `true` if RSVP is for an event host</p><p><b>member:</b> Member who RSVP&#39;d,[object Object]</p><p><b>event:</b> The event associated with the RSVP,[object Object]</p><p><b>group:</b> Group hosting the event,[object Object]</p></pre>

&nbsp;
## RSVP Create/Update
Creates or updates an existing RSVP
```Javascript
meetup.postRSVP(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request.

The RSVP is recorded for the currently authenticated member account, unless a member_id is supplied, in which case the authenticated member must have permissions to edit the event or a host.

Member&#39;s RSVP&#39;ing as themselves may supply answers to a Meetup event&#39;s survey questions by supplying answers as request parameters corresponding to question ids in the format `answer_{question_id}`. To discover available Meetup event survey questions, supply the [Events 2](/meetup_api/docs/2/events/) method with the &#39;fields&#39; parameter set to &#39;survey_questions&#39;.

Repeated attempts to RSVP to the same event given the same member credentials will result in an update to previous RSVP. The state of the event may or may not allow for this update to occur depending on the organizer-defined constraints and pre-requisites for the event.

Note: waitlist responses may be coerced into yes responses when there is space available and yes responses may be coerced into waitlist response when space is not.

If the event requires payment you are required to send an &#34;agree_to_refund&#34; parameter set to the true or false. This represents the authorized members agreement to understanding the event&#39;s refund policy.
)</i></p>
> <pre><p><b>*rsvp:</b> The RSVP setting - value must be either &#34;yes&#34;, &#34;no&#34; or &#34;waitlist&#34;</p><p><b>member_id:</b>  Organizers and event hosts may RSVP on behalf of a member by specifying an ID here. As when editing RSVPs on the site, organizers may enter a &#34;yes&#34; for a member even if the event requires payment.</p><p><b>comments:</b> A comment to post along with the RSVP</p><p><b>*event_id:</b> The event that you are RSVP&#39;ing to</p><p><b>guests:</b> Number of guests also coming to the event.</p><p><b>opt_to_pay:</b> For events with fees, the authorized member may opt to pay as part of the RSVP request. This may be set to true or false</p><p><b>answer_{qid}:</b> Answers to event survey questions. Answers may not be longer than 250 characters. Organizers and hosts my not edit or create answers on behalf of members</p><p><b>agree_to_refund:</b> For events with fees, the authorized member must agree to the event&#39;s refund policy. This must be set to either true or false</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p><p><b>comments:</b> The message that the member provided when RSVP was made</p><p><b>payment_redirect:</b> If the event RSVP&#39;d to requires online payment and a yes response was accepted, this field will contain a payment URL you should redirect the authenticated member to in order to complete the online payment</p><p><b>created:</b> Creation time of the RSVP, in milliseconds since the epoch.</p><p><b>member_photo:</b> Rsvping Member&#39;s photo,[object Object]</p><p><b>answers:</b> List of answers to event survey questions asked when the member RSVP&#39;d in the order asked, only available to organizers and assistant organizers. By default, this field returns a list of strings answers. You can request more structured answer info including the time the answer was updated, by setting fields=answer_info in the request,[object Object]</p><p><b>rsvp_id:</b> The RSVP id</p><p><b>mtime:</b> Last modified time of the RSVP, in milliseconds since the epoch.</p><p><b>watching:</b> if the current member choose to watch and event for open spot notifications, their response will be waitlist and watching will be true</p><p><b>pay_status:</b> The RSVPer&#39;s payment status if the event has an associated fee. Returned only for organizers when &#39;pay_status&#39; is requested with the fields parameter. This may be one of &#39;none&#39;, &#39;paid&#39;, &#39;partially_paid&#39;, &#39;payment_pending&#39;, &#39;echeck_pending&#39;, &#39;refund_pending&#39;, &#39;partially_refunded&#39;, &#39;refunded&#39;.</p><p><b>response:</b> &#34;yes&#34;, &#34;no&#34;, &#34;waitlist&#34; or &#34;yes_pending_payment&#34; which is the response returned after RSVPing &#34;yes&#34; to an event that requires payment.</p><p><b>tallies:</b> The current set of counts for RSVPs,[object Object]</p><p><b>host:</b> Optional field, `true` if RSVP is for an event host</p><p><b>member:</b> Member who RSVP&#39;d,[object Object]</p><p><b>guests:</b> Number of guests the RSVP&#39;d member will be bringing</p><p><b>event:</b> The event associated with the RSVP,[object Object]</p><p><b>group:</b> Group hosting the event,[object Object]</p></pre>

&nbsp;
## WebSocket Photo Stream

For browsers that support it, [WebSockets](http://dev.w3.org/html5/websockets/) is a more
efficient alternative to the long-polling stream. This is a **push only** endpoint and will discard
any messages received from the client after the socket is open.

Because browser support for WebSockets is limited, we recommend that you consume this stream
through the [must.js](https://github.com/meetup/must.js#readme) client, which can fallback to long-polling.
    
```Javascript
meetup.getStreamPhotos(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The full url for this method is **`ws://stream.meetup.com/2/photos`**)</i></p>
> <pre><p><b>since_mtime:</b> Return recent photos with an mtime greater then the supplied time, in millisends since the epoch</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p></pre>

&nbsp;
## Topic Categories
Returns a list of Meetup topic categories
```Javascript
meetup.getTopicCategories(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(No parameters required parameters)</i></p>
> <pre><p><b>fields:</b> Parameter for requesting optional response properties</p><p><b>lat,lon,radius:</b> Use a given lat/lon/radius (miles) to search best_topics for instead of using the member&#39;s lat/lon.  When present, all three are required.</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>shortname:</b> (default order) ascending</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>best_topics:</b> Optional fields parameter representing the best topic matches for the category,[object Object]</p><p><b>icon:</b> An icon representing the category,[object Object]</p><p><b>name:</b> Display name of the category</p><p><b>photo:</b> A photo representing the category,[object Object]</p><p><b>topic:</b> A topic linked to the category,[object Object]</p><p><b>category_ids:</b> list of category ids associated with this topic category</p><p><b>shortname:</b> String identifier of the category</p></pre>

&nbsp;
## Long-Polling RSVP Stream

This [long-polling](http://en.wikipedia.org/wiki/Comet_%28programming%29#Script_tag_long_polling) 
stream can be easily consumed using JavaScript in any modern browser. RSVP
notifications are received when they happen, or as soon as your script finishes handling its
last notification.
```Javascript
meetup.getRSVPs(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(These parameters are set automatically by Meetup&#39;s [must.js](https://github.com/meetup/must.js#readme) client.)</i></p>
> <pre><p><b>*callback:</b> Name of a function to be called with an array of RSVP notification objects. If this 
parameter is not supplied, the chunked stream is joined instead.</p><p><b>since_mtime:</b> Should be supplied for all but the first polling request, so that any missed notifications are can be sent in an immediate response</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p><p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>venue:</b> Venue, if public,[object Object]</p><p><b>response:</b> &#34;yes&#34; or &#34;no&#34;</p><p><b>guests:</b> Number of guests the member is bringing</p><p><b>member:</b> Member who RSVP&#39;d,[object Object]</p><p><b>rsvp_id:</b> Unique numeric identifier</p><p><b>event:</b> Event for the RSVP,[object Object]</p><p><b>mtime:</b> Last modified time of this RSVP, in milliseconds since the epoch</p><p><b>group:</b> Group hosting the event,[object Object]</p></pre>

&nbsp;
## Chunked HTTP Event Comments Stream

Live HTTP stream of Event Comments  within public meetup groups. This method uses [chunked
transfer encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding)
to maintain a persistent connection with the client. This connection will only be
terminated for server maintenance or a connection error.
    
```Javascript
meetup.getEventComments(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(This method does not require authentication, or any parameters. Applications should
                           only need a single connection to the stream, and at most 10 connections are allowed
                           per client IP address.)</i></p>
> <pre><p><b>since_mtime:</b> Return recent Event Comments with an mtime greater than the supplied time, in milliseconds since the epoch</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p><p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p></pre>

&nbsp;
## WebSockets Event Comments Stream

For browsers that support it, [WebSockets](http://dev.w3.org/html5/websockets/) is a more
efficient alternative to the long-polling stream. This is a **push only** endpoint and will discard
any messages received from the client after the socket is open.

Because browser support for WebSockets is limited, we recommend that you consume this stream
through the [must.js](https://github.com/meetup/must.js#readme) client, which can fallback to long-polling.
    
```Javascript
meetup.getStreamEventComments(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The full URL for this method is **`ws://stream.meetup.com/2/event_comments`**)</i></p>
> <pre><p><b>since_mtime:</b> Return recent Event Comments with an mtime greater than the supplied time, in milliseconds since the epoch</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p><p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p></pre>

&nbsp;
## Long-Polling Event Comments Stream

This [long-polling](http://en.wikipedia.org/wiki/Comet_%28programming%29#Script_tag_long_polling)
stream can be easily consumed using JavaScript in any modern browser. Event Comment
notifications are received when they happen, or as soon as your script finishes handling its
last notification.
```Javascript
meetup.getEventComments(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(These parameters are set automatically by Meetup&#39;s [must.js](https://github.com/meetup/must.js#readme) client.)</i></p>
> <pre><p><b>*callback:</b> Name of a function to be called with an array of Event Comment notification objects. If this
parameter is not supplied, the chunked stream is joined instead.</p><p><b>since_mtime:</b> Should be supplied for all but the first polling request, so that any missed notifications are can be sent in an immediate response</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p><p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>member:</b> Member who posted the comment,[object Object]</p><p><b>comment:</b> The comment text</p><p><b>id:</b> Unique numeric identifier</p><p><b>event:</b> Event comment was posted in,[object Object]</p><p><b>mtime:</b> Last modified time of this event comment, in milliseconds since the epoch</p><p><b>status:</b> Set to &#39;active&#39; or &#39;deleted&#39;. Comments are republished to the stream when members delete them, so that apps may update their local comment display.</p><p><b>group:</b> Group hosting the event,[object Object]</p></pre>

&nbsp;
## Chunked HTTP Open Venues Stream

Live HTTP stream of the creation and modification of public Meetup venues using
[chunked encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding)
to maintian a persistent connection with a client. The connection will only be
terminiated for server maintenance or a connection error. It is suitable for
low-level HTTP clients rather than web browsers.
      
```Javascript
meetup.getOpenVenues(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(This method does not require authentication, or any parameters. Applications should
                           only need a single connection to the stream, and at most 10 connections are allowed
                           per client IP address. This method can also be used to download all of Meetup&#39;s public venues by passing in the URL request parameter &#39;trickle&#39;)</i></p>
> <pre><p><b>since_mtime:</b> Return recent open venues with an mtime greater then the supplied time, in milliseconds since the epoch</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p><p><b>trickle:</b> When supplied with a request, the Meetup API will push your client the entire Meetup database of public venues in batches of 512</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>zip:</b> If available, the venue&#39;s zipcode</p><p><b>country:</b> If available, the name of the venue&#39;s country code</p><p><b>city:</b> If available, the name of the venue&#39;s city</p><p><b>address_1:</b> If available, the first address line of the venue</p><p><b>address_2:</b> If available, the second address line of the venue</p><p><b>address_3:</b> If available, the third address line of the venue</p><p><b>lon:</b> If available, the venue&#39;s longitude</p><p><b>phone:</b> If available, the venue&#39;s phone number</p><p><b>name:</b> If available, the venue&#39;s name</p><p><b>state:</b> If available and the venue&#39;s country is within the US or Canada, the venue&#39;s state</p><p><b>id:</b> ID of the venue</p><p><b>lat:</b> If available, the venue&#39;s latitude</p></pre>

&nbsp;
## Topics
API method for accessing meetup topics
```Javascript
meetup.getTopics(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request.)</i></p>
> <pre><p><b>member_id:</b> Return topics a target member is subscribed to</p><p><b>name:</b> Return topics that match the specified name (e.g. &#39;Digital Photography&#39;, &#39;Classical Music&#39;)</p><p><b>topic:</b> Return members that RSVP&#39;d to events with these ID numbers [separated by commas]</p><p><b>search:</b> Return topics related to a list of search terms [separate search keywords with +&#39;s]</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>name:</b> the topic name</p><p><b>topic:</b> the topic key</p><p><b>alertees:</b> total alertees in the topic</p><p><b>members:</b> total members in the topic</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>urlkey:</b> The unique keyword used to identify this topic</p><p><b>members:</b> The number of members who belong to groups under this topic</p><p><b>link:</b> A URL of the topic&#39;s page on meetup.com updated The last date and time that this topic&#39;s information changed</p><p><b>name:</b> The name of the topic</p><p><b>description:</b> A description of the topic</p><p><b>id:</b> The ID of the topic</p></pre>

&nbsp;
## WebSockets RSVP Stream

For browsers that support it, [WebSockets](http://dev.w3.org/html5/websockets/) is a more
efficient alternative to the long-polling stream. This is a **push only** endpoint and will discard
any messages received from the client after the socket is open.

Because browser support for WebSockets is limited, we recommend that you consume this stream
through the [must.js](https://github.com/meetup/must.js#readme) client, which can fallback to long-polling.
    
```Javascript
meetup.getStreamRSVPs(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(The full URL for this method is **`ws://stream.meetup.com/2/rsvps`**)</i></p>
> <pre><p><b>since_mtime:</b> Return recent RSVPs with an mtime greater than the supplied time, in milliseconds since the epoch</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p><p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p></pre>

&nbsp;
## Recommend Group Topics
Recommends suggestions for group topics based on a text search or other topics
```Javascript
meetup.getRecommendedGroupTopics(parameters, callback);
```
<b>Request Parameters</b>
> <pre><p><b>page:</b> Target number of recommendations to return. defaults to 36</p><p><b>text:</b> Free form text search</p><p><b>lang:</b> Defines a language preference for ordering results. Valid values are frptitdeesen_us. You may also substitute this with the Accept-Language header</p><p><b>other_topics:</b> A comma-delimited list of topic ids to inform recommendations</p><p><b>exclude_topics:</b> A comma-delimited list of topic ids to exclude from the recommendations</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>urlkey:</b> The unique keyword used to identify this topic</p><p><b>group_count:</b> The number of groups using this topic</p><p><b>name:</b> Display name of the topic</p><p><b>id:</b> Numeric topic id</p><p><b>member_count:</b> The number of members interested in this topic</p><p><b>lang:</b> Language topic originates from</p></pre>

&nbsp;
## Long-Polling Photo Stream

This [long-polling](http://en.wikipedia.org/wiki/Comet_%28programming%29#Script_tag_long_polling) 
stream can be easily consumed using JavaScript in any modern browser. Photo upload
notifications are received when they happen, or as soon as your script finishes handling its
last notification.
      
```Javascript
meetup.getStreamPhotos(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(These parameters are set automatically by Meetup&#39;s [must.js](https://github.com/meetup/must.js#readme) client.)</i></p>
> <pre><p><b>*callback:</b> Name of a function to be called with an array of photo notification objects. If this 
parameter is not supplied, the chunked stream is joined instead.</p><p><b>since_mtime:</b> Should be supplied for all but the first polling request, so that any missed notifications are can be sent in an immediate response</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p><p><b>event_id:</b> Limit notifications to a specific event id. Use alphanumeric ids for repeating events.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>photo_album:</b> Photo album this photo belongs to,[object Object]</p><p><b>highres_link:</b> URL for the original sized photo</p><p><b>photo_id:</b> ID of the photo</p><p><b>member:</b> Member that uploaded the photo,[object Object]</p><p><b>caption:</b> Photo caption if available</p><p><b>ctime:</b> Created time in millisseconds since the epoch</p><p><b>photo_link:</b> URL for the standard sized photo</p><p><b>mtime:</b> Last updated time in milliseconds since the epoch</p><p><b>thumb_link:</b> URL for the thumbail sized photo</p></pre>

&nbsp;
## OpenEvents Stream

Live HTTP stream of events within public Meetup groups. This method uses [chunked
transfer encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding)
to maintain a persistent connection with the client. This connection will only be
terminated for server maintenance or a connection error.
      
```Javascript
meetup.getStreamOpenEvents(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(This method does not require authentication, or any parameters. Applications should
                           only need a single connection to the stream, and at most 10 connections are allowed
                           per client IP address.)</i></p>
> <pre><p><b>since_mtime:</b> Return events with an mtime greater than the supplied time, in milliseconds since the epoch</p><p><b>since_count:</b> Request that some number of recent messages be sent immediately, if available. May not be specified in the same request as since_mtime.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>utc_offset:</b> The local offset from UTC time, in milliseconds</p><p><b>rsvp_limit:</b> The number of &#34;yes&#34; rsvps an event can have before members will be added to the waiting list</p><p><b>venue:</b> Venue, if selected and not hidden,[object Object]</p><p><b>venue_visibility:</b> Set to &#34;members&#34; or &#34;public&#34;. The &#34;venue&#34; element will not be present if the visibility is &#34;members&#34;.</p><p><b>fee:</b> fee info returned when payment is required,[object Object]</p><p><b>description:</b> HTML Description of the event</p><p><b>mtime:</b> Last modified time of this event, in milliseconds since the epoch</p><p><b>event_url:</b> URL of the event&#39;s page on meetup.com</p><p><b>yes_rsvp_count:</b> Number of yes RSVPs including guests</p><p><b>duration:</b> Event duration in milliseconds, if an end time is specified by the organizer. When not present, a default of 3 hours may be assumed by applications.</p><p><b>payment_required:</b>  &#34;1&#34; if required &#34;0&#34; otherwise</p><p><b>name:</b> The name of the event</p><p><b>photo_url:</b> URL of the event photo, if any</p><p><b>id:</b> The event id, May be numeric or alphanumeric, always served as a string</p><p><b>time:</b> UTC start time of the event, in milliseconds since the epoch</p><p><b>status:</b>  &#34;upcoming&#34;, &#34;proposed&#34;, &#34;suggested&#34;, &#34;canceled&#34; or &#34;deleted&#34; </p><p><b>group:</b> Group that is hosting,[object Object]</p></pre>

&nbsp;
## Recommended Venues
Returns venues Meetup finds relevant to you based on location and category. This method does not yet support sorting or pagination.
```Javascript
meetup.getRecommendedVenues(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(All parameters are optional. If you do not supply a location your request will be based on your IP&#39;s geographic location. If the server is unable to produce recommendations in a suitable amount of time, a 503 error will be returned.)</i></p>
> <pre><p><b>zip:</b> Zip code you are searching for recommendations in</p><p><b>country:</b> A valid two character country code, defaults to US</p><p><b>used_between:</b> Return venues that have been used within the given time range, defined by two times separated with a single comma. Each end of the range may be specified with relative dates, such as &#34;1m&#34; for one month from now, or by absolute time in milliseconds since the epoch. If an endpoint is omitted, the range is unbounded on that end. The default value is unbounded on both ends (though restricted to the search window described above).</p><p><b>min_groups:</b> The minimum number of groups that have hosted events at this venue</p><p><b>group_id:</b> Comma-delimited list of up to 200 group ids to help inform recommendations</p><p><b>location:</b> Raw text location query</p><p><b>lon:</b> Approximate longitude</p><p><b>radius:</b> Radius in miles</p><p><b>category:</b> Comma-delimited list of up to 200 category ids to help inform recommendations</p><p><b>group_urlname:</b> Comma-delimited list of up to 200 group urlnames to help inform recommendations</p><p><b>lat:</b> Approximate latitude</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>zip:</b> If available, the venue&#39;s zipcode</p><p><b>country:</b> If available, the name of the venue&#39;s country code</p><p><b>visibility:</b> &#39;private&#39; if this venue is a private home, otherwise &#39;public&#39;</p><p><b>city:</b> If available, the name of the venue&#39;s city</p><p><b>address_1:</b> If available, the first address line of the venue</p><p><b>address_2:</b> If available, the second address line of the venue</p><p><b>address_3:</b> If available, the third address line of the venue</p><p><b>lon:</b> If available, the venue&#39;s longitude</p><p><b>phone:</b> If available, the venue&#39;s photo number</p><p><b>name:</b> If available, the venue&#39;s name</p><p><b>state:</b> If available and the venue&#39;s country id within the US or Canada, the venue&#39;s state</p><p><b>id:</b> ID, of the venue</p><p><b>lat:</b> If available, the venue&#39;s latitude</p></pre>

&nbsp;
## OpenVenues
Searches for public venues within a given geo space. To search for specific venues that your group has used, use the [Venues](/meetup_api/docs/2/venues) method
```Javascript
meetup.getOpenVenues(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request. If you are not able to provide a relative location you may supply a group_urlname which this method will use to infer location from. You can perform prefix searching by appending a * character to your query)</i></p>
> <pre><p><b>*lat:</b> A valid latitude, limits the returned venues to those within radius miles</p><p><b>*state:</b> For the US, a valid 2 character state code</p><p><b>*text:</b> Venues that contain the given term or terms somewhere in their content. Separate terms with &#34; AND &#34; for venues that have combined terms. Append a trailing * to treat this as a prefix search</p><p><b>*zip:</b> A valid US zip code, limits the returned venues to those within radius miles</p><p><b>*country:</b> A valid country code.</p><p><b>*lon:</b> A valid longitude, limits the returned venues to those within radius miles</p><p><b>*group_urlname:</b> Returns venues with location relative to the group associated with this urlname</p><p><b>*city:</b> A valid city</p><p><b>radius:</b> Radius, in miles for geographic requests, default 25.0 -- maximum 100.0</p><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>rating:</b> average member rating</p><p><b>distance:</b> (default order) ordering is approximate and will not exactly match the values in the &#34;distance&#34; field.</p><p><b>rating_count:</b> number of member ratings.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>zip:</b> if US or Canada</p><p><b>distance:</b> Distance in miles from the search location, if one was specified</p><p><b>address_1:</b> line 1 of venue address</p><p><b>address_2:</b> line 2 of venue address</p><p><b>address_3:</b> line 3 of venue address</p><p><b>rating:</b> The average member rating</p><p><b>venue_url:</b> URL of the venues&#39;s page on meetup.com</p><p><b>rating_count:</b> The number of member ratings</p><p><b>taglist:</b> Optional array of associated tagnames provided when a value of &#34;taglist&#34; is supplied with the &#34;fields&#34; request parameter</p><p><b>lat, lon:</b> coordinates of venue</p><p><b>phone:</b> phone number of venue</p><p><b>city, state, country:</b> City, County and if in US state of venue</p><p><b>name:</b> Name of the venue</p><p><b>id:</b> ID of the venue</p><p><b>fax:</b> fax number of venue</p><p><b>email:</b> email address of venue</p></pre>

&nbsp;

<b>Response</b>
> <pre><p><b>zip:</b> If available, the venue&#39;s zipcode</p><p><b>country:</b> If available, the name of the venue&#39;s country code</p><p><b>visibility:</b> &#39;private&#39; if this venue is a private home, otherwise &#39;public&#39;</p><p><b>city:</b> If available, the name of the venue&#39;s city</p><p><b>address_1:</b> If available, the first address line of the venue</p><p><b>address_2:</b> If available, the second address line of the venue</p><p><b>address_3:</b> If available, the third address line of the venue</p><p><b>lon:</b> If available, the venue&#39;s longitude</p><p><b>phone:</b> If available, the venue&#39;s photo number</p><p><b>name:</b> If available, the venue&#39;s name</p><p><b>state:</b> If available and the venue&#39;s country id within the US or Canada, the venue&#39;s state</p><p><b>id:</b> ID, of the venue</p><p><b>lat:</b> If available, the venue&#39;s latitude</p></pre>

&nbsp;
## Venues
Search for Meetup venues by one of your groups, events, or venue identifiers. For a full text search on public venues use [OpenVenues](/meetup_api/docs/2/open_venues).
```Javascript
meetup.getVenues(parameters, callback);
```
<b>Request Parameters</b>
<p><i>(At least one of the required parameter(s) must be supplied with the request. You can use either group_urlname or group_id to filter by groups but not both.)</i></p>
> <pre><p><b>*venue_id:</b> multiple ids may be separated with commas</p><p><b>fields:</b> Request that additional fields (separated by commas) be included in the output</p><p><b>*group_id:</b> multiple ids may be separated with commas</p><p><b>*group_urlname:</b> path to group from meetup.com, no slashes</p><p><b>*event_id:</b> multiple ids may be separated with commas</p></pre>

&nbsp;
<b>Order</b>
> <pre><p><b>rating:</b> average member rating</p><p><b>distance:</b> (default order) ordering is approximate and will not exactly match the values in the &#34;distance&#34; field.</p><p><b>rating_count:</b> number of member ratings.</p></pre>

&nbsp;
<b>Response</b>
> <pre><p><b>zip:</b> if US or Canada</p><p><b>distance:</b> Distance in miles from the search location, if one was specified</p><p><b>address_1:</b> line 1 of venue address</p><p><b>address_2:</b> line 2 of venue address</p><p><b>address_3:</b> line 3 of venue address</p><p><b>rating:</b> The average member rating</p><p><b>venue_url:</b> URL of the venues&#39;s page on meetup.com</p><p><b>rating_count:</b> The number of member ratings</p><p><b>taglist:</b> Optional array of associated tagnames provided when a value of &#34;taglist&#34; is supplied with the &#34;fields&#34; request parameter</p><p><b>lat, lon:</b> coordinates of venue</p><p><b>phone:</b> phone number of venue</p><p><b>city, state, country:</b> City, County and if in US state of venue</p><p><b>name:</b> Name of the venue</p><p><b>id:</b> ID of the venue</p><p><b>fax:</b> fax number of venue</p><p><b>email:</b> email address of venue</p></pre>

&nbsp;

<b>Response</b>
> <pre><p><b>zip:</b> If available, the venue&#39;s zipcode</p><p><b>country:</b> If available, the name of the venue&#39;s country code</p><p><b>visibility:</b> &#39;private&#39; if this venue is a private home, otherwise &#39;public&#39;</p><p><b>city:</b> If available, the name of the venue&#39;s city</p><p><b>address_1:</b> If available, the first address line of the venue</p><p><b>address_2:</b> If available, the second address line of the venue</p><p><b>address_3:</b> If available, the third address line of the venue</p><p><b>lon:</b> If available, the venue&#39;s longitude</p><p><b>phone:</b> If available, the venue&#39;s photo number</p><p><b>name:</b> If available, the venue&#39;s name</p><p><b>state:</b> If available and the venue&#39;s country id within the US or Canada, the venue&#39;s state</p><p><b>id:</b> ID, of the venue</p><p><b>lat:</b> If available, the venue&#39;s latitude</p></pre>

&nbsp;
