# B2D Ventures Project Use Case
## Use Case Diagram
![B2D Usecase Diagram](https://github.com/user-attachments/assets/dd609825-f704-47d4-b7da-1a7353069057)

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
___
### Startup Create Fundraising Campaign
![Startup Start Fundraising Campaign drawio](https://github.com/user-attachments/assets/83c01b9f-ebe4-4a20-b797-af5a56d0376d)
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
6. Admin validates and approves the proposal
7. Startups get notification about the Fundraising Campaign approval.
8. The Fundraising Campaign started and the Business Portfolio is available in the system.
#### Extension
1. In **step 4**, if admin deny the proposal, the notification will be send to startup. No Fundraising will be held.
___
### Investor Invest in Fundraising Campaign
![Investor Invest In Fundraising Campaign drawio](https://github.com/user-attachments/assets/149f3b7c-f6e1-4ea6-9835-6c58c5e72ce6)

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
___
### Investor Request for the Dataroom
![Investor Request For Dataroom](https://github.com/user-attachments/assets/1f9ed7d6-2dc0-423b-b77b-6a0c05904bc4)

#### Actor
- Investor: Get access to the business's data room
- Startup: Control access for the investor
#### Goal
Investors can access the data room if they get permission from the startup (data owner).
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
1. In **step 3**, the investor will get a notification if the startup denies access. No data room will be served.
___
