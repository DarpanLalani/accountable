# Accountable MVP Specification

## Overview

Accountable is a sales CRM for a single user running locally. It manages organizations, contacts, deals and activities with a visual pipeline board and dashboard.

## Technical Requirements

### Stack
Per `TECH_STACK.md`.

### Commands
- One command starts the application
- One command resets data to sample state
- Works on Mac, Linux and Windows
- No internet connection required after installation

### Data Persistence
All changes persist across browser refreshes and application restarts.

## Data Models

### Organization
- name (required, string)
- website (optional, string)
- industry (optional, enum: Technology, Healthcare, Finance, Manufacturing, Retail)
- notes (optional, text)

Relationships: has many contacts, has many deals

### Contact
- name (required, string)
- email (required, string)
- phone (optional, string)
- jobTitle (optional, string)
- organizationId (optional, foreign key)
- status (required, enum: lead, qualified, customer)

Relationships: belongs to organization, has many activities

### Deal
- name (required, string)
- organizationId (required, foreign key)
- contactId (optional, foreign key)
- stage (required, enum: New, Qualified, Proposal, Negotiation, Won, Lost)
- value (required, number, US dollars)
- probability (required, number, percentage 0-100)
- expectedCloseDate (required, date)
- actualCloseDate (optional, date)

Relationships: belongs to organization, belongs to contact, has many activities

**Stage Probabilities**
- New: 10%
- Qualified: 30%
- Proposal: 50%
- Negotiation: 70%
- Won: 100%
- Lost: 0%

When a deal moves to a new stage, its probability updates to that stage's default unless manually set. Expected revenue = value × (probability / 100).

### Activity
- type (required, enum: note, call, email)
- contactId (optional, foreign key)
- dealId (optional, foreign key)
- description (required, text)
- activityDate (required, datetime)
- followUpDate (optional, date)
- isDone (boolean, default false)

Relationships: belongs to contact or deal (at least one must be set)

### Stage Change Event
Automatically created when a deal's stage changes.
- dealId (foreign key)
- fromStage (string)
- toStage (string)
- timestamp (datetime)

## User Interface

### Layout
- Left navigation: Dashboard, Organizations, Contacts, Deals, Pipeline
- Main content area
- Light mode only
- Designed for laptop/desktop screens (minimum 1280px width)

### Fonts
- Headings and body: Instrument Sans
- Code, numbers, identifiers: JetBrains Mono
- Accent text: Instrument Serif (if needed for quotes or taglines)

### Colors
**Brand Colors**
- Primary: Sea Green #06D6A0 (use with Midnight text #073B4C)
- Secondary: Marigold #FFC145 (use with Midnight text)
- Tertiary: Coral #F78C6B (use with Midnight text)
- Information: Cerulean #118AB2 (use with white text)
- Alert: Raspberry #EF476F (use with white text)
- Text on light: Midnight #073B4C
- Text on dark: Sea Mist #CDD8DB

**Surfaces**
- Page background: #F0F4F5
- Panels and cards: white (#FFFFFF)
- Panels have rounded corners, no outline

**Usage Guidelines**
- Use Sea Green, Marigold, Coral for three-item sets (pipeline stages, chart series)
- Add Cerulean as fourth, Raspberry as fifth
- Darken Sea Green and Marigold for text on light backgrounds
- Avoid borders on single edges of panels
- Avoid overuse of gradients

### Common Table Features
Every table includes:
- Search box (filters visible rows)
- Sortable columns (click heading to sort)
- Add new button
- Edit and delete actions on each row
- Delete confirmation dialog explaining consequences

## Section Specifications

### 1. Dashboard

The landing page. Shows sales performance and upcoming work.

**Metrics**
- Monthly revenue: deals won by month (last 6 months)
- Open pipeline value: sum of open deal values
- Expected revenue: sum of open deals' expected revenue (value × probability)
- Sales funnel: count of deals at each stage (open only)

**Components**
1. **Revenue Chart** (line chart)
   - X-axis: months (last 6 months)
   - Y-axis: revenue in US dollars
   - Line shows deals won each month
   - Use Sea Green for the line

2. **Sales Funnel** (bar chart or funnel visualization)
   - Shows current deal distribution across stages
   - Stages: New, Qualified, Proposal, Negotiation
   - Use brand colors: Sea Green, Marigold, Coral, Cerulean
   - Display count and total value per stage

3. **Pipeline Summary** (visual display)
   - Total open deals count
   - Total pipeline value
   - Total expected revenue
   - Use cards or stat tiles with brand colors

4. **Recent Activity** (list)
   - Last 10 activities or stage changes
   - Shows type, description, related contact/deal, date
   - Newest first

5. **Follow-ups** (list)
   - Activities with follow-up dates that are not done
   - Separate into overdue (red/Raspberry) and upcoming
   - Shows description, related contact/deal, date
   - Mark done action

**Visual Requirements**
- Dashboard must be visually stunning
- Clear hierarchy of information
- Generous white space
- Use brand colors thoughtfully
- All figures update in real time as data changes

### 2. Organizations

**List View**
- Table columns: name, industry, number of contacts, number of deals
- Search by name
- Sort by any column
- Add organization button
- Edit and delete actions

**Detail View**
- Organization details at top
- Contacts table (all contacts for this organization)
- Deals table (all deals for this organization)
- Edit organization button

**Forms**
- Add/edit form with all fields
- Industry dropdown with five options
- Validation: name required

**Delete Confirmation**
- Message: "Delete [Organization Name]? This will also delete [X] contacts and [Y] deals."
- Confirm and cancel buttons

### 3. Contacts

**List View**
- Filter by status: all, lead, qualified, customer
- Table columns: name, email, job title, organization, status
- Search by name or email
- Sort by any column
- Add contact button
- Edit and delete actions

**Detail View**
- Contact details at top
- Organization link (if set)
- Timeline of activities (newest first)
- Add activity button
- Edit contact button

**Forms**
- Add/edit form with all fields
- Organization dropdown (all organizations)
- Status radio buttons or dropdown
- Validation: name and email required

**Delete Confirmation**
- Message: "Delete [Contact Name]? This will also delete [X] activities."
- Confirm and cancel buttons

### 4. Deals

**List View**
- Table columns: name, organization, stage, value, probability, expected close date, expected revenue
- Late deals (expected close date in past, stage not Won or Lost) highlighted in Raspberry
- Search by name
- Sort by any column
- Add deal button
- Edit and delete actions

**Detail View**
- Deal details at top
- Organization and contact links
- Timeline of activities and stage changes (newest first)
- Add activity button
- Edit deal button

**Forms**
- Add/edit form with all fields
- Organization dropdown (required)
- Contact dropdown (filtered by selected organization)
- Stage dropdown
- Value input (US dollars, number)
- Probability input (percentage, number)
- Date picker for expected close date
- When stage changes, probability updates to stage default (unless manually set before)
- Validation: name, organization, stage, value, expected close date required

**Delete Confirmation**
- Message: "Delete [Deal Name]? This will also delete [X] activities."
- Confirm and cancel buttons

### 5. Pipeline

Visual board with draggable cards.

**Columns**
One column per stage:
- New (Sea Green)
- Qualified (Marigold)
- Proposal (Coral)
- Negotiation (Cerulean)
- Won (not shown on board)
- Lost (not shown on board)

**Column Headers**
- Stage name
- Deal count
- Total value
- Expected revenue

**Cards**
- Deal name
- Organization name
- Value (formatted as currency)
- Expected close date
- Late indicator if date is in past
- Color coded by column

**Card Ordering**
- Cards can be dragged within a column to reorder
- Cards can be dragged to other columns to change stage
- Manually reordered cards stay in position
- Cards without manual order are sorted by value (highest first)
- Position persists across refreshes

**Add Deal**
- Add button on each column
- Opens form with stage pre-filled to that column's stage

**Board Summary**
- Total open deals
- Total pipeline value
- Total expected revenue
- Updates in real time as cards move

**Interactions**
- Drag card to another column: updates deal stage and probability
- Drag card within column: changes order
- Drop anywhere in column: card stays at drop position
- Stage change creates timeline entry

### 6. Activities

No separate section. Activities are created and viewed from contacts and deals.

**Add Activity Form**
- Type: radio buttons (note, call, email)
- Description: text area (required)
- Activity date: date/time picker (defaults to now)
- Follow-up date: date picker (optional)
- Save button

**Timeline Display**
- Mixed list of activities and stage changes
- Newest first
- Activity shows: type icon, description, date
- Stage change shows: "Moved from [X] to [Y]", date
- Edit and delete for activities
- Mark done checkbox for activities with follow-up dates

**Follow-up Behavior**
- Activities with follow-up dates appear on dashboard
- Overdue (date in past, not done): shown in Raspberry
- Upcoming: shown normally
- Marking done removes from dashboard follow-ups

## Sample Data

Generate realistic sample data on first run:

**Organizations** (8-12)
- Spread across all industries
- Include websites for most

**Contacts** (20-30)
- Mix of statuses: leads (40%), qualified (35%), customers (25%)
- Assigned to various organizations
- Include emails, some with phone and job title

**Deals** (15-25)
- All stages represented
- Won deals: 5-8 from past 6 months (spread across months)
- Lost deals: 3-5 from past 6 months
- Open deals: at various stages
- Include 2-3 late deals (expected close date in past)
- Future close dates spread over next 3 months
- Realistic values: $5,000 to $250,000

**Activities** (30-50)
- Mix of notes, calls, emails
- Attached to various contacts and deals
- Dates spread over past 2 months
- Include 3-4 follow-ups due in next week
- Include 2-3 overdue follow-ups

**Stage Changes**
- Generated for deals that have moved stages
- Include Won and Lost events

## Validation Rules

**Organization**
- Name required

**Contact**
- Name required
- Email required

**Deal**
- Name required
- Organization required
- Stage required
- Value required, must be positive number
- Probability required, must be 0-100
- Expected close date required

**Activity**
- Type required
- Description required
- Activity date required
- Must have contact or deal (or both)

## Formatting

**Currency**
- Always show with $ symbol
- Format: $1,234.56
- Use thousands separator
- Two decimal places

**Dates**
- Display: Jan 15, 2026
- Use short month names

**Numbers**
- Percentages: 70% (no decimal places)
- Counts: 1,234 (thousands separator for large numbers)

## Tone and Language

Plain business English:
- Short labels
- No jargon
- No exclamation marks
- Use "Delete" not "Remove"
- Use "Expected close date" not "Close date"
- Use "Follow-up" not "Task" or "To-do"

## Success Criteria

1. Non-technical user can start app with one command and see dashboard with sample data
2. Add, search, sort, edit, delete works for all record types
3. Changes persist across refresh and restart
4. Reset command restores sample data
5. Contact filtering by status works
6. Record detail pages show related records
7. Pipeline drag and drop changes stage and probability
8. Card order persists after refresh
9. Column and board totals update immediately on drag
10. Add deal from column sets correct stage
11. Late deals are visually distinct
12. Activities and stage changes appear in timelines (newest first)
13. Follow-ups appear on dashboard (overdue in red)
14. Mark done removes follow-up from dashboard
15. Dashboard metrics match current data
16. Dashboard is visually stunning with line chart, bar chart, and pipeline visual
17. All screens follow brand guidelines
18. End-to-end testing in real browser with no console errors

## Design Diagrams

### Data Model

```
┌─────────────────┐
│  Organization   │
├─────────────────┤
│ id (PK)         │
│ name*           │
│ website         │
│ industry        │
│ notes           │
└─────────────────┘
        │
        │ 1:N
        ├─────────────────────┐
        │                     │
        ▼                     ▼
┌─────────────────┐   ┌─────────────────┐
│    Contact      │   │      Deal       │
├─────────────────┤   ├─────────────────┤
│ id (PK)         │   │ id (PK)         │
│ name*           │   │ name*           │
│ email*          │   │ organizationId* │
│ phone           │   │ contactId       │
│ jobTitle        │   │ stage*          │
│ organizationId  │◄──│ value*          │
│ status*         │ N:1│ probability*    │
└─────────────────┘   │ expectedCloseDate*│
        │             │ actualCloseDate │
        │ 1:N         └─────────────────┘
        │                     │
        │                     │ 1:N
        │                     │
        └─────────┬───────────┘
                  │
                  ▼
          ┌─────────────────┐
          │    Activity     │
          ├─────────────────┤
          │ id (PK)         │
          │ type*           │
          │ contactId       │
          │ dealId          │
          │ description*    │
          │ activityDate*   │
          │ followUpDate    │
          │ isDone          │
          └─────────────────┘

          ┌─────────────────────┐
          │  StageChangeEvent   │
          ├─────────────────────┤
          │ id (PK)             │
          │ dealId*             │
          │ fromStage*          │
          │ toStage*            │
          │ timestamp*          │
          └─────────────────────┘

* = required field
```

### Architecture

```
┌────────────────────────────────────────────────┐
│                   Browser                       │
├────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────────────────────────────────────┐ │
│  │         React Frontend (Vite)            │ │
│  ├──────────────────────────────────────────┤ │
│  │  Pages: Dashboard, Organizations,        │ │
│  │         Contacts, Deals, Pipeline        │ │
│  │                                           │ │
│  │  Components: Tables, Forms, Charts,      │ │
│  │             Pipeline Board               │ │
│  │                                           │ │
│  │  State: React Query / Local State        │ │
│  └──────────────────────────────────────────┘ │
│                     │                           │
│                     │ HTTP / JSON               │
└─────────────────────┼───────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────┐
│          FastAPI Backend (Python)               │
├─────────────────────────────────────────────────┤
│  Routes: /api/organizations, /api/contacts,     │
│          /api/deals, /api/activities,           │
│          /api/dashboard                         │
│                                                  │
│  Business Logic: CRUD operations,               │
│                  Stage changes,                 │
│                  Dashboard calculations         │
│                                                  │
│  SQLAlchemy Core (no raw SQL)                   │
└─────────────────────┬───────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────┐
│            SQLite Database                      │
│         (local file: accountable.db)            │
└─────────────────────────────────────────────────┘
```

### Navigation Flow

```
┌─────────────────────────────────────────────────────┐
│                     Dashboard                       │
│  (Landing page - sales metrics and visualizations)  │
└─────┬───────┬───────┬───────┬────────┬─────────────┘
      │       │       │       │        │
      │       │       │       │        │
      ▼       ▼       ▼       ▼        ▼
   ┌────┐ ┌────┐ ┌────┐ ┌────┐  ┌──────────┐
   │Orgs│ │Cont│ │Deal│ │Pipe│  │          │
   │    │ │acts│ │s   │ │line│  │   Nav    │
   └──┬─┘ └──┬─┘ └──┬─┘ └──┬─┘  │   Bar    │
      │      │      │      │     │          │
      │      │      │      │     │  Always  │
      ▼      ▼      ▼      ▼     │ Visible  │
   ┌────┐ ┌────┐ ┌────┐ ┌────┐  │          │
   │Org │ │Cont│ │Deal│ │Drag│  └──────────┘
   │Det │ │Det │ │Det │ │Drop│
   │ail│ │ail │ │ail │ │Card│
   └────┘ └────┘ └────┘ └────┘

Each detail page includes:
- Record information
- Related records
- Activity timeline
- Add activity form
```

### Component Hierarchy

```
App
├── Navigation
│   ├── NavItem (Dashboard)
│   ├── NavItem (Organizations)
│   ├── NavItem (Contacts)
│   ├── NavItem (Deals)
│   └── NavItem (Pipeline)
│
├── Pages
│   ├── DashboardPage
│   │   ├── RevenueChart (line chart)
│   │   ├── SalesFunnel (bar chart)
│   │   ├── PipelineSummary (stats cards)
│   │   ├── RecentActivityList
│   │   └── FollowUpsList
│   │
│   ├── OrganizationsPage
│   │   ├── DataTable
│   │   ├── SearchBox
│   │   └── OrganizationForm (modal)
│   │
│   ├── OrganizationDetailPage
│   │   ├── OrganizationHeader
│   │   ├── ContactsTable
│   │   └── DealsTable
│   │
│   ├── ContactsPage
│   │   ├── StatusFilter
│   │   ├── DataTable
│   │   ├── SearchBox
│   │   └── ContactForm (modal)
│   │
│   ├── ContactDetailPage
│   │   ├── ContactHeader
│   │   ├── OrganizationLink
│   │   ├── ActivityTimeline
│   │   └── AddActivityForm
│   │
│   ├── DealsPage
│   │   ├── DataTable
│   │   ├── SearchBox
│   │   └── DealForm (modal)
│   │
│   ├── DealDetailPage
│   │   ├── DealHeader
│   │   ├── OrganizationLink
│   │   ├── ContactLink
│   │   ├── ActivityTimeline
│   │   └── AddActivityForm
│   │
│   └── PipelinePage
│       ├── BoardSummary
│       └── PipelineBoard
│           ├── Column (New)
│           │   ├── ColumnHeader
│           │   ├── AddDealButton
│           │   └── DealCard[]
│           ├── Column (Qualified)
│           ├── Column (Proposal)
│           └── Column (Negotiation)
│
└── Shared Components
    ├── DataTable (sortable, searchable)
    ├── SearchBox
    ├── DeleteConfirmDialog
    ├── DealCard
    ├── ActivityTimeline
    ├── ActivityForm
    └── Charts (using charting library)
```

## Test Plan

### Testing Strategy

The application uses three layers of testing:
1. Frontend unit tests (Vitest)
2. Backend unit tests (pytest)
3. End-to-end tests (Playwright)

All tests use a separate test database to avoid affecting development data.

### Frontend Unit Tests (Vitest)

**Location**: `frontend/src/**/*.test.tsx` or `frontend/src/**/*.test.ts`

**Coverage Areas**

1. **Component Rendering**
   - Each page component renders without errors
   - Components display correct props
   - Conditional rendering works (e.g., overdue follow-ups in red)

2. **User Interactions**
   - Form validation triggers on submit
   - Search filters table rows
   - Sort changes table order
   - Delete confirmation shows before delete

3. **Data Formatting**
   - Currency displays as $1,234.56
   - Dates display as Jan 15, 2026
   - Percentages display as 70%

4. **Calculations**
   - Expected revenue = value × probability / 100
   - Dashboard totals sum correctly
   - Column totals match card values

5. **State Management**
   - React Query cache updates on mutations
   - Optimistic updates work correctly
   - Error states display properly

**Example Test Cases**
- Render organization list with mock data
- Filter contacts by status (lead/qualified/customer)
- Display late deal indicator when date is past
- Calculate expected revenue correctly
- Format currency with thousands separator

### Backend Unit Tests (pytest)

**Location**: `backend/tests/`

**Coverage Areas**

1. **API Endpoints**
   - GET /api/organizations returns list
   - POST /api/contacts creates record with valid data
   - PUT /api/deals/:id updates record
   - DELETE /api/activities/:id removes record
   - Invalid data returns 400 with error message

2. **Data Validation**
   - Required fields enforce presence
   - Email validation
   - Probability range 0-100
   - Value must be positive
   - Stage must be valid enum value

3. **Business Logic**
   - Stage change updates probability to stage default
   - Stage change creates timeline event
   - Deleting organization cascades to contacts and deals
   - Expected revenue calculation

4. **Database Operations**
   - Create record with valid data
   - Query with filters (e.g., contact status)
   - Update record updates timestamp
   - Relationships load correctly

5. **Sample Data Generation**
   - Seed command creates all record types
   - Sample data meets requirements (counts, distributions)
   - Realistic values and relationships

**Example Test Cases**
```python
def test_create_deal_sets_default_probability():
    # Creating deal at "Qualified" stage sets probability to 30%

def test_move_deal_creates_stage_change_event():
    # Moving deal from Proposal to Negotiation logs event

def test_delete_organization_cascades():
    # Deleting organization removes its contacts and deals

def test_late_deal_identified():
    # Deal with past expected_close_date and open stage

def test_dashboard_metrics_calculation():
    # Monthly revenue, pipeline value, expected revenue
```

### End-to-End Tests (Playwright)

**Location**: `e2e/`

**Configuration**
- Tests start the app with `npm run dev`
- Use separate test database
- Run in headless Chrome
- Each test reseeds database for consistency

**Test Scenarios**

**1. First Run Experience**
```
Test: User starts app and sees sample data
- Run npm run dev
- Navigate to http://localhost:3000
- Assert dashboard displays with charts
- Assert organizations list shows 8+ items
- Assert contacts list shows 20+ items
- Assert deals list shows 15+ items
```

**2. CRUD Operations**
```
Test: Create organization
- Navigate to Organizations
- Click Add Organization
- Fill form (name, industry)
- Submit
- Assert organization appears in list
- Refresh page
- Assert organization still present

Test: Edit contact
- Navigate to Contacts
- Click edit on first contact
- Change name and status
- Save
- Assert changes displayed
- Navigate away and back
- Assert changes persisted

Test: Delete deal with confirmation
- Navigate to Deals
- Click delete on a deal
- Assert confirmation dialog appears
- Assert message mentions activities
- Confirm delete
- Assert deal removed from list
```

**3. Search and Filter**
```
Test: Search organizations
- Navigate to Organizations
- Type in search box
- Assert only matching organizations visible
- Clear search
- Assert all organizations return

Test: Filter contacts by status
- Navigate to Contacts
- Select "Leads" filter
- Assert only lead contacts visible
- Assert qualified and customers hidden
```

**4. Relationships and Detail Pages**
```
Test: Organization detail shows related records
- Navigate to Organizations
- Click on organization
- Assert organization details displayed
- Assert contacts table shows contacts for this org
- Assert deals table shows deals for this org
- Click on a contact
- Assert navigates to contact detail
```

**5. Pipeline Board**
```
Test: Drag deal to new stage
- Navigate to Pipeline
- Note initial column totals
- Drag a deal from New to Qualified
- Assert card moves to Qualified column
- Assert deal probability changes to 30%
- Assert column totals update immediately
- Refresh page
- Assert deal still in Qualified column

Test: Reorder cards within column
- Navigate to Pipeline
- Drag bottom card to top of same column
- Note new order
- Refresh page
- Assert order persisted

Test: Add deal from column
- Navigate to Pipeline
- Click Add Deal in Proposal column
- Assert form opens with stage=Proposal
- Fill required fields
- Save
- Assert card appears in Proposal column
```

**6. Activities and Timeline**
```
Test: Log activity on contact
- Navigate to contact detail
- Click Add Activity
- Fill activity form (type, description)
- Save
- Assert activity appears in timeline
- Assert newest first

Test: Create follow-up
- Navigate to deal detail
- Add activity with follow-up date (tomorrow)
- Navigate to Dashboard
- Assert follow-up appears in upcoming section
- Navigate back to deal
- Mark follow-up done
- Navigate to Dashboard
- Assert follow-up removed from list
```

**7. Dashboard Updates**
```
Test: Dashboard reflects deal won
- Note dashboard revenue figures
- Navigate to Deals
- Edit a deal, change stage to Won
- Navigate to Dashboard
- Assert revenue chart updated
- Assert open pipeline value decreased
- Assert recent activity shows stage change
```

**8. Visual Indicators**
```
Test: Late deals highlighted
- Navigate to Deals
- Assert deals with past expected close date show in red
- Navigate to Pipeline
- Assert late deal cards have indicator

Test: Overdue follow-ups in red
- Navigate to Dashboard
- Assert overdue follow-ups display in red/Raspberry
- Assert upcoming follow-ups display normally
```

**9. Data Reset**
```
Test: Seed command resets data
- Create new organization
- Run npm run seed
- Refresh page
- Assert new organization gone
- Assert sample data present
```

**10. Brand Consistency**
```
Test: Visual design follows brand
- Check primary color is Sea Green #06D6A0
- Check page background is #F0F4F5
- Check panels are white with rounded corners
- Check fonts: Instrument Sans for body
- Check currency formatted with $ symbol
```

### Test Commands

**Run all tests**
```bash
npm test
```

**Run frontend tests only**
```bash
npm run test:frontend
```

**Run backend tests only**
```bash
npm run test:backend
```

**Run e2e tests only**
```bash
npm run test:e2e
```

**Run tests in watch mode (development)**
```bash
npm run test:watch
```

### Test Data Strategy

**Unit Tests**
- Use mock data inline in tests
- Keep data minimal (only what's needed for the test)
- Use factories for creating test objects

**E2E Tests**
- Each test starts with fresh seeded database
- Seed data is realistic and comprehensive
- Tests are independent (can run in any order)
- Tests clean up after themselves

### Success Criteria

Tests pass when:
1. All unit tests pass (frontend and backend)
2. All e2e tests pass in headless Chrome
3. No console errors during e2e test runs
4. Code coverage >80% for critical business logic
5. `npm test` completes successfully from clean state

## Out of Scope

Not in MVP:
- Sign-in or user accounts
- Multiple users or multi-user access
- Dark mode
- Mobile or tablet layouts
- AI features
- Email, calendar, phone integrations
- Multiple currencies
- Reports beyond dashboard
- Tags or custom fields
- Customizable pipeline stages
- Import or export
- Audit trail of who made changes
