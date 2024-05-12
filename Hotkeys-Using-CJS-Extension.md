0. Ensure that you have the "Order Panel" somewhere on the TSX page layout.  DOM traders take note, you may have turned this off.
![image](https://github.com/cargocultscience/topstepx/assets/28972498/65c6c071-591b-49d6-8176-9d67fb01cd20)
1. Download the following extension for Chrome https://chromewebstore.google.com/detail/custom-javascript-for-web/ddbjnfjiigjmcpcpkmhogomapikjbjdk?hl=en

2. Open TopStepX.com and click the CJS extension.  Load the following [text](https://raw.githubusercontent.com/cargocultscience/topstepx/main/hotkeys/topstepx.hotkeys.cjs.bootstrap.js) directly into the editor window.
Once the text is inserted into the CJS editor click "Save"
![image](https://github.com/cargocultscience/topstepx/assets/28972498/4804d62f-dca7-4c54-92b7-41dee53537b2)

3. You may use your keyboard to execute any of the mapped shortcut.   By default the following shortcuts are provided
```
   var hotkeys = [
        {"keys" : ["alt", "ctrl", "keyb"], "f" : () => buttonClickBuySellMarket(true)},
        {"keys" : ["alt", "ctrl", "keys"], "f" : () => buttonClickBuySellMarket(false)},
        {"keys" : ["shift", "alt", "ctrl", "keyb"], "f" : () => buttonClickBuySellJoin(true)},
        {"keys" : ["shift", "alt", "ctrl", "keyb"], "f" : () => buttonClickBuySellJoin(false)},
        {"keys" : ["alt", "ctrl", "keyc"], "f" : () => buttonClickClosePosition()},
        {"keys" : ["alt", "ctrl", "keyr"], "f" : () => buttonClickReversePosition()},
        {"keys" : ["shift", "alt", "ctrl", "keyc"], "f" : () => buttonClickCancelOrders()},
        {"keys" : ["alt", "ctrl", "keyf"], "f" : () => buttonClickFlattenAll()},
        {"keys" : ["alt", "ctrl", "keyx"], "f" : () => buttonClickCancelAll()},
        
        {"keys" : ["alt", "ctrl", "digit1"], "f" : () => buttonClickBuySellMarketQuantity(true, '1')},
        {"keys" : ["alt", "ctrl", "digit2"], "f" : () => buttonClickBuySellMarketQuantity(true, '2')},
        {"keys" : ["alt", "ctrl", "digit3"], "f" : () => buttonClickBuySellMarketQuantity(true, '3')},
        {"keys" : ["alt", "ctrl", "digit4"], "f" : () => buttonClickBuySellMarketQuantity(true, '4')},
        {"keys" : ["alt", "ctrl", "digit5"], "f" : () => buttonClickBuySellMarketQuantity(true, '5')},
        {"keys" : ["alt", "ctrl", "digit9"], "f" : () => buttonClickBuySellMarketQuantity(true, '10')},
        {"keys" : ["alt", "ctrl", "digit0"], "f" : () => buttonClickBuySellMarketQuantity(true, '15')},
        {"keys" : ["alt", "ctrl", "f1"], "f" : () => buttonClickBuySellMarketQuantity(false, '1')},
        {"keys" : ["alt", "ctrl", "f2"], "f" : () => buttonClickBuySellMarketQuantity(false, '2')},
        {"keys" : ["alt", "ctrl", "f3"], "f" : () => buttonClickBuySellMarketQuantity(false, '3')},
        {"keys" : ["alt", "ctrl", "f4"], "f" : () => buttonClickBuySellMarketQuantity(false, '4')},
        {"keys" : ["alt", "ctrl", "f5"], "f" : () => buttonClickBuySellMarketQuantity(false, '5')},
        {"keys" : ["alt", "ctrl", "f9"], "f" : () => buttonClickBuySellMarketQuantity(false, '10')},
        {"keys" : ["alt", "ctrl", "f10"], "f" : () => buttonClickBuySellMarketQuantity(false, '15')},

        {"keys" : ["alt", "digit1"], "f" : () => buttonClickBuySellJoinQuantity(true, '1')},
        {"keys" : ["alt", "digit2"], "f" : () => buttonClickBuySellJoinQuantity(true, '2')},
        {"keys" : ["alt", "digit3"], "f" : () => buttonClickBuySellJoinQuantity(true, '3')},
        {"keys" : ["alt", "digit4"], "f" : () => buttonClickBuySellJoinQuantity(true, '4')},
        {"keys" : ["alt", "digit5"], "f" : () => buttonClickBuySellJoinQuantity(true, '5')},
        {"keys" : ["alt", "digit9"], "f" : () => buttonClickBuySellJoinQuantity(true, '10')},
        {"keys" : ["alt", "digit10"], "f" : () => buttonClickBuySellJoinQuantity(true, '15')},
        {"keys" : ["alt", "f1"], "f" : () => buttonClickBuySellJoinQuantity(false, '1')},
        {"keys" : ["alt", "f2"], "f" : () => buttonClickBuySellJoinQuantity(false, '2')},
        {"keys" : ["alt", "f3"], "f" : () => buttonClickBuySellJoinQuantity(false, '3')},
        {"keys" : ["alt", "f4"], "f" : () => buttonClickBuySellJoinQuantity(false, '4')},
        {"keys" : ["alt", "f5"], "f" : () => buttonClickBuySellJoinQuantity(false, '5')},
        {"keys" : ["alt", "f9"], "f" : () => buttonClickBuySellJoinQuantity(false, '10')},
        {"keys" : ["alt", "f10"], "f" : () => buttonClickBuySellJoinQuantity(false, '15')},

        {"keys" : ["alt", "ctrl", "numpad1"], "f" : () => setContract('nq', 10)},
        {"keys" : ["alt", "ctrl", "numpad2"], "f" : () => setContract('es', 10)},
        {"keys" : ["alt", "ctrl", "numpad3"], "f" : () => setContract('gc', 10)},
        {"keys" : ["alt", "ctrl", "numpad4"], "f" : () => setContract('cl', 10)},
        {"keys" : ["alt", "ctrl", "numpad5"], "f" : () => setContract('nkd', 10)},
        {"keys" : ["alt", "ctrl", "numpad6"], "f" : () => setContract('ym', 10)},
        {"keys" : ["alt", "ctrl", "numpad7"], "f" : () => setContract('si', 10)},
        {"keys" : ["alt", "ctrl", "numpad8"], "f" : () => setContract('mnq', 10)},
        {"keys" : ["alt", "ctrl", "numpad9"], "f" : () => setContract('mes', 10)},
        
        {"keys" : ["shift", "alt", "ctrl", "digit1"], "f" : () => setQuantity(1)},
        {"keys" : ["shift", "alt", "ctrl", "digit2"], "f" : () => setQuantity(2)},
        {"keys" : ["shift", "alt", "ctrl", "digit3"], "f" : () => setQuantity(3)},
        {"keys" : ["shift", "alt", "ctrl", "digit4"], "f" : () => setQuantity(4)},
        {"keys" : ["shift", "alt", "ctrl", "digit5"], "f" : () => setQuantity(5)},
        {"keys" : ["shift", "alt", "ctrl", "digit9"], "f" : () => setQuantity(10)},
        {"keys" : ["shift", "alt", "ctrl", "digit0"], "f" : () => setQuantity(15)},
        
        {"keys" : ["ctrl", "numpad1"], "f" : () => setAccount(accounts[0])},
        {"keys" : ["ctrl", "numpad2"], "f" : () => setAccount(accounts[1])},
        {"keys" : ["ctrl", "numpad3"], "f" : () => setAccount(accounts[2])},
        {"keys" : ["ctrl", "numpad4"], "f" : () => setAccount(accounts[3])},
        {"keys" : ["ctrl", "numpad5"], "f" : () => setAccount(accounts[4])},
        {"keys" : ["ctrl", "numpad6"], "f" : () => setAccount(accounts[5])},
        {"keys" : ["ctrl", "numpad7"], "f" : () => setAccount(accounts[6])},
        {"keys" : ["ctrl", "numpad8"], "f" : () => setAccount(accounts[7])},
        {"keys" : ["ctrl", "numpad9"], "f" : () => setAccount(accounts[8])},
        {"keys" : ["alt", "ctrl", "keye"], "f" : () => buttonClickStopBreakEven()},
    ];
```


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
