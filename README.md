```mermaid
flowchart LR
    A((Employee Request))
    B[HR NHC Engagement]
    C[Administrative Affairs]
    D[Employee requester CXO]

    E([FYI: HR Engagement])
    F([FYI: Admin])
    G([FYI: Internal])

    A --> B
    B --> C
    C --> D

    D -.-> E
    D -.-> F
    D -.-> G
```

```mermaid
flowchart TD

    A([Start])

    B["Step 1:<br/>Committee Leader<br/>- Selects the committee name<br/>- LOV displays only employees in the selected committee<br/>- Submits the request"]

    C["Step 2:<br/>Payroll Group<br/>(Abdullah Almuhanna,<br/>Ibrahim H. Altowiresh)<br/>- Receives the request<br/>- Can edit the request<br/>- Approves the request"]

    D["Step 3:<br/>HR Operation Manager<br/>(Yasser Y. Alzahrani)<br/>- Reviews the request<br/>- Can edit or approve the request"]

    E["Step 4:<br/>ServiceNow System<br/>- Reflects the required information<br/>to the Oracle system"]

    F["Step 5:<br/>Oracle System<br/>- Based on the data entry, chooses the appropriate element<br/>- Reflects it for employees based on:<br/>• Committee Name<br/>• Members<br/>• Committee Type"]

    G([End])

    A --> B --> C --> D --> E --> F --> G

```
