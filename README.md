# APM Monitoring Mule Application

A Mule application that monitors Partner Manager API for error transactions and integrates with ServiceNow for incident management.

## Overview

This application implements an automated monitoring solution that:
- Polls the Partner Manager API every 5 minutes for error transactions
- Uses Object Store for watermarking to track processed records
- Sends error notifications to ServiceNow (configurable)
- Falls back to local file storage if ServiceNow integration fails
- Implements comprehensive logging and error handling

## Architecture

### Components
- **Scheduler Flow**: Triggers monitoring every 5 minutes
- **Watermark Management**: Uses Object Store to track last processed timestamp
- **API Integration**: Calls Partner Manager API with filtering
- **ServiceNow Integration**: Sends error records to ServiceNow (placeholder implementation)
- **Fallback Mechanism**: Writes errors to local files if ServiceNow fails
- **Error Handling**: Comprehensive error handling with logging

### Flow Structure
```
Scheduler → Get Watermark → Call API → Process Response → Send to ServiceNow → Update Watermark
                                                               ↓ (on error)
                                                        Write to Local File
```

## Configuration

### Environment Configuration (config.yaml)

Update the following properties in `src/main/resources/config.yaml`:

#### API Configuration
```yaml
api:
  partnerManager:
    baseUrl: "https://anypoint.mulesoft.com/exchange/portals/anypoint-platform/..."
    clientId: "${secure::api.client.id}"      # Set in secure properties
    clientSecret: "${secure::api.client.secret}"  # Set in secure properties
    searchString: "status:ERRORED"
    timeout: "30000"
```

#### ServiceNow Configuration
```yaml
servicenow:
  url: "${secure::servicenow.url}"          # Set in secure properties
  username: "${secure::servicenow.username}"  # Set in secure properties
  password: "${secure::servicenow.password}"  # Set in secure properties
  table: "incident"                         # ServiceNow table to use
```

#### Scheduler Configuration
```yaml
scheduler:
  frequency: "5"                            # How often to run
  timeUnit: "MINUTES"                       # Time unit for frequency
  initialDelay: "30"                        # Delay before first run
  initialDelayUnit: "SECONDS"               # Time unit for initial delay
```

#### Storage Configuration
```yaml
storage:
  errorFilePath: "/tmp/partner-manager-errors/"  # Local error file path
  fileNamePrefix: "pm-errors-"             # Prefix for error files
  watermarkKey: "lastProcessedTimestamp"   # Object Store key
  defaultWatermark: "2024-01-01T00:00:00.000Z"  # Default watermark
```

### Secure Properties

For production deployment, create a `secure-config.yaml` file with encrypted properties:

1. Create the secure configuration file:
```yaml
# src/main/resources/secure-config.yaml
api:
  client:
    id: "your-encrypted-client-id"
    secret: "your-encrypted-client-secret"

servicenow:
  url: "your-encrypted-servicenow-url"
  username: "your-encrypted-username"
  password: "your-encrypted-password"
```

2. Set the encryption key environment variable:
```bash
export encryption.key=your-encryption-key
```

3. Uncomment the secure properties configuration in `global.xml`

## ServiceNow Integration Setup

### Current Status
The ServiceNow integration is currently implemented as a placeholder. To enable actual ServiceNow integration:

### 1. Configure ServiceNow Connection
In `global.xml`, ensure the ServiceNow configuration is properly set:
```xml
<servicenow:config name="ServiceNow_Config" doc:name="ServiceNow Config" doc:id="servicenow-config">
    <servicenow:basic-connection 
        username="${servicenow.username}" 
        password="${servicenow.password}" 
        serviceNowUrl="${servicenow.url}"/>
</servicenow:config>
```

### 2. Enable ServiceNow Operation
In `apm-monitoring.xml`, uncomment and configure the ServiceNow operation:
```xml
<servicenow:invoke doc:name="Create ServiceNow Record" doc:id="create-servicenow-record" 
                  config-ref="ServiceNow_Config" 
                  operation="insert" 
                  table="${servicenow.table}"/>
```

### 3. Customize ServiceNow Fields
Update the transformation in `send-to-servicenow-subflow` according to your ServiceNow instance requirements:
```dataweave
%dw 2.0
output application/json
---
{
    // Customize these fields based on your ServiceNow instance schema
    short_description: "Partner Manager Error: " ++ (vars.currentError.id default "Unknown"),
    description: "Error details from Partner Manager API:\n" ++ write(vars.currentError, "application/json"),
    category: "Partner Manager",
    subcategory: "API Error",
    priority: "3",        // 1=Critical, 2=High, 3=Moderate, 4=Low, 5=Planning
    state: "1",          // 1=New, 2=In Progress, 6=Resolved, 7=Closed
    caller_id: "system",
    correlation_id: vars.correlationId,
    // Add additional fields as required by your ServiceNow instance
    assignment_group: "your-assignment-group",
    business_service: "partner-manager",
    impact: "3",         // 1=High, 2=Medium, 3=Low
    urgency: "3"         // 1=High, 2=Medium, 3=Low
}
```

### 4. ServiceNow Table Options
Common ServiceNow tables for error reporting:
- `incident` - For operational issues requiring immediate attention
- `problem` - For root cause analysis of recurring issues
- `change_request` - For planned changes to resolve issues
- `task` - For general work items

## Deployment

### Local Development
1. Install dependencies:
```bash
mvn clean install
```

2. Run locally:
```bash
mvn mule:run
```

### CloudHub Deployment
1. Build the application:
```bash
mvn clean package
```

2. Deploy using Anypoint CLI:
```bash
anypoint-cli runtime-mgr cloudhub-application deploy [app-name] target/apm-monitoring-1.0.0-SNAPSHOT-mule-application.jar
```

### Runtime Fabric Deployment
1. Build and deploy:
```bash
mvn clean package mule:deploy -DmuleDeploy
```

## Monitoring and Troubleshooting

### Logging
The application uses structured logging with correlation IDs for tracking. Log levels:
- **INFO**: High-level flow progress and key metrics
- **DEBUG**: Detailed processing information
- **ERROR**: Error conditions and exceptions

### Key Log Messages
- `"Starting Partner Manager monitoring"` - Scheduler execution start
- `"Found error records to process"` - API returned error records
- `"[PLACEHOLDER] Successfully would send to ServiceNow"` - ServiceNow placeholder execution
- `"Writing error to local file as fallback"` - ServiceNow integration failed
- `"Watermark updated successfully"` - Successful processing cycle

### File-based Error Tracking
When ServiceNow integration fails, errors are written to local files:
- **Location**: `${storage.errorFilePath}` (default: `/tmp/partner-manager-errors/`)
- **Format**: `pm-errors-YYYY-MM-DD-HH-mm-ss-{correlationId}.json`
- **Content**: Original error data plus processing metadata

### Watermark Management
- **Storage**: Object Store (persistent)
- **Key**: `lastProcessedTimestamp`
- **Format**: ISO 8601 timestamp string
- **Reset**: Delete the key from Object Store to restart from default watermark

### Common Issues

#### 1. API Authentication Failures
- Verify `client_id` and `client_secret` in configuration
- Check API endpoint accessibility
- Review API rate limits

#### 2. ServiceNow Connection Issues
- Verify ServiceNow URL, username, and password
- Check ServiceNow instance availability
- Validate table permissions

#### 3. Object Store Issues
- Ensure Object Store is properly configured
- Check disk space if using persistent storage
- Review Object Store connector version compatibility

#### 4. File System Issues
- Verify write permissions to error file directory
- Check disk space availability
- Ensure directory exists or can be created

## Testing

### Unit Testing
Run MUnit tests:
```bash
mvn clean test
```

### Integration Testing
1. Verify scheduler execution in logs
2. Test API connectivity manually
3. Validate watermark functionality
4. Confirm error file creation

### API Testing
Test the Partner Manager API endpoint manually:
```bash
curl -X GET \
  "https://anypoint.mulesoft.com/exchange/portals/anypoint-platform/f1e97bc6-315a-4490-82a7-23abe036327a.anypoint-platform/partner-manager-v2-tracking-api/?searchString=status:ERRORED" \
  -H "client_id: your-client-id" \
  -H "client_secret: your-client-secret"
```

## Customization

### Modifying Search Criteria
Update the search string in `config.yaml`:
```yaml
api:
  partnerManager:
    searchString: "status:ERRORED AND severity:HIGH"
```

### Changing Scheduler Frequency
Modify scheduler configuration:
```yaml
scheduler:
  frequency: "10"        # Every 10 minutes
  timeUnit: "MINUTES"
```

### Adding Custom Fields to ServiceNow
Update the transformation in the `send-to-servicenow-subflow`.

### Implementing Additional Integrations
Add new subflows and configurations for additional systems (email, Slack, etc.).

## Dependencies

### Required Connectors
- HTTP Connector (1.7.3)
- Object Store Connector (1.2.1)
- File Connector (1.5.0)
- ServiceNow Connector (6.13.0)
- Scheduler Module (1.0.1)
- Secure Configuration Property Module (1.2.5)

### Runtime Requirements
- Mule Runtime 4.10.0+
- Java 17
- Sufficient memory for Object Store operations

## Version History

### 1.0.0-SNAPSHOT
- Initial implementation
- Basic Partner Manager API integration
- Object Store watermarking
- ServiceNow placeholder integration
- File-based error fallback
- Comprehensive logging and error handling

## Support

For issues and questions:
1. Check application logs for error details
2. Verify configuration properties
3. Test individual components (API, ServiceNow, File System)
4. Review Object Store contents for watermark issues

## Security Considerations

- Use secure properties for all credentials
- Implement proper access controls for error files
- Rotate API credentials regularly
- Monitor for unauthorized access attempts
- Use HTTPS for all API communications
- Validate and sanitize all external data
