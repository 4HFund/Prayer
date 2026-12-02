# Prayer
The Power of Prayer

Live site: https://pray.thefoundery.church/

## Enable the live public wall
1. Create a dedicated Firebase project and register a web app.
2. Enable Cloud Firestore and Anonymous sign-in in Firebase Authentication.
3. Add pray.thefoundery.church to the Authentication authorized domains if required.
4. Publish the included firestore.rules to this dedicated project's Firestore Rules tab. Do not replace another application's rules.
5. In prayer-wall-config.js replace null with the Firebase web app configuration object. Do not put admin credentials or service-account keys in this public repository.
6. Test with two separate browsers: submit an explicitly public request and a check-in; both should appear in the other browser. Test that a private request never appears in Firestore.
7. Before public launch, consider Firebase App Check, abuse monitoring and quotas. Direct public posting is not premoderated; admins can remove inappropriate entries in the Firebase console.

Formspree continues to receive all requests, including explicit public-sharing consent. Until Firebase is configured, only church-reviewed entries in praying.json (array of display-name strings) and prayer-requests.json (array of objects with name and message) appear publicly. Never copy private submissions into these files. The site polls these lists every 30 seconds.
