# vadapav
LAB 5 – HIGHLY AVAILABLE HYBRID CLOUD ARCHITECTURE 
Question: Design a Highly Available Hybrid Cloud Architecture with SLA Requirements. 
1. Aim 
To design a hybrid architecture that keeps services available during common component failures and documents 
an SLA target. 
2. Requirements / Software 
• Draw.io / Lucidchart 
3. Theory / Concept 
High availability is achieved through redundancy, failure isolation, health checks, monitoring and controlled failover. 
The architecture must be designed around the required service level. 
4. Step-by-Step Procedure 
1. Identify users, applications, databases and on-premises dependencies. 
2. Write the SLA target, for example 99.9% availability for the application. 
3. Create two independent connectivity paths between on-premises and cloud. 
4. Use a load balancer and at least two application instances across separate availability zones where 
supported. 
5. Use a primary database with a replicated standby. 
6. Separate web/application/database network tiers. 
7. Add monitoring, health checks, centralized logging and alerting. 
8. Define what happens if one application instance, one availability zone, one connectivity path or the primary 
database fails. 
9. Add backup and operational runbooks. 



5. Worked Example / Design

 
Layer ,Design ,Failure Handling


Users,DNS / traffic routing ,Route to healthy endpoint 



Connectivity ,Two independent paths ,Fail over to secondary path 



Web/App ,Load balancer + 2+ instances in separate AZs ,Remove unhealthy instance 


Database,Primary + replicated standby ,Promote/reconnect according to DR design 


On-prem ,Redundant servers/network ,Use alternate component/path


Operations,Monitoring + logs + alerts,Trigger incident/runbook 



7. Implementation 
Trigger incident/runbook 
Draw.io flow: Users → DNS/Traffic Router → Load Balancer → App AZ-1 + App AZ-2 → Database 
Primary/Standby. Connect the cloud network to the on-premises network through two separately labelled 
connectivity paths. Put Monitoring/Logging on the side with arrows from all major components. 
8. Execution / Expected Output 
Expected architecture has redundancy at connectivity, application and data layers and a documented response for 
each failure scenario. 
9. Result 
The experiment is completed successfully according to the stated objective. The student should attach the relevant 
diagram, Excel calculation, configuration screenshot or pipeline execution screenshot as practical evidence. 


LAB 7 – 6R MIGRATION STRATEGY 
Question: Assess a Legacy Application and Select the Appropriate 6R Migration Strategy. 
1. Aim 
To assess workloads and map each to Retain, Retire, Rehost, Relocate, Repurchase or Refactor. 
2. Requirements / Software 
• MS Word / MS Excel 
3. Theory / Concept 
The 6R framework provides different migration approaches. The correct selection depends on business value, 
technical constraints, cost, licensing, modernization need and risk. 
4. Step-by-Step Procedure 
1. Create an application inventory. 
2. Record business value, technical debt, dependencies, licensing, cloud readiness and modernization effort. 
3. Determine whether the application is still required. 
4. If not required, consider Retire. 
5. If required and can move with little change, consider Rehost. 
6. If moving an existing platform/virtualization environment with minimal architectural change, consider 
Relocate where applicable. 
7. If a commercial SaaS/product replacement is suitable, consider Repurchase. 
8. If the application should be redesigned to improve scalability/maintainability, consider Refactor. 
9. If the current environment remains appropriate, consider Retain. 
10. Document risks and migration prerequisites. 


5. Worked Example / Design


 
Application ,Assessment ,Strategy ,Justification

Legacy ERP ,Critical, complex dependencies ,Retain High change risk reassess later



VM-based Web App , Cloud compatible , Rehost, Low code change fast migration 



Old Reporting Tool ,Low usage ,Retire,Limited continuing value 



HR capability ,SaaS alternative ,Repurchase,Replace custom capability with SaaS 


Custom Monolith , High value modernization required ,Refactor,Improve architecture and maintainability 



7. Implementation 
Excel scoring columns can be: Business Value 1–5, Cloud Readiness 1–5, Technical Debt 1–5, 
Modernization Need 1–5, Dependency Risk 1–5. Do not use the score as an automatic answer; use it to 
support the written assessment and 6R justification. 
8. Execution / Expected Output 
A completed 6R matrix with a written reason, risks and next step for every application. 
9. Result 
The experiment is completed successfully according to the stated objective. The student should attach the relevant 
diagram, Excel calculation, configuration screenshot or pipeline execution screenshot as practical evidence.


LAB 8 – CLOUD GOVERNANCE AND IAM 
Question: Perform Cloud Governance and IAM Implementation for an Enterprise. 
1. Aim 
To create a role-based cloud access model with governance guardrails, least privilege, MFA and auditability. 
2. Requirements / Software 
• AWS IAM or Azure Entra ID 
• Draw.io 
3. Theory / Concept 
Governance defines rules and ownership. IAM authenticates identities and authorizes actions. Least privilege 
means a user or workload receives only the permissions required for its job. 
4. Step-by-Step Procedure 
1. Create role categories: Cloud Admin, Developer, Auditor and ReadOnly. 
2. Create groups or roles instead of sharing individual credentials. 
3. Give Cloud Admin privileged permissions and require MFA. 
4. Give Developer only required deployment and development permissions. 
5. Give Auditor read-only access to configuration, logs and audit information. 
6. Give ReadOnly read-only access to approved services. 
7. Create separate workload identities for applications. 
8. Enable audit logging. 
9. Schedule periodic access reviews. 
10. Test each role with an allowed and a denied action. 
11. Document the approval process for privileged access. 


5. Worked Example / Design

Role ,Allowed Access ,Restricted Access, Control

Cloud Admin ,Administration ,No shared credentials,MFA + approval 


Developer ,Deploy approved application resources,Unrestricted IAM/admin ,Role-based access




Auditor ,Read configuration/logs ,Create/delete resources ,ReadOnly 




Read Only,Read approved services ,Create/update/delete ,Read-only



7. Implementation 
Read-only 
AWS example sequence: IAM → Users/Groups/Roles → create role/group → attach narrowly scoped policies → 
enable MFA for privileged human access → enable CloudTrail/audit logging → test access. Azure 
equivalent: Entra ID → Groups/Roles → Azure RBAC → MFA/Conditional Access where available → Activity 
Logs. 
8. Execution / Expected Output 
Expected evidence: role/group screen, policy/role assignment, MFA configuration, audit log and screenshots of 
successful/denied test actions. 
9. Result 
The experiment is completed successfully according to the stated objective. The student should attach the relevant 
diagram, Excel calculation, configuration screenshot or pipeline execution screenshot as practical evidence.
