Target of this app is to provide a diary for any form of activities with the following features
* android based
* cloud support (in whatever form, we have to see)
* autodetection of activities with some form form of "conditions" (e. g. while condition "bluetooth connection to car" evaluates true activity "driving" is logged, GPS location of the garden logs activity "gardening")
* activities are organized in a hierarchical structure (gardening can have the "sub-activity" planting potato)
* manual log entries can be created for the activities, they can be free text, but also structured data to allow statistics (amount of harvested potato over the years)
* planting potato cannot be autodeteced, but logged manually
* logging activities can also be done in the past and explicitly scheduled, if some recurrence is detected or configured the app shall remind about the activity
* global search (When did I plant the potato in the last years? -> search for potato)
* integration of different data sources like weather, location, etc.
* some form of activity templates should be integrated

See [Data-Model](Data-Model) for a description of the internal structure of the stored data.