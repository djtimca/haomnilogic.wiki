# Welcome to the Hayward Omnilogic integration for Home Assistant. 

Install and usage instructions are provided on the main page of this repo (https://github.com/djtimca/haomnilogic).

# Tips for Best Usage

## Sensors

We provide a few dashboard widgets and blocks which might be useful to you for some of your general sensors on our [Sensors](https://github.com/djtimca/haomnilogic/wiki/Sensors) page.

## Variable Speed Pumps

Unfortunately Home Assistant doesn't have a "pump" entity with variable speed capabilities, so we have leveraged the "switch" entity for all pumps and added a custom service which will allow you to control your variable speed pumps.

I've added my recommended additional configurations on the [Variable Speed Pumps](https://github.com/djtimca/haomnilogic/wiki/Variable-Speed-Pumps) page.

## Water Heaters

Overall the Home Assistant water heater entity works well, but the Dashboard controls aren't awesome out of the box. I've provided my setup for a great control card and also a way to track the history/usage of your water heater over time on the [Water Heaters](https://github.com/djtimca/haomnilogic/wiki/Water-Heaters) page.