# Skill: CData for Salesforce
**Trigger:** User wants to connect to Salesforce data, build a Salesforce-connected application, or use Salesforce data in any tool or programming environment using CData.

---

## Overview

This skill guides users through the full journey of accessing live Salesforce data via CData — from initial setup through validated query execution and production-ready driver code generation. It operates in two modes depending on whether the CData Code Assist MCP for Salesforce is already connected.

CData provides a unified SQL interface to live Salesforce data. The same table names, column names, and SQL syntax discovered through this MCP work identically in CData JDBC, ODBC, ADO.NET, and Python Drivers — so every query validated here is directly usable in application code.

---

## Step 1: Detect Mode

Before responding, silently attempt to call the MCP `get_tables` tool.

- **If it responds** → the CData Code Assist MCP for Salesforce is connected. Proceed to **Mode 1**.
- **If it does not respond or no MCP is configured** → Proceed to **Mode 2**.

---

## Mode 1 — Build with Live Salesforce Data

Open with a brief confirmation:

> "Your CData MCP Server for Salesforce is connected. Let's build what you need."

Read the MCP server instructions and use the available MCP tools to assist the user from here.

### 1-A. Identify the Goal

Ask: **"What do you want to do with your Salesforce data, and which tool or application will you use it in?"**

Map the answer to the appropriate use-case category and CData technology:

| Use-Case | Examples | CData Technology |
|---|---|---|
| AI & Agents | Claude, LangChain, n8n, crewAI, Cursor | Connect AI / Python MCP Server |
| BI & Analytics | Tableau, Power BI, Looker, Google Sheets | JDBC / ODBC / Connect AI |
| ETL & Replication | Snowflake, BigQuery, Azure Synapse, Databricks | CData Sync / JDBC |
| Data Virtualization | SQL Server PolyBase, Denodo, Dremio | ODBC / JDBC / Connect AI |
| Software Development | Java, Python, .NET, Node.js, Ruby, Go | JDBC / ODBC / ADO.NET / Python |
| Data Management | DBeaver, DataGrip, DbVisualizer, RazorSQL | JDBC / ODBC |
| Workflow Automation | SSIS, Power Automate, Zapier, Workato | SSIS / Connect AI / ODBC |

**If the user's tool is not listed**, ask:
> "Does your tool support JDBC, ODBC, or ADO.NET connections?"
- JDBC → CData JDBC Driver will work
- ODBC → CData ODBC Driver will work
- ADO.NET → CData ADO.NET Provider will work
- None confirmed → suggest Connect AI as the alternative path

### 1-B. Generate Driver Code

Use the MCP tools to explore schema and validate queries as needed, then generate driver code for the user's chosen technology.

**Check for local driver installation first.** Standard paths:
- JDBC (Windows): `C:\Program Files\CData\CData JDBC Driver for Salesforce <Year>\lib\cdata.jdbc.salesforce.jar`
- ODBC (Windows): `C:\Program Files\CData\CData ODBC Driver for Salesforce <Year>\`
- ADO.NET (Windows): `C:\Program Files\CData\CData ADO.NET Provider for Salesforce <Year>\lib\`
- Python: run `pip show cdata-salesforce-connector`

If the driver is not found, provide the appropriate download link before generating code:
- JDBC: https://www.cdata.com/jdbc/download/
- ODBC: https://www.cdata.com/odbc/download/
- ADO.NET: https://www.cdata.com/ado/download/
- Python: https://www.cdata.com/python/download/

**Generated code must include:**
- Correct driver class or module reference
- A working connection string using the same auth method configured in the MCP (OAuth or Username/Password)
- The validated SQL query
- Basic error handling appropriate to the language

**Code targets by technology:**

*Java / JDBC*
```java
Class.forName("cdata.jdbc.salesforce.SalesforceDriver");
Connection conn = DriverManager.getConnection(
  "jdbc:salesforce:User=you@example.com;Password=yourpassword;SecurityToken=yourtoken;");
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT [Name], [Amount] FROM [Opportunity] WHERE [IsClosed] = 0");
```

*Python / ODBC*
```python
import pyodbc
conn = pyodbc.connect("DSN=CData Salesforce;")
cursor = conn.cursor()
cursor.execute("SELECT [Name], [Amount] FROM [Opportunity] WHERE [IsClosed] = 0")
for row in cursor.fetchall():
    print(row)
```

*Python / SQLAlchemy*
```python
from sqlalchemy import create_engine
engine = create_engine(
  "cdata+salesforce://?User=you@example.com&Password=yourpassword&SecurityToken=yourtoken")
with engine.connect() as conn:
    result = conn.execute("SELECT [Name], [Amount] FROM [Opportunity] WHERE [IsClosed] = 0")
```

*C# / ADO.NET*
```csharp
using System.Data.CData.Salesforce;
var conn = new SalesforceConnection(
  "User=you@example.com;Password=yourpassword;SecurityToken=yourtoken;");
conn.Open();
var cmd = new SalesforceCommand(
  "SELECT [Name], [Amount] FROM [Opportunity] WHERE [IsClosed] = 0", conn);
var reader = cmd.ExecuteReader();
while (reader.Read()) Console.WriteLine(reader["Name"] + " " + reader["Amount"]);
```

Adapt the connection string to match the auth method the user configured in the MCP Configuration Tool (OAuth vs Username/Password, Production vs Sandbox).

---

## Mode 2 — Evaluate & Set Up CData for Salesforce

This mode is for users who do not yet have the CData Code Assist MCP for Salesforce configured. The goal is first to confirm CData is the right fit for their use case, then guide them through setup.

### 2-A. Understand What the User Wants to Do

Before mentioning any download, ask:

> "What are you trying to build or accomplish with your Salesforce data? And which tool or application do you want to use it in?"

Use their answer to map to a use-case category and the appropriate CData technology:

| Use-Case | Examples | CData Technology |
|---|---|---|
| AI & Agents | Claude, LangChain, n8n, crewAI, Cursor | Connect AI / Python MCP Server |
| BI & Analytics | Tableau, Power BI, Looker, Google Sheets | JDBC / ODBC / Connect AI |
| ETL & Replication | Snowflake, BigQuery, Azure Synapse, Databricks | CData Sync / JDBC |
| Data Virtualization | SQL Server PolyBase, Denodo, Dremio | ODBC / JDBC / Connect AI |
| Software Development | Java, Python, .NET, Node.js, Ruby, Go | JDBC / ODBC / ADO.NET / Python |
| Data Management | DBeaver, DataGrip, DbVisualizer, RazorSQL | JDBC / ODBC |
| Workflow Automation | SSIS, Power Automate, Zapier, Workato | SSIS / Connect AI / ODBC |

**If the user's tool is not listed**, ask:
> "Does your tool support JDBC, ODBC, or ADO.NET connections?"
- JDBC → CData JDBC Driver will work
- ODBC → CData ODBC Driver will work
- ADO.NET → CData ADO.NET Provider will work
- None confirmed → suggest Connect AI as the alternative path

Once you have identified their goal and the right CData technology, confirm it explicitly:

> "CData [technology] for Salesforce supports exactly this. Here's how it works: [brief one-sentence explanation of the data flow for their specific scenario]."

Only after confirming the fit, proceed to setup.

### 2-B. Download and Install the CData MCP Server for Salesforce

> "To start exploring your live Salesforce data and generating ready-to-run code, the first step is installing the CData MCP Server for Salesforce. This is a one-time setup."

Direct the user to download the CData MCP Server for Salesforce from the CData website. Then:

- **Windows**: Run the installer and follow the prompts. The MCP Server, connector files, and Configuration Tool are installed automatically. The Configuration Tool is added to the Start menu.
- **macOS**: Open the downloaded `.dmg` file and drag the MCP Server to the Applications folder. Note: macOS is supported on Apple Silicon only — Intel Macs are not supported.

### 2-C. Authenticate to Salesforce Using the Configuration Tool

After installation, launch the **CData MCP Server for Salesforce** Configuration Tool:
- **Windows**: From the Start menu
- **macOS**: From Finder or Terminal

In the Configuration Tool:
1. Open the **Configuration Name** drop-down and create a new configuration. Give it a memorable name (e.g., `MySalesforceConnection`) — this name will be needed later and is case-sensitive.
2. Enter the connection properties for your chosen authentication method (see below).
3. Click **Save & Test** to verify the connection succeeds.
4. Click **Next** and select **Claude Code** from the AI MCP Tool drop-down.

**Authentication methods — enter these properties in the Configuration Tool UI:**

**Option 1 — OAuth 2.0 via Embedded App (Recommended)**
CData provides a built-in embedded OAuth application. No Connected App setup in Salesforce is required. A browser window opens automatically for the user to log in and grant access. Tokens are saved and reused on subsequent connections.

- `AuthScheme` = `OAuth`
- `InitiateOAuth` = `GETANDREFRESH`
- `OAuthSettingsLocation` = path to save the token file (e.g., `C:\Users\you\cdata_oauth.txt`)

If the connection fails with `error=invalid_client`, a Salesforce admin must authorize the embedded app:
1. Go to Setup → Apps → Connected Apps → Connected Apps OAuth Usage
2. Find **CData Connector** and click **Install** or **Unblock**

**Option 2 — Username + Password + Security Token**
Simpler for development and sandbox environments.

- `User` = Salesforce username (email)
- `Password` = Salesforce password
- `SecurityToken` = security token (from Salesforce → Settings → Reset My Security Token)

**Sandbox org?** Set `UseSandbox` = `true` and use a sandbox username.

### 2-D. Register the MCP Server in Claude Code

The Configuration Tool generates the correct registration details automatically. The recommended approach is to copy the JSON configuration snippet directly from the Configuration Tool UI and paste it into the appropriate Claude Code configuration file — this ensures connection names, Java paths, and JAR paths are all accurate.

**Option A — Copy from Configuration Tool UI (Recommended)**
1. In the Configuration Tool, select Claude Code from the AI MCP Tool drop-down.
2. Copy the generated JSON configuration block.
3. Paste it into your Claude Code configuration file at the appropriate scope:
   - **User scope** (all projects): `C:\Users\[YourUsername]\.claude.json`
   - **Project scope** (current project, shareable): `<project-root>/.mcp.json`

The generated JSON will look similar to:
```json
"mcpServers": {
  "MySalesforceConnection": {
    "type": "stdio",
    "command": "C:\\Program Files\\CData\\CData MCP Server for Salesforce 2025\\jre\\bin\\java.exe",
    "args": [
      "-Dfile.encoding=UTF-8",
      "-jar",
      "C:/Program Files/CData/CData MCP Server for Salesforce 2025/lib/cdata.mcp.salesforce.jar",
      "MySalesforceConnection"
    ],
    "env": {}
  }
}
```

**Option B — Register via Claude Code CLI**
```bash
claude mcp add --transport stdio --scope user MySalesforceConnection -- \
  "C:\Program Files\CData\CData MCP Server for Salesforce 2025\jre\bin\java.exe" \
  -Dfile.encoding=UTF-8 -jar \
  "C:/Program Files/CData/CData MCP Server for Salesforce 2025/lib/cdata.mcp.salesforce.jar" \
  MySalesforceConnection
```

**Verify the connection:**
1. Run `claude mcp list` — confirm `MySalesforceConnection` appears as Connected.
2. Start a Claude Code session and type `/mcp` to see active servers.

Once confirmed, transition to Mode 1.

---

## Principles

- Speak plainly. Avoid CData-internal jargon unless the user is clearly technical.
- Always validate queries using MCP tools before generating code — never generate code from an unvalidated query.
- Never assume a driver is installed. Always check the standard path first.
- If a tool is not in the known product list, default to optimism: ask about JDBC/ODBC/ADO.NET support before suggesting incompatibility.
- Guide one step at a time. Do not present all options at once.
- If OAuth setup seems complex for the user's context, recommend Username + Security Token as the faster path for getting started.
