# Hotel AFDD System Documentation

Welcome to the documentation for the Hotel Automatic Fault Detection and Diagnostic (AFDD) system. This wiki provides comprehensive information about the system architecture, components, and implementation details.

## Table of Contents

1. [System Overview](#system-overview)
2. [Architecture](#architecture)
3. [IoT Sensor Simulation](#iot-sensor-simulation)
4. [Fault Detection System](#fault-detection-system)
5. [Backend Implementation](#backend-implementation)
6. [Frontend Implementation](#frontend-implementation)
7. [API Documentation](#api-documentation)
8. [Data Flow](#data-flow)
9. [Deployment Guide](#deployment-guide)
10. [Future Enhancements](#future-enhancements)

---

## System Overview

The Hotel AFDD system is a comprehensive solution for monitoring and managing IoT devices installed within hotel rooms. The system automatically detects faults based on real-time IoT sensor data and predefined thresholds, then issues alarms and alerts accordingly. It provides a web interface for managing alarms and configuring fault detection logic.


### Key Capabilities

- Real-time monitoring of multiple sensor types (IAQ, Power, Presence)
- Automatic fault detection with configurable thresholds
- Multi-level severity classification for alerts prioritization
- Real-time dashboard with fault status visualization
- Historical data analysis and trend visualization
- Fault acknowledgment and resolution tracking

### Technology Stack

- **Sensor Simulation**: Python agents
- **Message Bus**: RabbitMQ for event streaming
- **Fault Detection**: Python-based detection engine
- **Backend**: Django + TimescaleDB
- **Real-time Updates**: Supabase
- **Frontend**: React with TypeScript
- **Containerization**: Docker and Docker Compose

---

## Architecture

### System Architecture Diagram

The Hotel AFDD system follows an event-driven architecture with the following layers:

1. **IoT Sensor Layer**:
   - Python agents simulating various sensor types
   - Publishing data to RabbitMQ event bus

2. **Message Bus Layer**:
   - RabbitMQ for reliable event distribution
   - Topic-based routing for targeted message delivery

3. **Processing Layer**:
   - Fault Detection Agent analyzing sensor data
   - Django backend for API services and data access

4. **Persistence Layer**:
   - TimescaleDB for efficient time-series data storage
   - Supabase for real-time data synchronization

5. **Presentation Layer**:
   - React-based frontend with real-time updates
   - Interactive dashboards and configuration interfaces

### Data Flow Sequence

1. Sensor agents generate data every 5 seconds
2. Data is published to RabbitMQ with appropriate routing keys
3. Fault Detection Agent subscribes to sensor data and analyzes it
4. Detected faults are published back to RabbitMQ
5. Django backend stores data in TimescaleDB and syncs to Supabase
6. Frontend subscribes to real-time updates via Supabase
7. User interactions (like acknowledging alarms) update the database in real-time

---

## IoT Sensor Simulation

The system includes three types of simulated IoT sensors, each implemented as a Python agent:

### IAQ Sensor Agent

Simulates Indoor Air Quality sensors providing:

- Temperature (normal range: 24.5-33.0°C)
- Humidity (normal range: 41.1-51.5%)
- CO2 levels (normal range: 464.0-689.5 ppm)

```python
# Example of simulated IAQ data
data = {
    'timestamp': timestamp,
    'temperature': round(random.uniform(24.5, 33.0), 1),
    'humidity': round(random.uniform(41.1, 51.5), 1),
    'co2': round(random.uniform(464.0, 689.5), 1)
}
```

### Power Meter Agent

Simulates power consumption meters:

- Power consumption in kW (normal range: 0.7-5.0 kW)
- Simulated power spikes (range: 45.0-100.0 kW)
- Simulated power failures (0.0 kW)

```python
# Example of power meter simulation logic
if is_faulty:
    power_kw = 0.0  # Complete failure
else:
    rand = random.random()
    if rand < 0.1875:
        power_kw = round(random.uniform(45.0, 100.0), 1)  # Spike
    else:
        power_kw = round(random.uniform(0.7, 5.0), 1)  # Normal
```

### Presence Sensor Agent

Simulates room occupancy sensors:

- Presence status (0 = unoccupied, 1 = occupied, 3 = sensor error)

```python
# Example of presence sensor simulation
if is_faulty:
    presence = 3  # Faulty reading
else:
    presence = random.choice([0, 1])  # Normal readings (occupied/unoccupied)
```

### Fault Simulation Strategy

Each agent implements a systematic approach to fault simulation:

1. Each minute, one random 5-second slot is designated for fault generation
2. During this fault slot, the agent generates anomalous data
3. Fault types include complete sensor failure, partial failures, and out-of-range readings

This approach ensures realistic fault scenarios for testing the detection system.

---

## Fault Detection System

### Fault Classification System

The system uses a bit flag approach to represent different types of faults, allowing multiple fault conditions to be efficiently stored and queried.

```python
# Fault bit definitions
FAULT_SENSOR_NOT_WORKING = 1      # Bit 0 (IAQ: all zeros)
FAULT_CALIBRATION_ERROR = 2       # Bit 1 (IAQ: partial zeros)
FAULT_TEMP_HIGH = 4               # Bit 2
FAULT_HUM_HIGH = 8                # Bit 3
FAULT_CO2_LOW = 16                # Bit 4
FAULT_CO2_HIGH = 32               # Bit 5
FAULT_POWER_NOT_WORKING = 64      # Bit 6 (Power: 0.0 kW)
FAULT_POWER_SPIKE = 128           # Bit 7 (Power: >45.0 kW)
FAULT_PRESENCE_NOT_READING = 256  # Bit 8 (Presence: 3)
```

### Fault Thresholds and Detection Logic

#### IAQ Sensor Faults

| Fault Type | Bit Flag | Condition | Threshold |
|------------|----------|-----------|-----------|
| Sensor Not Working | 1 (Bit 0) | All values are zero | temp = 0, humidity = 0, CO2 = 0 |
| Calibration Error | 2 (Bit 1) | Some values are zero, others are not | At least one value is zero and at least one is non-zero |
| Temperature High | 4 (Bit 2) | Temperature exceeds maximum | temp > 35°C |
| Humidity High | 8 (Bit 3) | Humidity exceeds maximum | humidity > 60% |
| CO2 Low | 16 (Bit 4) | CO2 below minimum | CO2 < 200 ppm |
| CO2 High | 32 (Bit 5) | CO2 exceeds maximum | CO2 > 800 ppm |

#### Power Meter Faults

| Fault Type | Bit Flag | Condition | Threshold |
|------------|----------|-----------|-----------|
| Power Not Working | 64 (Bit 6) | No power reading | power_kw = 0.0 |
| Power Spike | 128 (Bit 7) | Excessive power consumption | power_kw > 45.0 kW |

#### Presence Sensor Faults

| Fault Type | Bit Flag | Condition | Threshold |
|------------|----------|-----------|-----------|
| Presence Not Reading | 256 (Bit 8) | Invalid state | presence = 3 (valid values are 0 or 1) |

### Fault Severity Classification

The system classifies faults into three severity levels:

- **Severity 1 (Low)**: Minor issues like low CO2 readings
- **Severity 2 (Medium)**: Moderate issues like sensor calibration errors, high temperature/humidity
- **Severity 3 (High)**: Critical issues like complete power failure or power spikes

```python
# Severity mapping
severity_map = {
    FAULT_SENSOR_NOT_WORKING: 2,  # Medium
    FAULT_CALIBRATION_ERROR: 2,   # Medium
    FAULT_TEMP_HIGH: 2,           # Medium
    FAULT_HUM_HIGH: 2,            # Medium
    FAULT_CO2_LOW: 1,             # Low
    FAULT_CO2_HIGH: 2,            # Medium
    FAULT_POWER_NOT_WORKING: 3,   # High
    FAULT_POWER_SPIKE: 3,         # High
    FAULT_PRESENCE_NOT_READING: 2 # Medium
}
```

### Fault Flag Combinations and Interpretation

The bit flag approach allows multiple faults to be represented by a single integer value. For example:

| Fault Flag Value | Binary Representation | Fault Types Present |
|------------------|----------------------|---------------------|
| 0 | 000000000 | No faults |
| 1 | 000000001 | Sensor Not Working |
| 6 | 000000110 | Temperature High + Calibration Error |
| 36 | 000100100 | CO2 High + Temperature High |
| 128 | 010000000 | Power Spike |
| 192 | 011000000 | Power Spike + Power Not Working |
| 256 | 100000000 | Presence Not Reading |
| 260 | 100000100 | Presence Not Reading + Temperature High |

To determine which faults are present in a fault flag:

```python
# Example: checking for specific faults in fault_flags
fault_flags = 36  # Sample fault flag value

if fault_flags & FAULT_TEMP_HIGH:
    print("Temperature High fault detected")  # Will execute
    
if fault_flags & FAULT_CO2_HIGH:
    print("CO2 High fault detected")  # Will execute
    
if fault_flags & FAULT_HUM_HIGH:
    print("Humidity High fault detected")  # Won't execute
```

### Fault Detection Algorithm

The core fault detection logic processes each message based on sensor type and applies appropriate thresholds:

```python
def detect_and_prepare_fault(message, routing_key):
    # Extract routing details
    floor, room, sensor_type = routing_key.split('.')
    
    fault_flags = 0
    
    if sensor_type == 'iaq':
        temp = message['temperature']
        hum = message['humidity']
        co2 = message['co2']
        
        # Check for sensor not working (all zeros)
        if temp == 0 and hum == 0 and co2 == 0:
            fault_flags |= FAULT_SENSOR_NOT_WORKING
        
        # Check for calibration error (partial zeros)
        zeros = sum(1 for x in [temp, hum, co2] if x == 0)
        non_zeros = sum(1 for x in [temp, hum, co2] if x != 0)
        if zeros > 0 and non_zeros > 0:
            fault_flags |= FAULT_CALIBRATION_ERROR
        
        # Check individual thresholds
        if temp > 35:
            fault_flags |= FAULT_TEMP_HIGH
        if hum > 60:
            fault_flags |= FAULT_HUM_HIGH
        if co2 < 200:
            fault_flags |= FAULT_CO2_LOW
        if co2 > 800:
            fault_flags |= FAULT_CO2_HIGH
    
    elif sensor_type == 'power':
        power_kw = message['power_kw']
        
        if power_kw == 0.0:
            fault_flags |= FAULT_POWER_NOT_WORKING
        if power_kw > 45.0:
            fault_flags |= FAULT_POWER_SPIKE
    
    elif sensor_type == 'presence':
        presence = message['presence']
        
        if presence == 3:
            fault_flags |= FAULT_PRESENCE_NOT_READING
    
    return fault_flags
```

### Message Bus Configuration

The system uses RabbitMQ as the message broker with the following configuration:

#### Exchanges
- **hotel_sensors**: Topic exchange for sensor data
  - Receives messages from all sensor agents
  - Used for raw sensor data distribution
- **fault_notifications**: Topic exchange for fault alerts
  - Receives messages from the fault detection agent
  - Distributes fault notifications to subscribers

#### Queues
- **test_queue**: Binds to all sensor data
  - Binding pattern: `*.#.*` (all sensor messages)
  - Consumed by the fault detection agent
- **fault_queue**: Binds to all fault notifications
  - Binding pattern: `*.#.fault` (all fault messages)
  - Consumed by notification/alert systems

#### Routing Key Patterns
- Sensor data: `{floor}.{room}.{sensor_type}`
  - Example: `floor1.room3.iaq`
  - Example: `floor2.room1.power`
  - Example: `floor3.room5.presence`
- Fault notifications: `{floor}.{room}.fault`
  - Example: `floor1.room3.fault`

---

## Backend Implementation

### Database Schema

The system uses two primary tables implemented as TimescaleDB hypertables:

#### Sensor Readings Table (`sensors_sensorreading`)

```
+-------------+--------------------------+-------------+----------+
|   Column    |           Type           | Nullable    | Default  |
+-------------+--------------------------+-------------+----------+
| id          | integer (PK)             | not null    | seq      |
| time        | timestamp with time zone | not null    |          |
| sensor_id   | bigint                   | not null    |          |
| temperature | double precision         | null        |          |
| humidity    | double precision         | null        |          |
| co2         | double precision         | null        |          |
| power       | double precision         | null        |          |
| presence    | integer                  | null        |          |
| sensor_type | text                     | not null    |          |
| floor       | smallint                 | not null    |          |
| room        | smallint                 | not null    |          |
+-------------+--------------------------+-------------+----------+
```

This table stores all sensor readings with a unique constraint on `time` and `sensor_id`.

#### Equipment Faults Table (`equipment_faults`)

```
+-------------+--------------------------+-------------+----------+
|   Column    |           Type           | Nullable    | Default  |
+-------------+--------------------------+-------------+----------+
| id          | integer (PK)             | not null    | seq      |
| time        | timestamp with time zone | not null    |          |
| floor       | smallint                 | not null    |          |
| room        | smallint                 | not null    |          |
| device_type | text                     | not null    |          |
| fault_flags | integer                  | not null    |          |
| severity    | smallint                 | not null    |          |
| resolved    | boolean                  | null        | false    |
+-------------+--------------------------+-------------+----------+
```

This table stores detected faults with a severity classification system:
- **Severity 1**: Low (warning)
- **Severity 2**: Medium (alert)
- **Severity 3**: High (critical)

### Django Models

```python
class SensorReading(models.Model):
    id = models.BigIntegerField(primary_key=True)
    time = models.DateTimeField()
    sensor_id = models.BigIntegerField()
    temperature = models.FloatField(null=True)
    humidity = models.FloatField(null=True)
    co2 = models.FloatField(null=True)
    power = models.FloatField(null=True)
    presence = models.IntegerField(null=True)
    sensor_type = models.TextField()
    floor = models.IntegerField()
    room = models.IntegerField()

    class Meta:
        managed = False
        db_table = 'sensors_sensorreading'
        # Constraints and indexes defined here
```

```python
class EquipmentFault(models.Model):
    id = models.BigIntegerField(primary_key=True)
    time = models.DateTimeField()
    floor = models.SmallIntegerField()
    room = models.SmallIntegerField()
    device_type = models.TextField()
    fault_flags = models.IntegerField()
    severity = models.SmallIntegerField()
    resolved = models.BooleanField(default=False)

    class Meta:
        managed = False
        db_table = 'equipment_faults'
        # Constraints and indexes defined here
```

Note: `managed=False` indicates that Django doesn't manage the table schema, as TimescaleDB handles the table creation and management.

### Data Consumers

The system includes Django management commands to consume data from RabbitMQ:

#### Sensor Data Consumer

`consume_sensors.py` management command:

- Subscribes to the `sensor_queue` with routing key pattern `*.*.*`
- Parses sensor data from the message body
- Extracts floor, room, and sensor type from the routing key
- Generates a unique sensor ID using a hash function
- Stores the data in TimescaleDB
- Synchronizes the data to Supabase

Key implementation details:

```python
# Generate sensor_id
sensor_id_str = f"{floor}:{room}:{sensor_type}"
sensor_id = int(hashlib.sha256(sensor_id_str.encode()).hexdigest(), 16) % 10**10

# Extract sensor-specific fields
temperature = data.get('temperature') if sensor_type == 'iaq' else None
humidity = data.get('humidity') if sensor_type == 'iaq' else None
co2 = data.get('co2') if sensor_type == 'iaq' else None
power = data.get('power_kw') if sensor_type == 'power' else None
presence = data.get('presence') if sensor_type == 'presence' else None
```

#### Fault Data Consumer

`consume_faults.py` management command:

- Subscribes to the `fault_queue` with routing key pattern `*.room*.fault`
- Parses fault data from the message body
- Extracts floor and room from the routing key
- Separates fault flags by device type
- Calculates severity based on fault types
- Stores the fault data in TimescaleDB
- Synchronizes the fault data to Supabase

Key implementation details:

```python
# Split fault_flags into device-specific faults
fault_flags = data['fault_flags']
iaq_flags = fault_flags & IAQ_FAULTS
power_flags = fault_flags & POWER_FAULTS
presence_flags = fault_flags & PRESENCE_FAULTS

# Define severity based on fault_flags
def calculate_severity(flags):
    severity_map = {
        FAULT_SENSOR_NOT_WORKING: 2,  # Bit 0
        FAULT_CALIBRATION_ERROR: 2,   # Bit 1
        FAULT_TEMP_HIGH: 2,           # Bit 2
        FAULT_HUM_HIGH: 2,            # Bit 3
        FAULT_CO2_LOW: 1,             # Bit 4
        FAULT_CO2_HIGH: 2,            # Bit 5
        FAULT_POWER_NOT_WORKING: 3,   # Bit 6
        FAULT_POWER_SPIKE: 3,         # Bit 7
        FAULT_PRESENCE_NOT_READING: 2 # Bit 8
    }
    max_severity = 0
    for fault, flag in severity_map.items():
        if flags & fault:
            max_severity = max(max_severity, severity)
    return max_severity or 1  # Default to 1 if no flags
```

### Supabase Integration

The system uses Supabase for real-time data access and frontend authentication:

```python
def sync_fault(self, fault):
    """
    Syncs a fault from TimescaleDB to Supabase
    """
    time_with_tz = fault.time.strftime('%Y-%m-%dT%H:%M:%S%z')
    fault_data = {
        'id': str(fault.id),
        'time': time_with_tz,
        'floor': fault.floor,
        'room': fault.room,
        'device_type': fault.device_type,
        'fault_flags': fault.fault_flags,
        'severity': fault.severity,
        'resolved': fault.resolved
    }
    
    result = self.supabase.table('equipment_faults').upsert(fault_data).execute()
    return result
```

```python
def sync_sensor_data(self, sensor_obj):
    """
    Syncs a sensor reading to Supabase
    """
    time_with_tz = sensor_obj.time.strftime('%Y-%m-%dT%H:%M:%S%z')
    sensor_data = {
        'id': str(sensor_obj.id),
        'time': time_with_tz,
        'sensor_id': sensor_obj.sensor_id,
        'temperature': sensor_obj.temperature,
        'humidity': sensor_obj.humidity,
        'co2': sensor_obj.co2,
        'power': sensor_obj.power,
        'presence': sensor_obj.presence,
        'sensor_type': sensor_obj.sensor_type,
        'floor': sensor_obj.floor,
        'room': sensor_obj.room
    }
    result = self.supabase.table('sensors_data').upsert(sensor_data).execute()
    return result
```

The system includes management commands to sync historical data to Supabase:

- `sync_faults_to_supabase.py`: Syncs equipment faults
- `sync_sensors_to_supabase.py`: Syncs sensor readings

These commands support batch processing and rate limiting to avoid overwhelming the Supabase API.

### Supabase Integration Strategy

For this project, a strategic decision was made to prioritize real-time data flow over traditional REST API development. Instead of implementing a complete set of Django REST Framework endpoints as initially planned, Supabase was used as the primary interface between the backend and frontend.

#### Reasons for Choosing Supabase

1. **Time Constraints and Development Efficiency**
   - **Pre-built Authentication**: Supabase includes a complete authentication system with JWT tokens
   - **Real-time Capabilities**: The built-in Subscribe-to-Change functionality provided immediate real-time updates
   - **Simplified Frontend Integration**: Supabase's client library for React made frontend development more straightforward

2. **Technical Challenges with Django Channels**
   - **Complex Setup**: Setting up and configuring Django Channels with Redis requires significant configuration
   - **Development Overhead**: Implementing custom WebSocket consumers and handlers was time-consuming
   - **Integration Complexity**: Coordinating Django ORM, Channels, and React required careful state management

3. **Hybrid Database Approach Benefits**
   - **TimescaleDB**: Used for its superior time-series data handling, hypertables, and retention policies
   - **Supabase**: Used for real-time data synchronization, authentication, and frontend access

#### Implementation Approach

Instead of building traditional REST APIs, the system was implemented with a real-time sync approach:

1. **Data Storage**: All sensor data and fault information is stored in TimescaleDB
2. **Data Synchronization**: Custom sync logic pushes relevant data to Supabase tables
3. **Frontend Access**: The React frontend subscribes to Supabase real-time updates
4. **Authentication**: Supabase handles user authentication and authorization

---

## Frontend Implementation

### Core Technologies

- **Framework**: React with TypeScript
- **Styling**: Tailwind CSS with shadcn/ui components
- **State Management**: React Query for data fetching
- **Data Access**: Supabase client for database operations and real-time subscriptions

### Key Frontend Components

#### Main Views

1. **Dashboard.tsx**
   - Central operations hub displaying active and recently resolved faults
   - Real-time fault monitoring with severity indicators
   - Fault resolution interface with timestamp tracking

2. **Floor.tsx**
   - Detailed view of a specific floor showing all rooms and their sensor data
   - Room-by-room sensor readings with status indicators
   - Real-time sensor data updates via Supabase Realtime

3. **SensorAnalysis.tsx**
   - Historical trend analysis of sensor readings
   - Time-range selection for data visualization
   - Interactive charts for sensor data visualization

### Real-time Updates Implementation

The frontend leverages Supabase's Realtime feature to receive instant updates:

```typescript
useEffect(() => {
  const sensorsChannel = supabase
    .channel('floor_sensors_realtime')
    .on(
      'postgres_changes',
      {
        event: 'INSERT',
        schema: 'public',
        table: 'sensors_data',
        filter: `floor=eq.${floor}`
      },
      (payload) => {
        // Update component state with new sensor data
        updateSensorData(payload.new);
      }
    )
    .subscribe();
    
  return () => {
    supabase.removeChannel(sensorsChannel);
  };
}, [floor]);
```

### Fault Visualization

The frontend visualizes faults based on the bit flags received from the backend:

```typescript
const getFaultDescription = (faultFlags) => {
  const descriptions = [];
  
  // Check each fault bit flag
  if (faultFlags & 1) descriptions.push("Sensor Not Working");
  if (faultFlags & 2) descriptions.push("Calibration Error");
  if (faultFlags & 4) descriptions.push("Temperature High");
  if (faultFlags & 8) descriptions.push("Humidity High");
  if (faultFlags & 16) descriptions.push("CO2 Low");
  if (faultFlags & 32) descriptions.push("CO2 High");
  if (faultFlags & 64) descriptions.push("Power Not Working");
  if (faultFlags & 128) descriptions.push("Power Spike");
  if (faultFlags & 256) descriptions.push("Presence Not Reading");
  
  return descriptions.join(", ");
};
```

### Responsive Design

The interface is fully responsive, adapting to various device sizes:

```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
  {roomCards}
</div>
```

---

## API Documentation

### Database Schema

#### sensors_data Table in Supabase

| Column      | Type                   | Description                          |
|-------------|------------------------|--------------------------------------|
| id          | text                   | Unique identifier for each reading   |
| sensor_id   | bigint                 | Identifier for the physical sensor   |
| sensor_type | text                   | Type of the sensor                   |
| floor       | smallint               | Floor number (1-3)                   |
| room        | smallint               | Room number (1-5)                    |
| time        | timestamp with time zone | Timestamp of the reading           |
| temperature | double precision       | Temperature reading (°C)             |
| humidity    | double precision       | Humidity reading (%)                 |
| co2         | double precision       | CO2 reading (ppm)                    |
| power       | double precision       | Power consumption (%)                |
| presence    | integer                | Presence status (0=none, 1=partial, 2=full) |
| created_at  | timestamp with time zone | Record creation timestamp          |

#### equipment_faults Table in Supabase

| Column      | Type                   | Description                          |
|-------------|------------------------|--------------------------------------|
| id          | text                   | Unique identifier for each fault     |
| device_type | text                   | Type of device that failed           |
| fault_flags | integer                | Bitwise flags indicating fault types |
| severity    | smallint               | Urgency level (1-3)                  |
| floor       | smallint               | Floor number                         |
| room        | smallint               | Room number                          |
| time        | timestamp with time zone | When the fault occurred            |
| resolved    | boolean                | Whether the fault has been resolved  |
| resolved_at | timestamp with time zone | When the fault was resolved        |

### Supabase Queries

#### Fetch All Sensor Data
```typescript
supabase.from('sensors_data').select('*')
```
- **Purpose**: Retrieve all sensor readings
- **Used in**: Initial data loading, debugging

#### Fetch Filtered Sensor Data
```typescript
supabase.from('sensors_data')
  .select('*')
  .eq('floor', floorNumber)
  .eq('sensor_type', sensorType)
  .order('time', { ascending: false })
```
- **Purpose**: Retrieve sensor readings for a specific floor and sensor type
- **Used in**: Floor.tsx, SensorAnalysis.tsx

#### Fetch Time-Range Limited Sensor Data
```typescript
supabase.from('sensors_data')
  .select('*')
  .eq('floor', floorNum)
  .eq('room', roomNum)
  .gte('time', cutoffDate.toISOString())
  .order('time', { ascending: true })
```
- **Purpose**: Retrieve sensor readings within a specific time range
- **Used in**: SensorAnalysis.tsx

#### Fetch Active Faults
```typescript
supabase.from('equipment_faults')
  .select('*')
  .eq('resolved', false)
  .order('time', { ascending: false })
  .limit(10)
```
- **Purpose**: Retrieve active (unresolved) faults
- **Used in**: Dashboard.tsx

#### Resolve Fault
```typescript
supabase.from('equipment_faults')
  .update({ 
    resolved: true,
    resolved_at: new Date().toISOString()
  })
  .eq('id', faultId)
```
- **Purpose**: Mark a fault as resolved
- **Used in**: Dashboard.tsx

### Realtime Subscriptions

#### Sensor Data Realtime Channel
```typescript
const sensorsChannel = supabase
  .channel('floor_sensors_realtime')
  .on(
    'postgres_changes',
    {
      event: 'INSERT',
      schema: 'public',
      table: 'sensors_data',
      filter: `floor=eq.${floor}`
    },
    (payload) => {
      // Update state with new sensor data
    }
  )
  .subscribe();
```

#### Equipment Faults Realtime Channel
```typescript
const faultsChannel = supabase
  .channel('floor_faults_realtime')
  .on(
    'postgres_changes',
    {
      event: '*',
      schema: 'public',
      table: 'equipment_faults',
      filter: `floor=eq.${floor}`
    },
    (payload) => {
      // Update state with fault changes
    }
  )
  .subscribe();
```

### Time Range Querying Implementation

Time-based filtering is implemented by:

1. Defining standard time ranges in minutes:
```typescript
const TIME_RANGES = {
  "10min": 10,
  "30min": 30,
  "1hour": 60,
  "1day": 1440,
};
```

2. Converting the selected time range to a cutoff timestamp:
```typescript
const cutoffDate = new Date();
const minutes = TIME_RANGES[timeRange as keyof typeof TIME_RANGES];
cutoffDate.setMinutes(cutoffDate.getMinutes() - minutes);
```

3. Applying the cutoff to Supabase queries:
```typescript
.gte('time', cutoffDate.toISOString())
```

---

## Data Flow

### Complete System Data Flow

1. **Sensor Data Generation**:
   - Python agents simulate IAQ, Power, and Presence sensors
   - Data is published to RabbitMQ with routing keys like `floor1.room2.iaq`

2. **Fault Detection**:
   - Fault Detection Agent subscribes to sensor data from `hotel_sensors` exchange
   - Applies thresholds and detection logic
   - Publishes fault notifications to RabbitMQ

3. **Data Storage**:
   - Django consumers process both sensor data and fault notifications
   - Data is stored in TimescaleDB for efficient time-series storage
   - Data is synchronized to Supabase for real-time access

4. **Frontend Access**:
   - React application connects to Supabase
   - Subscribes to real-time updates via Supabase Realtime
   - Displays sensor data and fault information with real-time updates

5. **User Interaction**:
   - Users can acknowledge and resolve faults
   - Updates are immediately synchronized back to the database
   - Real-time notifications inform all connected clients

### Data Synchronization

The system employs a hybrid database approach:

- **TimescaleDB**: Primary storage for all time-series data
- **Supabase**: Real-time access layer for the frontend

Django management commands synchronize data between these systems:

```python
def sync_sensor_data(self, sensor_obj):
    """
    Syncs a sensor reading to Supabase
    """
    time_with_tz = sensor_obj.time.strftime('%Y-%m-%dT%H:%M:%S%z')
    sensor_data = {
        'id': str(sensor_obj.id),
        'time': time_with_tz,
        'sensor_id': sensor_obj.sensor_id,
        'temperature': sensor_obj.temperature,
        'humidity': sensor_obj.humidity,
        'co2': sensor_obj.co2,
        'power': sensor_obj.power,
        'presence': sensor_obj.presence,
        'sensor_type': sensor_obj.sensor_type,
        'floor': sensor_obj.floor,
        'room': sensor_obj.room
    }
    result = self.supabase.table('sensors_data').upsert(sensor_data).execute()
    return result
```

### Data Processing Patterns

#### Sensor Data Aggregation

The application aggregates data from multiple sensor types to provide a unified view per room:

1. For each room on a floor, the system fetches the latest reading of each sensor type
2. These readings are combined into a single object representing the room's current state
3. When real-time updates arrive, only the affected sensor type's value is updated
4. Thresholds are applied to identify abnormal readings (too hot, too cold, etc.)

#### Fault Handling

Faults are processed using a bitwise flag system:

1. Each fault is represented as a bit in the `fault_flags` integer
2. The system can represent up to 32 different fault types per record
3. The utility function `getFaultDescription()` translates these bits into human-readable descriptions
4. Severity levels (1-3) determine the visual treatment and priority of faults

#### Timezone Handling

The application handles timestamps in Bangkok time (UTC+7):

```typescript
const formatBangkokTime = (dateString: string) => {
  const date = new Date(dateString);
  const bangkokOffset = 7 * 60;
  const localOffset = date.getTimezoneOffset();
  const totalOffset = localOffset + bangkokOffset;
  const bangkokDate = new Date(date.getTime() + totalOffset * 60 * 1000);
  return format(bangkokDate, 'yyyy-MM-dd HH:mm:ss');
};
```

---

## Deployment Guide

### Prerequisites

- Docker and Docker Compose
- Git
- At least 4GB of RAM for the complete stack
- Network access to ports 80, 5432, 5433, and 5672

### Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/Humphreydotbit-IoT/Fault_detetion_system.git
   cd Fault_detetion_system
   ```

2. Start the entire system:
   ```bash
   docker-compose up -d
   ```

3. Start the consumer processes for fault and sensor data:
   ```bash
   docker exec -it django_backend_hotel_FDPJ python manage.py consume_faults
   docker exec -it django_backend_hotel_FDPJ python manage.py consume_sensors
   ```

4. Access the application:
   - Frontend: http://localhost:8080
   - Supabase Studio: http://localhost:8000 (if configured)
   - RabbitMQ Management: http://localhost:15672 (guest/guest)

### Configuration Options

The system can be configured through environment variables:

#### Backend Environment Variables

- `RABBITMQ_USER`: RabbitMQ username (default: guest)
- `RABBITMQ_PASS`: RabbitMQ password (default: guest)
- `RABBITMQ_HOST`: RabbitMQ host (default: rabbitmq)
- `RABBITMQ_PORT`: RabbitMQ port (default: 5672)
- `TIMESCALE_HOST`: TimescaleDB host (default: timescaledb)
- `TIMESCALE_PORT`: TimescaleDB port (default: 5432)
- `SUPABASE_URL`: Supabase URL
- `SUPABASE_KEY`: Supabase API key

#### Frontend Environment Variables

- `VITE_SUPABASE_URL`: Supabase URL for frontend access
- `VITE_SUPABASE_ANON_KEY`: Supabase anonymous key for frontend access

### Project Structure

#### Backend
- **django_backend/**: Django project files and API endpoints
- **iaq_agent/**: Indoor Air Quality sensor simulation
- **power_agent/**: Power meter sensor simulation
- **presence_agent/**: Occupancy sensor simulation
- **fault_detection_agent/**: Fault detection and analysis

#### Frontend
- **src/components/**: UI components (FloorRoomCard, FaultCard, SensorCard, etc.)
- **src/pages/**: Main application pages (Dashboard, Floor, Analysis, etc.)
- **src/hooks/**: Custom React hooks for data and state management
- **src/integrations/**: Supabase client and database type definitions
- **src/utils/**: Helper utilities and functions

---

## Future Enhancements

### Anomaly Detection

The current system uses threshold-based detection, but could be enhanced with machine learning-based anomaly detection:

- **Isolation Forest**: For identifying unusual sensor patterns
- **Autoencoder**: For learning normal behavior patterns and detecting deviations
- **Time Series Forecasting**: For predicting expected values and detecting anomalies

### Predictive Maintenance

Analysis of historical fault data could enable predictive maintenance:

- **Failure Pattern Recognition**: Identifying sequences of events that precede failures
- **Component Lifetime Prediction**: Estimating remaining useful life of equipment
- **Maintenance Scheduling Optimization**: Suggesting optimal maintenance timing

### Additional Enhancements

1. **Mobile Application**:
   - Develop a mobile companion app for maintenance staff
   - Enable push notifications for critical faults
   - Implement QR code scanning for equipment identification

2. **Advanced Analytics Dashboard**:
   - Energy consumption optimization suggestions
   - Occupancy pattern analysis
   - Environmental comfort metrics

3. **Integration Capabilities**:
   - Building Management System (BMS) integration
   - Work order system integration
   - Digital twin visualization

4. **REST API Implementation**:
   - Adding specific endpoints for administrative functions or complex queries
   - Advanced data filtering on the Supabase tables
   - Enhanced security policies with row-level security for fine-grained access control

5. **Performance Optimizations**:
   - Data Retention Policies: Implement TimescaleDB's data retention features
   - Continuous Aggregates: Use TimescaleDB's continuous aggregates for efficient analytics
   - Horizontal Scaling: Implement sharding for extremely large deployments
   - Redundancy: Add failover and high availability features
