# Lab 4 – Cloud Migration Discovery & Assessment Report  
**Course:** CST8912 – Cloud Solution Architecture  
**Student:** Muhannad Jaber  
**Lab Title:** Discovery & Assessment Phase of Cloud Migration (Azure Migrate)

---

## 1) Digital Estate Understanding

### What is a Digital Estate?
A **digital estate** refers to the complete inventory of an organization’s IT assets, including servers, applications, databases, storage, networking components, dependencies, and configurations that exist in an on-premises or cloud environment.

### Why Digital Estate Understanding Matters Before Migration
Understanding the digital estate is critical because it allows organizations to:
- Identify what systems exist and how they interact
- Avoid migrating unnecessary or obsolete workloads
- Properly plan architecture, sizing, security, and cost in the cloud
- Reduce downtime and business disruption during migration

### Risks of Migrating Without Proper Discovery and Assessment
1. **Application outages** – Dependencies between systems may be broken, causing services to fail.  
2. **Unexpected costs** – Incorrect sizing can lead to over-provisioning or under-provisioning in Azure.  
3. **Security and compliance risks** – Legacy systems or unsupported OS versions may introduce vulnerabilities in the cloud.

---

## 2) Discovery & Assessment Approach (Azure Migrate)

### Type of Discovery (High-Level)
**Azure Migrate** uses a lightweight appliance installed in the on-premises environment. This appliance connects to VMware vCenter and automatically discovers virtual machines, their configurations, and performance metrics without requiring agents on each VM.

### Data Collected
Azure Migrate collects:
- VM metadata (CPU, RAM, disk, OS)
- Performance data (CPU usage, memory usage, disk I/O)
- Network configuration
- Dependencies between servers (if dependency visualization is enabled)

### Workloads Discovered in This Scenario
- Web Server (WEB-01 – IIS)
- Application Server (APP-01)
- Database Server (DB-01 – SQL Server)
- Domain Controller (DC-01 – Active Directory)
- File Server (FILE-01 – Legacy Windows Server 2012 R2)

---

## 3) Dependency Analysis

### Identified Dependencies
- **WEB-01 → APP-01** (Web layer depends on application layer)
- **APP-01 → DB-01** (Application requires database access)
- **DC-01 → All servers** (Authentication and identity services)
- **FILE-01 → Possibly APP-01 / users** (File shares used by applications or staff)

### Why Dependency Analysis Prevents Outages
Dependency analysis ensures that interconnected systems are migrated together or in the correct order. Migrating one server without its dependency can cause:
- Application failures
- Authentication issues
- Data access problems  
This prevents service downtime and production outages.

### Logical Migration Group
**Migration Group 1 (Tiered Application Stack):**
- WEB-01  
- APP-01  
- DB-01  

These three servers form a tightly coupled production workload and should be migrated together to maintain application functionality.

---

## 4) Azure Readiness & Suitability

| Server  | Azure Readiness        | Justification |
|--------|------------------------|----------------|
| WEB-01 | Ready                  | Modern OS (Windows Server 2019), public-facing web workloads migrate well to Azure IaaS or PaaS. |
| APP-01 | Ready                  | Standard application workload, supported OS, suitable for Azure VM migration. |
| DB-01  | Conditionally Ready    | SQL Server on Windows Server 2016 is supported, but performance, latency, and backup strategies must be validated. |
| DC-01  | Conditionally Ready    | Domain Controllers can run in Azure, but identity architecture and redundancy planning are required. |
| FILE-01| Not Ready              | Runs Windows Server 2012 R2 (legacy OS), which may require OS upgrade before migration. |

### Remediation Actions
- **DB-01:** Validate performance requirements, consider Azure SQL Managed Instance if modernization is possible.  
- **DC-01:** Design Azure AD integration and ensure multiple DCs exist for resilience.  
- **FILE-01:** Upgrade OS to Windows Server 2019 or migrate to Azure Files.

---

## 5) Sizing & Cost Considerations

### How Azure Migrate Supports Sizing & Cost Estimation
Azure Migrate analyzes performance data (CPU, memory, disk, network) to:
- Recommend appropriate Azure VM sizes
- Estimate monthly Azure costs
- Identify opportunities to right-size resources to avoid overpaying

### Performance-Based Sizing vs As-Is Sizing

**Performance-Based Sizing:**  
- Uses actual utilization data  
- Results in optimized VM sizes  
- More cost-efficient and accurate  

**As-Is Sizing:**  
- Matches current on-prem VM specs directly  
- Easier to plan but often leads to over-provisioning  
- Higher cloud costs  

---

## 6) Migration Prioritization & Plan

### Which Workload Goes First and Why
**WEB-01** should be migrated first because:
- It is public-facing and easy to test independently
- It is less stateful compared to databases
- Low-risk validation of networking and security in Azure

### High-Level Migration Order
1. **WEB-01** – Validate connectivity, security, and public access  
2. **APP-01** – Migrate application tier  
3. **DB-01** – Migrate database with careful downtime planning  
4. **DC-01** – Extend Active Directory into Azure  
5. **FILE-01** – Upgrade legacy OS, then migrate file services  

### Business Considerations
- Mission-critical workloads (DB-01) require planned downtime windows  
- Identity services must remain highly available  
- Legacy systems should be modernized before migration  

---

##  Conclusion
This discovery and assessment phase demonstrates how Azure Migrate enables informed decision-making for cloud migration. Proper digital estate understanding, dependency analysis, readiness evaluation, and sizing planning significantly reduce risk, cost, and downtime during cloud adoption.
