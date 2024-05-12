![image](https://github.com/cargocultscience/topstepx/assets/28972498/fcda4247-51ce-4dd5-95bc-8bef88c3734d)
**If you find this work useful, please considering donating [paypal](https://paypal.me/ChrisBreen?country.x=US&locale.x=en_US) / [venmo](https://account.venmo.com/pay?recipients=chrisbreen&txn=pay) so I can buy more TSX combines!**

0. Ensure that you have the "Order Panel" somewhere on the TSX page layout.  DOM traders take note, you may have turned this off.
![image](https://github.com/cargocultscience/topstepx/assets/28972498/65c6c071-591b-49d6-8176-9d67fb01cd20)

1. Install the [CJS Extension for Chrome](https://chromewebstore.google.com/detail/custom-javascript-for-web/ddbjnfjiigjmcpcpkmhogomapikjbjdk?hl=en)

2. Open TopStepX.com and click the CJS extension icon.  Load the following [text](https://raw.githubusercontent.com/cargocultscience/topstepx/main/hotkeys/topstepx.hotkeys.cjs.bootstrap.js) directly into the editor window.
Once the text is inserted into the CJS editor click "Save"
![image](https://github.com/cargocultscience/topstepx/assets/28972498/4804d62f-dca7-4c54-92b7-41dee53537b2)

3. You may use your keyboard to execute any of the mapped shortcut.   By default the following shortcuts are provided

| key sequence | TSX actions |
| -------- | ------- |
| alt + ctrl + b | market buy |
| alt + ctrl + s | market sell |
| shift + alt + ctrl + b | join bid |
| shift + alt + ctrl + s | join ask |
| alt + ctrl + c | close position |
| alt + ctrl + r | reverse position |
| shift + alt + ctrl + c | cancel orders |
| alt + ctrl + f | flatten all |
| alt + ctrl + x | cancel all |
| alt + ctrl + digit1 | market buy quantity 1 |
| alt + ctrl + digit2 | market buy quantity 1 |
| alt + ctrl + digit3 | market buy quantity 1 |
| alt + ctrl + digit4 | market buy quantity 1 |
| alt + ctrl + digit5 | market buy quantity 1 |
| alt + ctrl + digit9 | market buy quantity 10 |
| alt + ctrl + digit0 | market buy quantity 15 |
| alt + ctrl + f1 | market sell quantity 1 |
| alt + ctrl + f2 | market sell quantity 2 |
| alt + ctrl + f3 | market sell quantity 3 |
| alt + ctrl + f4 | market sell quantity 4 |
| alt + ctrl + f5 | market sell quantity 5 |
| alt + ctrl + f9 | market sell quantity 10 |
| alt + ctrl + f10 | market sell quantity 15 |
| alt + digit1 | join bid quantity 1 |
| alt + digit2 | join bid quantity 2 |
| alt + digit3 | join bid quantity 3 |
| alt + digit4 | join bid quantity 4 |
| alt + digit5 | join bid quantity 5 |
| alt + digit9 | join bid quantity 10 |
| alt + digit0 | join bid quantity 15 |
| alt + f1 | join ask quantity 1 |
| alt + f2 | join ask quantity 2 |
| alt + f3 | join ask quantity 3 |
| alt + f4 | join ask quantity 4 |
| alt + f5 | join ask quantity 5 |
| alt + f9 | join ask quantity 10 |
| alt + f10 | join ask quantity 15 |
| alt + ctrl + numpad1 | change contract to NQ |
| alt + ctrl + numpad2 | change contract to ES |
| alt + ctrl + numpad3 | change contract to GC |
| alt + ctrl + numpad4 | change contract to CL |
| alt + ctrl + numpad5 | change contract to NKD |
| alt + ctrl + numpad6 | change contract to YM |
| alt + ctrl + numpad7 | change contract to SI |
| alt + ctrl + numpad8 | change contract to MNQ |
| alt + ctrl + numpad9 | change contract to MES |

| shift + alt + ctrl + digit1 | set quantity 1 |
| shift + alt + ctrl + digit1 | set quantity 1 |
| shift + alt + ctrl + digit1 | set quantity 1 |
| shift + alt + ctrl + digit1 | set quantity 1 |
| shift + alt + ctrl + digit1 | set quantity 1 |        
        // change quantity selected
        {"keys" : ["shift", "alt", "ctrl", "digit1"], "f" : () => setQuantity(1)},
        {"keys" : ["shift", "alt", "ctrl", "digit2"], "f" : () => setQuantity(2)},
        {"keys" : ["shift", "alt", "ctrl", "digit3"], "f" : () => setQuantity(3)},
        {"keys" : ["shift", "alt", "ctrl", "digit4"], "f" : () => setQuantity(4)},
        {"keys" : ["shift", "alt", "ctrl", "digit5"], "f" : () => setQuantity(5)},
        {"keys" : ["shift", "alt", "ctrl", "digit9"], "f" : () => setQuantity(10)},
        {"keys" : ["shift", "alt", "ctrl", "digit0"], "f" : () => setQuantity(15)},
        
        // switch to account
        {"keys" : ["ctrl", "numpad1"], "f" : () => setAccount(accounts[0])},
        {"keys" : ["ctrl", "numpad2"], "f" : () => setAccount(accounts[1])},
        {"keys" : ["ctrl", "numpad3"], "f" : () => setAccount(accounts[2])},
        {"keys" : ["ctrl", "numpad4"], "f" : () => setAccount(accounts[3])},
        {"keys" : ["ctrl", "numpad5"], "f" : () => setAccount(accounts[4])},
        {"keys" : ["ctrl", "numpad6"], "f" : () => setAccount(accounts[5])},
        {"keys" : ["ctrl", "numpad7"], "f" : () => setAccount(accounts[6])},
        {"keys" : ["ctrl", "numpad8"], "f" : () => setAccount(accounts[7])},
        {"keys" : ["ctrl", "numpad9"], "f" : () => setAccount(accounts[8])},
        
        // move stop to break even
        {"keys" : ["alt", "ctrl", "keye"], "f" : () => buttonClickStopBreakEven()},
```

# Override Hotkey Definitions
You may provide your own hotkey definitions by providing your own file.  This file must be accessible publicly on the internet.  Setting up your own github is a free way to accomplish this.  Use this file as a template and update the URL in the extension text
![image](https://github.com/cargocultscience/topstepx/assets/28972498/47121189-c8d7-4635-8c8c-cc2b1201d238)

# StreamDeck
![image](https://github.com/cargocultscience/topstepx/assets/28972498/888204e6-bc65-4e73-8f47-f6a6cbb21d4f)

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

To change the accounts that you switch to edit the following array in the extension bootstrap text:
![image](https://github.com/cargocultscience/topstepx/assets/28972498/914af822-5bb0-4672-9cca-1408d1eaf0ea)


