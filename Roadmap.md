# Roadmap
There is still a lot to do. Here is a rough plan about the next major steps to take.
## Client (UI Toolkit)
* We first will develop the [UiWidget layer](../tree/master/mmm-uit/mmm-uit-widget) with focus on a native GWT implementation
* <s>We then create the [UiElement layer](../tree/master/mmm-uit/mmm-uit-element) on top of this</s>
Update: It seems we can put all features including custom extensions directly into the widget layer. This will make it a lot more easy. For the end user. Note: We already had to create an internal layer inside the widget layer that is called UiWidgetAdapter. This way we can solve multi-inhertance problems and also offer lazy and late creation of nativ widgets.
* We further improve the [Client infrastructure](../tree/master/mmm-client)
* Based on all of this we can develop the actual client for the [multi-media-manager application](../tree/master/mmm-app)

## Server
* We have to improve and refactor the [data layer infrastructure](../tree/master/mmm-data) (including simplification - removing view interfaces?)
* Therefore we have to implement a flexible BLOB store (implementation for filesystem and database)
* We create the actual data model and persistence layer for the [multi-media-manager application](../tree/master/mmm-app) on top of this

## Technical Challenges
* We want to complete a metadata detection working while streaming the data based on our existing strean-detector framework - see [mmm-util-contenttype](../tree/master/mmm-util/mmm-util-contenttype) 
* We want to find a way to recognize audio data by analyzing PCM data. Maybe get some ideas from Shazam/Soundhound.
* It would be cool to have ability to render musical partitures (e.g. from MusicXML) synchronized to the music. However showing a static PDF or image would also do it in the first place.