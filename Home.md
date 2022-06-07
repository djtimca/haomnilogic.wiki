# Welcome to the Hayward Omnilogic integration for Home Assistant. 

Install and usage instructions are provided on the main page of this repo (https://github.com/djtimca/haomnilogic).

# Tips for Best Usage

## Variable Speed Pumps

Unfortunately Home Assistant doesn't have a "pump" entity with variable speed capabilities, so we have leveraged the "switch" entity for all pumps and added a custom service which will allow you to control your variable speed pumps.

The pump speed for variable pumps is exposed as a sensor which you can track. I prefer to also have a control to use for the pump as a slider in my UI, so I found it easier to create a helper for this purpose. Go to the Helpers section of the setup in Home Assistant and create a new helper with the following characteristics:

* **Name:** `Pool Pump Speed`
* **Icon:** `mdi:gauge`
* **Minimum Value:** _The lowest % setting allowed on your pump - in my case this was_ `35`
* **Maximum Value:** `100`
* **Display Mode:** `Slider`
* **Step Size:** `1`
* **Unit of Measurement:** `%`
* **Entity ID:** `input_number.pool_pump_speed`


