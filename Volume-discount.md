# On the Price Management home page, click the Price Adjustment Schedules tile.
Change the list view to All Price Adjustment Schedules. All the standard out-of-the-box price adjustment schedules are listed here.
1. Click Standard Price Adjustment Tier.
1. In the Details tab, ensure the Active checkbox isn’t selected. Salesforce Pricing requires deactivating a price adjustment schedule before adding new 1. tiers.
1. Click the Price Adjustment Tiers tab.
1. Click New.
1. Enter the details
1. Click Save.
1. Close the tabs for the new price adjustment tiers you just created.
1. Refresh the page. You can see the two newly created price adjustments tiers
1. On the Price Adjustment Schedule page, navigate to the Details tab.
1. Next to the Active checkbox, click the Edit icon.
1. Select the Active checkbox, and click Save.

# Refresh the Decision Table
To ensure that the latest pricing data is available in the Volume Discount Entries decision table, refresh it.

1. From Setup, in the Quick Find box, search for and select Decision Tables.
1. From the available decision tables list, click Volume Discount Entries.
1. Click the Refresh button.

# Add the Volume Discount Pricing Element
1. Get the Id of the Pricing tier 
<img width="1600" height="697" alt="image" src="https://github.com/user-attachments/assets/9cf0c8ae-a8b9-4856-a2df-b9fb786aff13" />

1. In the pricing procedure, deactivate it
1. Find the constant **VolumePASIdConstant**, update the value to the Id
1. Save the pricing procedure and activate it
