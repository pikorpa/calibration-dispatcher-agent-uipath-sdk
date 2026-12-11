# Architecture Documentation

## System Architecture Overview

The Calibration Dispatcher Agent is a sophisticated multi-component system that combines AI-powered decision making with enterprise automation capabilities. This document provides detailed technical architecture, design decisions, and integration patterns.

## Core Components

### 1. Agent Framework (LangGraph)

#### StateGraph Pattern
The agent uses LangGraph's StateGraph pattern for deterministic workflow execution with dynamic branching based on state conditions.

**State Schema (WorkflowState)**:
```python
class WorkflowState(BaseModel):
    agent_messages: list = []              # LLM conversation history
    agent_completed: bool = False          # Phase 1 completion flag
    routing_plan: Dict[str, Any] = {}      # Generated routes
    current_route_index: int = 0           # HITL approval progress
    approved_routes: List[Dict] = []       # Manager-approved routes
    rejected_routes: List[Dict] = []       # Manager-rejected routes
    workflow_complete: bool = False        # Final completion flag
    
    # Revision loop state
    revision_in_progress: bool = False     # Active revision flag
    current_revision_iteration: int = 0    # Iteration counter (max 3)
    pending_manager_note: str = ""         # Manager constraints
```

**Graph Topology**:
```
       ┌─────────┐
       │  START  │
       └────┬────┘
            │
            ▼
    ┌───────────────┐
    │  Agent Node   │
    │  (ReAct)      │
    └───────┬───────┘
            │
            ▼
    ┌──────────────────┐
    │ should_start_     │
    │ approvals()       │
    └─────┬──────┬─────┘
          │      │
      NO  │      │ YES
          │      │
          ▼      ▼
    ┌─────────┐ ┌──────────────┐
    │ Summary │ │ Approval Node│
    │  Node   │ │   (HITL)     │
    └────┬────┘ └───────┬──────┘
         │              │
         │              ▼
         │      ┌──────────────────┐
         │      │ should_continue_  │
         │      │ approvals()       │
         │      └──────┬──────┬────┘
         │             │      │
         │         NEXT│      │ FINISH
         │             │      │
         │             └──────┘
         │             (loop)
         │
         ▼
    ┌─────────┐
    │   END   │
    └─────────┘
```

#### Node Implementations

**Agent Node (`run_agent_node`)**:
- Creates a ReAct agent with LangChain tools
- Provides system prompt with execution steps
- Handles tool calls (equipment analysis, policy retrieval, routing)
- Fallback mechanism: if agent fails, deterministic path executes
- Updates state with routing plan

**Approval Node (`approval_hitl_node`)**:
- Iterates through routes sequentially
- Creates UiPath Action Center task via `interrupt(CreateAction(...))`
- Suspends execution until manager responds
- Parses manager decision: Approved, Rejected, or ChangesRequested
- For ChangesRequested: triggers revision loop with new constraints
- For Approved: calls `trigger_rpa_for_route()` for post-approval actions

**Summary Node (`summary_node`)**:
- Logs final statistics (approved/rejected counts)
- Sets `workflow_complete = True`
- No further state modifications

#### Conditional Edges

**`should_start_approvals(state) -> str`**:
```python
routes = state.routing_plan.get("routing_plan", [])
return "approve" if routes else "end"
```
Routes to approval phase if any routes were created, otherwise skips to summary.

**`should_continue_approvals(state) -> str`**:
```python
if state.revision_in_progress:
    return "next"  # Loop back for revised route
total_routes = len(state.routing_plan.get("routing_plan", []))
return "next" if state.current_route_index < total_routes else "finish"
```
Continues approval loop until all routes are processed or revision is active.

### 2. LLM Integration (UiPath LLM Gateway)

**Model**: GPT-4o-2024-11-20 via UiPath LLM Gateway

**Usage Pattern**:
```python
llm = UiPathChat(model="gpt-4o-2024-11-20")
agent = create_react_agent(llm, tools)
```

**System Prompt Design**:
- Explicit step-by-step execution instructions
- Examples of correct tool parameter usage
- Clear priority rules (manager note > OVERDUE protocol > default policy)
- Current date injection for temporal reasoning

**ReAct Pattern**:
```
Thought: I need to analyze equipment status first
Action: analyze_equipment_status
Observation: Found 11 OVERDUE, 8 URGENT devices

Thought: I need to retrieve policy constraints
Action: get_calibration_rules
Action Input: {"query": "routing constraints work hours visits distance overtime"}
Observation: [policy document fragments]

Thought: I can now build the routing plan
Action: build_routing_plan
Action Input: {
  "max_work_hours": 12.0,
  "max_visits_per_route": 4,
  ...
}
Observation: Created 4 routes

Final Answer: Successfully created 4 optimized routes covering 19 devices.
```

### 3. Data Fabric Integration

**Entities Schema**:

**Equipment** (`EQUIPMENT_ENTITY_ID`):
```json
{
  "equipmentId": "EQP001",
  "deviceType": "Audiometer",
  "clinicId": "CLI005",
  "nextCalibrationDue": "2025-10-20T00:00:00Z",
  "serialNumber": "AU-2023-0045",
  "manufacturer": "Grason-Stadler"
}
```

**Clinics** (`CLINICS_ENTITY_ID`):
```json
{
  "clinicId": "CLI005",
  "clinicName": "Warsaw General Hospital",
  "address": "ul. Wolska 137, 01-201 Warszawa",
  "city": "Warszawa",
  "latitude": 52.2297,
  "longitude": 21.0122,
  "contactEmail": "audiology@warsaw-hospital.pl",
  "contactPerson": "Dr. Anna Kowalska",
  "slaHours": 24.0
}
```

**Technicians** (`TECHNICIANS_ENTITY_ID`):
```json
{
  "technicianId": "TECH001",
  "technicianName": "Jan Nowak",
  "email": "jan.nowak@medtech.pl",
  "specialization": "All",
  "homeBaseCity": "Warszawa"
}
```

**ServiceOrders** (created post-approval):
```json
{
  "orderId": "ORD-20251027-A3F5B2",
  "clinicId": "CLI005",
  "equipmentId": "EQP001",
  "technicianId": "TECH001",
  "scheduledDate": "2025-10-28",
  "status": "Approved",
  "routeMapUrl": "https://www.google.com/maps/dir/...",
  "totalDistanceKm": 45.2,
  "estimatedDurationHours": 6.5,
  "notes": "Agent auto-created after manager approval."
}
```

**Access Pattern**:
```python
# Query
records = uipath_client.entities.list_records(
    entity_key=EQUIPMENT_ENTITY_ID,
    start=0,
    limit=100
)

# Create
uipath_client.entities.create_record(
    entity_key=SERVICE_ORDERS_ENTITY_ID,
    record=entity_record
)
```

### 4. Context Grounding (RAG)

**Index Configuration**:
- Index Name: "Calibration Procedures"
- Folder: "Coded Agent UiPath SDK"
- Number of Results: 3 (top-k retrieval)

**Documents**:
1. **Calibration_Rules_Document.pdf**:
   - Device thresholds (OVERDUE: <0 days, URGENT: ≤14d/7d)
   - SLA windows (24h/48h/72h response times)
   - Priority matrix
   
2. **Service_Procedures_Document.pdf**:
   - Service time estimates (Audiometer: 2.0h, Tympanometer: 1.5h)
   - Equipment checklists
   - Quality assurance standards

3. **Routing_Guidelines_Document.pdf**:
   - Max work hours per day (8h default)
   - Max visits per route (4 default)
   - Max distance per route (200km default)
   - Overtime rules for OVERDUE devices

**Query Pattern**:
```python
retriever = ContextGroundingRetriever(
    index_name="Calibration Procedures",
    folder_path=FOLDER_PATH,
    number_of_results=3,
)
docs = retriever.invoke("routing constraints work hours visits distance overtime")
rules_text = "\n\n".join([doc.page_content for doc in docs])
```

**LLM Processing**:
The retrieved text is fed to a temporary ReAct agent that extracts structured limits:
```python
agent_tmp = create_react_agent(llm, [get_calibration_rules])
response = agent_tmp.invoke({
    "messages": [HumanMessage(content="Extract JSON limits from policy...")]
})
# Expected output: {"max_work_hours": 8.0, "max_visits_per_route": 4, ...}
```

### 5. MCP Server Integration

**Architecture**:
```
┌─────────────────────────────────────────────────────┐
│             LangGraph Agent (main.py)               │
│                                                       │
│  ┌──────────────────────────────────────────────┐  │
│  │  trigger_rpa_for_route(route)                │  │
│  │    ├─ send_calibration_notifications()       │  │
│  │    ├─ send_slack_notification()              │  │
│  │    └─ add_service_order()                    │  │
│  └──────────────┬───────────────────────────────┘  │
└─────────────────┼───────────────────────────────────┘
                  │
                  ▼
        ┌─────────────────────┐
        │  mcp_bridge.py      │
        │  (Async ↔ Sync)     │
        └──────────┬──────────┘
                   │
                   ▼
    ┌──────────────────────────────────────────────┐
    │   MCP Client (persistent session)            │
    │   ┌────────────────────────────────────┐    │
    │   │ streamablehttp_client              │    │
    │   │   └─ HTTP/2 server-sent events     │    │
    │   └────────────────────────────────────┘    │
    │                                              │
    │   Session Management:                        │
    │   ├─ Persistent session (no reconnect)      │
    │   ├─ Auto-reconnect on stream closure       │
    │   └─ Tool cache refresh on reconnect        │
    └──────────────┬───────────────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────────────┐
    │   UiPath MCP Server (Orchestrator)           │
    │   ┌────────────────────────────────────┐    │
    │   │ Send_Calibration_Notifications     │    │
    │   │   InArg: in_RouteData              │    │
    │   │   └─ Integration Service (M365)    │    │
    │   ├────────────────────────────────────┤    │
    │   │ Send_Slack_Notification            │    │
    │   │   InArg: in_MessageData            │    │
    │   │   └─ Integration Service (Slack)   │    │
    │   ├────────────────────────────────────┤    │
    │   │ AddServiceOrder                    │    │
    │   │   InArg: in_ServiceOrderData       │    │
    │   │   └─ Data Fabric Entity Create     │    │
    │   └────────────────────────────────────┘    │
    └──────────────────────────────────────────────┘
```

**Persistent Session Management**:
```python
# Global state
_bg_loop: Optional[asyncio.AbstractEventLoop] = None  # Dedicated event loop
_session: Optional[ClientSession] = None              # MCP session
_tools_cache: List = []                               # Cached tools

# Async-to-sync bridge
def _run_coro_sync(coro):
    _ensure_bg_loop()  # Create loop if needed
    fut = asyncio.run_coroutine_threadsafe(coro, _bg_loop)
    return fut.result()

# Tool invocation with auto-reconnect
async def _invoke_tool(tool_name: str, payload: Any, arg_name: str):
    try:
        return await _invoke_tool_once(tool_name, payload, arg_name)
    except (ClosedResourceError, RuntimeError) as e:
        if "cancel scope" in str(e) or "asynchronous generator" in str(e):
            await _close_session()
            await _open_session()
            await get_mcp_tools(refresh=True)
            return await _invoke_tool_once(tool_name, payload, arg_name)
        raise
```

**Tool Invocation Pattern**:
```python
# In main.py (synchronous context):
ok_mail = send_calibration_notifications(route_data)

# In mcp_bridge.py:
def send_calibration_notifications(route_data: Dict[str, Any]) -> bool:
    async def _run():
        # Payload must be JSON string wrapped in {InArgumentName: "..."}
        payload_str = json.dumps(route_data, ensure_ascii=False)
        args = {"in_RouteData": payload_str}
        return await tool.ainvoke(args)
    
    try:
        res = _run_coro_sync(_run())
        return True
    except Exception as e:
        logger.error("MCP workflow failed: %s", e)
        return False
```

### 6. Google Maps Integration

**API**: Directions API with waypoint optimization

**Request Pattern**:
```python
result = gmaps.directions(
    origin=technician_home,
    destination=technician_home,  # Round trip
    waypoints=[
        {"location": (lat1, lng1)},
        {"location": (lat2, lng2)},
        {"location": (lat3, lng3)},
    ],
    optimize_waypoints=True,       # Key feature: reorder for shortest path
    mode="driving",
    departure_time=datetime.now(), # Include real-time traffic
)
```

**Response Processing**:
```python
total_distance_m = sum(leg['distance']['value'] for leg in result[0]['legs'])
total_duration_s = sum(leg['duration']['value'] for leg in result[0]['legs'])
optimized_order = result[0]['waypoint_order']  # e.g., [1, 0, 2] (visit C2 → C1 → C3)

# Generate Google Maps URL
waypoints_str = "|".join(f"{c['latitude']},{c['longitude']}" for c in clinics)
route_map_url = f"https://www.google.com/maps/dir/{home}/{waypoints_str}/{home}"
```

**Fallback Logic**:
If API fails (quota, network):
```python
fallback_distance_km = len(clinic_ids) * 8.0  # 8km average per clinic
fallback_duration_h = fallback_distance_km / 40.0  # 40km/h average speed
```

### 7. Action Center Integration

**Create Task Pattern**:
```python
action_data = interrupt(CreateAction(
    app_name="Routeapprovalform",
    title=f"Route - {city} - {num_visits} visits",
    data={
        "City": city,
        "RouteDate": route_date,
        "TechnicianName": tech_name,
        "TotalVisits": num_visits,
        "TotalDistanceKm": distance,
        "RouteMapUrl": map_url,
        "VisitDetails": visit_summary,
        "AgentComments": ai_rationale,
    },
    app_version=1,
    app_folder_path=FOLDER_PATH,
))
```

**interrupt() Behavior**:
- Suspends LangGraph execution
- Creates Action Center task
- Waits for human response
- Returns task data when manager submits form

**Response Parsing**:
```python
decision = action_data.get("SelectedOutcome")  # "Approved", "Rejected", "ChangesRequested"
manager_note = action_data.get("ManagerComments")  # Free text
```

**Revision Loop Logic**:
```python
if decision == "ChangesRequested":
    if current_revision_iteration >= max_revision_iterations:
        # Reject route after 3 failed revisions
        return Command(update={"rejected_routes": [...], "current_route_index": +1})
    else:
        # Parse manager note, rebuild route, loop back
        parsed = _parse_manager_note(manager_note)  # Extract "max 6 hours", etc.
        revised_plan = _plan_with_limits(devices, parsed)
        return Command(update={
            "routing_plan": updated_routing_plan,
            "revision_in_progress": True,
            "current_revision_iteration": +1,
            "pending_manager_note": manager_note,
        })
```

## Data Flow

### End-to-End Flow for Single Route

```
1. Agent Node
   ├─ Query Data Fabric: SELECT * FROM Equipment WHERE nextCalibrationDue < ...
   ├─ Context Grounding: "routing constraints work hours visits distance overtime"
   └─ Build routing plan:
       ├─ Group devices by city (Warszawa: 4 devices)
       ├─ Find technician (TECH001: Jan Nowak, home_base=Warszawa, specialization=All)
       ├─ Call Google Maps: optimize([CLI001, CLI005, CLI007, CLI011])
       ├─ Apply constraints: 6.5h < 8h ✓, 4 visits ✓, 45km < 200km ✓
       └─ Generate route object

2. Approval Node
   ├─ Create Action Center task:
   │   {
   │     "City": "Warszawa",
   │     "TechnicianName": "Jan Nowak",
   │     "TotalVisits": 4,
   │     "TotalDistanceKm": 45.2,
   │     "RouteMapUrl": "https://maps.google.com/...",
   │     "VisitDetails": "Visit 1: Warsaw General Hospital (2 devices)\n...",
   │     "AgentComments": "AI Agent Analysis:\n- Route optimized..."
   │   }
   ├─ Wait for manager decision
   └─ Manager selects "Approved"

3. Post-Approval Actions
   ├─ Email (via MCP):
   │   └─ Send_Calibration_Notifications({
   │         "City": "Warszawa",
   │         "TechnicianEmail": "jan.nowak@medtech.pl",
   │         "Visits": [
   │           {
   │             "ClinicEmail": "audiology@warsaw-hospital.pl",
   │             "Devices": [{"EquipmentId": "EQP001", "DeviceType": "Audiometer"}]
   │           },
   │           ...
   │         ]
   │       })
   ├─ Slack (via MCP):
   │   └─ Send_Slack_Notification({
   │         "technician_name": "Jan Nowak",
   │         "city": "Warszawa",
   │         "visit_count": 4,
   │         "route_map_url": "https://maps.google.com/..."
   │       })
   └─ Data Fabric (via MCP):
       └─ AddServiceOrder({
             "orderId": "ORD-20251027-A3F5B2",
             "clinicId": "CLI001",
             "technicianId": "TECH001",
             "scheduledDate": "2025-10-28",
             "status": "Approved",
             ...
           })

4. Summary Node
   └─ Log: "Approved: 1, Rejected: 0"
```

## Design Decisions

### 1. Why LangGraph StateGraph?
**Decision**: Use StateGraph instead of simpler agent loops.

**Rationale**:
- Explicit state management for complex multi-phase workflow
- Clean separation of concerns (agent logic vs approval logic vs post-approval)
- Built-in support for human-in-the-loop via `interrupt()`
- Easy to add new phases (e.g., post-execution monitoring)
- State persistence for debugging and auditing

**Alternative Considered**: Single ReAct agent with tool-based HITL.
**Rejected Because**: Tool-based HITL lacks native Action Center integration; state would be implicit in messages.

### 2. Why Persistent MCP Session?
**Decision**: Maintain single persistent MCP session instead of per-call connections.

**Rationale**:
- UiPath MCP requires session handshake (negotiate protocol version)
- Reconnecting per tool call adds 2-3 seconds overhead
- Persistent session reduces latency from 5s to 0.5s per tool call
- Dedicated event loop prevents `asyncio.run()` conflicts in LangChain

**Trade-off**: Must handle stream closure errors (anyio.ClosedResourceError) with auto-reconnect logic.

### 3. Why Manager Note Parsing?
**Decision**: Parse free-text manager notes instead of structured form fields.

**Rationale**:
- Managers prefer natural language ("max 6 hours") over form fields
- Flexible: supports new constraint types without schema changes
- LLM-friendly: can extend to conversational revision ("try 5 visits instead")

**Implementation**:
```python
def _parse_manager_note(manager_note: str) -> Dict[str, Any]:
    note = manager_note.lower()
    out = {}
    
    # Regex for hours: "max 6 hours", "allow 10h", "up to 8 hours"
    m = re.search(r"(?:max|allow|up to)\s*([0-9.]+)\s*(?:h|hours?)", note)
    if m:
        out["max_work_hours"] = float(m.group(1))
    
    # Regex for visits: "max 3 visits", "4 locations", "allow 5 stops"
    m = re.search(r"(?:max\s*)?([0-9]+)\s*(?:visits?|locations?|stops?)", note)
    if m:
        out["max_visits_per_route"] = int(m.group(1))
    
    # Keyword detection for special cases
    if any(k in note for k in ["overtime", "extra hours", "weekend"]):
        out["allow_overtime"] = True
    
    return out
```

### 4. Why Fallback Policy Limits?
**Decision**: Provide fallback limits if Context Grounding or LLM fails.

**Rationale**:
- RAG retrieval may fail (index empty, network error)
- LLM may return malformed JSON
- Agent must never proceed without constraints (violates safety)

**Fallback Values**:
```python
{
    "max_work_hours": 8.0,
    "max_visits_per_route": 4,
    "max_distance_km_per_route": 200.0,
    "allow_overtime": False,
}
```

### 5. Why Auto-Override for OVERDUE?
**Decision**: Agent auto-enables overtime for OVERDUE devices unless manager explicitly forbids.

**Rationale**:
- OVERDUE devices risk regulatory violations (FDA, ISO)
- 24h/48h SLA response is legally binding
- Better to schedule immediately (even on Saturday) than incur penalties
- Manager can always override ("no overtime") if needed

**Logic**:
```python
if has_overdue_devices and not manager_set_hours:
    limits["allow_overtime"] = True
    limits["max_work_hours"] = 12.0  # Extend from 8h to 12h
```

## Security Considerations

### 1. Authentication
- UiPath access token stored in environment variables (`.env` not committed)
- Token expiry: 1 hour (auto-refresh via UiPath SDK)
- Google Maps API key restricted by IP and referer

### 2. Data Privacy
- No PII stored in logs (emails/names sanitized)
- MCP payloads are JSON strings (no raw binary data)
- Data Fabric access restricted to folder-level permissions

### 3. Error Handling
- All external API calls wrapped in try/except
- MCP failures logged but don't crash agent
- Graceful degradation: if Google Maps fails, use distance estimation

## Performance Characteristics

### Latency Breakdown (per route)
```
Agent Analysis:         15-30s  (3 LLM calls, 2 Data Fabric queries, 1 RAG query)
Route Optimization:     2-5s    (Google Maps API)
Action Center Task:     0.5s    (create task)
Manager Approval:       [human time: 30s - 5min]
Post-Approval (MCP):    3-8s    (3 workflows in sequence)
Total Agent Time:       20-40s
Total with Human:       1-6 minutes
```

### Scalability
- **Throughput**: 1 route per minute (limited by manager approval time)
- **Concurrency**: LangGraph agent is single-threaded; MCP client is async-safe
- **Data Volume**: Tested with 100 equipment, 50 clinics, 10 technicians
- **Bottlenecks**: 
  - Google Maps API quota (2500 requests/day free tier)
  - Action Center task creation rate (no hard limit, but UI may lag with >20 pending tasks)

## Testing Strategy

### Unit Tests (Planned)
```python
def test_parse_manager_note():
    note = "max 6 hours and allow 5 visits"
    result = _parse_manager_note(note)
    assert result["max_work_hours"] == 6.0
    assert result["max_visits_per_route"] == 5

def test_tech_ok_for_devices():
    tech = {"specialization": "Audiometry"}
    visits = [{"devices": [{"device_type": "Audiometer"}]}]
    assert _tech_ok_for_devices(tech, visits) == True
    
    visits = [{"devices": [{"device_type": "Tympanometer"}]}]
    assert _tech_ok_for_devices(tech, visits) == False
```

### Integration Tests (Manual)
1. Populate Data Fabric with test data
2. Run agent locally: `python main.py`
3. Verify Action Center tasks created
4. Approve routes manually
5. Check email inbox, Slack channel, Data Fabric ServiceOrders

### Edge Cases Tested
- All devices OVERDUE → overtime enabled
- Manager requests "max 3 visits" → route split into 2 routes
- Google Maps API failure → fallback distance estimation
- MCP stream closure → auto-reconnect successful
- No technicians available → agent logs error, skips city

## Future Enhancements

### Phase 2 (Planned)
1. **Multi-Language Support**: Translate emails/Slack messages based on clinic locale
2. **Cost Optimization**: Minimize travel cost ($0.50/km) in addition to distance
3. **Predictive Scheduling**: ML model to predict device failure before calibration due date
4. **Mobile App**: Technician receives route on mobile, marks completion

### Phase 3 (Wish List)
1. **Real-Time Rescheduling**: Technician reports delay → agent re-optimizes remaining stops
2. **Customer Self-Service**: Clinics can request priority via portal
3. **IoT Integration**: Devices automatically report calibration drift
4. **Carbon Footprint Tracking**: Log CO2 emissions per route for ESG reporting

## Conclusion

This architecture demonstrates enterprise-grade AI agent design with:
- Robust error handling and graceful degradation
- Clean separation of concerns (planning, approval, execution)
- Integration with existing UiPath ecosystem (Data Fabric, Action Center, MCP)
- Human oversight at critical decision points
- Compliance with medical device regulations

The system is production-ready for deployment in healthcare calibration services.

---

**Document Version**: 1.0  
**Last Updated**: October 27, 2025  
**Author**: Piotr Kolakowski
