# Prism CLI Mock Server Guide

## What is Prism?

**Prism** is an open-source HTTP mock server that turns your OpenAPI specification into a **working API server** - instantly, without writing any backend code.

**Project**: https://github.com/stoplightio/prism
**Maintained by**: Stoplight.io
**Purpose**: API mocking, validation, and testing

## How Prism Works

```
┌──────────────────┐
│  OpenAPI Spec    │  Your specification file
│ (compute.json)   │  defines the API contract
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Prism CLI      │  Reads the spec and
│                  │  starts HTTP server
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Mock Server     │  Responds to requests
│ localhost:4010   │  with generated data
└──────────────────┘
```

### What Prism Does

1. **Parses your OpenAPI spec** - Reads all paths, methods, schemas
2. **Starts an HTTP server** - Creates a real server on localhost
3. **Generates mock responses** - Uses examples or generates data from schemas
4. **Validates requests** - Ensures requests match your spec
5. **Returns realistic data** - Based on your schema definitions

### What Prism Does NOT Do

❌ **It's ONLY for mocking** - No real business logic
❌ **No database** - Data is generated on-the-fly
❌ **No persistence** - Data doesn't save between requests
❌ **No custom code** - Can't add your own logic/functions

**Prism = "Fake API for Testing"**

---

## Installation

### Option 1: NPM (Recommended)
```bash
npm install -g @stoplight/prism-cli
```

### Option 2: NPX (No installation needed)
```bash
npx @stoplight/prism-cli mock your-spec.json
```

### Verify Installation
```bash
prism --version
# Output: 5.x.x (or latest)
```

---

## Basic Usage

### Starting a Mock Server

```bash
# Start mock server on default port (4010)
prism mock example_openapis/compute-provisioning.json

# Specify custom port
prism mock -p 8080 example_openapis/compute-provisioning.json

# With dynamic response generation
prism mock --dynamic example_openapis/compute-provisioning.json
```

### Expected Output
```
[2:28:45 PM] › [CLI] …  awaiting  Starting Prism…
[2:28:46 PM] › [CLI] ℹ  info      GET        http://127.0.0.1:4010/v1/projects/{project}/compute-instances
[2:28:46 PM] › [CLI] ℹ  info      POST       http://127.0.0.1:4010/v1/projects/{project}/compute-instances
[2:28:46 PM] › [CLI] ℹ  info      GET        http://127.0.0.1:4010/v1/projects/{project}/compute-instances/{compute-instance}
[2:28:46 PM] › [CLI] ▶  start     Prism is listening on http://127.0.0.1:4010
```

---

## Testing Our Compute Provisioning API

### Example 1: List Compute Instances

**Start Mock Server:**
```bash
prism mock -p 4010 example_openapis/compute-provisioning.json
```

**Make Request (curl):**
```bash
curl http://127.0.0.1:4010/v1/projects/my-project/compute-instances
```

**Mock Response (Generated from our schema):**
```json
{
  "results": [
    {
      "path": "projects/my-project/compute-instances/instance-12345",
      "display_name": "web-server-01",
      "machine_type": "e2-medium",
      "zone": "us-central1-a",
      "status": "RUNNING",
      "disks": [
        {
          "disk_type": "pd-ssd",
          "size_gb": 100,
          "boot": false,
          "image": "projects/ubuntu-os-cloud/global/images/ubuntu-2204-lts"
        }
      ],
      "create_time": "2025-01-15T10:30:00Z",
      "update_time": "2025-01-15T14:20:00Z"
    }
  ],
  "next_page_token": ""
}
```

**Using aepcli with Prism:**
```bash
./aepcli --path-prefix=/v1 \
  --server-url=http://127.0.0.1:4010 \
  example_openapis/compute-provisioning.json \
  compute-instance list
```

---

### Example 2: Create Compute Instance

**Request:**
```bash
curl -X POST http://127.0.0.1:4010/v1/projects/my-project/compute-instances \
  -H "Content-Type: application/json" \
  -d '{
    "path": "projects/my-project/compute-instances/web-01",
    "display_name": "Web Server 01",
    "machine_type": "e2-medium",
    "zone": "us-central1-a"
  }'
```

**Mock Response:**
```json
{
  "path": "projects/my-project/compute-instances/web-01",
  "display_name": "Web Server 01",
  "machine_type": "e2-medium",
  "zone": "us-central1-a",
  "status": "PROVISIONING",
  "create_time": "2025-10-26T14:30:00Z",
  "update_time": "2025-10-26T14:30:00Z"
}
```

---

### Example 3: Get Specific Instance

**Request:**
```bash
curl http://127.0.0.1:4010/v1/projects/my-project/compute-instances/web-01
```

**Mock Response:**
```json
{
  "path": "projects/my-project/compute-instances/instance-12345",
  "display_name": "web-server-01",
  "description": "Production web server",
  "machine_type": "e2-medium",
  "zone": "us-central1-a",
  "status": "RUNNING",
  "disks": [
    {
      "disk_type": "pd-ssd",
      "size_gb": 100,
      "boot": false,
      "image": "projects/ubuntu-os-cloud/global/images/ubuntu-2204-lts"
    }
  ],
  "network_interfaces": [
    {
      "network": "default",
      "subnetwork": "default",
      "internal_ip": "10.128.0.2",
      "external_ip": "35.192.10.50",
      "assign_external_ip": true
    }
  ],
  "metadata": {
    "startup-script": "#!/bin/bash\necho 'Hello World'",
    "ssh-keys": "user:ssh-rsa AAAAB3..."
  },
  "labels": {
    "environment": "production",
    "team": "backend"
  },
  "tags": [
    "http-server",
    "https-server"
  ],
  "create_time": "2025-01-15T10:30:00Z",
  "update_time": "2025-01-15T14:20:00Z"
}
```

---

## Testing Database Provisioning API

### Example: Create PostgreSQL Database

**Start Mock Server:**
```bash
prism mock -p 4020 example_openapis/database-provisioning.json
```

**Create Database Request:**
```bash
curl -X POST http://127.0.0.1:4020/v1/projects/my-project/database-instances \
  -H "Content-Type: application/json" \
  -d '{
    "path": "projects/my-project/database-instances/postgres-prod",
    "display_name": "Production PostgreSQL",
    "database_type": "POSTGRES",
    "version": "15.2",
    "tier": "db-n1-standard-2",
    "region": "us-central1",
    "storage_size_gb": 100
  }'
```

**Mock Response:**
```json
{
  "path": "projects/my-project/database-instances/db-postgres-prod-01",
  "display_name": "Production PostgreSQL Database",
  "description": "Main production database for user data",
  "database_type": "POSTGRES",
  "version": "15.2",
  "tier": "db-n1-standard-2",
  "region": "us-central1",
  "status": "READY",
  "storage_size_gb": 100,
  "storage_type": "SSD",
  "auto_resize_enabled": true,
  "auto_resize_limit_gb": 500,
  "backup_enabled": true,
  "backup_config": {
    "backup_window_start": "03:00",
    "retention_days": 30,
    "point_in_time_recovery_enabled": false
  },
  "high_availability": false,
  "connection_string": "postgres-prod.database.example.com:5432",
  "private_ip": "10.1.2.3",
  "enable_public_ip": false,
  "create_time": "2025-01-15T10:30:00Z",
  "update_time": "2025-01-15T14:20:00Z"
}
```

---

## Advanced Prism Features

### 1. Dynamic Response Generation

```bash
# Generate random data for each request
prism mock --dynamic example_openapis/compute-provisioning.json
```

With `--dynamic`:
- Each request returns different data
- Values generated based on schema types
- Example values used as templates

### 2. Request Validation

Prism automatically validates:
- ✅ Request body matches schema
- ✅ Required fields are present
- ✅ Data types are correct
- ✅ Enums have valid values

**Example - Invalid Request:**
```bash
curl -X POST http://127.0.0.1:4010/v1/projects/test/compute-instances \
  -H "Content-Type: application/json" \
  -d '{
    "display_name": "Web Server",
    "machine_type": "INVALID_TYPE",
    "zone": "us-central1-a"
  }'
```

**Prism Response (Error):**
```json
{
  "type": "https://stoplight.io/prism/errors#UNPROCESSABLE_ENTITY",
  "title": "Invalid request body payload",
  "status": 422,
  "detail": "Request body does not match the expected schema",
  "validation": [
    {
      "location": ["body", "machine_type"],
      "severity": "Error",
      "message": "should be equal to one of the allowed values"
    }
  ]
}
```

### 3. Custom Examples

Prism uses the `example` fields in your schema:

```json
{
  "properties": {
    "status": {
      "type": "string",
      "enum": ["RUNNING", "STOPPED"],
      "example": "RUNNING"  ← Prism uses this
    }
  }
}
```

### 4. Response Code Selection

```bash
# Prefer specific response codes
prism mock --errors example_openapis/compute-provisioning.json
```

Options:
- Default: Always returns 200/201 success
- `--errors`: Can return 4xx/5xx errors randomly

---

## Can You Add Real Code/Backend Logic?

### ❌ NO - Prism is ONLY for Mocking

Prism cannot:
- Execute custom business logic
- Connect to databases
- Run authentication
- Perform calculations
- Save data persistently

### ✅ YES - You Can Build a Real Implementation

Your OpenAPI spec is the **contract**. You can build a real backend that implements it:

#### Option 1: Manual Implementation

**Python (FastAPI):**
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class ComputeInstance(BaseModel):
    path: str
    display_name: str
    machine_type: str
    zone: str
    status: str

@app.get("/v1/projects/{project}/compute-instances")
def list_instances(project: str):
    # Your real business logic here
    instances = database.query_instances(project)
    return {"results": instances}

@app.post("/v1/projects/{project}/compute-instances")
def create_instance(project: str, instance: ComputeInstance):
    # Your real business logic here
    db_instance = database.create(instance)
    return db_instance
```

**Node.js (Express):**
```javascript
const express = require('express');
const app = express();

app.get('/v1/projects/:project/compute-instances', (req, res) => {
  // Your real business logic here
  const instances = database.queryInstances(req.params.project);
  res.json({ results: instances });
});

app.post('/v1/projects/:project/compute-instances', (req, res) => {
  // Your real business logic here
  const instance = database.create(req.body);
  res.json(instance);
});
```

**Go (Gin):**
```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()

    r.GET("/v1/projects/:project/compute-instances", listInstances)
    r.POST("/v1/projects/:project/compute-instances", createInstance)

    r.Run(":8080")
}

func listInstances(c *gin.Context) {
    // Your real business logic here
    instances := database.QueryInstances(c.Param("project"))
    c.JSON(200, gin.H{"results": instances})
}
```

#### Option 2: Code Generation

Some tools can **generate server stubs** from OpenAPI:

1. **OpenAPI Generator**:
   ```bash
   openapi-generator generate \
     -i compute-provisioning.json \
     -g go-server \
     -o ./server
   ```

2. **Swagger Codegen**:
   ```bash
   swagger-codegen generate \
     -i compute-provisioning.json \
     -l python-flask \
     -o ./server
   ```

These generate **skeleton code** - you still need to add business logic.

---

## Prism vs Real Backend

| Feature | Prism Mock | Real Backend |
|---------|------------|--------------|
| **Setup Time** | Instant | Hours/Days |
| **Business Logic** | ❌ No | ✅ Yes |
| **Database** | ❌ No | ✅ Yes |
| **Data Persistence** | ❌ No | ✅ Yes |
| **Custom Code** | ❌ No | ✅ Yes |
| **Use Case** | Testing/Development | Production |
| **Cost** | Free | Server costs |

---

## Complete Testing Workflow

### Step 1: Design API (OpenAPI Spec)
```yaml
# Define your API in OpenAPI format
paths:
  /compute-instances:
    get: ...
    post: ...
```

### Step 2: Mock with Prism (For Testing)
```bash
# Test your API design immediately
prism mock compute-provisioning.json
```

### Step 3: Use aepcli (For CLI Testing)
```bash
# Test CLI commands against mock
./aepcli --server-url=http://localhost:4010 \
  compute-provisioning.json compute-instance list
```

### Step 4: Build Real Backend (For Production)
```python
# Implement actual business logic
@app.get("/compute-instances")
def list_instances():
    return database.query(...)
```

---

## Full Example: Complete Testing Session

### Terminal 1: Start Prism
```bash
cd /mnt/c/Users/Nixon/Desktop/4.5/aepcli

prism mock -p 4010 example_openapis/compute-provisioning.json
```

### Terminal 2: Test with curl
```bash
# List instances
curl http://127.0.0.1:4010/v1/projects/test-project/compute-instances

# Create instance
curl -X POST http://127.0.0.1:4010/v1/projects/test-project/compute-instances \
  -H "Content-Type: application/json" \
  -d '{
    "path": "projects/test-project/compute-instances/web-01",
    "display_name": "Web Server",
    "machine_type": "e2-medium",
    "zone": "us-central1-a"
  }'

# Get specific instance
curl http://127.0.0.1:4010/v1/projects/test-project/compute-instances/web-01

# Update instance
curl -X PATCH http://127.0.0.1:4010/v1/projects/test-project/compute-instances/web-01 \
  -H "Content-Type: application/merge-patch+json" \
  -d '{"display_name": "Updated Web Server"}'

# Delete instance
curl -X DELETE http://127.0.0.1:4010/v1/projects/test-project/compute-instances/web-01
```

### Terminal 3: Test with aepcli
```bash
cd /mnt/c/Users/Nixon/Desktop/4.5/aepcli

# List instances
./aepcli --path-prefix=/v1 \
  --server-url=http://127.0.0.1:4010 \
  example_openapis/compute-provisioning.json \
  compute-instance list

# Get instance
./aepcli --path-prefix=/v1 \
  --server-url=http://127.0.0.1:4010 \
  example_openapis/compute-provisioning.json \
  compute-instance get web-01

# Create instance
./aepcli --path-prefix=/v1 \
  --server-url=http://127.0.0.1:4010 \
  example_openapis/compute-provisioning.json \
  compute-instance create \
  --display_name="Test Server" \
  --machine_type=e2-medium \
  --zone=us-central1-a
```

---

## Prism Configuration File

Create `.prism.json` for advanced settings:

```json
{
  "mock": {
    "dynamic": true,
    "port": 4010,
    "host": "0.0.0.0"
  },
  "validate": {
    "request": true,
    "response": true
  }
}
```

Then run:
```bash
prism mock example_openapis/compute-provisioning.json
```

---

## Summary

### What Prism IS:
✅ Instant mock API server from OpenAPI specs
✅ Request/response validation
✅ Great for frontend development without backend
✅ Perfect for testing API designs
✅ Free and open-source

### What Prism is NOT:
❌ A real backend implementation
❌ A database
❌ A way to add custom code/logic
❌ Production-ready infrastructure

### When to Use Prism:
- ✅ Testing your OpenAPI spec design
- ✅ Frontend development before backend is ready
- ✅ API contract testing
- ✅ Demonstrating API behavior
- ✅ Integration testing with aepcli

### When to Build Real Backend:
- ✅ Production deployment
- ✅ Need database persistence
- ✅ Complex business logic
- ✅ Authentication/authorization
- ✅ Real-world use cases

---

## Resources

- **Prism GitHub**: https://github.com/stoplightio/prism
- **Documentation**: https://stoplight.io/open-source/prism
- **OpenAPI Spec**: https://swagger.io/specification/
- **aepcli**: https://github.com/aep-dev/aepcli

---

**Next Steps**:
1. Install Prism: `npm install -g @stoplight/prism-cli`
2. Start mock server: `prism mock example_openapis/compute-provisioning.json`
3. Test with aepcli or curl
4. Iterate on your API design
5. Build real backend when ready!
