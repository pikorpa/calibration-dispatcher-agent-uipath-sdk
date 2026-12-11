# Setup Guide

Complete step-by-step instructions for deploying the Calibration Dispatcher Agent.

## Prerequisites

### Required Accounts & Access
- [ ] UiPath Automation Cloud account (Enterprise or Trial)
- [ ] Personal Access Token with scopes:
  - Orchestrator API User Access
  - Data Service
  - Connection Service
  - LLM Gateway
- [ ] Google Cloud account with Maps API enabled
- [ ] Access to create Data Fabric entities
- [ ] Permission to deploy MCP servers in Orchestrator
- [ ] Permission to create Apps in UiPath Apps

### Software Requirements
- [ ] Python 3.11 or higher
- [ ] pip or uv package manager
- [ ] Git (for cloning repository)
- [ ] Code editor (VS Code recommended)

### Optional but Recommended
- [ ] Slack workspace with admin access (for notifications)
- [ ] M365 account with Outlook access (for emails)

---

## Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/calibration-dispatcher-agent.git
cd calibration-dispatcher-agent
```

---

## Step 2: Python Environment Setup

### Option A: Using pip
```bash
# Create virtual environment
python3.11 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

### Option B: Using uv (faster)
```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create project
uv init
uv add uipath uipath-langchain uipath-mcp
uv add langchain langgraph langchain-mcp-adapters
uv add googlemaps python-dotenv pydantic
```

### Verify Installation
```bash
python -c "import uipath, langgraph, googlemaps; print('All packages installed')"
```

---

## Step 3: UiPath Authentication

### Authenticate via CLI
```bash
uipath auth

# When prompted:
# 1. Paste your Personal Access Token
# 2. Select your tenant from the list
```

### Verify Authentication
```bash
uipath env

# Expected output:
# UIPATH_ACCESS_TOKEN: [set]
# UIPATH_URL: https://cloud.uipath.com/yourorg/tenant
# UIPATH_TENANT_ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

---

## Step 4: Data Fabric Setup

### 4.1 Create Folder
1. Go to **Data Service** → **Entities**
2. Create folder: "Coded Agent UiPath SDK"
3. Note the folder path for `.env` configuration

### 4.2 Create Entities

#### Equipment Entity
```bash
# Entity Name: Equipment
# Display Name: Equipment
# Description: Medical devices requiring calibration
```

**Fields**:
| Field Name            | Type            | Required | Unique | Description                      |
|-----------------------|-----------------|----------|--------|----------------------------------|
| equipmentId           | NVARCHAR(200)   | ✓        | ✓      | Unique device identifier         |
| deviceType            | NVARCHAR(200)   | ✓        |        | "Audiometer" or "Tympanometer"   |
| clinicId              | NVARCHAR(200)   | ✓        |        | Foreign key to Clinics           |
| nextCalibrationDue    | DATETIMEOFFSET  | ✓        |        | Next calibration deadline        |
| serialNumber          | NVARCHAR(200)   |          |        | Manufacturer serial number       |
| manufacturer          | NVARCHAR(200)   |          |        | Device manufacturer name         |

**Sample Data** (import via CSV):
```csv
equipmentId,deviceType,clinicId,nextCalibrationDue,serialNumber,manufacturer
EQP001,Audiometer,CLI005,2025-10-15T00:00:00Z,AU-2023-0045,Grason-Stadler
EQP002,Audiometer,CLI005,2025-11-01T00:00:00Z,AU-2023-0046,Grason-Stadler
EQP003,Tympanometer,CLI007,2025-10-20T00:00:00Z,TY-2024-0012,Interacoustics
```

#### Clinics Entity
```bash
# Entity Name: Clinics
# Display Name: Clinics
# Description: Healthcare facilities with equipment
```

**Fields**:
| Field Name       | Type            | Required | Description                  |
|------------------|-----------------|----------|------------------------------|
| clinicId         | NVARCHAR(200)   | ✓        | Unique clinic identifier     |
| clinicName       | NVARCHAR(200)   | ✓        | Facility name                |
| address          | NVARCHAR(200)   | ✓        | Full street address          |
| city             | NVARCHAR(200)   | ✓        | City name                    |
| postalCode       | NVARCHAR(200)   | ✓        | Postal code                  |
| latitude         | DECIMAL(10,6)   | ✓        | Latitude for mapping         |
| longitude        | DECIMAL(10,6)   | ✓        | Longitude for mapping        |
| contactPerson    | NVARCHAR(200)   | ✓        | Contact name                 |
| contactEmail     | NVARCHAR(200)   | ✓        | Contact email                |
| contactPhone     | NVARCHAR(200)   |          | Contact phone                |
| slaHours         | DECIMAL(10,2)   | ✓        | 24, 48, or 72 (SLA window)   |

**Sample Data**:
```csv
clinicId,clinicName,address,city,postalCode,latitude,longitude,contactPerson,contactEmail,slaHours
CLI005,Warsaw General Hospital,ul. Wolska 137,Warszawa,01-201,52.2297,21.0122,Dr. Anna Kowalska,audiology@warsaw-hospital.pl,24
CLI007,Poznań Medical Center,ul. Długa 1/2,Poznań,61-848,52.4064,16.9252,Mgr. Piotr Nowak,admin@poznan-medical.pl,48
```

#### Technicians Entity
```bash
# Entity Name: Technicians
# Display Name: Technicians
# Description: Field service technicians
```

**Fields**:
| Field Name       | Type            | Required | Unique | Description                           |
|------------------|-----------------|----------|--------|---------------------------------------|
| technicianId     | NVARCHAR(200)   | ✓        | ✓      | Unique technician identifier          |
| technicianName   | NVARCHAR(200)   | ✓        |        | Full name                             |
| email            | NVARCHAR(200)   | ✓        | ✓      | Email address                         |
| phone            | NVARCHAR(200)   |          |        | Phone number                          |
| specialization   | NVARCHAR(200)   | ✓        |        | "Audiometry", "Tympanometry", or "All"|
| homeBaseCity     | NVARCHAR(200)   | ✓        |        | Home city for route assignment        |

**Sample Data**:
```csv
technicianId,technicianName,email,specialization,homeBaseCity
TECH001,Jan Nowak,jan.nowak@medtech.pl,All,Warszawa
TECH002,Anna Kowalska,anna.kowalska@medtech.pl,Audiometry,Poznań
TECH003,Tomasz Wiśniewski,tomasz.wisniewski@medtech.pl,Tympanometry,Wrocław
```

#### ServiceOrders Entity
```bash
# Entity Name: ServiceOrders
# Display Name: Service Orders
# Description: Approved calibration service orders
```

**Fields**:
| Field Name               | Type            | Required | Description                      |
|--------------------------|-----------------|----------|----------------------------------|
| orderId                  | NVARCHAR(200)   | ✓        | Unique order identifier          |
| clinicId                 | NVARCHAR(200)   | ✓        | Foreign key to Clinics           |
| equipmentId              | NVARCHAR(200)   | ✓        | Foreign key to Equipment         |
| technicianId             | NVARCHAR(200)   | ✓        | Foreign key to Technicians       |
| scheduledDate            | DATETIMEOFFSET  | ✓        | Planned service date             |
| routeSequence            | INT             |          | Visit order in route             |
| estimatedDurationHours   | DECIMAL(10,2)   |          | Estimated work hours             |
| status                   | NVARCHAR(200)   | ✓        | "Approved", "Completed", etc.    |
| priority                 | INT             |          | 1 (high) to 5 (low)              |
| notes                    | NVARCHAR(2000)  |          | Additional comments              |
| routeMapUrl              | NVARCHAR(500)   |          | Google Maps route URL            |
| totalDistanceKm          | DECIMAL(10,2)   |          | Route distance                   |
| approvedBy               | NVARCHAR(200)   |          | Manager email                    |
| createdDate              | DATETIMEOFFSET  |          | Record creation timestamp        |
| completionDate           | DATETIMEOFFSET  |          | Service completion date          |

**Note**: This entity is populated by the agent post-approval; no initial data needed.

### 4.3 Note Entity IDs
After creating entities, note their Entity IDs:
1. Go to **Data Service** → **Entities**
2. Click on entity name
3. Copy the Entity ID from the URL (e.g., `8aba5611-1eaa-f011-8e61-002248862cce`)
4. Update `main.py`:
```python
EQUIPMENT_ENTITY_ID = "your_equipment_entity_id"
CLINICS_ENTITY_ID = "your_clinics_entity_id"
TECHNICIANS_ENTITY_ID = "your_technicians_entity_id"
SERVICE_ORDERS_ENTITY_ID = "your_service_orders_entity_id"  # Add this line
```

---

## Step 5: Context Grounding Setup

### 5.1 Create Index
1. Go to **Orkiestrator** → **Indexes**
2. Click **Add index**
3. Name: "Calibration Procedures"
4. Folder: "Coded Agent UiPath SDK"
5. Create new Storage bucket
6. Click **Create**

### 5.2 Upload Documents
Upload the following PDF files to the index:
- `Calibration_Rules_Document.pdf`
- `Service_Procedures_Document.pdf`
- `Routing_Guidelines_Document.pdf`

**Important**: Ensure documents are in the `/docs` folder of the repository.

### 5.3 Verify Retrieval
Test the index:
1. Go to **Indexes** → Your Index
2. Check Ingestion status - successful

---

## Step 6: Google Maps API Setup

### 6.1 Enable API
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Navigate to **APIs & Services** → **Library**
4. Search for "Directions API"
5. Click **Enable**

### 6.2 Create API Key
1. Go to **APIs & Services** → **Credentials**
2. Click **Create Credentials** → **API Key**
3. Copy the API key
4. **Restrict the key** (recommended):
   - Application restrictions: HTTP referrers or IP addresses
   - API restrictions: Directions API only

### 6.3 Test API
```bash
curl "https://maps.googleapis.com/maps/api/directions/json?origin=Warszawa&destination=Poznań&key=YOUR_API_KEY"
```
Expected: JSON response with route data.

---

## Step 7: MCP Server Setup

### 7.1 Create RPA Workflows

#### Workflow 1: Send_Calibration_Notifications
**Purpose**: Send email notifications to technician and clinics.

**Steps**:
1. Create new workflow in Studio Web
2. Add InArgument: `in_RouteData` (String)
3. Add activity: **Deserialize JSON** → parse `in_RouteData`
4. For each visit:
   - Use **Send Email** activity (Integration Service - M365)
   - To: `TechnicianEmail` (first email) or `ClinicEmail` (subsequent)
   - Subject: "Calibration Service Scheduled"
   - Body: Use HTML template with route details
5. Add OutArgument: `out_Success` (Boolean)
6. Publish workflow

**Sample Email Template**:
```html
<h2>Calibration Service Scheduled</h2>
<p>Dear {TechnicianName},</p>
<p>You have been assigned the following calibration route for {City} on {RouteDate}:</p>
<ul>
  <li>Total Visits: {TotalVisits}</li>
  <li>Distance: {TotalDistanceKm} km</li>
  <li>Route Map: <a href="{RouteMapUrl}">View on Google Maps</a></li>
</ul>
<h3>Visit Details:</h3>
{VisitDetails}
```

#### Workflow 2: Send_Slack_Notification
**Purpose**: Post route summary to Slack channel.

**Steps**:
1. Create new workflow
2. Add InArgument: `in_MessageData` (String)
3. Add activity: **Deserialize JSON** → parse `in_MessageData`
4. Use **Send Message** activity (Integration Service - Slack)
5. Channel: `#calibration-dispatch` (or your channel)
6. Message:
```
New calibration route assigned!
Technician: {technician_name}
City: {city}
Visits: {visit_count}
Distance: {total_distance_km} km
Route Map: {route_map_url}
```
7. Publish workflow

#### Workflow 3: AddServiceOrder
**Purpose**: Create ServiceOrders entity record.

**Steps**:
1. Create new workflow
2. Add InArgument: `in_ServiceOrderData` (String)
3. Add activity: **Deserialize JSON** → parse `in_ServiceOrderData`
4. Use **Create Entity Record** activity
5. Entity: ServiceOrders
6. Map fields from deserialized data
7. Add OutArgument: `out_Success` (Boolean)
8. Publish workflow

### 7.2 Deploy MCP Server
1. Go to **Orchestrator** → **MCP Servers**
2. Click **Create MCP Server**
3. Name: "CalibrationDispatcherAgentMCPServer"
4. Add tools:
   - Tool 1: `Send_Calibration_Notifications`
     - Workflow: Select your published workflow
     - InArgument: `in_RouteData`
   - Tool 2: `Send_Slack_Notification`
     - Workflow: Select your published workflow
     - InArgument: `in_MessageData`
   - Tool 3: `AddServiceOrder`
     - Workflow: Select your published workflow
     - InArgument: `in_ServiceOrderData`
5. Click **Deploy**
6. Copy the MCP Server URL (format: `https://.../mcp/{server_id}/...`)

### 7.3 Update Environment Variables
Add to `.env`:
```bash
MCP_SERVER_URL=https://cloud.uipath.com/yourorg/tenant/agenthub_/mcp/your_server_id/calibrationdispatcheragentmcpserver
```

---

## Step 8: Integration Service Setup

### 8.1 M365 Connection (for Emails)
1. Go to **Integration Service** → **Connections**
2. Click **Add Connection** → **Microsoft 365**
3. Authenticate with your M365 account
4. Grant permissions for Outlook

**Configure in Workflows**:
- In `Send_Calibration_Notifications` workflow, select this connection in **Send Email** activity

### 8.2 Slack Connection
1. Go to **Integration Service** → **Connections**
2. Click **Add Connection** → **Slack**
3. Authenticate with your Slack workspace
4. Grant permissions for posting messages

**Configure in Workflows**:
- In `Send_Slack_Notification` workflow, select this connection in **Send Message** activity
- Create channel `#calibration-dispatch` in Slack workspace

---

## Step 9: UiPath Apps Form Setup

### 9.1 Create App
1. Go to **Apps** → **Create App**
2. Template: Start from scratch
3. Name: "Routeapprovalform"
4. Version: 1

### 9.2 Add Form Fields

**Display Fields** (read-only):
| Field Name           | Type        | Label                      | Binding          |
|----------------------|-------------|----------------------------|------------------|
| City                 | Text        | City                       | {Entity.City}    |
| RouteDate            | Date        | Route Date                 | {Entity.RouteDate}|
| TechnicianName       | Text        | Technician                 | {Entity.TechnicianName}|
| TotalVisits          | Number      | Total Visits               | {Entity.TotalVisits}|
| TotalDistanceKm      | Number      | Distance (km)              | {Entity.TotalDistanceKm}|
| RouteMapUrl          | URL         | Route Map                  | {Entity.RouteMapUrl}|
| VisitDetails         | Multi-line  | Visit Details              | {Entity.VisitDetails}|
| AgentComments        | Multi-line  | AI Agent Analysis          | {Entity.AgentComments}|
| TotalServiceHours    | Number      | Service Hours              | {Entity.TotalServiceHours}|
| TotalTravelHours     | Number      | Travel Hours               | {Entity.TotalTravelHours}|
| TotalWorkHours       | Number      | Total Work Hours           | {Entity.TotalWorkHours}|

**Input Fields** (editable by manager):
| Field Name           | Type        | Label                      | Required |
|----------------------|-------------|----------------------------|----------|
| SelectedOutcome      | Dropdown    | Decision                   | ✓        |
| ManagerComments      | Multi-line  | Manager Comments           |          |

**Dropdown Options for SelectedOutcome**:
- Approved
- Rejected
- ChangesRequested

### 9.3 Configure Actions
1. Add **Submit** button
2. Action: **Complete Task**
3. Output mapping:
   - `SelectedOutcome` → Entity.SelectedOutcome
   - `ManagerComments` → Entity.ManagerComments

### 9.4 Publish App
1. Click **Publish**
2. Publish to Action Center
3. Note the App Key (found in app URL: `/apps/{app_key}`)

### 9.5 Update Environment Variables
Add to `.env`:
```bash
ACTION_APP_KEY=your_app_key
ACTION_ASSIGNEE=manager@example.com
```

---

## Step 10: Environment Configuration

Create `.env` file in project root:

```bash
# ============================================================
# UiPath Authentication
# ============================================================
UIPATH_ACCESS_TOKEN=your_personal_access_token
UIPATH_URL=https://cloud.uipath.com/yourorg/tenant
UIPATH_TENANT_ID=your_tenant_id
UIPATH_ORGANIZATION_ID=your_org_id
UIPATH_FOLDER_PATH=Coded Agent UiPath SDK

# ============================================================
# Google Maps API
# ============================================================
GOOGLE_MAPS_API_KEY=your_google_api_key

# ============================================================
# MCP Server
# ============================================================
MCP_SERVER_URL=https://cloud.uipath.com/.../mcp/your_server_id/calibrationdispatcheragentmcpserver
USE_MCP=true

# ============================================================
# Action Center / Apps
# ============================================================
APP_FIELD_SELECTED_OUTCOME=SelectedOutcome
APP_FIELD_MANAGER_COMMENTS=ManagerComments
ACTION_APP_KEY=your_app_key
ACTION_ASSIGNEE=manager@example.com

# ============================================================
# RPA Workflow InArguments (must match workflow names)
# ============================================================
RPA_ARG_NAME=in_RouteData
RPA_ARG_NAME_SLACK=in_MessageData
RPA_ARG_NAME_ENTITY=in_ServiceOrderData

# ============================================================
# Logging & Misc
# ============================================================
LOG_LEVEL=INFO
APPROVER_EMAIL=manager@example.com
```

---

## Step 11: Test Locally

### 11.1 Run Agent
```bash
python main.py
```

**Expected Output**:
```
INFO: Starting calibration dispatcher agent...
INFO: Analyzing equipment status...
INFO: Analysis: 11 OVERDUE, 8 URGENT, 0 SCHEDULED
INFO: Building routing plan...
INFO: Created 4 routes
INFO: PHASE 2: HITL Approval (1/4) for Warszawa
```

### 11.2 Check Action Center
1. Go to **Action Center** → **Tasks**
2. Verify task appears with title "Route - Warszawa - 4 visits"
3. Open task → review details → select "Approved" → submit

### 11.3 Verify Outputs
After approval:
- [ ] Check email inbox (technician + clinics should receive emails)
- [ ] Check Slack channel (message posted)
- [ ] Check Data Fabric ServiceOrders (new record created)

### 11.4 Troubleshooting
If agent fails:
```bash
# Check logs for errors
tail -f agent.log

# Common issues:
# 1. MCP connection: verify MCP_SERVER_URL
# 2. Google Maps: verify GOOGLE_MAPS_API_KEY and quota
# 3. Action Center: verify ACTION_APP_KEY
# 4. Data Fabric: verify entity IDs in main.py
```

---

## Step 12: Deploy to Orchestrator

### 12.1 Initialize Project
```bash
uipath init
```
This creates `uipath.json` with project metadata.

### 12.2 Pack Agent
```bash
uipath pack
```
Creates `calibration-dispatcher-agent-0.6.1.nupkg` (version from `pyproject.toml`).

### 12.3 Publish to Orchestrator
```bash
uipath publish
```

### 12.4 Run via Orchestrator
1. Go to **Orchestrator** → **Automation** → **Processes**
2. Find "calibration-dispatcher-agent"
3. Click **Run**

---


## Troubleshooting Guide

### Issue: "Authentication failed"
**Cause**: Expired Personal Access Token  
**Solution**: Generate new token and update `.env` or run `uipath auth`

### Issue: "MCP tool not found"
**Cause**: Tool name mismatch or server not deployed  
**Solution**: 
1. Verify tool names in MCP server (case-sensitive)
2. Check `mcp_bridge.py` for correct tool names
3. Redeploy MCP server if needed

### Issue: "No routes created"
**Cause**: No OVERDUE/URGENT devices in Data Fabric  
**Solution**: Update `nextCalibrationDue` dates in Equipment entity to be in the past or within 14 days

### Issue: "Action Center task not appearing"
**Cause**: App not published or incorrect APP_FIELD names  
**Solution**: 
1. Verify app is published to Action Center
2. Check field names are exact match (SelectedOutcome, ManagerComments)
3. Verify ACTION_ASSIGNEE email is correct

### Issue: "Google Maps API quota exceeded"
**Cause**: Too many requests (free tier: 2500/day)  
**Solution**: Upgrade to paid tier or reduce testing frequency

### Issue: "Context Grounding returns no results"
**Cause**: Documents not indexed or wrong index name  
**Solution**: 
1. Verify documents are uploaded
2. Check index name is exactly "Calibration Procedures"
3. Re-index documents if needed

---

## Next Steps

After successful setup:
1. Populate Data Fabric with real equipment data
2. Train managers on Action Center approval workflow
3. Customize email/Slack templates in RPA workflows
4. Add more policy documents to Context Grounding
5. Monitor agent performance for 1-2 weeks

## Support

For issues:
- Check logs: `tail -f agent.log`
- Review UiPath Community Forums
- Contact: pikorpa@gmail.com

---

**Setup Guide Version**: 1.0  
**Last Updated**: October 27, 2025
