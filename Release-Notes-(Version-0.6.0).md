#Overview

New features:
 * Search for recordings by date, phone number or contact ([#14](../../issues/14));
 * Picking numbers for black or white list from contacts ([#18](../../issues/18));
 * Optional automatic removal of old recordings due to size or age limit ([#19](../../issues/19));
 * Optional approval of storage after each call ([#9](../../issues/9));
 * Dutch translation;
 * .nomedia file is created at storage location to prevent tracker from mining recordings as media ([#24](../../issues/24), [#25](../../issues/25)).

Bufs fixed:
 * Private numbers are now recorded ([#30](../../issues/30));
 * Changes for SailfishOS >= 1.1.6 were integrated ([#29](../../issues/29));
 * Regression with default source switching fixed ([#21](../../issues/21)).

Other notable changes:
 * Main page (list of recordings, EventsPage.qml) is now merged with selection page (EventsPicker.qml);
 * Every list item on the main page displays its phone number now;
 * All actions of list context menu are now available in push and pull menus on Details page (EventPage.qml);
 * DBus interfaces were refactored.

#Usage Notes

Recordings selection and mass removal are now implemented in the main recording list. The modes are switched by the corresponding pull menu item. All recordings meeting filter criteria may be removed in selection mode by the corresponding pull menu item. 

Filtering by phone number works also with partial phone numbers. Starting, ending or middle digit sequences can be used to search. Search term is highlighted in filtered results.

A .nomedia file is created automatically at storage location to prevent tracker from mining the recordings and displaying them in Media application. However, if the recordings already appear in Media, it might be needed to rebuild the media database using Sailfish Utililies (see Jolla Store) and reboot your phone (by Åke Engelbrektson, see [#24](../../issues/24)).

UI application may close unexpectedly when changing UI language and quickly minimizing it with a gesture. 

#Translators

Thanks to these people the Call Recorder is available in different languages. Names and locale codes are listed in alphabetical order.

| Locale | Translator |
|--------|----------
| cs | Jozef Mlích |
| de | blubdbibub  |
|    | peter_berlin |
|    | Timo Könnecke |
|    | Wasilis Mandratzis-Walz |
| el | Wasilis Mandratzis-Walz |
| en | Dmitriy Purgin |
| es | Carmen Fernández B. |
| fi | Jukka Aaltonen |
| fr | Jordi |
| it | Yuri Bongiorno |
| nl | Heimen Stoffels |
|    | HtheB |
| pl | szopin |
| ru | Dmitriy Purgin |
| sv | Åke Engelbrektson |
| zh_TW | hanhsuan |
