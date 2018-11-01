The data model consists of the following items
* DiaryActivities (not the Android UI-Activities, that's why we prefix the name with Diary)
  * name
  * color
  * id (_ID)
  * deleted (_DELETED)
  * aliases (in case the name is not obvious and the same activity should be found by different names)
  * hierarchical structure (link to parent)
  * required conditions
  * activation conditions (with probability)
  * (?actions like set ringtone volume?)
* Conditions (to autodetect activities, planned by nyi)
  * name
  * id (_ID)
  * type (location, acceleration, WLAN, BT, time, calendar entries, NFC)
  * parameter (e.g. SSID for WLAN)
* Diary
  * id (_ID)
  * deleted (_DELETED)
  * Activity entry (start + stop time, in milliseconds since epoch)
  * Manual log (text/image linked to an activity _NOTE)
* DiaryImage
  * id (_ID)
  * deleted (_DELETED)
  * uri (URI) string specifying the image resource
  * diary_id (DIARY_ID) foreign key into Diary table
* Locations (only filled if configured, planned but nyi)
 * did (foreign key for diary entry)
 * location
* Templates (planned, but nyi)
  * id (_ID)
  * Activities with Conditions, but they are not active
  * on adding of a new activity the templates shall be searched for a fitting template and the template conditions to be suggested but values to be filled.

An additional idea might be to add tags. E. g. the activity "planting" could have a tag attached for linking it to "potato" or "tomato", while the activity "harvesting" could share the same tag...