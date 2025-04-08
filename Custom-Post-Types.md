### Description

Below are the custom types used, along with their specifications:
|_**Post Type**_|_**Digital Content**_|_**Custom Fields**_|_**Relationships**_|
|     :---:     |      :-------:      |      :-----:      |      :-----:      |
|Prayer time    |Guide|Date Picker ,TimePicker(6)|Prayer Times - Ramadan Year|
|Islamic Reminder|How to Guide \| Image|Date \| Image|Islamic Reminder -> Event Type
|Livestreams| Video|OEmbed, Date |Livestream -> Event Type |
|Events| Q&A  \| Image| Image, Date| Event -> Event Type|
|Event Types|Timeline \| Image|Image(9), Date | Ramadan Insights -> Ramadan Year| 
|Ramadan Insights| Wiki| Image, Date(2)||
|Ramadan Year|Image |Image||

### Addition

The initial table was kept to provide the original plan, however prayer times did not remain in use as a post type, as it made more sense to have it dynamically generate based on the day. This reasoning is because the primary reason for having a prayer time is to know when to pray on a specific day.
