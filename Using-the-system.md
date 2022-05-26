**NOTE: This refers to the latest tagged release and not the files in the main branch, this page will be updated soon**

# Using the system

## Before you begin, please read this paragraph
The system is setup in the following way, imagine you sell used computer games, you may sell a game such as 'GTAV' for Xbox One, all copies of the game have the same description and postage rates etc, so in Keeping Stock you can create a unique _SKU (Stock Keeping Unit)_ number. However, you may have 10 different copies of the game, each purchased on a different date for a different price, in Keeping stock you can create a unique _purchase id_ number to keep track of unique costs.

## Your first purchase
_You will now add your first stock item._

1. On the home page hit the 'Purchase' button.
1. First, you will need to create a new SKU, so go ahead and hit the 'new sku' link.
1. Give your stock item a helpful description and choose the correct postage rate (this can be altered later). Then hit the 'Submit' button.
1. You are now returned to the purchase page, and your new SKU number has been populated. Continue to complete the form fields then hit the 'submit' button once done.

Upon returning to the homepage you will notice your first item in the table. Clicking the 'puchase id' number in the table will take you to a helpful page that details the various costs involved in selling, and at the bottom you can see the minimum value you must sell for to achieve your margin.

## Your first sale
_Congratulations, you have sold something, now time to update the table_

1. Use the search functionality to find the item you have sold, make a not of it's purchase id.
1. On the home page hit the 'Sale' button
1. Tap in the purchase id you noted down earlier, then type how many units you sold. Now hit the 'Submit' button to complete.

Upon returning to the homepage you will notice table has been updated. You can use the radio button above the table to remove items that you no longer have in stock from view.


## Updating various settings
Hitting the 'Settings' tab will allow you to amend the various values that calculate the required selling price in the purchase id summary. (found by clicking on the 'purchase id' number in the table on the home page). The defaults are the current (as of the last version) rates to sell on eBay and receive money on PayPal for regular users.

If the royal mail postage rates change I will post an update on GitHub, download the updated files and navigate to settings and click to adjust the rates, then click to set all rates to the new prices. The rates will then be adjusted, leaving your stock data intact.

## Backing up your data
On your server you should see a file called 'Keeping Stock.db' once you have visited the home page for the first time. This contains all of your data, you should regularly make a copy of this file.

If you apply any updates, always ensure this file is not deleted, any other file can be replaced as and when needed.

