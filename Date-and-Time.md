In this project we are using ISO date time format and we relay on moment.js on the client side to deal with dates.
All dates in the system should have the same ISO format which is "**YYYY-MM-DDTHH:mm:ss**".
If the ISO format is different than the above it may result in a wrong date that will be sent to the server.
As this is a valid ISO format most systems (server side\client side DB) can handle it with no extra conversions.