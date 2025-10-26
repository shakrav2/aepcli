# Example OpenAPI Specifications

This directory contains AEP-compliant OpenAPI specifications that demonstrate how to use `aepcli` with various APIs.

## Available Examples

### 1. Compute Provisioning API (`compute-provisioning.json`)

A complete example for provisioning and managing compute instances (virtual machines).

**Resources:**
- `compute-instance` - Virtual machine instances with full CRUD operations

**Features demonstrated:**
- Nested resources under projects (`projects/{project}/compute-instances/{compute-instance}`)
- Machine types, zones, and availability
- Disk configurations (boot disks, persistent disks)
- Network interfaces with internal/external IPs
- Metadata and labels for resource organization
- Status lifecycle management

**Standard Methods:**
- `list` - List all compute instances in a project
- `create` - Create a new compute instance
- `get` - Get details of a specific instance
- `update` - Update instance configuration (using PATCH)
- `delete` - Delete an instance

**Custom Methods (AEP-136):**
- `start` - Start a stopped instance
- `stop` - Stop a running instance (graceful or forced)
- `restart` - Restart an instance

### 2. Database Provisioning API (`database-provisioning.json`)

A complete example for provisioning and managing database instances.

**Resources:**
- `database-instance` - Managed database instances with full CRUD operations

**Features demonstrated:**
- Multiple database engines (PostgreSQL, MySQL, MongoDB, Redis, etc.)
- Storage configuration with auto-resize
- Automated backup configuration
- High availability setup
- Network security with authorized networks
- Maintenance windows
- Database-specific configuration flags

**Standard Methods:**
- `list` - List all database instances in a project
- `create` - Create a new database instance
- `get` - Get details of a specific instance
- `update` - Update instance configuration (using PATCH)
- `delete` - Delete an instance

**Custom Methods (AEP-136):**
- `backup` - Create a manual backup of the database
- `restore` - Restore database from a backup
- `failover` - Trigger high-availability failover

### 3. Roblox Cloud API (`roblox.json`)

Official Roblox Cloud API demonstrating real-world AEP compliance.

## Using These Examples with aepcli

### Direct Usage (Without Configuration)

You can use any OpenAPI spec directly without configuration:

```bash
# List available resources
aepcli example_openapis/compute-provisioning.json --help

# See available methods for a resource
aepcli example_openapis/compute-provisioning.json compute-instance --help
```

### With Configuration (Recommended)

Add a configuration for cleaner commands:

```bash
# Add compute provisioning API
aepcli core config add compute \
  --openapi-path=./example_openapis/compute-provisioning.json \
  --server-url=https://compute.example.com

# Add database provisioning API
aepcli core config add database \
  --openapi-path=./example_openapis/database-provisioning.json \
  --server-url=https://database.example.com

# List configurations
aepcli core config list
```

### Example Commands

#### Compute Instances

```bash
# List compute instances
aepcli compute compute-instance --project=my-project list

# Create a compute instance
aepcli compute compute-instance --project=my-project create \
  --id=web-server-01 \
  --display_name="Web Server 01" \
  --machine_type=e2-medium \
  --zone=us-central1-a

# Get instance details
aepcli compute compute-instance --project=my-project get web-server-01

# Update an instance
aepcli compute compute-instance --project=my-project update web-server-01 \
  --display_name="Updated Web Server"

# Delete an instance
aepcli compute compute-instance --project=my-project delete web-server-01

# Custom Methods
# Start a stopped instance
aepcli compute compute-instance --project=my-project start web-server-01

# Stop a running instance (graceful)
aepcli compute compute-instance --project=my-project stop web-server-01

# Stop with force (immediate shutdown)
aepcli compute compute-instance --project=my-project stop web-server-01 --force=true

# Restart an instance
aepcli compute compute-instance --project=my-project restart web-server-01
```

#### Database Instances

```bash
# List database instances
aepcli database database-instance --project=my-project list

# Create a PostgreSQL database
aepcli database database-instance --project=my-project create \
  --id=postgres-prod \
  --display_name="Production PostgreSQL" \
  --database_type=POSTGRES \
  --version=15.2 \
  --tier=db-n1-standard-2 \
  --region=us-central1 \
  --storage_size_gb=100

# Get database details
aepcli database database-instance --project=my-project get postgres-prod

# Update database configuration
aepcli database database-instance --project=my-project update postgres-prod \
  --storage_size_gb=200 \
  --backup_enabled=true

# Delete a database
aepcli database database-instance --project=my-project delete postgres-prod --force=true

# Custom Methods
# Create a manual backup
aepcli database database-instance --project=my-project backup postgres-prod \
  --backup_id=manual-backup-001 \
  --description="Pre-maintenance backup"

# Restore from a backup
aepcli database database-instance --project=my-project restore postgres-prod \
  --backup_id=manual-backup-001

# Restore to a specific point in time
aepcli database database-instance --project=my-project restore postgres-prod \
  --backup_id=auto-backup-20250115 \
  --point_in_time="2025-01-15T10:00:00Z"

# Trigger HA failover
aepcli database database-instance --project=my-project failover postgres-prod

# Force failover (may cause data loss)
aepcli database database-instance --project=my-project failover postgres-prod --force=true
```

### Dry Run Mode

Test commands without making actual API calls:

```bash
# See the HTTP request that would be made
aepcli --dry-run --log-http compute compute-instance --project=my-project get web-server-01
```

Output:
```
Request: GET https://compute.example.com/v1/projects/my-project/compute-instances/web-server-01
```

### Debug Mode

Enable debug logging to see how aepcli parses the OpenAPI spec:

```bash
aepcli --log-level=debug compute compute-instance --help
```

## Do You Need Running API Endpoints?

**No!** You can test these specs without having actual API endpoints using:

1. **Dry run mode** (`--dry-run`) - Shows what request would be made
2. **Log HTTP mode** (`--log-http`) - Displays the HTTP request details
3. **Mock servers** - Use tools like [Prism](https://stoplight.io/open-source/prism) to create mock APIs

### Creating a Mock Server

```bash
# Install Prism
npm install -g @stoplight/prism-cli

# Start a mock server for compute provisioning
prism mock example_openapis/compute-provisioning.json

# In another terminal, configure aepcli to use the mock server
aepcli core config add compute-mock \
  --openapi-path=./example_openapis/compute-provisioning.json \
  --server-url=http://127.0.0.1:4010

# Now you can make real calls that return mock data
aepcli compute-mock compute-instance --project=test list
```

## AEP Compliance

All examples in this directory are validated against the [AEP OpenAPI Linter](https://github.com/aep-dev/aep-openapi-linter) to ensure compliance with:

- **AEP-4**: Resource-oriented design with proper path patterns
- **AEP-131**: Get method specifications
- **AEP-132**: List method specifications with pagination
- **AEP-133**: Create method specifications
- **AEP-134**: Update method specifications with PATCH
- **AEP-135**: Delete method specifications
- **AEP-136**: Custom method specifications (Start, Stop, Restart, Backup, Restore, Failover)

### Validation

To validate these specs yourself:

```bash
npx @stoplight/spectral-cli lint \
  -r https://raw.githubusercontent.com/aep-dev/aep-openapi-linter/main/spectral.yaml \
  example_openapis/compute-provisioning.json
```

## Key AEP Concepts Demonstrated

### Resource Patterns

Resources follow hierarchical patterns:
```
projects/{project}/compute-instances/{compute-instance}
projects/{project}/database-instances/{database-instance}
```

### Required Fields

All AEP resources must include:
- `path` - Full resource path (e.g., `projects/my-project/compute-instances/instance-123`)
- `x-aep-resource` extension in schema with:
  - `singular` - Singular resource name
  - `plural` - Plural resource name
  - `patterns` - Array of resource path patterns

### Standard Methods

| Method | HTTP | Path | Purpose |
|--------|------|------|---------|
| List | GET | `/resources` | List all resources |
| Get | GET | `/resources/{id}` | Get single resource |
| Create | POST | `/resources` | Create new resource |
| Update | PATCH | `/resources/{id}` | Update existing resource |
| Delete | DELETE | `/resources/{id}` | Delete resource |

### Custom Methods (AEP-136)

Custom methods extend the standard CRUD operations with domain-specific actions. They use a colon (`:`) separator in the URI path.

**Compute API Custom Methods:**

| Method | HTTP | Path | Purpose |
|--------|------|------|---------|
| Start | POST | `/resources/{id}:start` | Start a stopped instance |
| Stop | POST | `/resources/{id}:stop` | Stop a running instance |
| Restart | POST | `/resources/{id}:restart` | Restart an instance |

**Database API Custom Methods:**

| Method | HTTP | Path | Purpose |
|--------|------|------|---------|
| Backup | POST | `/resources/{id}:backup` | Create manual backup |
| Restore | POST | `/resources/{id}:restore` | Restore from backup |
| Failover | POST | `/resources/{id}:failover` | Trigger HA failover |

### Pagination

List operations support:
- `page_token` - Token for next page
- `max_page_size` - Maximum results per page
- `filter` - Filter expression

Response includes:
- `results` - Array of resources
- `next_page_token` - Token for next page (if more results exist)

## Contributing

To add a new example:

1. Create an AEP-compliant OpenAPI spec
2. Validate with the AEP linter (see above)
3. Add documentation to this README
4. Test with aepcli

## Resources

- [AEP Standards](https://aep.dev)
- [aepcli Documentation](../docs/userguide.md)
- [AEP OpenAPI Linter](https://github.com/aep-dev/aep-openapi-linter)
- [OpenAPI 3.0 Specification](https://swagger.io/specification/)
