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

```
        // market buy
        {"keys" : ["alt", "ctrl", "keyb"], "f" : () => buttonClickBuySellMarket(true)},
        // market sell
        {"keys" : ["alt", "ctrl", "keys"], "f" : () => buttonClickBuySellMarket(false)},
        // join bid
        {"keys" : ["shift", "alt", "ctrl", "keyb"], "f" : () => buttonClickBuySellJoin(true)},
        // join ask
        {"keys" : ["shift", "alt", "ctrl", "keys"], "f" : () => buttonClickBuySellJoin(false)},
        // close position
        {"keys" : ["alt", "ctrl", "keyc"], "f" : () => buttonClickClosePosition()},
        // reverse position
        {"keys" : ["alt", "ctrl", "keyr"], "f" : () => buttonClickReversePosition()},
        // cancel orders
        {"keys" : ["shift", "alt", "ctrl", "keyc"], "f" : () => buttonClickCancelOrders()},
        // flatten all
        {"keys" : ["alt", "ctrl", "keyf"], "f" : () => buttonClickFlattenAll()},
        // cancel all
        {"keys" : ["alt", "ctrl", "keyx"], "f" : () => buttonClickCancelAll()},
        
        // buy quantity 1 at market
        {"keys" : ["alt", "ctrl", "digit1"], "f" : () => buttonClickBuySellMarketQuantity(true, '1')},
        // buy quantity 2 at market
        {"keys" : ["alt", "ctrl", "digit2"], "f" : () => buttonClickBuySellMarketQuantity(true, '2')},
        // buy quantity 3 at market
        {"keys" : ["alt", "ctrl", "digit3"], "f" : () => buttonClickBuySellMarketQuantity(true, '3')},
        // buy quantity 4 at market
        {"keys" : ["alt", "ctrl", "digit4"], "f" : () => buttonClickBuySellMarketQuantity(true, '4')},
        // buy quantity 5 at market
        {"keys" : ["alt", "ctrl", "digit5"], "f" : () => buttonClickBuySellMarketQuantity(true, '5')},
        // buy quantity 10 at market
        {"keys" : ["alt", "ctrl", "digit9"], "f" : () => buttonClickBuySellMarketQuantity(true, '10')},
        // buy quantity 15 at market
        {"keys" : ["alt", "ctrl", "digit0"], "f" : () => buttonClickBuySellMarketQuantity(true, '15')},
        // sell quantity 1 at market
        {"keys" : ["alt", "ctrl", "f1"], "f" : () => buttonClickBuySellMarketQuantity(false, '1')},
        // sell quantity 2 at market
        {"keys" : ["alt", "ctrl", "f2"], "f" : () => buttonClickBuySellMarketQuantity(false, '2')},
        // sell quantity 3 at market
        {"keys" : ["alt", "ctrl", "f3"], "f" : () => buttonClickBuySellMarketQuantity(false, '3')},
        // sell quantity 4 at market
        {"keys" : ["alt", "ctrl", "f4"], "f" : () => buttonClickBuySellMarketQuantity(false, '4')},
        // sell quantity 5 at market
        {"keys" : ["alt", "ctrl", "f5"], "f" : () => buttonClickBuySellMarketQuantity(false, '5')},
        // sell quantity 10 at market
        {"keys" : ["alt", "ctrl", "f9"], "f" : () => buttonClickBuySellMarketQuantity(false, '10')},
        // sell quantity 15 at market
        {"keys" : ["alt", "ctrl", "f10"], "f" : () => buttonClickBuySellMarketQuantity(false, '15')},

        // join bid with quantity 1
        {"keys" : ["alt", "digit1"], "f" : () => buttonClickBuySellJoinQuantity(true, '1')},
        // join bid with quantity 2
        {"keys" : ["alt", "digit2"], "f" : () => buttonClickBuySellJoinQuantity(true, '2')},
        // join bid with quantity 3
        {"keys" : ["alt", "digit3"], "f" : () => buttonClickBuySellJoinQuantity(true, '3')},
        // join bid with quantity 4
        {"keys" : ["alt", "digit4"], "f" : () => buttonClickBuySellJoinQuantity(true, '4')},
        // join bid with quantity 5
        {"keys" : ["alt", "digit5"], "f" : () => buttonClickBuySellJoinQuantity(true, '5')},
        // join bid with quantity 10
        {"keys" : ["alt", "digit9"], "f" : () => buttonClickBuySellJoinQuantity(true, '10')},
        // join bid with quantity 15
        {"keys" : ["alt", "digit0"], "f" : () => buttonClickBuySellJoinQuantity(true, '15')},
        // join ask with quantity 1
        {"keys" : ["alt", "f1"], "f" : () => buttonClickBuySellJoinQuantity(false, '1')},
        // join ask with quantity 2
        {"keys" : ["alt", "f2"], "f" : () => buttonClickBuySellJoinQuantity(false, '2')},
        // join ask with quantity 3
        {"keys" : ["alt", "f3"], "f" : () => buttonClickBuySellJoinQuantity(false, '3')},
        // join ask with quantity 4
        {"keys" : ["alt", "f4"], "f" : () => buttonClickBuySellJoinQuantity(false, '4')},
        // join ask with quantity 5
        {"keys" : ["alt", "f5"], "f" : () => buttonClickBuySellJoinQuantity(false, '5')},
        // join ask with quantity 10
        {"keys" : ["alt", "f9"], "f" : () => buttonClickBuySellJoinQuantity(false, '10')},
        // join ask with quantity 15
        {"keys" : ["alt", "f10"], "f" : () => buttonClickBuySellJoinQuantity(false, '15')},

        // change contract
        {"keys" : ["alt", "ctrl", "numpad1"], "f" : () => setContract('nq', 10)},
        {"keys" : ["alt", "ctrl", "numpad2"], "f" : () => setContract('es', 10)},
        {"keys" : ["alt", "ctrl", "numpad3"], "f" : () => setContract('gc', 10)},
        {"keys" : ["alt", "ctrl", "numpad4"], "f" : () => setContract('cl', 10)},
        {"keys" : ["alt", "ctrl", "numpad5"], "f" : () => setContract('nkd', 10)},
        {"keys" : ["alt", "ctrl", "numpad6"], "f" : () => setContract('ym', 10)},
        {"keys" : ["alt", "ctrl", "numpad7"], "f" : () => setContract('si', 10)},
        {"keys" : ["alt", "ctrl", "numpad8"], "f" : () => setContract('mnq', 10)},
        {"keys" : ["alt", "ctrl", "numpad9"], "f" : () => setContract('mes', 10)},
        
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


