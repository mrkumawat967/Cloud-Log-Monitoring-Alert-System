# 📘 SETUP.md – Cloud Log Monitoring & Alert System

## 📌 Step-by-Step Implementation

This document explains the complete process followed to build the Cloud Log Monitoring & Alert System using Microsoft Azure.

---

## 🔹 Step 1: Create Log Analytics Workspace
- Logged into Azure Portal
- Searched for "Log Analytics Workspace"
- Created a new workspace
- Selected resource group and region

---

## 🔹 Step 2: Create Virtual Machine
- Created a Windows/Linux Virtual Machine
- Configured networking and public IP
- Enabled monitoring during setup
- Connected VM to Log Analytics Workspace

---

## 🔹 Step 3: Enable Log Collection
- Opened Virtual Machine
- Navigated to Monitoring → Insights
- Enabled data collection
- Verified logs are being sent to workspace

---

## 🔹 Step 4: Access Logs in Azure Monitor
- Navigated to Azure Monitor
- Clicked on Logs
- Selected Log Analytics Workspace

---

## 🔹 Step 5: Run Log Queries (KQL)

### CPU Usage Query
```kusto
Perf
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by Computer, bin(TimeGenerated, 5m)