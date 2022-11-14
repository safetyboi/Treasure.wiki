# Technologies and Technical Challenges

## Backend

Treasure is built with the MERN stack, allowing for the utilization of Node, Express, and MongoDB to create backend of the platform.

Treasure's back-end HTTP API constantly updates during each scavenger hunt for each player. It will house the information of every event, every player, which event each player is subscribed to, and the progress of each player in the event they are participating in. This requires the database to respond seamlessly to nearly every front-end input. The requirements to meet this challenge can be achieved with a noSQL database, but will need:

  * Clear and deliberate organization of the backend models
  * An comprehensive understanding of the backend organization by the frontend developers
  * Extensive trial and error of each frontend component's communication with the backend

## GPS location fetching, geotagging, distance measuring, and route drawing

Perhaps Treasure's single largest scavenger hunt management value-add is the ability to tag event points on a map and trigger actions when users reach these points. This is facilitated through external APIs in the following specific ways:

1. Event points are placed by an event planner as markers on a map using [Google Maps API](https://developers.google.com/maps/documentation).
2. A fetch to the [Google Directions and Google Directions Renderer APIs](https://developers.google.com/maps/documentation/javascript/directions) paints a line depicting a route from one point to the next and calculates the distance and estimated walking travel time. Total event distance and duration are calculated and made visible to the planner and participants.
3. During the event, event participants' current locations are queried every 30 seconds using the [navigator.geolocation JavaScript API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API/Using_the_Geolocation_API). Participants' may view their own positions, while planners may view each participant location. 
4. Distances between participants and event points are [calculated using the Haversine function.](https://cloud.google.com/blog/products/maps-platform/how-calculate-distances-map-maps-javascript-api)
5. These distances are compared with a radius set by the event planner. This comparison is used as the conditional for triggering event actions in the app. 


## Frontend: Intuitive, and fast development
The goal for Treasure's front-end is to make a sleek and intuitive interface in a rapid development cycle. This can be achieved by increasing code reuse across platform by using the technology below:
1. [React/Redux](https://react-redux.js.org/introduction/getting-started): helps to create UI that can be reused across platform
2. [React Bootstrap](https://react-bootstrap.github.io/): minimalize the redundancy to style common components (e.g. button, navigation, modal) and allows creating sleek UI in a shorter time.