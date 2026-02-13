# Design Document: Zuno Financial Assistant

## Overview

Zuno is a serverless, voice-first financial assistant platform built on AWS that enables micro-entrepreneurs in India to maintain digital financial records through passive voice capture. The system architecture follows an event-driven, microservices pattern using AWS Lambda functions orchestrated through API Gateway, with Amazon Bedrock providing LLM-powered intent extraction from Hinglish conversations.

The platform consists of three primary layers:
1. **Mobile Client Layer**: React Native app with offline-first architecture
2. **API and Orchestration Layer**: API Gateway + Lambda functions for business logic
3. **Data and AI Layer**: DynamoDB for storage, Bedrock for NLP, SageMaker for ML predictions

Key design principles:
- Serverless-first for cost efficiency and scalability
- Offline-first for poor connectivity scenarios
- Voice-first for low-literacy users
- Security-by-default with encryption at rest and in transit
- Event-driven architecture for loose coupling

## Architecture

### High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Mobile Client (React Native)              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Voice Capture│  │   Ledger UI  │  │  Biometric   │          │
│  │   Module     │  │   Dashboard  │  │    Auth      │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│         │                  │                  │                  │
│         └──────────────────┴──────────────────┘                  │
│                            │                                     │
│                   ┌────────▼────────┐                           │
│                   │  Offline Store  │                           │
│                   │  (AsyncStorage) │                           │
│                   └────────┬────────┘                           │
└────────────────────────────┼──────────────────────────────────┘
                             │ HTTPS/TLS 1.3
                             │
┌────────────────────────────▼──────────────────────────────────┐
│                     Amazon API Gateway                         │
│                  (REST API + WebSocket)                        │
└────────────────────────────┬──────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌────────▼────────┐  ┌───────▼────────┐
│ Audio Upload   │  │  Transaction    │  │  Auth & User   │
│    Lambda      │  │     Lambda      │  │     Lambda     │
└───────┬────────┘  └────────┬────────┘  └───────┬────────┘
        │                    │                    │
        │           ┌────────▼────────┐           │
        │           │  Intent Extract │           │
        │           │     Lambda      │           │
        │           │  (Bedrock LLM)  │           │
        │           └────────┬────────┘           │
        │                    │                    │
┌───────▼────────┐  ┌────────▼────────┐  ┌───────▼────────┐
│   Amazon S3    │  │   DynamoDB      │  │    Cognito     │
│  (Audio Files) │  │  (Ledger Data)  │  │  (Auth Store)  │
└───────┬────────┘  └────────┬────────┘  └────────────────┘
        │                    │
┌───────▼────────┐  ┌────────▼────────┐
│   Transcribe   │  │  Credit Score   │
│    Service     │  │     Lambda      │
└────────────────┘  └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   SageMaker     │
                    │   (Inventory    │
                    │   Prediction)   │
                    └─────────────────┘
```

### Component Interaction Flow

**Voice-to-Ledger Flow:**
1. Mobile app captures ambient audio → stores locally
2. Audio uploaded to S3 via presigned URL
3. S3 event triggers Transcribe service
4. Transcribe outputs text to S3
5. S3 event triggers Intent Extraction Lambda
6. Bedrock LLM extracts transaction JSON
7. Transaction Lambda validates and stores in DynamoDB
8. Credit Score Lambda recalculates Zuno Score
9. SNS sends notifications if thresholds met
10. Mobile app syncs updated ledger data

**Authentication Flow:**
1. User opens app → face capture
2. Biometric data sent to Auth Lambda
3. Cognito validates identity
4. JWT token returned to client
5. Token used for all subsequent API calls

**Offline Sync Flow:**
1. App detects network loss → switches to offline mode
2. Audio and transactions queued in AsyncStorage
3. Network restored → sync service activates
4. Queued items uploaded in priority order
5. Server responses update local state
6. Conflict resolution for duplicate transactions

## Components and Interfaces

### 1. Voice Capture Module (Mobile)

**Responsibilities:**
- Continuous ambient audio recording
- Local audio buffering
- Audio compression before upload
- Offline queue management

**Interfaces:**
```typescript
interface VoiceCaptureModule {
  startRecording(): Promise<void>;
  stopRecording(): Promise<void>;
  pauseRecording(): Promise<void>;
  getRecordingStatus(): RecordingStatus;
  uploadAudio(audioFile: AudioFile): Promise<UploadResult>;
}

interface AudioFile {
  id: string;
  filePath: string;
  duration: number;
  timestamp: Date;
  compressed: boolean;
}

interface RecordingStatus {
  isRecording: boolean;
  isPaused: boolean;
  currentDuration: number;
  bufferSize: number;
}
```

**Implementation Notes:**
- Use React Native Audio Recorder library
- Compress audio using AAC codec at 32kbps
- Maximum 5-minute segments to manage file size
- Store locally until network available

### 2. Audio Upload Lambda

**Responsibilities:**
- Generate presigned S3 URLs for audio upload
- Validate audio file metadata
- Trigger transcription pipeline
- Manage S3 lifecycle policies

**Interfaces:**
```typescript
interface AudioUploadRequest {
  userId: string;
  audioMetadata: {
    duration: number;
    timestamp: string;
    deviceId: string;
  };
}

interface AudioUploadResponse {
  uploadUrl: string;
  audioId: string;
  expiresIn: number;
}

async function generateUploadUrl(request: AudioUploadRequest): Promise<AudioUploadResponse>;
```

**AWS Services:**
- S3 for storage with 90-day lifecycle policy
- KMS for encryption at rest
- CloudWatch for logging

### 3. Transcription Service

**Responsibilities:**
- Convert audio to text
- Support Hinglish language
- Handle background noise
- Output timestamped transcripts

**Interfaces:**
```typescript
interface TranscriptionJob {
  audioId: string;
  s3Uri: string;
  languageCode: string;
}

interface TranscriptionResult {
  audioId: string;
  transcript: string;
  confidence: number;
  timestamps: Array<{word: string, start: number, end: number}>;
  status: 'completed' | 'failed';
}
```

**AWS Services:**
- Amazon Transcribe with custom vocabulary for Hindi terms
- S3 for input/output storage
- EventBridge for job completion events

### 4. Intent Extraction Lambda

**Responsibilities:**
- Parse transcribed text using LLM
- Extract transaction entities
- Classify transaction type
- Handle ambiguous cases

**Interfaces:**
```typescript
interface IntentExtractionRequest {
  audioId: string;
  transcript: string;
  userId: string;
}

interface TransactionIntent {
  type: 'sale' | 'credit' | 'payment' | 'expense';
  amount: number;
  confidence: number;
  itemDescription?: string;
  customerName?: string;
  timestamp: Date;
  requiresReview: boolean;
}

interface IntentExtractionResponse {
  audioId: string;
  transactions: TransactionIntent[];
  rawLLMOutput: string;
}

async function extractIntent(request: IntentExtractionRequest): Promise<IntentExtractionResponse>;
```

**LLM Prompt Template:**
```
You are analyzing a conversation from a small shop in India. Extract all financial transactions.

Transcript: {transcript}

For each transaction, identify:
- Type: sale, credit (udhaar), payment, or expense
- Amount in rupees
- Item description (if mentioned)
- Customer name (if mentioned)

Output as JSON array. If no transactions found, return empty array.
```

**AWS Services:**
- Amazon Bedrock (Claude or Llama model)
- Amazon Comprehend for PII detection
- DynamoDB for caching common patterns

### 5. Ledger Engine (Transaction Lambda)

**Responsibilities:**
- Validate transaction data
- Store transactions in DynamoDB
- Calculate running balances
- Detect duplicate transactions
- Trigger downstream events

**Interfaces:**
```typescript
interface Transaction {
  transactionId: string;
  userId: string;
  type: 'sale' | 'credit' | 'payment' | 'expense';
  amount: number;
  itemDescription?: string;
  customerName?: string;
  timestamp: Date;
  audioId?: string;
  source: 'voice' | 'manual' | 'digital_wallet';
  status: 'confirmed' | 'pending_review';
}

interface LedgerEntry {
  entryId: string;
  transaction: Transaction;
  runningBalance: number;
  createdAt: Date;
  updatedAt: Date;
}

interface LedgerQuery {
  userId: string;
  startDate?: Date;
  endDate?: Date;
  transactionType?: string;
  customerName?: string;
  limit?: number;
  lastEvaluatedKey?: string;
}

async function createTransaction(transaction: Transaction): Promise<LedgerEntry>;
async function queryLedger(query: LedgerQuery): Promise<{entries: LedgerEntry[], nextKey?: string}>;
async function updateTransaction(transactionId: string, updates: Partial<Transaction>): Promise<LedgerEntry>;
```

**DynamoDB Schema:**
```
Table: Transactions
Partition Key: userId (String)
Sort Key: timestamp (Number)
GSI1: transactionId (String) - for direct lookups
GSI2: userId + customerName - for customer-specific queries

Attributes:
- transactionId
- type
- amount
- itemDescription
- customerName
- audioId
- source
- status
- runningBalance
- createdAt
- updatedAt
```

### 6. Credit Scoring Engine Lambda

**Responsibilities:**
- Calculate Zuno Score (300-900 range)
- Analyze transaction patterns
- Track repayment behavior
- Generate credit reports

**Interfaces:**
```typescript
interface CreditScoreRequest {
  userId: string;
  triggerType: 'new_transaction' | 'scheduled' | 'on_demand';
}

interface ZunoScore {
  score: number; // 300-900
  factors: {
    transactionVolume: number;
    transactionRegularity: number;
    creditRepaymentRate: number;
    businessGrowth: number;
  };
  calculatedAt: Date;
  trend: 'improving' | 'stable' | 'declining';
}

interface CreditReport {
  userId: string;
  zunoScore: ZunoScore;
  summary: {
    totalTransactions: number;
    averageMonthlyRevenue: number;
    outstandingCredit: number;
    creditRepaymentRate: number;
  };
  generatedAt: Date;
}

async function calculateScore(request: CreditScoreRequest): Promise<ZunoScore>;
async function generateReport(userId: string): Promise<CreditReport>;
```

**Scoring Algorithm:**
```
Zuno Score = Base(300) + 
  TransactionVolume(0-200) + 
  Regularity(0-150) + 
  RepaymentRate(0-200) + 
  Growth(0-50)

TransactionVolume: Based on monthly transaction count (normalized)
Regularity: Consistency of daily transactions over 30 days
RepaymentRate: (Payments Received / Credit Given) * 200
Growth: Month-over-month revenue increase
```

### 7. Inventory Prediction Service

**Responsibilities:**
- Analyze sales patterns
- Predict stock depletion
- Generate restock alerts
- Learn from user behavior

**Interfaces:**
```typescript
interface InventoryPredictionRequest {
  userId: string;
  itemDescription: string;
}

interface StockPrediction {
  itemDescription: string;
  currentStock: number;
  predictedDepletionDate: Date;
  confidence: number;
  recommendedRestockQuantity: number;
}

interface InventoryAlert {
  userId: string;
  predictions: StockPrediction[];
  alertType: 'low_stock' | 'out_of_stock' | 'restock_recommendation';
}

async function predictInventory(request: InventoryPredictionRequest): Promise<StockPrediction>;
async function generateAlerts(userId: string): Promise<InventoryAlert[]>;
```

**AWS Services:**
- SageMaker for time-series forecasting model
- DynamoDB for historical sales data
- EventBridge for scheduled predictions (daily)

**ML Model:**
- Algorithm: DeepAR (time-series forecasting)
- Features: daily sales count, day of week, seasonality
- Training: Retrain weekly with new transaction data
- Inference: Batch predictions for all active items

### 8. Recovery Module (Udhaar Reminders)

**Responsibilities:**
- Track outstanding credit
- Send payment reminders
- Match payments to credit
- Generate recovery reports

**Interfaces:**
```typescript
interface CreditRecord {
  creditId: string;
  userId: string;
  customerName: string;
  customerPhone?: string;
  amount: number;
  dateGiven: Date;
  dueDate?: Date;
  amountPaid: number;
  amountOutstanding: number;
  status: 'outstanding' | 'partially_paid' | 'fully_paid';
  remindersSent: number;
  lastReminderDate?: Date;
}

interface ReminderRequest {
  creditId: string;
  reminderType: 'auto_7day' | 'auto_15day' | 'manual';
}

interface ReminderResult {
  creditId: string;
  sent: boolean;
  channel: 'sms' | 'whatsapp';
  sentAt: Date;
}

async function trackCredit(transaction: Transaction): Promise<CreditRecord>;
async function sendReminder(request: ReminderRequest): Promise<ReminderResult>;
async function recordPayment(creditId: string, paymentAmount: number): Promise<CreditRecord>;
```

**AWS Services:**
- Amazon SNS for SMS delivery
- DynamoDB for credit tracking
- EventBridge for scheduled reminders (daily scan)

### 9. Biometric Authentication Module

**Responsibilities:**
- Face recognition for login
- Secure biometric storage
- Fallback PIN authentication
- Session management

**Interfaces:**
```typescript
interface BiometricRegistration {
  userId: string;
  faceData: string; // Base64 encoded
  deviceId: string;
}

interface BiometricAuthRequest {
  faceData: string;
  deviceId: string;
}

interface AuthResponse {
  success: boolean;
  userId?: string;
  token?: string;
  expiresIn?: number;
  fallbackRequired?: boolean;
}

async function registerBiometric(registration: BiometricRegistration): Promise<{success: boolean}>;
async function authenticateWithBiometric(request: BiometricAuthRequest): Promise<AuthResponse>;
async function authenticateWithPIN(userId: string, pin: string): Promise<AuthResponse>;
```

**AWS Services:**
- Amazon Rekognition for face comparison
- Cognito for user management and JWT tokens
- KMS for encrypting biometric templates
- DynamoDB for storing face IDs

**Security Considerations:**
- Store only face embeddings, not raw images
- Encrypt embeddings with KMS
- Implement rate limiting (3 attempts per 5 minutes)
- JWT tokens expire after 24 hours

### 10. Digital Wallet Integration

**Responsibilities:**
- Generate UPI payment links
- Track digital payments
- Reconcile with voice transactions
- Prevent duplicate entries

**Interfaces:**
```typescript
interface PaymentLinkRequest {
  userId: string;
  amount: number;
  description: string;
  customerPhone?: string;
}

interface PaymentLink {
  linkId: string;
  upiUrl: string;
  qrCode: string; // Base64 PNG
  amount: number;
  expiresAt: Date;
}

interface DigitalPayment {
  paymentId: string;
  userId: string;
  amount: number;
  source: 'upi' | 'paytm' | 'phonepe';
  transactionRef: string;
  timestamp: Date;
  status: 'success' | 'pending' | 'failed';
}

async function generatePaymentLink(request: PaymentLinkRequest): Promise<PaymentLink>;
async function recordDigitalPayment(payment: DigitalPayment): Promise<LedgerEntry>;
async function reconcilePayments(userId: string, date: Date): Promise<{duplicates: number, reconciled: number}>;
```

**Integration:**
- Use UPI deep links for payment initiation
- Webhook endpoint for payment confirmations
- Deduplication logic: match amount + timestamp within 5-minute window

### 11. Notification Service

**Responsibilities:**
- Send push notifications
- Send SMS alerts
- Manage notification preferences
- Track delivery status

**Interfaces:**
```typescript
interface NotificationRequest {
  userId: string;
  type: 'stock_alert' | 'credit_reminder' | 'score_update' | 'system';
  title: string;
  message: string;
  data?: Record<string, any>;
  channels: Array<'push' | 'sms'>;
}

interface NotificationPreferences {
  userId: string;
  stockAlerts: boolean;
  creditReminders: boolean;
  scoreUpdates: boolean;
  systemNotifications: boolean;
  preferredChannel: 'push' | 'sms' | 'both';
}

async function sendNotification(request: NotificationRequest): Promise<{sent: boolean, messageId: string}>;
async function updatePreferences(prefs: NotificationPreferences): Promise<void>;
```

**AWS Services:**
- Amazon SNS for push notifications and SMS
- DynamoDB for preferences storage
- CloudWatch for delivery tracking

## Data Models

### User Profile
```typescript
interface UserProfile {
  userId: string;
  phoneNumber: string;
  name: string;
  businessName: string;
  businessType: 'kirana' | 'street_vendor' | 'retail';
  location: {
    city: string;
    state: string;
    pincode: string;
  };
  language: 'hi' | 'en' | 'ta' | 'te' | 'mr';
  registeredAt: Date;
  lastActiveAt: Date;
  deviceId: string;
  faceId?: string; // Rekognition face ID
  pinHash?: string;
  notificationPreferences: NotificationPreferences;
  subscriptionStatus: 'active' | 'inactive';
}
```

### Transaction
```typescript
interface Transaction {
  transactionId: string;
  userId: string;
  type: 'sale' | 'credit' | 'payment' | 'expense';
  amount: number;
  itemDescription?: string;
  customerName?: string;
  customerPhone?: string;
  timestamp: Date;
  audioId?: string;
  source: 'voice' | 'manual' | 'digital_wallet';
  status: 'confirmed' | 'pending_review';
  confidence?: number;
  metadata: {
    deviceId: string;
    location?: {lat: number, lon: number};
    reviewedBy?: string;
    reviewedAt?: Date;
  };
}
```

### Credit Record
```typescript
interface CreditRecord {
  creditId: string;
  userId: string;
  customerName: string;
  customerPhone?: string;
  originalAmount: number;
  amountPaid: number;
  amountOutstanding: number;
  dateGiven: Date;
  dueDate?: Date;
  status: 'outstanding' | 'partially_paid' | 'fully_paid' | 'written_off';
  payments: Array<{
    paymentId: string;
    amount: number;
    date: Date;
  }>;
  reminders: Array<{
    sentAt: Date;
    type: 'auto_7day' | 'auto_15day' | 'manual';
    delivered: boolean;
  }>;
}
```

### Zuno Score Record
```typescript
interface ZunoScoreRecord {
  userId: string;
  score: number;
  calculatedAt: Date;
  factors: {
    transactionVolume: number;
    transactionRegularity: number;
    creditRepaymentRate: number;
    businessGrowth: number;
  };
  trend: 'improving' | 'stable' | 'declining';
  history: Array<{
    score: number;
    date: Date;
  }>;
}
```

### Inventory Item
```typescript
interface InventoryItem {
  itemId: string;
  userId: string;
  itemDescription: string;
  normalizedName: string; // For matching variations
  currentStock?: number;
  salesHistory: Array<{
    date: Date;
    quantitySold: number;
  }>;
  predictions: {
    depletionDate?: Date;
    confidence: number;
    recommendedRestock: number;
    lastPredicted: Date;
  };
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Audio Encryption at Rest
*For any* audio file captured by the system, when stored in S3, the file SHALL be encrypted using AWS KMS encryption.
**Validates: Requirements 4.2**

### Property 2: Voice Capture Continuity Across App States
*For any* sequence of app state transitions (foreground, background, paused), the Voice_Capture_Module SHALL maintain recording state correctly without data loss.
**Validates: Requirements 1.2, 1.5**

### Property 3: Audio Storage Latency
*For any* captured audio segment, the time from capture completion to encrypted storage SHALL be less than 5 seconds.
**Validates: Requirements 1.3**

### Property 4: Offline Audio Buffering and Sync
*For any* audio captured during network unavailability, the system SHALL buffer it locally and successfully sync all buffered audio when connectivity is restored.
**Validates: Requirements 1.4, 11.1, 11.2**

### Property 5: Transcription Latency
*For any* audio file submitted for transcription, the Transcription_Service SHALL complete processing and return results within 10 seconds.
**Validates: Requirements 2.1**

### Property 6: Transcription Retry Logic
*For any* transcription failure, the system SHALL retry up to 3 times before notifying the user, and SHALL log each attempt.
**Validates: Requirements 2.3, 20.1**

### Property 7: Transcription Data Integrity
*For any* completed transcription, the stored result SHALL include transcript text, timestamp, and audio reference ID.
**Validates: Requirements 2.4**

### Property 8: Transaction Type Classification
*For any* transcribed text containing transaction keywords, the Intent_Extractor SHALL correctly identify the transaction type (sale, credit, payment, expense).
**Validates: Requirements 3.1**

### Property 9: Transaction Field Extraction Completeness
*For any* identified transaction, the Intent_Extractor SHALL extract and output structured JSON containing transaction type, amount, and optional fields (item description, customer name).
**Validates: Requirements 3.2, 3.3, 5.2**

### Property 10: Empty Transaction Handling
*For any* transcribed text containing no transaction information, the Intent_Extractor SHALL return an empty result array without creating ledger entries.
**Validates: Requirements 3.4**

### Property 11: Multiple Transaction Extraction
*For any* conversation containing N distinct transactions, the Intent_Extractor SHALL produce exactly N separate transaction JSON objects.
**Validates: Requirements 3.5**

### Property 12: Ambiguous Amount Flagging
*For any* transaction with confidence score below 0.7, the system SHALL flag the entry with requiresReview=true.
**Validates: Requirements 3.6, 20.2**

### Property 13: PII Detection
*For any* transcribed text processed, the system SHALL detect and flag personally identifiable information using Amazon Comprehend.
**Validates: Requirements 4.1**

### Property 14: Ledger Entry Creation Latency
*For any* valid transaction JSON produced by Intent_Extractor, the Ledger_Engine SHALL create a ledger entry within 2 seconds.
**Validates: Requirements 5.1**

### Property 15: Running Balance Accuracy
*For any* user's ledger, the running balance SHALL equal the sum of all sales and payments minus all expenses and credits.
**Validates: Requirements 5.4**

### Property 16: Ledger Query Ordering
*For any* ledger query without explicit sorting, transactions SHALL be returned in reverse chronological order (newest first).
**Validates: Requirements 5.5**

### Property 17: Ledger Filtering Correctness
*For any* ledger query with filters (date range, customer name, transaction type), all returned entries SHALL match the filter criteria exactly.
**Validates: Requirements 5.6**

### Property 18: Credit Score Recalculation Latency
*For any* new transaction recorded, the Credit_Scoring_Engine SHALL recalculate the Zuno_Score within 5 seconds.
**Validates: Requirements 6.1**

### Property 19: Credit Score Bounds
*For any* calculated Zuno_Score, the value SHALL be between 300 and 900 inclusive.
**Validates: Requirements 6.3**

### Property 20: Credit Score Factor Sensitivity
*For any* user, if transaction volume increases by 20% while other factors remain constant, the Zuno_Score SHALL increase.
**Validates: Requirements 6.2**

### Property 21: Credit Score API Response Completeness
*For any* Financial_Institution API request for Zuno_Score, the response SHALL include the score value and transaction summary with volume, frequency, and repayment rate.
**Validates: Requirements 6.4, 18.3**

### Property 22: Inventory Prediction Generation
*For any* item with at least 30 days of sales history, the Inventory_Predictor SHALL generate a stock prediction with depletion date and confidence score.
**Validates: Requirements 7.2**

### Property 23: Stock Alert Triggering
*For any* item with predicted depletion within 3 days, the system SHALL send a stock alert notification to the user.
**Validates: Requirements 7.3**

### Property 24: Fast-Moving Items Ranking
*For any* dashboard request, the system SHALL display the top 10 items sorted by sales velocity (quantity sold per day) in descending order.
**Validates: Requirements 7.5**

### Property 25: Credit Tracking Creation
*For any* transaction with type='credit', the Recovery_Module SHALL create a CreditRecord with outstanding amount equal to transaction amount.
**Validates: Requirements 8.1**

### Property 26: Payment Matching and Balance Update
*For any* payment recorded for a customer with outstanding credit, the Recovery_Module SHALL reduce the outstanding amount by the payment amount.
**Validates: Requirements 8.4**

### Property 27: Biometric Authentication Latency
*For any* biometric authentication attempt with valid face data, the authentication SHALL complete within 3 seconds.
**Validates: Requirements 9.2**

### Property 28: Biometric Template Encryption
*For any* stored biometric template, the data SHALL be encrypted using AWS KMS before storage in DynamoDB.
**Validates: Requirements 9.4**

### Property 29: Digital Payment Ledger Integration
*For any* digital payment received via UPI/wallet, the Digital_Wallet SHALL automatically create a corresponding ledger entry with source='digital_wallet'.
**Validates: Requirements 10.1**

### Property 30: Digital Payment History Completeness
*For any* user's payment history query, all digital transactions SHALL be returned with accurate timestamps and amounts.
**Validates: Requirements 10.3**

### Property 31: Payment Deduplication
*For any* digital payment, if a voice-captured transaction exists with matching amount and timestamp within 5 minutes, the system SHALL mark one as duplicate and not double-count.
**Validates: Requirements 10.4**

### Property 32: Combined Payment Totals Accuracy
*For any* dashboard display, the total revenue SHALL equal the sum of cash transactions plus digital wallet transactions minus any duplicates.
**Validates: Requirements 10.5, 14.1**

### Property 33: Offline Mode Indicator
*For any* network connectivity loss, the system SHALL display an offline mode indicator in the UI within 2 seconds.
**Validates: Requirements 11.3**

### Property 34: Offline Ledger Access
*For any* previously synced ledger entry, the user SHALL be able to view it while offline without errors.
**Validates: Requirements 11.4**

### Property 35: Sync Prioritization
*For any* sync operation with limited bandwidth, transaction data SHALL be transmitted before audio files.
**Validates: Requirements 11.5**

### Property 36: Audio Compression Ratio
*For any* audio file, compression before upload SHALL reduce file size by at least 50% compared to uncompressed format.
**Validates: Requirements 12.1**

### Property 37: Network-Aware Upload Deferral
*For any* non-critical upload (audio files, analytics) when on mobile data, the system SHALL defer the upload until WiFi connectivity is detected.
**Validates: Requirements 12.3**

### Property 38: Data Usage Tracking Accuracy
*For any* data transmitted by the app, the usage statistics SHALL accurately reflect the total bytes sent and received within 5% margin.
**Validates: Requirements 12.4**

### Property 39: Sync Configuration Persistence
*For any* user configuration change (sync frequency, data limits), the settings SHALL be persisted and applied to all subsequent sync operations.
**Validates: Requirements 12.5, 17.4**

### Property 40: Language Preference Persistence
*For any* language selection by the user, the preference SHALL be persisted and applied across all screens and app restarts.
**Validates: Requirements 13.2**

### Property 41: Dashboard Calculation Accuracy
*For any* dashboard view, the displayed sales, expenses, net profit, and outstanding credit SHALL match the aggregated ledger data exactly.
**Validates: Requirements 14.1, 14.2, 14.3, 14.4**

### Property 42: Ledger Export Data Integrity
*For any* ledger export (PDF or CSV), the exported file SHALL contain all transactions from the selected date range with accurate amounts and timestamps.
**Validates: Requirements 14.5**

### Property 43: API Authorization Enforcement
*For any* API endpoint request without valid authentication token, the system SHALL return 401 Unauthorized and deny access.
**Validates: Requirements 15.1**

### Property 44: Comprehensive Audit Logging
*For any* authentication attempt, data access request, or critical error, the system SHALL create a log entry in CloudWatch with timestamp, user ID, and action details.
**Validates: Requirements 15.2, 18.5, 20.4**

### Property 45: API Rate Limiting
*For any* API endpoint, requests exceeding 100 per minute from a single user SHALL be throttled with 429 Too Many Requests response.
**Validates: Requirements 15.4**

### Property 46: Transcription Performance SLA
*For any* batch of 100 transcription requests, at least 95 SHALL complete within 10 seconds.
**Validates: Requirements 16.1**

### Property 47: Cache Hit Reduction
*For any* frequently accessed ledger query (same user, same date range within 5 minutes), the second request SHALL be served from cache without database call.
**Validates: Requirements 16.5**

### Property 48: Alert Notification Delivery
*For any* triggered alert (stock, score update, large credit), the system SHALL send a notification via SNS within 10 seconds.
**Validates: Requirements 17.1, 17.2, 17.3**

### Property 49: Consent-Based Data Sharing
*For any* Financial_Institution API request for user data, if user consent is not recorded, the system SHALL return 403 Forbidden and deny access.
**Validates: Requirements 18.2**

### Property 50: Error Recovery Queueing
*For any* failed ledger save operation, the system SHALL queue the transaction for retry and alert the user after 3 failed attempts.
**Validates: Requirements 20.3**

### Property 51: Localized Error Messages
*For any* critical error displayed to the user, the error message SHALL be in the user's selected language preference.
**Validates: Requirements 20.5**


## Error Handling

### Error Categories and Strategies

**1. Network Errors**
- **Scenario**: API calls fail due to connectivity issues
- **Strategy**: Implement exponential backoff retry (3 attempts with 2s, 4s, 8s delays)
- **User Experience**: Show offline indicator, queue operations locally, auto-sync when online
- **Logging**: Log network errors with request details to CloudWatch

**2. Transcription Errors**
- **Scenario**: Audio quality too poor, unsupported language, service timeout
- **Strategy**: Retry up to 3 times, flag for manual review if all attempts fail
- **User Experience**: Silent retry, notify user only after 3 failures with option to re-record
- **Logging**: Log audio metadata, error type, and retry attempts

**3. Intent Extraction Errors**
- **Scenario**: LLM returns invalid JSON, low confidence extraction, ambiguous amounts
- **Strategy**: Validate JSON schema, flag low-confidence transactions for review
- **User Experience**: Show flagged transactions in review queue with original audio playback
- **Logging**: Log LLM input/output, confidence scores, and validation errors

**4. Database Errors**
- **Scenario**: DynamoDB throttling, write failures, conditional check failures
- **Strategy**: Implement retry with exponential backoff, use DynamoDB on-demand for auto-scaling
- **User Experience**: Queue failed writes locally, show sync status, retry automatically
- **Logging**: Log table name, operation type, error code, and retry count

**5. Authentication Errors**
- **Scenario**: Biometric match failure, token expiration, invalid credentials
- **Strategy**: Allow 3 biometric attempts, fallback to PIN, refresh tokens automatically
- **User Experience**: Clear error messages, smooth fallback to PIN, re-authentication prompt
- **Logging**: Log auth attempts (without sensitive data), failure reasons, fallback triggers

**6. Payment Integration Errors**
- **Scenario**: UPI timeout, payment gateway errors, webhook failures
- **Strategy**: Implement idempotent payment handling, verify payment status via polling
- **User Experience**: Show payment pending status, auto-verify after 30 seconds, manual refresh option
- **Logging**: Log payment IDs, gateway responses, verification attempts

**7. Data Validation Errors**
- **Scenario**: Invalid transaction amounts, missing required fields, data type mismatches
- **Strategy**: Validate at API gateway level, return 400 Bad Request with detailed error messages
- **User Experience**: Show field-specific error messages in user's language
- **Logging**: Log validation failures with request payload (sanitized)

**8. Service Quota Errors**
- **Scenario**: Lambda concurrent execution limit, Transcribe job limit, Bedrock throttling
- **Strategy**: Implement request queuing, use SQS for buffering, monitor quotas with CloudWatch alarms
- **User Experience**: Show "processing" status, queue position if available
- **Logging**: Log quota errors, queue depth, processing delays

### Error Response Format

All API errors follow consistent JSON structure:
```json
{
  "error": {
    "code": "TRANSCRIPTION_FAILED",
    "message": "Unable to process audio after 3 attempts",
    "details": {
      "audioId": "abc123",
      "attempts": 3,
      "lastError": "Audio quality too low"
    },
    "userMessage": "हम आपकी ऑडियो को समझ नहीं पाए। कृपया फिर से कोशिश करें।",
    "retryable": true,
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Circuit Breaker Pattern

Implement circuit breakers for external service calls:
- **Closed State**: Normal operation, all requests pass through
- **Open State**: After 5 consecutive failures, stop sending requests for 60 seconds
- **Half-Open State**: After timeout, allow 1 test request to check if service recovered

Applied to:
- Amazon Transcribe calls
- Amazon Bedrock LLM calls
- Payment gateway webhooks
- SMS notification service

### Graceful Degradation

**When Transcribe is unavailable:**
- Queue audio files locally
- Show "processing delayed" message
- Process queue when service recovers

**When Bedrock is unavailable:**
- Fall back to rule-based intent extraction for simple patterns
- Flag all transactions for review
- Reprocess with LLM when service recovers

**When DynamoDB is throttled:**
- Use local SQLite cache for reads
- Queue writes with SQS
- Show "syncing" indicator

**When SNS is unavailable:**
- Queue notifications locally
- Display in-app notification center
- Retry delivery when service recovers


## Testing Strategy

### Dual Testing Approach

Zuno requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
- Specific transaction parsing examples (₹50 chai, ₹200 udhaar)
- Edge cases (zero amounts, negative numbers, special characters)
- Error conditions (network failures, invalid JSON, missing fields)
- Integration points (S3 upload, DynamoDB writes, SNS notifications)

**Property-Based Tests**: Verify