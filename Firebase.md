## Firebase features

- [authentication](https://firebase.google.com/docs/auth/) has a built-in capacity for email/password authentication and for FB, Twitter and G+ social authentication but may require to deal with [custom authentication](https://firebase.google.com/docs/auth/admin/) for LinkedIn and eventually for SMS.
- [invites](https://firebase.google.com/docs/invites): work across the App Store and Play Store installation processes and ensure that recipients get the referral code or shared content, whether or not they have your app installed
- [GeoFire]https://github.com/firebase/geofire/) helps retrieving geographic data and 
> GeoFire is smart about how it looks for keys within the query. It does not need to load all of the GeoFire data into memory. If your user is looking for bicycle shops in San Francisco, GeoFire will not load data for locations in New York only to realize that they are on the opposite side of the country. It only checks on locations which are actually nearby. This keeps your app light and responsive, regardless of how big your data set is.
- [Cloud Storage](https://firebase.google.com/docs/storage/) that seems a perfect replacement for S3
- [Crash reporting](https://firebase.google.com/docs/crash)
- [Cloud Functions](https://firebase.google.com/docs/functions/) that enables developer to code in Node.js custom code. They are subject to [quotas](https://cloud.google.com/functions/quotas). 

   * This is a new feature and see this [blog post](https://howtofirebase.com/firebase-cloud-functions-753935e80323)
   * There plenty of examples in [Firebase function sample repository](https://github.com/firebase/functions-samples) including very valuable ones such as 

       * [LinkedIn oauth](https://github.com/firebase/functions-samples/tree/master/linkedin-auth)

## Firebase CLI usage
* `npm install -g firebase-tools` to install the CLI
* `firebase login` to enter login information for the app. Note that firebase app are not like Heroku identified by their name but by an ID that includes the name and an index.
* `firebase functions:config:set linkedin.client_id="AAAAAA" linkedin.client_secret="BBBB"` to configure env variable such as those required in the linkedin login
* `firebase deploy` to deploy
* `firebase open hosting:site` to open the web page

## [Firebase database](https://firebase.google.com/docs/database/web/start)
* It's a no-relational DB, presented as a JSON tree
* All changes are seamlessly updated to all clients in milliseconds by setting listener `on` to events such as `value` event. For one shot read, use the `once` listener that is 
* Enable transactional write by ???
* `push` create new pairs key/values with automatically generated keys. Useful to manage concurrent data creation.
* It can enable to build a presence feature in a app - see https://firebase.google.com/docs/database/web/offline-capabilities
