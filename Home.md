# Hotkeys
Hotkey support is currently implemented using a Chrome extension called AutoControl which allows the execution of JavaScript for a given key press combination.  The JavaScript is used to search for page elements (eg Buttons) and preform actions (eg click event).  Note that if TopStep changes the structure of their page this approach *may* break until updates can be made to index into the right element.  

**By downloading this code, you agree that it is for entertainment purposes only.  Authors assume no responsibility for any actions this code performs**

1. Download the following extension for Chrome https://www.autocontrol.app/
2. Import the following file [topstep-auto-control.acs](https://raw.githubusercontent.com/cargocultscience/topstepx/main/hotkeys/topstep-auto-control.acs) into the extension 
![image](https://github.com/cargocultscience/topstepx/assets/28972498/e64c03de-7827-4b09-a3c5-e81a057399be)
3. Once the file is loaded you should see sections like the following
![image](https://github.com/cargocultscience/topstepx/assets/28972498/331c03ff-8ec7-4340-9554-15bc18c8603b)
4. You may use your keyboard to execute any of the mapped shortcut

# StreamDeck
![image](https://github.com/cargocultscience/topstepx/assets/28972498/73a6be6b-f71f-46b9-acb8-de41312fe9c5)
1. StreamDeck profile for TopStepX Hotkeys can be downloaded here [TopStepX.Cargocult.streamDeckProfile](https://github.com/cargocultscience/topstepx/raw/main/hotkeys/TopStepX.Cargocult.streamDeckProfile)


# Current Mappings
## Order Buttons
* Buy
* Sell
* Join Bid
* Join Ask
* Close
* Reverse
* Cancel Orders
* Flatten All
* Cancel All

## Set Quantity 
* Hotkeys for setting the value of the quantity box to 1,2,3,4,5,10,15

## Market Buy/Sell Quantity
* Hotkeys for buy/sell of 1,2,3,4,5,10,15

## Join Passive Side of Book At Fixed Quantity
* Hotkeys for buy/sell of 1,2,3,4,5,10,15

## Change contract
* Generic function added to switch to any symbol 
* es, nq, gc, cl, ym, nkd, rty, si, mnq, mes explicitly mapped to numpad 1-9

## Future Hotkeys
My JavaScript skills are basic so more research is needed, but I would like to implement the following
* +/- scroll on futures contract
* Change account
* +/- scroll on account



