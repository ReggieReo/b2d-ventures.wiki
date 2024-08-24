# B2D Ventures Project Use Case
## Use Case Diagram
![](https://cdn.discordapp.com/attachments/1274728297225392218/1276453159983648779/Untitled-2024-08-13-1436.png?ex=66ca3de4&is=66c8ec64&hm=0ee286158a9c64c29badb9ade6fb823b8bcc8a1be29b532105f4fe7f76d433e1&=)
## Use Case

### User Login
#### Actor
- Investor
- Startup
> In this case, the User will be used to refer to the Investor and Startup
#### Main Success Scenario
1. User click "Login" on the Navigation Bar
2. The user reaches the Authentication Page
3. User Select authentication method (Login via Google / Apple ID / Line)
4. The user got redirected to the selected authentication method page
5. After identification and authentication to the selected method, the user got redirected to the Home Page
#### Extention
1. From **step 3** if the user fails to authenticate with the selected method. The user will be redirected back to the Authentication Page.

### Startup Create Fundraising Campaign
#### Actor
- Startup: Create and Start a Fundraising Campaign
- Admin: Supervise the Fundraising Campaign
#### Goal
Startups can create and start a Fundraising campaign
#### Scope
- No transaction committed in the system
#### Precondition
1. The startup must be logged in to perform this action
2. The startup must reach the profile page before performing this action
#### Main Success Scenario
1. The startup selects "Start Fundraising Campaign"
2. Redirect to the Fundraising Campaign Form
3. Startup fills in the form
4. Startup check and confirm the information
5. Admin get Fundraising Campaign Proposal
6.  Admin validates and approves the proposal
7. Startups get notification about the Fundraising Campaign approval.
8. The Fundraising Campaign started and the Business Portfolio is available in the system.
#### Extension

### Investor Invest in Fundraising Campaign
#### Actor
- Investor: Invest in the Fundraising Campaign
- Startup: Get an investment
#### Goal
Investors can invest in the Startup Fundraising Campaign
#### Scope
- No transaction committed in the system
#### Precondition
1. The investor must be logged in to perform this action
2. The investor reaches the Startup's business portfolio page.
3. The Fundraising campaign must be "Active" and not expired
#### Main Success Scenario
1. Investor click "Invest in [Startup Name]" button
2. The investor got redirected to the Investment Page
3. The investor fills out the investment form (including the amount proposed)
4. Investor check and confirm the form
7. Investor and Startup get notification about the confirmation of the deal. 
#### Extension
1. In **step 4**, if the investor filled in the invalid field. After the confirmation, the investor will be redirected back to the investment form and notified about invalid information.

### Investor Request for the Dataroom
#### Actor
- Investor: Get access to the business's data room
- Startup: Control access for the investor
#### Goal
Investors will be able to access the dataroom if they got permission from the startup (data owner).
#### Scope
- No transaction committed in the system
#### Precondition
1. The investor must be logged in to perform this action
2. The investor reaches the Startup's business portfolio page.
3. The Fundraising campaign must be "Active" and not expired
#### Main Success Scenario
1. Investor clicks the "Request for Dataroom" button
2. Startups receive a notification in the inbox.
3. The startup approves the permission to access the data room
4. Investor receives a notification
5. Investors can access/download the data room from the Business Portfolio Page.
#### Extension
1. In **step 3**, if the startup deny the access, the investor will get a notification. No data room will be serve.

