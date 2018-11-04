The data which is stored by ActivityDiary is made available via ContentProvider and described by a corresponding [contract class](https://github.com/ramack/ActivityDiary/blob/master/app/src/main/java/de/rampro/activitydiary/db/ActivityDiaryContract.java). The app itself shall access the data only via content provider, to prevent access from multiple threads on the database.

The data model consists of the following entities and their attributes:

* DiaryActivities (not the Android UI-Activities, that's why we prefix the name with Diary)
  * TEXT: name
  * INT: color (in 32bit ARGB format)
  * INT: id (_ID, primary key, autoincremented)
  * INT: deleted (_DELETED, default: 0, 1 means deleted)
  * _aliases (in case the name is not obvious and the same activity should be found by different names, not yet used)_
  * _hierarchical structure (link to parent, not yet used)_
  * _required conditions_ (not yet used)
  * _activation conditions (with probability, not yet used)_
  * _(?actions like set ringtone volume?, not yet used)_
* _Conditions (to autodetect activities, planned by nyi)_
  * _TEXT: name_ (not yet used)
  * _INT: id (\_ID, primary key, autoincrement)_ (not yet used)
  * _TEXT?: type (location, acceleration, WLAN, BT, time, calendar entries, NFC)_ (not yet used)
  * _TEXT: parameter (e.g. SSID for WLAN)_ (not yet used)
* Diary
  * INT: id (_ID, primnary key, autoincrement)
  * INT: deleted (_DELETED, default: 0, 1 means deleted)
  * INT: start (milliseconds since epoch of the start of this entry)
  * INT: end (milliseconds since epoch of the end of this entry)
  * TEXT: note Manual log (text linked to an activity _NOTE)
* DiaryImage
  * INT: id (_ID, primnary key, autoincrement)
  * INT: deleted (_DELETED, default: 0, 1 means deleted)
  * TEXT: uri (URI) string specifying the image resource
  * INT: diary_id (DIARY_ID, foreign key into Diary table)
* Locations (only filled if configured)
  * INT: id (primary key, autoincrement)
  * REAL: latitude (not NULL)
  * REAL: longitude (not NULL)
  * REAL: altitude (not NULL)
  * INT: timestamp (millis since epoch, not NULL)
  * REAL: speed (meters/sec over ground, NULL means unknown)
  * REAL: hacc (estimated horizontal accuracy in in 1/10 meters, NULL means unknown)
  * REAL: vacc (estimated vertical accuracy in in 1/10 meters, NULL means unknown)
  * REAL: sacc (estimated speed accuracy in in 1/10 meters/sec, NULL means unknown)
* _Templates (planned, but nyi)_
  * _id (_ID)_
  * _Activities with Conditions, but they are not active_
  * _on adding of a new activity the templates shall be searched for a fitting template and the template conditions to be suggested but values to be filled._

Available on the ContentProvider, but not stored in the database:
* DiaryStats
  * TEXT: name
  * INT: color (32 bit ARGB)
  * INT: duration (in millis)
  * FLOAT: portion (in % of the selected result)

An additional idea might be to add tags. E. g. the activity "planting" could have a tag attached for linking it to "potato" or "tomato", while the activity "harvesting" could share the same tag... And maybe "attributes" which can be any kind of number that allows to track data as the amount of harvested potato, etc.