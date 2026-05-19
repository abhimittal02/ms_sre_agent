SRE Agent Demo – Azure SRE Agent Capabilities

Introduction
This repository showcases a replicable SRE (Site Reliability Engineering) Agent demo designed for demonstrating Azure-native reliability, observability, and automated remediation capabilities.
It highlights how Azure-native monitoring, automation, and intelligent remediation workflows can work together to:

Detect issues proactively
Trigger incident response workflows
Execute automated or controlled remediation
Improve system reliability and operational efficiency
This is a ready-to-use, reusable demo asset intended for use in technical demonstrations and learning scenarios around SRE practices, platform engineering, and operational automation.


Demo Overview
The demo covers VM and AKS-based failure scenarios, integrated with Azure Monitor and collaboration tools to demonstrate an end-to-end SRE workflow.
Key Capabilities

Azure Monitor-driven observability and alerting
SRE Agent-based incident creation and orchestration
Autonomous and human-in-the-loop remediation
AKS auto-healing scenarios
Scheduled proactive health checks
Microsoft Teams-based incident collaboration


Supported Use Cases
1. Azure VM – CPU Stress Simulation

CPU stress is simulated on a Virtual Machine
Azure Monitor detects abnormal utilization
Incident is triggered via SRE Agent
Remediation Modes:

Autonomous Mode: SRE Agent automatically executes remediation (e.g., restart service/scale action)
Review Mode: Suggested remediation is presented for manual approval before execution
Outcome: Demonstrates controlled vs autonomous incident remediation strategies


2. AKS – Cluster Stress & Auto-Healing

Stress induced on AKS workloads (pods/nodes)
Container Insights identifies anomalies
SRE Agent triggers recovery workflows
Kubernetes + automation handles self-healing
Outcome: Demonstrates resilience in containerized environments


3. Scheduled Health Checks (Proactive SRE)

Periodic validation of AKS cluster health
Detects:

Pod failures
Resource pressure
Container issues
Incidents are created proactively
Outcome: Enables proactive operations and reduces incident impact


4. Teams Integration (Collaboration Loop)

Real-time notifications to Teams
Includes:Incident summary
Resource impact
Action status
Closure updates shared post remediation
Outcome: Improves visibility and MTTR via collaboration


SRE Agent Configuration
1. Incident Response Setup

Define alert-based triggers (CPU, memory, pod health)
Configure workflows:Incident creation
Severity assignment
Runbook execution
Lifecycle tracking: Detected → In Progress → Resolved


2. Azure Monitor Integration

Uses Azure Monitor + Log Analytics as telemetry backbone
Alerts configured for:

VM metrics (CPU, disk, memory)
AKS metrics (node/pod health)
Alerts routed to SRE Agent for workflow execution


3. RBAC Configuration

Assign identity to SRE Agent
Recommended roles:

Monitoring Reader
Log Analytics Reader
Contributor (scoped for remediation)
Follow least privilege principle for security


4. Autonomous vs Review Mode
The SRE Agent supports two operational models:

Mode	Behavior	Use Case
Autonomous	Executes remediation automatically	Low-risk, repeatable operations
Review Mode	Suggests actions for approval	Controlled environments requiring oversight

This flexibility allows organizations to balance automation with governance.


5. Teams Integration

Configure Teams webhook/connector
Map incidents to channels
Enable:Real-time alerts
Action updates
Resolution notifications
