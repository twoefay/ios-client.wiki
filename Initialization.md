1. User signs up for website using a user name and password
2. Website saves user name and password in database maintained by website developer
3. Website informs Twoefay server that a new user has been created
4. Twoefay server adds incomplete entry into database maintained by Twoefay
5. User signs into iOS application using the same user name
6. iOS application requests Apple Push Notification (APN) token from APN server
7. APN server returns APN token to iOS application
8. iOS application sends user name and corresponding APN token back to Twoefay server
9. Twoefay server adds APN token corresponding to database 