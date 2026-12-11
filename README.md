# Calibration Dispatcher Agent

An intelligent autonomous agent for medical device calibration scheduling, route optimization, and field service management. Built with UiPath SDK, LangGraph, and Model Context Protocol (MCP) integration.

## Overview

The Calibration Dispatcher Agent automates the complex process of scheduling medical equipment calibration visits across multiple clinics. It analyzes device status, optimizes technician routes, applies regulatory constraints, and manages human-in-the-loop approvals through UiPath Action Center.

### Business Problem

Medical device calibration is a critical compliance requirement with strict regulatory deadlines. Manual scheduling of field service technicians is:
- Time-consuming and error-prone
- Suboptimal for route planning (excessive travel costs)
- Difficult to balance between SLA compliance and resource efficiency
- Challenging to coordinate across multiple cities and specializations

### Solution

This agent provides:
- **Autonomous Planning**: Analyzes equipment status from Data Fabric, identifies OVERDUE and URGENT devices
- **Intelligent Routing**: Google Maps API integration for real-time route optimization
- **Policy-Aware Constraints**: RAG-based retrieval from corporate policy documents (max hours, distance, visits)
- **Human Oversight**: Manager approval workflow with dynamic constraint revision
- **End-to-End Automation**: Email notifications, Slack alerts, and Data Fabric record creation via MCP tools

## Key Features

### 1. Multi-Phase Workflow (LangGraph StateGraph)
- **Phase 1**: Agent analyzes equipment status and retrieves calibration policies via Context Grounding
- **Phase 2**: Human-in-the-loop approval with Action Center integration
- **Phase 3**: Post-approval execution (email, Slack, Data Fabric updates)

### 2. Dynamic Constraint Management
- Parses manager notes for custom limits (e.g., "max 6 hours", "allow overtime")
- Auto-adjusts constraints for OVERDUE devices (extends to 12h workday for SLA compliance)
- Supports iterative revisions: manager can request changes up to 3 times per route

### 3. Route Optimization
- Google Maps Directions API with waypoint optimization
- Minimizes total travel distance while respecting daily capacity
- City-based clustering to prioritize local technicians

### 4. Technician Specialization Matching
- Audiometers require "Audiometry" or "All" specialists
- Tympanometers require "Tympanometry" or "All" specialists
- Assigns closest qualified technician to each route

### 5. MCP Server Integration
- Three RPA workflows exposed as MCP tools:
  - `Send_Calibration_Notifications`: Email routes to technicians and clinics
  - `Send_Slack_Notification`: Post route summary to Slack channel
  - `AddServiceOrder`: Insert service order record in Data Fabric
- Safe async-to-sync bridge for LangChain tool compatibility

## Architecture

### Technology Stack
- **Agent Framework**: LangGraph (StateGraph pattern)
- **LLM**: UiPath LLM Gateway (GPT-4o)
- **Data Layer**: UiPath Data Fabric (4 entities: Equipment, Clinics, Technicians, ServiceOrders)
- **Human-in-Loop**: UiPath Apps + Action Center
- **Context Grounding**: UiPath Context Grounding Retriever (RAG for policy documents)
- **RPA Integration**: MCP Server (3 workflows)
- **Route Planning**: Google Maps API
- **Notifications**: Integration Service (M365 + Slack)

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    LangGraph Agent (main.py)                │
│                                                               │
│  ┌───────────────┐   ┌──────────────┐   ┌────────────────┐ │
│  │  Agent Node   │──▶│ Approval Node│──▶│ Summary Node   │ │
│  │ (ReAct Agent) │   │   (HITL)     │   │                │ │
│  └───────┬───────┘   └──────┬───────┘   └────────────────┘ │
│          │                  │                                │
└──────────┼──────────────────┼────────────────────────────────┘
           │                  │
           ▼                  ▼
  ┌────────────────┐   ┌────────────────┐
  │  LangChain     │   │ Action Center  │
  │  Tools         │   │  (UiPath Apps) │
  │                │   │                │
  │ • Equipment    │   │ • Approval Form│
  │ • Policies     │   │ • Revisions    │
  │ • Routing      │   │ • Comments     │
  └────────┬───────┘   └────────────────┘
           │
           ▼
  ┌──────────────────────────────────────────────────┐
  │          UiPath Platform Integration              │
  ├──────────────────────────────────────────────────┤
  │                                                    │
  │  Data Fabric          Context Grounding           │
  │  ┌─────────────┐      ┌──────────────────┐      │
  │  │ Equipment   │      │ Calibration Rules│      │
  │  │ Clinics     │      │ Service Procedures│     │
  │  │ Technicians │      │ Routing Guidelines│     │
  │  │ServiceOrders│      └──────────────────┘      │
  │  └─────────────┘                                  │
  │                                                    │
  │  MCP Server           Integration Service         │
  │  ┌─────────────┐      ┌──────────────────┐      │
  │  │Send Emails  │      │ M365 (Outlook)   │      │
  │  │Send Slack   │      │ Slack            │      │
  │  │Add Entity   │      └──────────────────┘      │
  │  └─────────────┘                                  │
  │                                                    │
  └────────────────────────────────────────────────────┘
           │
           ▼
  ┌────────────────┐
  │ Google Maps API│
  │ (Route Opt.)   │
  └────────────────┘
```

### Workflow Diagram

```
START
  │
  ▼
┌─────────────────────────────────────────────┐
│ Agent Node (ReAct Agent)                    │
├─────────────────────────────────────────────┤
│ 1. Call analyze_equipment_status()          │
│    └─▶ Query Data Fabric Equipment entity  │
│        ├─ OVERDUE: days_until_due < 0       │
│        ├─ URGENT: ≤14d (Audio), ≤7d (Tymp) │
│        └─ SCHEDULED: 15-30d (Audio)         │
│                                              │
│ 2. Call get_calibration_rules()             │
│    └─▶ Context Grounding RAG query          │
│        ├─ Max work hours                    │
│        ├─ Max visits per route              │
│        └─ Max distance per route            │
│                                              │
│ 3. Call build_routing_plan()                │
│    ├─ Query clinics & technicians           │
│    ├─ Group devices by city                 │
│    ├─ Match technician specialization       │
│    ├─ Call Google Maps optimize_route()    │
│    ├─ Apply constraints (hours/visits/km)  │
│    └─ Generate routes with dates            │
└──────────────┬──────────────────────────────┘
               │
               ▼
       Routing plan created?
               │
        ┌──────┴──────┐
        NO            YES
        │              │
        ▼              ▼
    ┌───────┐   ┌─────────────────────────────────┐
    │  END  │   │ Approval Node (HITL Loop)       │
    └───────┘   ├─────────────────────────────────┤
                │ For each route:                  │
                │   ├─ Create Action Center task  │
                │   ├─ Show route details & map   │
                │   └─ Interrupt for human decision│
                │                                   │
                │ Manager selects:                 │
                │   ├─ Approved                    │
                │   ├─ Rejected                    │
                │   └─ ChangesRequested            │
                └──────────┬──────────────────────┘
                           │
                           ▼
                  ┌────────────────────┐
                  │    Decision?       │
                  └────┬───────┬───────┤
                       │       │       │
                  Approved  Rejected  Changes
                       │       │       │
                       ▼       │       ▼
              ┌──────────┐    │  ┌────────────────┐
              │Trigger   │    │  │Re-plan route   │
              │RPA:      │    │  │with new limits │
              │• Email   │    │  └───────┬────────┘
              │• Slack   │    │          │
              │• Entity  │    │   Iteration < 3?
              └────┬─────┘    │     ┌────┴────┐
                   │          │    YES       NO
                   ▼          │     │         │
         ┌──────────────┐    │     │         ▼
         │Next route or │◀───┴─────┘    (Reject)
         │Summary       │
         └──────┬───────┘
                │
                ▼
       ┌─────────────────┐
       │  Summary Node   │
       │  (Report stats) │
       └────────┬────────┘
                │
                ▼
               END
```

## Installation & Setup

### Prerequisites
- Python 3.11+
- UiPath Automation Cloud account
- UiPath Personal Access Token with Orchestrator API access
- Google Maps API key (for route optimization)
- Data Fabric entities created (see schema below)
- MCP Server deployed in Orchestrator
- UiPath Apps form published ("Routeapprovalform")

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/calibration-dispatcher-agent.git
cd calibration-dispatcher-agent
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
# Or using the pyproject.toml:
pip install -e .
```

### 3. Configure Environment Variables

Create a `.env` file:

```bash
# UiPath Authentication
UIPATH_ACCESS_TOKEN=your_token_here
UIPATH_URL=https://cloud.uipath.com/yourorg/tenant
UIPATH_TENANT_ID=your_tenant_id
UIPATH_ORGANIZATION_ID=your_org_id
UIPATH_FOLDER_PATH=Coded Agent UiPath SDK

# Google Maps API
GOOGLE_MAPS_API_KEY=your_google_api_key

# MCP Server
MCP_SERVER_URL=https://cloud.uipath.com/.../mcp/your_server_id
USE_MCP=true

# Action Center / Apps
APP_FIELD_SELECTED_OUTCOME=SelectedOutcome
APP_FIELD_MANAGER_COMMENTS=ManagerComments
ACTION_APP_KEY=your_app_key
ACTION_ASSIGNEE=manager@example.com

# RPA Workflow InArguments
RPA_ARG_NAME_EMAIL=in_RouteData
RPA_ARG_NAME_SLACK=in_MessageData
RPA_ARG_NAME_ENTITY=in_ServiceOrderData

# Logging
LOG_LEVEL=INFO
APPROVER_EMAIL=manager@example.com
```

### 4. Data Fabric Setup

Create the following entities in UiPath Data Fabric:

#### Equipment Entity
Fields:
- `equipmentId` (string, unique)
- `deviceType` (string: "Audiometer" or "Tympanometer")
- `clinicId` (string, foreign key)
- `nextCalibrationDue` (datetime)
- `serialNumber` (string)
- `manufacturer` (string)

#### Clinics Entity
Fields:
- `clinicId` (string, unique)
- `clinicName` (string)
- `address` (string)
- `city` (string)
- `latitude`, `longitude` (decimal)
- `contactEmail`, `contactPerson` (string)
- `slaHours` (decimal: 24, 48, or 72)

#### Technicians Entity
Fields:
- `technicianId` (string, unique)
- `technicianName` (string)
- `email` (string)
- `specialization` (string: "Audiometry", "Tympanometry", or "All")
- `homeBaseCity` (string)

#### ServiceOrders Entity
Fields:
- `orderId` (string, unique)
- `clinicId`, `equipmentId`, `technicianId` (strings)
- `scheduledDate` (datetime)
- `status` (string)
- `routeMapUrl` (string)
- `totalDistanceKm` (decimal)
- `estimatedDurationHours` (decimal)
- `notes` (string)

### 5. Context Grounding Setup

Upload policy documents to UiPath Context Grounding index:
1. Create index named "Calibration Procedures" in folder "Coded Agent UiPath SDK"
2. Upload the following documents:
   - `Calibration_Rules_Document.pdf` (device thresholds, SLA windows)
   - `Service_Procedures_Document.pdf` (service time estimates)
   - `Routing_Guidelines_Document.pdf` (capacity constraints)

### 6. MCP Server Setup

Deploy the MCP server to Orchestrator with 3 workflows:

**Workflow 1: Send_Calibration_Notifications**
- InArgument: `in_RouteData` (JSON string)
- Uses Integration Service (M365) to send emails
- Returns success/failure status

**Workflow 2: Send_Slack_Notification**
- InArgument: `in_MessageData` (JSON string)
- Uses Integration Service (Slack) to post message
- Returns success/failure status

**Workflow 3: AddServiceOrder**
- InArgument: `in_ServiceOrderData` (JSON string)
- Creates entity record in Data Fabric
- Returns success/failure status

MCP server URL format:
```
https://{cloud_url}/{org}/{tenant}/agenthub_/mcp/{server_id}/{server_name}
```

### 7. UiPath Apps Form

Create an Apps form named "Routeapprovalform" with fields:
- `City` (text, display-only)
- `RouteDate` (date, display-only)
- `TechnicianName` (text, display-only)
- `TotalVisits`, `TotalDistanceKm` (numbers, display-only)
- `RouteMapUrl` (URL, display-only)
- `VisitDetails` (multi-line text, display-only)
- `AgentComments` (multi-line text, display-only)
- `SelectedOutcome` (dropdown: Approved, Rejected, ChangesRequested)
- `ManagerComments` (multi-line text, optional)

Publish to Action Center and note the app key.

## Usage

### Run Locally

```bash
python main.py
```

The agent will:
1. Analyze equipment status from Data Fabric
2. Query policy documents via Context Grounding
3. Build optimized routes with Google Maps
4. Create Action Center tasks for each route
5. Wait for manager approval (check Action Center UI)
6. Execute post-approval actions (email, Slack, entity creation)
7. Print summary statistics

### Deploy to Orchestrator

```bash
# Initialize UiPath project
uipath init

# Authenticate
uipath auth

# Publish package
uipath pack

# Deploy to Orchestrator
uipath publish
```

Run via Orchestrator:
```bash
uipath run agent '{"initial_request": "Analyze and schedule calibrations"}'
```

### Sample Execution

**Input**: No user input required (autonomous operation)

**Agent Actions**:
1. Queries Data Fabric: finds 11 OVERDUE + 8 URGENT devices
2. Retrieves policies: max 8h work, 4 visits, 200km per route
3. Builds 4 routes (Warszawa, Poznań, Wrocław, Szczecin)
4. Creates 4 Action Center tasks

**Manager Interaction**:
- Opens Action Center
- Reviews route for Warszawa (4 visits, 45km, 6.5h total)
- Approves route

**Post-Approval**:
- Email sent to technician + 4 clinics
- Slack message posted to #calibration-dispatch channel
- ServiceOrder entity created in Data Fabric

**Output**:
```
Approved: 3 routes
Rejected: 1 route
Total devices scheduled: 19
```

## Key Components

### main.py
Main agent orchestration with LangGraph StateGraph:
- `run_agent_node`: ReAct agent with equipment analysis, policy retrieval, routing
- `approval_hitl_node`: Human-in-the-loop with Action Center integration
- `summary_node`: Final statistics report

### mcp_bridge.py
MCP client integration with persistent session management:
- `send_calibration_notifications()`: Triggers email workflow
- `send_slack_notification()`: Triggers Slack workflow
- `add_service_order()`: Creates Data Fabric entity
- Async-to-sync bridge for LangChain tools
- Auto-reconnect on stream closure

### Tools (LangChain)
1. `analyze_equipment_status()`: Query Data Fabric equipment entity
2. `get_calibration_rules()`: RAG query to Context Grounding
3. `query_clinics()`: Fetch clinic details from Data Fabric
4. `query_technicians()`: Fetch technician availability
5. `optimize_route()`: Google Maps Directions API with waypoint optimization
6. `build_routing_plan()`: Core routing logic with constraint enforcement

## Advanced Features

### Dynamic Constraint Revision
When manager selects "ChangesRequested":
1. Agent parses manager note (e.g., "max 6 hours", "allow 5 visits")
2. Rebuilds route with new constraints
3. Shows revised route for approval
4. Supports up to 3 iterations per route

Example:
```
Manager: "Too many visits, max 3 visits please"
Agent: Re-plans route with max_visits_per_route=3
Manager: "Good, approved"
```

### Overtime Logic
For OVERDUE devices with 24h/48h SLA:
- Auto-enables `allow_overtime=True`
- Extends `max_work_hours` from 8h to 12h
- May schedule Saturday if Monday is too late
- Manager note can override this (e.g., "no overtime")

### Specialization Matching
Ensures compliance with ISO/IEC certification requirements:
- Audiometers: technician must have "Audiometry" or "All" certification
- Tympanometers: technician must have "Tympanometry" or "All" certification
- Agent refuses to assign unqualified technician

### Google Maps Optimization
- Uses Directions API with `optimize:true` flag
- Reorders waypoints to minimize total distance
- Falls back to simple distance estimation if API fails

## Monitoring & Logging

The agent logs to stdout with levels:
- `INFO`: Normal operation (route created, approval received)
- `WARNING`: Recoverable issues (API retry, fallback policy)
- `ERROR`: Failures (MCP tool error, invalid data)

Key log messages:
```
[INFO] Agent response: Found 11 OVERDUE, 8 URGENT devices. Created 4 routes.
[INFO] Approved: Warszawa (after 1 revision)
[INFO] Email notifications dispatched via MCP
[INFO] Slack notification sent
[INFO] Service order entity created: ORD-20251027-A3F5B2
```

## Project Structure

```
calibration-dispatcher-agent/
├── main.py                           # Main agent entry point
├── mcp_bridge.py                     # MCP client integration
├── pyproject.toml                    # Dependencies
├── langgraph.json                    # LangGraph config
├── .env                              # Environment variables (gitignored)
├── README.md                         # This file
├── ARCHITECTURE.md                   # Detailed architecture docs
├── SETUP.md                          # Step-by-step setup guide
├── docs/
│   ├── Calibration_Rules_Document.pdf
│   ├── Service_Procedures_Document.pdf
│   └── Routing_Guidelines_Document.pdf
└── examples/
```


## Acknowledgments

Built for the UiPath Specialist Coded Agent Challenge 2025.

Special thanks to:
- UiPath SDK team for excellent Python libraries
- LangGraph for the StateGraph pattern
- Google Maps API for routing capabilities

## Contact

**Author**: Piotr Kolakowski
**Email**: pikorpa@gmail.com
**Challenge Submission**: [Forum Link]

## Demo Video

https://youtu.be/o0y-5OuWuXo

## Screenshots

See `/screenshots` folder for:
- Data Fabric entities populated with sample data
- LangGraph execution trace in Orchestrator
- Action Center approval form
- Google Maps optimized route visualization
- Email notification template
- Slack message format
- ServiceOrders entity records

---

Built with UiPath SDK, LangGraph, and passion for intelligent automation.
