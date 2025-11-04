# Data Model: Vehicle Mileage Management System

**Date**: October 14, 2025  
**Feature**: Vehicle Mileage Management System  
**Source**: Extracted from feature specification and functional requirements

## Core Entities

### User
**Purpose**: System user who owns and manages vehicles
```typescript
interface User {
  id: string;                    // UUID primary key
  email: string;                 // Unique, required for authentication
  name: string;                  // Display name
  createdAt: Date;              // Account creation timestamp
  updatedAt: Date;              // Last profile update
}
```

**Validation Rules**:
- Email must be valid format and unique
- Name required, 2-100 characters
- Leverages existing authentication system

### Vehicle
**Purpose**: Represents a tracked vehicle with ownership and metadata
```typescript
interface Vehicle {
  id: string;                    // UUID primary key
  userId: string;                // Foreign key to User (owner)
  make: string;                  // Vehicle manufacturer
  model: string;                 // Vehicle model
  year: number;                  // Model year
  vin?: string;                  // Vehicle Identification Number (optional)
  licensePlate?: string;         // License plate number (optional)
  currentOdometer: number;       // Current odometer reading (miles)
  createdAt: Date;              // Vehicle registration timestamp
  updatedAt: Date;              // Last vehicle update
}
```

**Validation Rules**:
- User can only access their own vehicles (FR-016)
- Make, model required, 1-50 characters each
- Year between 1900 and current year + 1
- VIN format validation if provided
- Current odometer must be >= 0
- Odometer updates only via mileage entries

**Relationships**:
- One User → Many Vehicles
- One Vehicle → Many MileageEntries

### MileageEntry
**Purpose**: Individual mileage record with validation and metadata
```typescript
interface MileageEntry {
  id: string;                    // UUID primary key
  vehicleId: string;             // Foreign key to Vehicle
  odometer: number;              // Odometer reading at this entry
  date: Date;                    // Date of the reading
  tripPurpose: TripPurpose;      // Business classification
  entryType: EntryType;          // Manual vs automatic
  notes?: string;                // Optional user notes
  deviceId?: string;             // OBD device identifier (if automatic)
  createdAt: Date;              // Entry creation timestamp
  updatedAt: Date;              // Last entry update
}

enum TripPurpose {
  BUSINESS = 'business',
  PERSONAL = 'personal',
  MEDICAL = 'medical',
  CHARITY = 'charity'
}

enum EntryType {
  MANUAL = 'manual',
  AUTOMATIC = 'automatic'
}
```

**Validation Rules**:
- Odometer must be >= 0 and <= 999999999
- Date cannot be in the future
- Chronological consistency: new entries must have odometer >= previous entry (with rollover handling)
- Trip purpose required for business reporting
- Notes limited to 500 characters
- Device ID required for automatic entries

**Relationships**:
- One Vehicle → Many MileageEntries
- Sequential ordering by date for trend analysis

### ConnectedDevice
**Purpose**: OBD-II or other connected car integration metadata
```typescript
interface ConnectedDevice {
  id: string;                    // UUID primary key
  vehicleId: string;             // Foreign key to Vehicle
  deviceType: DeviceType;        // Device classification
  identifier: string;           // Device-specific identifier
  name: string;                  // User-friendly device name
  isActive: boolean;             // Connection status
  lastSync: Date;                // Last successful data sync
  createdAt: Date;              // Device registration timestamp
  updatedAt: Date;              // Last device update
}

enum DeviceType {
  OBD2 = 'obd2',
  CONNECTED_CAR = 'connected_car',
  SMARTPHONE = 'smartphone'
}
```

**Validation Rules**:
- No authentication required per clarification (FR-019)
- Device name 1-100 characters
- One active device per vehicle per type
- Identifier format varies by device type

**Relationships**:
- One Vehicle → Many ConnectedDevices
- One ConnectedDevice → Many MileageEntries (automatic entries)

### Report
**Purpose**: Generated document metadata and configuration
```typescript
interface Report {
  id: string;                    // UUID primary key
  userId: string;                // Foreign key to User
  vehicleIds: string[];          // Array of Vehicle IDs included
  title: string;                 // Report title/description
  dateRange: DateRange;          // Reporting period
  tripPurposes: TripPurpose[];   // Filtered trip types
  format: ExportFormat;          // Output format
  generatedAt: Date;             // Report creation timestamp
  downloadUrl?: string;          // Generated file location
  expiresAt?: Date;             // Download link expiration
}

interface DateRange {
  startDate: Date;
  endDate: Date;
}

enum ExportFormat {
  PDF = 'pdf',
  EXCEL = 'excel',
  CSV = 'csv'
}
```

**Validation Rules**:
- Date range: start <= end, both not in future
- Vehicle IDs must belong to the user
- Title required, 1-200 characters
- Generated reports expire after 30 days

### AnomalyAlert
**Purpose**: System-generated notifications for unusual patterns
```typescript
interface AnomalyAlert {
  id: string;                    // UUID primary key
  userId: string;                // Foreign key to User
  vehicleId: string;             // Foreign key to Vehicle
  entryId?: string;              // Related MileageEntry (if applicable)
  alertType: AlertType;          // Classification of anomaly
  severity: AlertSeverity;       // Impact level
  message: string;               // Human-readable description
  isResolved: boolean;           // User acknowledgment status
  resolvedAt?: Date;             // Resolution timestamp
  createdAt: Date;              // Alert generation timestamp
}

enum AlertType {
  ODOMETER_ROLLBACK = 'odometer_rollback',
  UNUSUAL_MILEAGE = 'unusual_mileage',
  DATA_CONFLICT = 'data_conflict',
  DEVICE_DISCONNECTION = 'device_disconnection'
}

enum AlertSeverity {
  LOW = 'low',
  MEDIUM = 'medium',
  HIGH = 'high'
}
```

**Validation Rules**:
- Message required, 1-500 characters
- Severity determines alert urgency
- Auto-resolve after 90 days if unacknowledged

## State Transitions

### Vehicle Lifecycle
```
Created → Active → [Archived]
- Created: Initial registration
- Active: Normal operation with mileage tracking
- Archived: Optional soft delete for sold vehicles
```

### MileageEntry Lifecycle
```
Draft → Validated → Committed → [Edited]
- Draft: Initial entry (validation pending)
- Validated: Passes all business rules
- Committed: Saved to database
- Edited: Modified with audit trail
```

### ConnectedDevice Lifecycle
```
Registered → Active → Syncing → [Disconnected]
- Registered: Initial device pairing
- Active: Ready for data capture
- Syncing: Actively receiving data
- Disconnected: Lost connection or removed
```

## Database Indexes

**Performance Requirements**: Support 1000 concurrent users with <3 second response times

```sql
-- Primary performance indexes
CREATE INDEX idx_vehicles_user_id ON vehicles(user_id);
CREATE INDEX idx_mileage_entries_vehicle_date ON mileage_entries(vehicle_id, date);
CREATE INDEX idx_mileage_entries_user_purpose ON mileage_entries(vehicle_id, trip_purpose);
CREATE INDEX idx_anomaly_alerts_user_unresolved ON anomaly_alerts(user_id, is_resolved);

-- Composite indexes for reporting
CREATE INDEX idx_mileage_reporting ON mileage_entries(vehicle_id, date, trip_purpose);
CREATE INDEX idx_device_active ON connected_devices(vehicle_id, is_active);
```

## Data Integrity Constraints

1. **Referential Integrity**: All foreign keys enforced with CASCADE deletes
2. **Chronological Validation**: Trigger to validate odometer progression
3. **User Isolation**: Row-level security ensuring users only access their data
4. **Audit Trail**: All modifications logged with timestamps and user context