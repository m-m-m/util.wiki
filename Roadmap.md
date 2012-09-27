# Roadmap
There is still a lot to do. Here is a rough plan about the next major steps to take.
## Client (UI Toolkit)
* We first will develop the [UiWidget layer](../tree/master/mmm-uit/mmm-uit-widget) with focus on a native GWT implementation
* We further improve the [Client infrastructure](../tree/master/mmm-client)
* Based on all of this we can develop the actual client for the [multi-media-manager application](../tree/master/mmm-app)

### UIT-Widget
Features for [UiWidget layer](../tree/master/mmm-uit/mmm-uit-widget):
* All standard features of a UI-toolkit
* HTML5 support for new input fields and access-keys
* validation support
* support to switch UiMode (View/Edit)
* build-in contextual online-help support (developer can apply help texts to widgets, defaults to tooltip if not set, help generates infos from that including validation rules, etc.)
* advanced print support
* accessability support (WAI-ARIA, keyboard control, etc.)
* high-level widgets and patterns
* support for toolkit independent composed widgets (created with new instead of UiWidgetFactory)

## Server
* We have to improve and refactor the [data layer infrastructure](../tree/master/mmm-data) (including simplification - removing view interfaces?)
* Therefore we have to implement a flexible BLOB store (implementation for filesystem and database)
* We create the actual data model and persistence layer for the [multi-media-manager application](../tree/master/mmm-app) on top of this

## Technical Challenges
* We want to complete a metadata detection working while streaming the data based on our existing strean-detector framework - see [mmm-util-contenttype](../tree/master/mmm-util/mmm-util-contenttype) 
* We want to find a way to recognize audio data by analyzing PCM data. Maybe get some ideas from Shazam/Soundhound.
* It would be cool to have ability to render musical partitures (e.g. from MusicXML) synchronized to the music. However showing a static PDF or image would also do it in the first place.