Here is a list of the public static methods from YikYakAPI.java

| Method Name        | Query Parameters (Only for POST requests)         | Parameters (For POST requests these become form-data parameters)                                      |
|--------------------|---------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| getYaks            |                                                   | userID, lat, long, userLat, userLong, accuracy, altitude, bc                                          |
| getAreaTop         |                                                   | userID, lat, long, userLat, userLong, accuracy, altitude                                              |
| getMyRecentYaks    |                                                   | userID, lat, long, userLat, userLong, accuracy, altitude                                              |
| getMyTops          |                                                   | userID, lat, long, userLat, userLong, accuracy, altitude                                              |
| getMyRecentReplies |                                                   | userID, lat, long, userLat, userLong, accuracy, altitude                                              |
| Post Yak           | userID                                            | bypassedThreadPopup, userID, lat, long, message, bc                                                   |
| deleteYak          |                                                   | userID, messageID, lat, long, userLat, userLong, accuracy, altitude, bc                               |
| upvoteYak          |                                                   | userID, messageID, lat, long, userLat, userLong, accuracy, altitude, bc                               |
| downvoteYak        |                                                   | userID, messageID, lat, long, userLat, userLong, accuracy, altitude, bc                               |
| getYakComments     |                                                   | userID, messageID, lat, long, userLat, userLong, accuracy, altitude, bc                               |
| Post Comment       | userID, userLat, userLong, accuracy, altitude, bc | bypassedThreadPopup, userID, messageID, comment, lat, long, userLat, userLong, accuracy, altitude, bc |
| deleteComment      |                                                   | userID, commentID, messageID, lat, long, userLat, userLong, accuracy, altitude, bc                    |
| upvoteComment      |                                                   | userID, commentID, lat, long, userLat, userLong, accuracy, altitude, bc                               |
| downvoteComment    |                                                   | userID, commentID, lat, long, userLat, userLong, accuracy, altitude, bc                               |
| reportComment      |                                                   | userID, commentID, messageID, reason, lat, long, userLat, userLong, accuracy, altitude, bc            |