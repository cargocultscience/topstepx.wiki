# Hotkeys
Hotkey support is currently implemented using a Chrome extension called AutoControl which allows the execution of JavaScript for a given key press combination.  The JavaScript is used to search for page elements (eg Buttons) and preform actions (eg click event).  Note that if TopStepX changes the HTML structure of the page this approach *may* break until updates can be made to index into the right element.  

**By downloading this code, you agree that it is for entertainment purposes only.  Authors assume no responsibility for any actions this code performs**

**If you find this work useful, please considering donating [paypal](https://paypal.me/ChrisBreen?country.x=US&locale.x=en_US) / [venmo](https://account.venmo.com/pay?recipients=chrisbreen&txn=pay) so I can buy more TSX combines!**

0. Ensure that you have the "Order Panel" somewhere on the TSX page layout.  DOM traders take note, you may have turned this off.
![image](https://github.com/cargocultscience/topstepx/assets/28972498/65c6c071-591b-49d6-8176-9d67fb01cd20)
1. Download the following extension for Chrome https://www.autocontrol.app/
2. Import the following file [topstep-auto-control.acs](https://raw.githubusercontent.com/cargocultscience/topstepx/main/hotkeys/topstep-auto-control.acs) into the extension 
![image](https://github.com/cargocultscience/topstepx/assets/28972498/e64c03de-7827-4b09-a3c5-e81a057399be)
3. Once the file is loaded you should see sections like the following
![image](https://github.com/cargocultscience/topstepx/assets/28972498/331c03ff-8ec7-4340-9554-15bc18c8603b)
4. You may use your keyboard to execute any of the mapped shortcut

# StreamDeck
![image](https://github.com/cargocultscience/topstepx/assets/28972498/3ef3ac01-0d43-4ee5-8fd6-8302b7bd766b)

1. StreamDeck profile for TopStepX Hotkeys can be downloaded here [TopStepX.Cargocult.streamDeckProfile](https://github.com/cargocultscience/topstepx/raw/main/hotkeys/TopStepX.Cargocult.streamDeckProfile)

# Order Buttons
* Buy
* Sell
* Join Bid
* Join Ask
* Close
* Reverse
* Cancel Orders
* Flatten All
* Cancel All

# Set Quantity 
* Hotkeys for setting the value of the quantity box to 1,2,3,4,5,10,15

# Market Buy/Sell Quantity
* Hotkeys for buy/sell of 1,2,3,4,5,10,15

# Join Passive Side of Book At Fixed Quantity
* Hotkeys for buy/sell of 1,2,3,4,5,10,15

# Change contract
* Generic function added to switch to any symbol 
* es, nq, gc, cl, ym, nkd, rty, si, mnq, mes explicitly mapped to numpad 1-9

# Change account 
Account changing works by matching any part of a string (eg 'ACCOUNTFEB123' will match on '123').  Therefore make sure that the strings you use to reference accounts are unique relative to your set of account names.   I typically will use the last 5 digits of the account number.

Since everyone's account numbers will be different, and we wish to allow updates to the hotkey code to not wipe out peoples account data, we will allow for a small config file to live on the user's machine that is referenced by the hotkey system.  
![image](https://github.com/cargocultscience/topstepx/assets/28972498/c2d867be-a37e-460d-ac1a-19e67c481bd0)

By default this file is expected to be at C:\topstepx\hotkey-configs.js.  I suggest you put your file here to make hotkey updates easier in the future.  If you choose a different location that is ok but you will need to repoint to the new location when you take up a new AutoControl file (eg when a new feature is added)

The format of the account switching config is relatively simple
```
hotkey_accounts = ['practice', '12345']
```
The order in which the accounts appears in the above will determine which account maps to which hotkey.  
The way that this will work is that up to 20 (more can be added if needed) accounts are mapped to hotkeys:
* ctrl + numpad1...numpad0 for accounts 1-10
* alt + numpad1..numpad0 for accounts 11-20

For the example above 'practice' appears in position 1, the first account that matches 'practice' will be switched to when ctrl+numpad1 is pressed.
Similarly, '12345' appears in position 2 and therefore the first account that matches '12345' will be selected when ctrl+numpad2 is pressed.

## Installing and Editing Config
### Install
* sample config can be found here: https://github.com/cargocultscience/topstepx/blob/main/hotkeys/hotkey-config.js
* download the config and install it somewhere on your machine.  I highly recommend using C:\topstepx\ as a directory to avoid needing to make edits on hotkey code updates in the future.
### Edit
* you may use any text editor to change the value of the config to match your accounts
* additionally you may use AutoControls built in editor and edit the script "TopStepX Load Config"
![image](https://github.com/cargocultscience/topstepx/assets/28972498/318fdceb-ba10-4cd0-86e5-694847a9b42d)
![image](https://github.com/cargocultscience/topstepx/assets/28972498/dac3d7eb-87ca-4661-a9ce-c30e45c6017b)
### StreamDeck
* once this is in place you can map any StreamDeck key to the account switch key sequences defined above
![image](https://github.com/cargocultscience/topstepx/assets/28972498/07f962f1-b5be-42a2-9cc2-3bf9a897b767)



