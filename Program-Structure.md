## HTML (full listing)

### index.html
Description: main page

Called from: N/A

Calls:
- css/leaflet.css
- css/tidepools.css
- css/jquery_ui.css
- php/record_map.php
- js/resources/leaflet.js
- js/resources/jquery.js
- js/resources/jquery_ui.js
- js/resources/jquery_ui_timepicker.js
- js/tidepoolsframeworks/APIkeys.js
- js/tidepoolsframeworks/global_functions.js
- js/tidepoolsframeworks/dragdrop.js
- js/tidepoolsframeworks/map_rendering.js
- js/tidepoolsframeworks/API_collect.js
- js/tidepoolsframeworks/landmark_functions.js
- js/tidepools.js

### boundingbox.html
Description:

Called from:

Calls:


## JavaScript (partial listing, js/resources/ omitted)

### js/tidepools.js
Description:

Called from:

Calls:


### js/tidepoolsframeworks/API_collect.js
Description:

Called from:

Calls:


### js/tidepoolsframeworks/dragdrop.js
Description:

Called from:

Calls:


### js/tidepoolsframeworks/global_functions.js
Description:

Called from:

Calls:


### js/tidepoolsframeworks/landmark_functions.js
Description:

Called from:

Calls:


### js/tidepoolsframeworks/map_rendering.js
Description:

Called from:

Calls:
- php/maps_collect.php
- php/maps_feed.php
- php/rebound.php
- php/landmark_feed.php
- php/landmark_feed_shouts.php
- php/popup_content.php
- php/image_size.php


## PHP (full listing)

### php/image_size.php
Description:

Called from:

Calls:


### php/landmark_feed.php
Description:

Called from: js/tidepoolsframeworks/map_rendering.js

Calls: none


### php/landmark_feed_shouts.php
Description:

Called from:

Calls:


### php/landmark_feed_single.php
Description:

Called from:

Calls:


### php/maps_collect.php
Description:

Called from:

Calls:


### php/maps_feed.php
Description:

Called from: js/tidepoolsframeworks/map_rendering.js

Calls: none


### php/popup_content.php
Description:

Called from:

Calls: none


### php/rebound.php
Description: loads initial landmarks in map window

Called from: js/tidepoolsframeworks/map_rendering.js

Calls: none


### php/record_comment.php
Description:

Called from:

Calls:


### php/record_landmark.php
Description:

Called from:

Calls:

    
### php/record_map.php
Description: Creates a new map entry in the DB, according to user's specifications

Called from: index.html

Calls: none


### php/record_user.php
Description:

Called from:

Calls:


### php/remove_landmark.php
Description:

Called from:

Calls:


### php/tidepools_variables.php
Description:

Called from:

Calls:
