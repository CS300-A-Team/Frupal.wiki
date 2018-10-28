In here we describe the interaction between classes.

Our Frupal game architecture is using the Model View Controller design pattern.
```
--------------
----Models----
--------------
MapModel        -- Holds all tiles of the map in a sparse structure
CharacterModel  -- Holds the character status and inventory
MessageModel    -- Holds messages given so far in game
--------------
----Views-----
--------------
MapView        -- Draws the map view, internal state in/visible
StatView       -- Draws the characters stats
InputView      -- Draws the input controls
MessageView    -- Draws any messages in game
--------------
--Controller--
--------------
Controller     -- Coordinates communication between models, initializes redraw each turn
```

The basic interaction:
```
InputView::onClick -> Controller
Controller::collectInformation -> MapModel
                               -> CharModel
Controller::gameLogic
Controller::setNewInformation -> MapModel
                              -> CharModel
                              -> MessageModel
Controller::redrawGame -> MapView
                       -> StatView
                       -> MessageView
```