![image](https://github.com/cargocultscience/topstepx/assets/28972498/fcda4247-51ce-4dd5-95bc-8bef88c3734d)
**If you find this work useful, please considering donating [paypal](https://paypal.me/ChrisBreen?country.x=US&locale.x=en_US) / [venmo](https://account.venmo.com/pay?recipients=chrisbreen&txn=pay) so I can buy more TSX combines!**

Alternatively, if you are interested in purchasing a StreamDeck to use with hotkeys, you may consider using my affiliate links to support my work.

* [StreamDeck XL](https://amzn.to/3x3ShdS) 32 Keys
* [StreamDeck MK2](https://amzn.to/4aSLjGm) 15 Keys
* [StreamDeck MK2 Atomic Purple Limited Edition](https://amzn.to/3WpI0T5) 15 Keys 
<img src="https://github.com/user-attachments/assets/3c3b6323-06dc-4cfb-b747-bbd9b610398a" width=25% height=25%>

* [StreamDeck Mini](https://amzn.to/3ReLQLY) 6 Keys



**By downloading this code, you agree that it is for entertainment purposes only.  Authors assume no responsibility for any actions this code performs**

# Installation and Setup


1. Ensure that you have the "Order Panel" somewhere on the TSX page layout.  Change Order Type to Market. _DOM traders take note, you may have removed the order panel._

![image](https://github.com/cargocultscience/topstepx/assets/154296113/9d66a6d8-fd50-4a1f-ad68-b91522d46dda)

2. Install the [Page Manipulator](https://chromewebstore.google.com/detail/page-manipulator/mdhellggnoabbnnchkeniomkpghbekko) Chrome Extension

3. Open [TopStepX](https://topstepx.com) and click the Page Manipulator extension icon.  
![image](https://github.com/cargocultscience/topstepx/assets/28972498/52edd5a8-f8e7-44d0-8644-439847250826)
* Click JavaScript button

![image](https://github.com/cargocultscience/topstepx/assets/28972498/f5a59394-7334-4394-a7f5-56ca7ecd41ed)
* Click "New"

![image](https://github.com/cargocultscience/topstepx/assets/28972498/795cc880-8a9e-4a60-80bf-d8cf6fdbcdb0)
* Give a name of "topstepx" and click "Make" button

![image](https://github.com/cargocultscience/topstepx/assets/28972498/2c74e3f6-6c7f-4175-8eef-624c83ef5356)
* Copy and paste the following [text](https://raw.githubusercontent.com/cargocultscience/topstepx/main/hotkeys/topstepx.hotkeys.pagemanipulator.bootstrap.js) directly into the editor window.
* Click "Active" checkbox
* Type "topstepx.com" for "Active Websites"
* Select "Recursive" for "Matching Pages"

Finally click the "Manipulate" button ensure that your Page Manipulator icon shows "on" 
![image](https://github.com/cargocultscience/topstepx/assets/28972498/50a860fb-5b7f-45f7-9735-b8ee8e9b7fad)

# Default Hotkey Definitions
You may use your keyboard to execute any of the mapped shortcuts: 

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
| alt + ctrl + u | change contract to NQ |
| alt + ctrl + i | change contract to ES |
| alt + ctrl + o | change contract to GC |
| alt + ctrl + p | change contract to CL |
| alt + ctrl + g | change contract to NKD |
| alt + ctrl + h | change contract to YM |
| alt + ctrl + j | change contract to SI |
| alt + ctrl + k | change contract to MNQ |
| alt + ctrl + l | change contract to MES |
| shift + alt + ctrl + digit1 | set quantity 1 |
| shift + alt + ctrl + digit2 | set quantity 2 |
| shift + alt + ctrl + digit3 | set quantity 3 |
| shift + alt + ctrl + digit4 | set quantity 4 |
| shift + alt + ctrl + digit5 | set quantity 5 |        
| shift + alt + ctrl + digit9 | set quantity 10 |        
| shift + alt + ctrl + digit0 | set quantity 15 |        
| shift + alt + ctrl + u | change to account 1 |
| shift + alt + ctrl + i | change to account 2 |
| shift + alt + ctrl + o | change to account 3 |
| shift + alt + ctrl + p | change to account 4 |
| shift + alt + ctrl + g | change to account 5 |
| shift + alt + ctrl + h | change to account 6 |
| shift + alt + ctrl + j | change to account 7 |
| shift + alt + ctrl + k | change to account 8 |
| shift + alt + ctrl + l | change to account 9 |
| shift + ctrl + alt + e | move stop to break even | 
| shift + ctrl + alt + d | center the DOM on the Last Price | 
| alt + ctrl + m | increase quantity |
| alt + ctrl + n | decrease quantity |

# Override Hotkey Definitions
You may provide your own hotkey definitions by editing the code inside the Page Manipulator script:
![image](https://github.com/cargocultscience/topstepx/assets/28972498/66434281-6af8-476e-95ac-bc452bb2687c)
All keys listed in the brackets ([....]) must be pressed for the action to fire.  For example [key1, key2, key3] means that key1, key2 and key3 must all be pushed to fire that action.

* "modifier" keys are:
  * shift
  * ctrl
  * alt
  * meta

* Letters are 'key' plus the letter 
  * eg. 'e' will be 'keye'

* Numbers appear as digit0...digit9
* F-Keys are f1...f12


# StreamDeck
![image](https://github.com/cargocultscience/topstepx/assets/28972498/888204e6-bc65-4e73-8f47-f6a6cbb21d4f)

1. StreamDeck profile for TopStepX Hotkeys can be downloaded here [TopStepX.Cargocult.PageManipulator.streamDeckProfile](https://github.com/cargocultscience/topstepx/raw/main/hotkeys/TopStepX.Cargocult.PageManipulator.streamDeckProfile)

# Mapped Functionality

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
* es, nq, gc, cl, ym, nkd, rty, si, mnq, mes explicitly mapped (see above)

## Change account 
Account changing works by matching any part of a string (eg 'ACCOUNTFEB123' will match on '123').  Therefore make sure that the strings you use to reference accounts are unique relative to your set of account names.   I typically will use the last 5 digits of the account number.

To change the accounts that you switch to edit the following array in the extension bootstrap text:
![image](https://github.com/cargocultscience/topstepx/assets/28972498/84aa6c33-a7e3-43f7-940b-b1ae974fd692)

# Financial Juice Econ Calendar and News Feed
Starting with version 4.3.0 you will get Financial Juice news and calendar widgets by default.  You may turn this off by setting the relevant flags to false
![image](https://github.com/cargocultscience/topstepx/assets/28972498/451514b1-9095-4827-ac22-24716c66b3a3)

![image](https://github.com/cargocultscience/topstepx/assets/28972498/9d5af1dc-7410-490d-bdb5-f26d1213399e)

# Notes
On some keyboards (MacBook) you may need to press "fn" to activate function keys which are required for keybinds that use function keys.



