I brought on a client that needed QA Engineering services to identify & resolve bugs to make a web app ready to sell to users.

Problem reports flow in through user feedback.

Client agreed that a tracking system needed to be implemented to be able to handle the large amount of issues in the app. So, I went to work:
First, I put together an outline for formatting each problem report (original text, steps to repro, etc.). 
Then, I started listing out the possible statuses that a problem report can have (I came up with 11). 
Then I wrote the logic to define the flow, starting with receiving a Problem Report, and ending in its resolution (via happy and alternate paths). 

Flow ended up being 436 words of text, and I needed a flow diagram. So, I asked Copilot to convert this into a visual diagram. Copilot identified three roles in the process (Tester / Customer / System) and suggested an option with swimlanes, which I opted for.

And here it is!

```mermaid
flowchart TB

%% ---------------------------------------------------------
%% SYSTEM SWIMLANE (Gray)
%% ---------------------------------------------------------
subgraph SYSTEM["System"]
    direction TB
    FeedbackReceived["Feedback Received<br>PR Created (Open)<br>Admin Email Alert"]
    EmailSent["Customer Email Sent<br>Includes original text, fix notice,<br>optional comments<br>Buttons: Yes / No"]
    NoResponseFollowUp["No Response in 5 Days → Follow-up Email"]
    ClosedNoResponse["Closed – No Response"]
end
style SYSTEM fill:#e5e5e5,stroke:#999,stroke-width:1px

%% ---------------------------------------------------------
%% TESTER SWIMLANE (Blue)
%% ---------------------------------------------------------
subgraph TESTER["Tester"]
    direction TB
    TesterTakesPR["Tester Takes PR<br>Assigns User<br>Expected vs Actual<br>Attempts to Reproduce"]

    NotRepro["Not Reproducible"]
    InfoRequested["Status: Can't Repro – Info Requested<br>Request more info"]
    InfoReceived["Status: Info Received<br>Try to Reproduce Again"]

    Repro["Reproducible"]
    WIPFix["WIP Fix<br>Tester works on fix"]
    FixConfirmedInternal["Fix Confirmed Internally<br>Manual testing"]
    FixPublished["Fix Published to PROD"]
    FixConfirmedExternal["Fix Confirmed Externally<br>Verified on PROD"]

    NotifyCustomer["Notify Customer?<br>Optional comment field"]
    ClosedConfirmed["Closed – Confirmed"]
end
style TESTER fill:#d9eaff,stroke:#4a90e2,stroke-width:1px

%% ---------------------------------------------------------
%% CUSTOMER SWIMLANE (Yellow)
%% ---------------------------------------------------------
subgraph CUSTOMER["Customer"]
    direction TB
    CustomerYes["Customer Clicks:<br>“Yes, it's fixed!”"]
end
style CUSTOMER fill:#fff7cc,stroke:#d4b100,stroke-width:1px

%% ---------------------------------------------------------
%% FLOW CONNECTIONS
%% ---------------------------------------------------------
FeedbackReceived --> TesterTakesPR

TesterTakesPR --> NotRepro
TesterTakesPR --> Repro

%% Not reproducible path
NotRepro --> InfoRequested
InfoRequested --> InfoReceived
InfoReceived --> TesterTakesPR

%% Reproducible path
Repro --> WIPFix
WIPFix --> FixConfirmedInternal
FixConfirmedInternal --> FixPublished
FixPublished --> FixConfirmedExternal

FixConfirmedExternal --> NotifyCustomer
NotifyCustomer --> EmailSent

%% Customer response paths
EmailSent --> NoResponseFollowUp
NoResponseFollowUp --> ClosedNoResponse

EmailSent --> CustomerYes
CustomerYes --> ClosedConfirmed
