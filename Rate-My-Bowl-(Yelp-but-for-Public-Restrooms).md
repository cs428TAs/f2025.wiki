
# Rate My Bowl (Yelp but for Public Restrooms)

*Rest in That Room*™

<!--## Pitch

Everyone has been through the pain of having to use a subpar restroom. It always goes the same way: I walk in, have one look at the bathroom, and think "Dang, I should have gone somewhere else. But what's the point? I'm already here". But NO MORE! Now, with this app, and the help of all who contribute ratings, I will finally be able to rest in that room.-->

## Summary of features

Rate, review, and discover public restrooms on the go! Will allow you to pan around on a map and see all the available restrooms, each displaying their average rating, out of 5 stars. You will also be able to add a restroom to the map, or add a review to an existing one. You will be able to report the following information in each review:

- Overall cleanliness (out of 5 stars)
- Toilet paper quality (out of 5 stars)
- Number of toilets in the restroom (tentative name "bowl counter"?)
- Notes about the restroom (text)
- Maybe - filter map results by user-specified criteria

In addition, the following general information will be gathered about each restroom, and asked alongside the reviewing process:

- Type of sink (automatic with a sensor or manual with knobs)
- Hand-drying options (air blower, paper towel, or both)

## Team

1. **Ethan Alvey**
2. **Ryan Brinton**
3. **Preston Corless**
4. **Keaton Folsom**
5. **Jisu Song**
6. **Ethan Wait**

### Organization Chart

![OrgChart](https://cdn.discordapp.com/attachments/1417299881093234789/1419821142478295070/Rate_my_Bowl.drawio-4.png?ex=68d86cfb&is=68d71b7b&hm=ddba6d47c4554f36bb68bdfc08322521917828fb5cf0f50a61280120f08b1e94&)

## Potential Implementation

Keep it simple. Use [Flutter](https://flutter.dev) to develop the frontend, and [Firebase](https://firebase.google.com/) for the backend. This instantly unlocks mobile, web, and potentially desktop as target platforms. Flutter has amazing libraries already for displaying a map with custom widgets on it and for authenticating with Google Firebase, which I imagine would normally be the largest sources of friction in such a project.

Idea by [Preston Corless](https://github.com/pgattic)
