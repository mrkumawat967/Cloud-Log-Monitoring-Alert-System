# ☁️ Cloud Log Monitoring & Alert System (Azure)

## 📌 Project Objective

The objective of this project is to build a cloud-based log monitoring system that collects, analyzes, and visualizes logs while generating alerts for critical events using Microsoft Azure services.

---

## 🚀 Technologies Used

* Microsoft Azure
* Azure Monitor
* Log Analytics Workspace
* Virtual Machine (VM)
* Azure Alerts
* Kusto Query Language (KQL)

---

## 🏗️ Architecture Overview

This system collects logs from a Virtual Machine, stores them in a Log Analytics Workspace, analyzes them using KQL queries, visualizes insights through dashboards, and triggers alerts based on defined conditions.

Cloud-Log-Monitoring-System/
│
├── screenshots/
│   ├── workspace.png
│   ├── vm-setup.png
│   ├── logs-query.png
│   ├── dashboard.png
│   ├── alert.png
│   ├── error-analysis.png
│
├── queries/
│   ├── cpu-query.txt
│   ├── error-query.txt
│
├── README.md

---

## ⚙️ Implementation Steps

### 1. Create Log Analytics Workspace

A workspace was created to store and manage logs collected from resources.

### 2. Create Virtual Machine

A Virtual Machine was deployed and connected to the Log Analytics Workspace with monitoring enabled.

### 3. Enable Log Collection

Logs such as system performance, events, and heartbeat data were automatically collected.

### 4. Log Analysis using KQL

**CPU Usage Query**

```
Perf
| where ObjectName == "Processor"
| summarize avg(CounterValue) by Computer
```

**Error Logs Query**

```
Event
| where Level == "Error"
```

---

### 5. Dashboard Creation

A dashboard was created in Azure Monitor to visualize logs and system performance metrics.

---

### 6. Alert Configuration

Alert rules were configured to notify users via email when specific conditions (e.g., high CPU usage) are met.

---

## 📸 Project Screenshots

### 1. Log Analytics Workspace

![alt text](<screenshots/Log Analytics Workspace.png>)

### 2. Virtual Machine Setup

![alt text](<screenshots/vm setup.png>)

### 3. Log Query Output

![alt text](<screenshots/log query output.png>)

### 4. Dashboard Visualization

![alt text](<screenshots/Dashboard visualization.png>)

### 5. Alert Configuration

![alt text](<screenshots/Alert configuration.png>)

---

## 📊 Key Features

* Centralized log collection
* Real-time monitoring
* Dashboard visualization
* Alert notifications
* Error detection and analysis

---

## 🎯 Conclusion

This project demonstrates how Azure cloud services can be used to build an efficient log monitoring and alert system with minimal coding and high scalability.

---

## 👨‍💻 Author

**Lokesh Kumawat**
