# Additional synthetic MuleSoft auction APIs

This supplemental package contains 35 projects x 5 files = 175 project files, plus 2 documentation files.
Merge the `generated-auction-apis` folder into the previous `combined-mule-code-dev/generated-auction-apis` folder.
The prior repository had 125 files, so the merged project content will have 300 files (302 including these two additional documents).

## New functionality
Auction operations, bid intelligence, fulfillment, and customer experience. Each project has five CRUD HTTP routes and one additional workflow-action route, for 210 new operations. The workflow-action route logs an action request to `auction_action_audit`; it does NOT execute the business process named by the action.

## Limits
Synthetic KM test fixtures, not runtime validated. SQL tables and `auction_action_audit` must be provisioned. Business logic such as fraud detection, ranking, payment reconciliation and tax computation is NOT implemented, only a named action/audit stub. Generated RAML contracts and Mule XML are not integrated through APIKit. Each project defaults to HTTP port 8081, requiring unique port assignments if deployed simultaneously. XML parsing was checked; Mule runtime validation was not performed.
