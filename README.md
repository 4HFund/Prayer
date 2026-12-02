# Prayer
The Power of Prayer

Live site: https://pray.thefoundery.church/

## Existing Firebase connection
The homepage uses the existing foundery-prayer-wall Firebase web application configured in prayer-wall-config.js. It listens to approvedPrayers in real time. The older prayer site at foundery-24-hours-2026/ uses the same project and collection. No new project is needed.

Public requests and check-ins require Anonymous Authentication and deployed Firestore rules permitting the intended writes. The checked-in older rules permit only admins to write approvedPrayers; verify actual deployed rules before changing them. The root firestore.rules file was drafted for an alternative collection and must NOT be deployed as a replacement for the existing project's rules. Preserve private prayerSubmissions access restrictions and admin moderation controls.

Private homepage requests continue to go to Formspree. Only explicitly consented public requests are eligible for public posting. The static praying.json and prayer-requests.json files can also display church-reviewed entries. Never place private requests in these files.

Test the actual live site from two browsers with a consented test entry and verify private requests never appear publicly. Remove the test entry through authorized administration. Consider abuse monitoring and moderation for public posting.
