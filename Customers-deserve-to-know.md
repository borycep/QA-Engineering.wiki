Once upon a time, I worked at a large software company. Over a more than five year span, I talked with hundreds of customers. I satisfactorily closed thousands of technical support cases; some quite complex and time-consuming. 

Sometimes, a reported issue was narrowed down to a software flaw, something commonly known as a bug. Part of my job was to log these reports with enough detail for a QA Engineer to interpret and confirm internally... 

More often than not, these tickets were confirmed as bugs, and placed in the development team's backlog.

Then, I'd be back to helping other customers, and sometimes after a few weeks, months, or years, the same issue would come up for another customer, and I'd locate the existing ticket, and see that nothing had changed on it since it was logged. Our process was to add a note that it was reported again, this time by customer at [Company name]. This served to "remind" the development team that this bug was still reproducible, and to suggest that effort be provided to fix it.

Again, more time would go by, and I was busy helping other customers. Every once in a while, I had the chance to represent customers in escalation meetings with the development team. Sometimes they'd pick up the bug and fix it. Other times, though, it wouldn't make the cut, usually because there wasn't a strong enough business case to dedicate development hours to fix it. 

Sometimes, I'd scratch my head, and think to myself:
_I know this is a large company, with a mature product, huge customer base, and revenue at stake. So, sometimes the overhead and/or risk outweighs the benefit. And developers have a pretty full calendar with feature development, tech debt, documentation, and the like. But at the same time..._
"It shouldn't be so hard to fix a bug!!" and 
"Why are customers left in the dark and not updated whenever an issue they reported is worked on internally???"

I did the best I could with the time, resources, and authority allocated me. But, I also wondered:

"What if a company was structured around quality from the beginning? What if taking customer feedback, sorting it, investigating it, and resolving bugs were just part of the company process, without bureaucracy getting in the way?"

This is how I imagined it for one client: 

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