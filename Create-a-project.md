# Create a project

```powershell
sf project generate --name "Revenue Scratch" --manifest
```

# Update the project-scratch-def.json file
```json
{
  "orgName": "Spring 26 Scratch Revenue",
  "edition": "developer",
  "hasSampleData": "false",
  "features": [
    "AnalyticsAdminPerms",
    "B2BCommerce",
    "BillingAdvanced",
    "BusinessRulesEngine",
    "Communities",
    "ContactsToMultipleAccounts",
    "ContextService",
    "CoreCpq",
    "CPQ",
    "CustomerCommunityPlus",
    "DevelopmentWave",
    "DocGen",
    "DocGenDesigner",
    "Einstein1AIPlatform",
    "EnableSetPasswordInApi",
    "ExternalClientApps",
    "ExternalIdentityLogin",
    "FieldAuditTrail",
    "FieldService:10",
    "FieldServiceDispatcherUser:10",
    "FieldServiceMobileUser:10",
    "FieldServiceSchedulingUser:10",
    "InvoiceManagement",
    "LightningSalesConsole",
    "LightningServiceConsole",
    "OrderManagement",
    "OrderSaveBehaviorBoth",
    "OrderSaveLogicEnabled",
    "PartnerCommunity",
    "PersonAccounts",
    "ProductCatalogManagementPCAddOn",
    "SalesforceConfiguratorEngine",
    "SalesforceIdentityForCommunities",
    "SalesforcePricing",
    "SalesUser",
    "ServiceCloud",
    "ServiceUser",
    "Sites",
    "UsageManagement"
  ],
  "language": "en_GB",
  "country": "GB",
  "settings": {
    "billingSettings": {
      "enableBillingSetup": true
    },
    "omniChannelSettings": {
      "enableOmniChannel": true
    },
    "communitiesSettings": {
      "enableNetworksEnabled": true
    },
    "chatterSettings": {
      "enableChatter": true
    },
    "currencySettings": {
      "enableMultiCurrency": true
    },
    "customAddressFieldSettings": {
      "enableCustomAddressField": true
    },
    "liveAgentSettings": {
      "enableLiveAgent": true
    },
    "pathAssistantSettings": {
      "pathAssistantEnabled": true
    },
    "userManagementSettings": {
      "enableNewProfileUI": true
    },
    "languageSettings": {
      "enableTranslationWorkbench": true
    },
    "commerceSettings": {
      "commerceEnabled": true
    },
    "experienceBundleSettings": {
      "enableExperienceBundleMetadata": true
    },
    "lightningExperienceSettings": {
      "enableS1DesktopEnabled": true
    },
    "mobileSettings": {
      "enableS1EncryptedStoragePref2": false
    },
    "industriesContextSettings": {
      "enableContextDefinitions": true
    },
    "opportunitySettings": {
      "enableOpportunityTeam": true
    },
    "revenueManagementSettings": {
      "enableCoreCPQ": true
    },
    "orderManagementSettings": {
      "enableOrderManagement": true
    },
    "orderSettings": {
      "enableOrders": true,
      "enableEnhancedCommerceOrders": true,
      "enableOrderEvents": true,
      "enableOptionalPricebook": true,
      "enableZeroQuantity": true,
      "enableNegativeQuantity": true
    },
    "quoteSettings": {
      "enableQuote": true,
      "enableQuotesWithoutOppEnabled": true
    },
    "industriesPricingSettings": {
      "enableSalesforcePricing": true
    },
    "industriesRatingSettings": {
      "enableRating": true,
      "enableRatingWaterfall": true,
      "enableRatingWaterfallPersistence": true
    },
    "DynamicFulfillmentOrchestratorSettings": {
      "enableDFOPref": true
    },
    "einsteinGptSettings": {
      "enableEinsteinGptPlatform": true
    },
    "fieldServiceSettings": {
      "fieldServiceOrgPref": true,
      "enableWorkOrders": true
    }
  },
  "objectSettings": {
    "account": {
      "sharingModel": "private",
      "defaultRecordType": "default"
    },
    "case": {
      "sharingModel": "private",
      "defaultRecordType": "default"
    },
    "opportunity": {
      "sharingModel": "private",
      "defaultRecordType": "default"
    },
    "order": {
      "sharingModel": "private",
      "defaultRecordType": "default"
    },
    "ServiceAppointment": {
      "sharingModel": "private",
      "defaultRecordType": "default"
    },
    "ServiceResource": {
      "sharingModel": "private",
      "defaultRecordType": "default"
    }
  }
}
```

# Create the scratch org
```powershell
sf org create scratch --definition-file .\config\project-scratch-def.json --alias "Spring 26 Scratch Revenue" --set-default
```

# Generate password
```powershell
sf org generate password
```