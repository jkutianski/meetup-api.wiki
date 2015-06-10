## For API Key you just need to pass it on the initialization

```javascript
var meetup = require('../lib/meetup')({
	key: 'yourAPIkey'
});
```


## For OAuth you've to request the requestToken and then the accessToken

```javascript
var meetup = require('../lib/meetup')({
	oauth: JSON.parse(process.env.MEETUP_OAUTH)
});
```

and then

```javascript
meetup.getOAuthRequestToken(function(error, Url) {
	response.writeHead(302, {
		'Location': Url
	});
	response.end();
});
```

after recive the OAuth access token

```javascript
meetup.getOAuthAccessToken(oauth_token, function() {
	//API commands goes here
});
```