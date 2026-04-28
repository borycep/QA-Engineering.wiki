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

classDef invisible fill:none,stroke:none;

%% ---------------------------------------------------------
%% SYSTEM SWIMLANE (Gray)
%% ---------------------------------------------------------
subgraph SYSTEM["System"]
    direction TB

    FeedbackReceived["Feedback Received<br>Context + App State Captured<br>Feedback Created → Available for conversion to PR"]
    PRCreated["PR Created (Open)<br>Added to Queue<br>Admin Email Alert (Opt‑in default ON)"]

    ReporterAutoEmail["Auto Email to Reporter:<br>“Thanks for your report… we are investigating.”"]
    EmailLogged["PR Note Added:<br>Email Sent + Timestamp"]

    InfoRequestDialog["Info Request Dialog<br>Actions: Send / Don’t Send"]

    EmailSent["Customer Notification Email Sent<br>Includes original text, fix notice,<br>optional comments"]

    NoResponseFollowUp["No Response in 5 Days → Follow‑up Email"]
    ClosedNoResponse["Another 5 Days elapses<br>Closed – No Response"]
end
style SYSTEM fill:#e5e5e5,stroke:#999,stroke-width:1px


%% ---------------------------------------------------------
%% TESTER SWIMLANE (Blue)
%% ---------------------------------------------------------
subgraph TESTER["Tester"]
    direction TB

    TesterTakesPR["Tester Takes PR<br>Makes sense of info<br>Corrects editable fields<br>Assigns PR to a user"]

    TryRepro["Tester Attempts to Reproduce Issue"]

    NotRepro["Not Reproducible"]
    CantReproStatus["Status: Can't Repro – Info Requested"]

    InfoReceived["Status: Info Received<br>Automatically changed when reply received.<br>Tester also has the option to change manually."]
    TryReproAgain["Try to Reproduce Again"]

    Repro["Reproducible"]
    WIPFix["Status: WIP Fix<br>Tester works on fix"]

    FixConfirmedInternal["Fix Confirmed Internally<br>Manual testing + iteration"]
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

    subgraph CUSTOMER_RESPONSES[" "]
        direction TB

        CustomerYes["Customer Clicks:<br>“Yes, it’s fixed!”"]

        Spacer1[" "]:::invisible

        CustomerNo["Customer Clicks:<br>“No, the issue remains”<br>Opens page to add comment + submit"]
    end

end
style CUSTOMER fill:#fff7cc,stroke:#d4b100,stroke-width:1px


%% ---------------------------------------------------------
%% FLOW CONNECTIONS
%% ---------------------------------------------------------

FeedbackReceived --> PRCreated
PRCreated --> TesterTakesPR

TesterTakesPR --> ReporterAutoEmail
ReporterAutoEmail --> EmailLogged

TesterTakesPR --> TryRepro

%% Not reproducible path
TryRepro --> NotRepro
NotRepro --> CantReproStatus
CantReproStatus --> InfoRequestDialog
InfoRequestDialog --> InfoReceived
InfoReceived --> TryReproAgain
TryReproAgain --> TryRepro

%% Reproducible path
TryRepro --> Repro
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

EmailSent --> CustomerNo
CustomerNo --> CantReproStatus