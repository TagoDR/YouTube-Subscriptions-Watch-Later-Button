# YOUTUBE SUBSCRIPTIONS WATCH LATER BUTTON 
> Version 0.5

## PURPOSE:
Adds a "Watch Later" button overlay to video thumbnails on the YouTube subscriptions feed (/feed/subscriptions). This replicates the functionality that exists on channel pages but is mysteriously absent from the sub feed.

## HOW IT WORKS:
1. Monitors for video elements appearing on the subscriptions feed
2. Injects a Watch Later button on each thumbnail (top-left corner)
3. Uses YouTube's internal API to add/remove videos from Watch Later
4. Authenticates using your existing YouTube session (SAPISIDHASH) 

## BUTTON STATES:
- Clock icon (hollow): Video is NOT in Watch Later
- Checkmark icon (green bg): Video IS in Watch Later

![dsfsadf](https://github.com/CharlesMagnuson/YouTube-Subscriptions-Watch-Later-Button/blob/main/CleanShot%202025-12-08%20at%2000.06.03%402x.png)

## HOW TO USE:
1. Install [Tampermonkey](https://www.tampermonkey.net/)
2. Navigate to [the script](https://raw.githubusercontent.com/CharlesMagnuson/YouTube-Subscriptions-Watch-Later-Button/main/youtube-subscriptions-watch-later.user.js) and use the Install option to add the script to Tampermonkey.
3. Load your [Subscriptions feed](https://www.youtube.com/feed/subscriptions).

## SECURITY NOTES:
- Only runs on youtube.com (verified by @match directive)
- Uses your existing authenticated session - no credentials stored
- All API calls go to official YouTube endpoints
