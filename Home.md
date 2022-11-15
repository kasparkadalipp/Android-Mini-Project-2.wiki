# Tasks

## Map and Location-awareness

✅ The main UI of the app should display a map

✅ The app should listen to location updates

* ✅ Location updates should be requested at interval of 5s

✅ The user's current location should be visible on the map as a blue dot.

* ✅ Either draw your own circle or use built-in features of Maps library

✅ Each time the user location changes, the app should make a web request to find out what PoIs are near the user

## Wikipedia Geosearch Web API

✅ Use MediaWiki's Geosearch module / API, which allows to query for Wikipedia pages based on coordinates. The PoI-s will be shown as markers on the map (read more about markers below)

* The base URL for this API is https://en.wikipedia.org/w/api.php

* See tips at bottom of this page and example 3 on [this page](https://www.mediawiki.org/wiki/API:Geosearch) for more details

For each PoI, the request should obtain:

* ✅ Description and Name of the PoI

* ✅ Thumbnail image of the PoI

* ❌ A link to the full wikipedia article of the PoI

✅ The PoI request should be limited to searching within radius of 500m of the given coordinates and limit to max 10 results

✅ For each Wiki Page, a marker should be shown on the map

✅ If the user moves and the set of PoIs returned by the web request changes, old markers from the map should be cleared/updated to only show the new PoI near the user

:x: Clicking on a marker should show the user details about the PoI:
This info can be shown in some fixed extra UI subsection (e.g. a Fragment, Layout placed alongside the map or hovering above it). An alternative is to place it in a [Pop-up InfoWindow](https://developers.google.com/maps/documentation/android-sdk/infowindows) when the marker is clicked, but it may be more difficult than the 1st option.

Minimum necessary info to display:

:x: Name, Description of PoI (as obtained from Web Request response)

:x: Image of the PoI (if available)
Tip: Use Ion libraries [Image-specific methods for this](https://github.com/koush/ion#load-an-image-into-an-imageview)
A button, which when clicked, will take open the Wikipedia page of the PoI in the phone's Browser (use Intents)

:x: Hitting back button after opening the browser should bring the user back to the app with the markers still visible

✅ The last clicked marker (currently selected PoI) should be shown in a different color than the other markers.


Permissions handling. The app should take care of proper permissions management:

✅  Ask the user for required permissions, and proceed with the main app logic once granted, or tell the user that parts of the app cannot work when permissions are missing

✅  Checking and requesting Location to be turned on

✅  The app should notify the user if they have not enabled location and ask them to do it.


Avoiding crashes and inconsistencies

✅ The app should not crash when Internet is lost or webrequest results