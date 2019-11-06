# Project overview

# APIs

## Display Message

- **msg/** - Displays on all devices that can output text. *No formatting on a msg - it is just plain text

## Display Led Messages
- **ledMsg/table-**# - (ex: ledMsg/table-1) Displays a Message on a specific table. *Optional formation information can be included in Msg 
- **ledMsg/all** - Displays a Message on All Tables



## Alerts - Notify  
- **alert/red** - Displays a Message with Red background and white text on all displays
- **alert/yellow** - Displays a Message with black background and yellow text on all displays
- **alert/green** - Displays a Message with Green background and white text on all displays

## Lights - Change the state of a Light(s)
- **light/all** - Turn on/off or change the State of all Lights
- **light/(#)** - Turn on/off or change the State of an individual Light

## Sensor

- **sensor/(#)/temp** - Sends sensor temp data out on a channel specific to table number
- **sensor/(#)/humidity** - Sends sensor temp data out on a channel specific to table number
- **sensor/(#)/pressure** - Sends sensor temp data out on a channel specific to table number

## Cameras

- **camera/motion/**(#) - When motion is detected
- **camera/image/**(#) - Have a specific Camera take an picture

## SUSE Mode

- **susemode/**{on/off} - When enabled everything should react. All Lights should slowly flash bright green, Music Should play from all the Alexa Speakers (one of the SUSE Band's Songs), The LED Displays should play an animation....

# Group Overview

## Display 
Project Wiki - https://github.com/wiredquill/c101-display/wiki

GitHub Project - https://github.com/wiredquill/c101-display

Project Leader - Rick Ashford w/ Fred Langen 

## Sensors 
Project Wiki - https://github.com/wiredquill/c101-sensors/wiki

GitHub Project - https://github.com/wiredquill/c101-sensors

Project Leader - Jonas Forsberg w/ Dan Hodge

## Input 
Project Wiki - https://github.com/wiredquill/c101-input/wiki

GitHub Project - https://github.com/wiredquill/c101-input

Project Leader - Niel Bornstein

## Translate 
Project Wiki - https://github.com/wiredquill/c101-translate/wiki

GitHub Project - https://github.com/wiredquill/c101-translate

Project Leader - Patrick Swartz

## Lights 
Project Wiki - https://github.com/wiredquill/c101-lights/wiki

GitHub Project - https://github.com/wiredquill/c101-lights

Project Leader - Brian Six

## Social 
Project Wiki - https://github.com/wiredquill/c101-social/wiki

GitHub Project - https://github.com/wiredquill/c101-social

Project Leader - Rodolfo Bejarano

## News 
Project Wiki - https://github.com/wiredquill/c101-news/wiki

GitHub Project - https://github.com/wiredquill/c101-news

Project Leader - Michael Carrington

## Calendar/Mail 
Project Wiki - https://github.com/wiredquill/c101-calendar/wiki

GitHub Project - https://github.com/wiredquill/c101-calendar

Project Leader - Dwain Sims

## Amazon Alexa/Echo 
Project Wiki - https://github.com/wiredquill/c101-amazon/wiki

GitHub Project - https://github.com/wiredquill/c101-amazon

Project Leader - Craig Liddle

## Weather 
Project Wiki - https://github.com/wiredquill/c101-weather/wiki

GitHub Project - https://github.com/wiredquill/c101-weather

Project Leader - Nathan Nelson

## Cameras 
Project Wiki - https://github.com/wiredquill/c101-cameras/wiki

GitHub Project - https://github.com/wiredquill/c101-cameras

Project Leader - Peter Andersson

## Dashboard/Grafana/Prometheus 
Project Wiki - https://github.com/wiredquill/c101-dashboard/wiki

GitHub Project - https://github.com/wiredquill/c101-dashboard

Project Leader - Jeff Lindholm
