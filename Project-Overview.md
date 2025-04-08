# Description 

## Purpose

Serves as an online platform to connect with the Muslim community and potential visitors. It provides essential information such as the prayer times, upcoming events, live streams for Khutba and community services, Islamic teachings and contact information.

It's more than just an informational site, though, it acts as a digital hub where members of the community and those seeking insight into the Masjid can engage with what the Masjid has to offer.

## Core Features:

### 1. Livestream & Media Archive

Live streaming of Jummah Khutbahs, guest lectures, and special events. The page also has a library of past Khutbahs and lectures for on-demand access. These live streams are taken from the main YouTube page 

### 2. Islamic Blog & Hadith of the Week

Daily Islamic reminders and reflections.
Weekly hadith selections from the Imam.

### 3. Prayer time

A section featuring the daily prayer times, and during Ramadaan, the Suhoor/Iftaar times as well.

### 4. Question and Answer Forum

The Question and Answer forum where users can generate questions to the forum for discussions about given topics. 

### Unique Interactive Feature: Zakaat Calculator

Allow users to calculate their Zakaat based on assets such as savings, gold, investments, and liabilities.
Provide educational insights on who is eligible to receive Zakaat and the importance of giving.

## Limitations 

* Live Streams: WordPress does not allow embedding of Facebook links, so the feed of Live Streams may be out of date. This is because the content manager for the Masjid has had issues in the past with the live stream to YouTube.

* Location for prayer times: The prayer times plugin uses an online API service for the time fetching, using parameters for location and current date. However, in our implementation the location was set as a static variable. If we had access to an API key for a dynamic location API from google, we could load the specific prayer times for users, even if they were to use the website outside of the country. 