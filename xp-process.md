# The eXtreme Programming Process

## Overall Process

```mermaid
flowchart LR
  US[User Stories] -->|Requirements| RP[Release Planning]
  US -->|Test Scenarios| AT[Acceptance Tests]
  AS[Architectural Spike] -->|System Metaphor| RP
  RP -->|Uncertain Estimates| SP[Spike]
  SP -->|Confident Estimates| RP
  RP -->|Release Plan| IT[Iteration]
  IT -->|New User Story<br/>Project Velocity| RP
  IT -->|Latest Version| AT
  AT -->|Bugs| IT
  AT -->|Next Iteration| IT
  AT -->|Customer Approval| SR[Small Releases]
```

## Iteration

```mermaid
flowchart LR
  RPl[Release Plan] -->|User Stories| IP[Iteration Planning]
  NI[Next Iteration] -->|Project Velocity| IP
  BG[Bugs] -->|Failed Acceptance Tests| IP
  IP -->|Iteration Plan| DEV[Development]
  DEV -->|Unfinished Tasks| IP
  DEV -->|Learn and Communicate| NUS[New User Story,<br/>Project Velocity]
  DEV -->|New Functionality| LV[Latest Version]
  DEV -->|Bug Fixes| LV
  LV -->|Day by Day| DEV
```

## Development

```mermaid
flowchart LR
  IPl[Iteration Plan] -->|Tasks| SU[Stand Up Meeting]
  DbD[Day by Day] -->|Failed Acceptance Tests| SU
  SU -->|Too Much To Do| UT[Unfinished Tasks]
  LC[Learn and Communicate] -->|Share| SU
  SU -->|Next Task or Failed Acceptance Test| CCO[Collective Code Ownership]
  CCO -->|Pair Programming<br/>Refactor Mercilessly<br/>Move People Around<br/>CRC Cards| LC
  CCO -->|100% Unit Tests Passed| NF[New Functionality]
  CCO -->|Acceptance Test Passed| BF[Bug Fixes]
```

## Collective Code Ownership

```mermaid
flowchart LR
  NT[Next Task or Failed Acceptance Test] -->|Complex Problem| CRC[CRC Cards]
  CRC -->|Simple Design| NT
  NT -->|Pair Up| CUT[Create a Unit Test]
  CUT -->|Failed Unit Test| PP[Pair Programming]
  PP -->|Passed Unit Test| CUT
  PP -->|We Need Help| MPA[Move People Around]
  MPA -->|Change Pair| PP
  PP -->|Complex Code| RM[Refactor Mercilessly]
  RM -->|Simple Code| PP
  PP -->|New Unit Tests| CI[Continuous Integration]
  PP -->|New Functionality| CI
  CI -->|Run All Unit Tests| UTP[100% Unit Tests Passed]
  UTP -->|Run Failed Acceptance Test| ATP[Acceptance Test Passed]
```

## Planning and Feedback Loops

```mermaid
flowchart TD
  RP[Release Plan] -->|Months| IP[Iteration Plan]
  IP -->|Weeks| AT[Acceptance Test]
  AT -->|Days| SU[Stand Up Meeting]
  SU -->|One Day| PN[Pair Negotiation]
  PN -->|Hours| UT[Unit Test]
  UT -->|Minutes| PP[Pair Programming]
  PP -->|Seconds| C[Code]
  C --> PP
  C --> UT
  C --> PN
  C --> SU
  C --> AT
  C --> IP
  C --> RP
```

