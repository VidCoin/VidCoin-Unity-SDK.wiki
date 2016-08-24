# Vidcoin Unity - QuickStart Guide

## Overview						
Vidcoin SDK enables you to broadcast videos in your games in order to give users access to restricted content or to obtain virtual currency for free.
This document and the archive contain all the information you need in order to integrate our solution and start broadcasting videos. You’ll find an integration example inside unitypackage. You can also contact us directly at publishers@vidcoin.com.

## Account Settings						
An approved and valid publisher account is necessary in order to use the SDK. If you do not have an account, please sign up directly on https://manager.vidcoin.com/publishers.
This also grants you access to statistics and detailed reports in our Publisher backoffice in the Vidcoin manager.

### App Creation
You can access App Creation in the “App” menu of your publisher area. The creation of an app generates an “App ID” which will be mandatory in order to use the Vidcoin SDK. 

### Placement Creation			
A Placement represents the zone in your app where the videos will be available for broadcasting. There are different settings available for any app Placement:
- Minimum Payout: corresponds to the minimum revenue that a video must generate in order to be offered to a user. We recommend you to set "No minimum payout" to get more videos. We will automatically give you the highest pricing.
- Test Mode: when “Test Mode” is activated, the Placement will always display videos for users, without any restrictions. Test mode placements do not generate any revenue.

#### Access Sponsoring		
An Access Sponsoring placement allows users to access a specific part of the game by watching a video. The user does not necessarily need to be logged in to your game in order to access videos. The process does not need a server-side callback and is only executed on the client-side.

#### Item Sponsoring					
An Item Sponsoring placement rewards the player with virtual currency. The user must therefore be logged in and have a specific and unique identifier. The validation of the transaction uses a secured server callback to credit the user.
The following settings can be defined for all Item Sponsoring placements:			
- Callback URL: URL that will be used to validate the transaction (please see “Set up of a server callback”)			
- Virtual Currency Name: name of your virtual currency			
- You can choose 2 types of rewards for the user:
    - Exchange rate: rate defining how much 1€ equals of your virtual currency. Please note that we recommend that you use a low exchange rate such that 1€ = 1000 of your virtual currency. This will prevent any problems of crediting users with small amounts of virtual currency.
    - Fixed reward: amount of virtual currency the user will be rewarded for 1 view.