# Requirements Document: Zuno Financial Assistant

## Introduction

Zuno is a Zero-Touch AI financial assistant designed for micro-entrepreneurs in India, specifically targeting kirana shop owners and street vendors who are credit invisible. The system passively listens to real-world shop conversations in Hinglish and automatically converts transactions into a verified digital ledger without requiring manual data entry. By creating digital financial records, Zuno enables these entrepreneurs to access formal credit and financial services while maintaining a low-friction, voice-first user experience suitable for low-literacy users.

**Theme Alignment**: This solution empowers underserved entrepreneurs by creating financial identity through AI-generated records, improving access to credit and economic participation. By providing a digital financial footprint for credit-invisible micro-entrepreneurs, Zuno bridges the gap between informal commerce and formal financial systems, enabling economic mobility for millions of small business owners across India.

## Glossary

- **Zuno_System**: The complete AI financial assistant platform including mobile app and backend services
- **Voice_Capture_Module**: Component that records ambient audio from shop environment
- **Transcription_Service**: AWS service that converts audio to text
- **Intent_Extractor**: LLM-powered component that identifies transaction details from transcribed text
- **Ledger_Engine**: Component that stores and manages transaction records
- **Credit_Scoring_Engine**: Component that calculates Zuno Score based on transaction history
- **Inventory_Predictor**: ML model that forecasts stock needs
- **Recovery_Module**: Component that sends payment reminders for outstanding credit
- **Biometric_Auth**: Face recognition authentication system
- **Digital_Wallet**: Component managing digital payment integration
- **User**: Micro-entrepreneur (kirana shop owner or street vendor)
- **Customer**: Person purchasing from the User
- **Financial_Institution**: Bank or lending partner accessing credit scores
- **Hinglish**: Mixed Hindi-English conversational language
- **Udhaar**: Hindi term for credit/outstanding payment
- **Kirana**: Small neighborhood retail store
- **PII**: Personally Identifiable Information
- **Transaction**: A sale, credit, payment, or expense event
- **Zuno_Score**: Micro-credit rating calculated by the system

## Requirements

### Requirement 1: Passive Voice Capture

**User Story:** As a kirana shop owner, I want the system to automatically listen to my shop conversations, so that I don't have to manually type transaction details.

#### Acceptance Criteria

1. WHEN the User opens the Zuno mobile app, THE Voice_Capture_Module SHALL begin recording ambient audio continuously
2. WHILE the app is in foreground or background mode, THE Voice_Capture_Module SHALL maintain audio capture without interruption
3. WHEN audio is captured, THE Zuno_System SHALL store raw audio files in encrypted format within 5 seconds
4. WHEN network connectivity is unavailable, THE Voice_Capture_Module SHALL buffer audio locally and sync when connection is restored
5. WHEN the User pauses recording, THE Voice_Capture_Module SHALL stop audio capture immediately and preserve existing recordings

### Requirement 2: Speech-to-Text Transcription

**User Story:** As a system, I need to convert spoken Hinglish conversations into text, so that I can extract transaction information.

#### Acceptance Criteria

1. WHEN audio is captured, THE Transcription_Service SHALL process the audio and generate text transcription within 10 seconds
2. THE Transcription_Service SHALL support Hinglish language mixing (Hindi and English)
3. WHEN transcription fails due to poor audio quality, THE Zuno_System SHALL log the error and retry up to 3 times
4. WHEN transcription is complete, THE Zuno_System SHALL store the transcribed text with timestamp and audio reference
5. THE Transcription_Service SHALL handle background noise and multiple speakers in shop environment

### Requirement 3: Transaction Intent Extraction

**User Story:** As a system, I need to identify transaction details from conversational text, so that I can create accurate ledger entries.

#### Acceptance Criteria

1. WHEN transcribed text is available, THE Intent_Extractor SHALL analyze the text and identify transaction type (sale, credit, payment, expense)
2. WHEN a transaction is identified, THE Intent_Extractor SHALL extract amount, item description, customer name, and transaction type
3. WHEN extraction is complete, THE Intent_Extractor SHALL output structured JSON containing all transaction fields
4. IF the transcribed text contains no transaction information, THEN THE Intent_Extractor SHALL return empty result without creating ledger entry
5. WHEN multiple transactions are mentioned in one conversation, THE Intent_Extractor SHALL create separate JSON objects for each transaction
6. THE Intent_Extractor SHALL handle ambiguous amounts by flagging entries for User review

### Requirement 4: PII Detection and Privacy

**User Story:** As a user, I want my customer data to be protected, so that privacy is maintained and regulations are followed.

#### Acceptance Criteria

1. WHEN transcribed text is processed, THE Zuno_System SHALL detect and flag PII using Amazon Comprehend
2. THE Zuno_System SHALL encrypt all audio files using AWS KMS before storage
3. THE Zuno_System SHALL encrypt all ledger data at rest in DynamoDB
4. WHEN data is transmitted, THE Zuno_System SHALL use TLS 1.3 encryption for all API calls
5. THE Zuno_System SHALL retain audio files for maximum 90 days and then automatically delete them

### Requirement 5: Digital Ledger Management

**User Story:** As a kirana shop owner, I want all my transactions automatically recorded in a digital ledger, so that I have accurate financial records without manual work.

#### Acceptance Criteria

1. WHEN the Intent_Extractor produces transaction JSON, THE Ledger_Engine SHALL create a new ledger entry within 2 seconds
2. THE Ledger_Engine SHALL store transaction date, time, type, amount, item description, customer name, and payment status
3. WHEN a ledger entry is created, THE Ledger_Engine SHALL assign a unique transaction ID
4. THE Ledger_Engine SHALL maintain running balance calculations for cash and credit transactions
5. WHEN the User views the ledger, THE Zuno_System SHALL display transactions in reverse chronological order
6. THE Ledger_Engine SHALL support filtering by date range, customer name, and transaction type

### Requirement 6: Zuno Score Calculation

**User Story:** As a financial institution, I want to access a micro-credit score for vendors, so that I can make informed lending decisions.

#### Acceptance Criteria

1. WHEN a new transaction is recorded, THE Credit_Scoring_Engine SHALL recalculate the Zuno_Score within 5 seconds
2. THE Credit_Scoring_Engine SHALL consider transaction volume, regularity, credit repayment history, and business growth trends
3. THE Zuno_Score SHALL be a numeric value between 300 and 900
4. WHEN a Financial_Institution requests a Zuno_Score, THE Zuno_System SHALL provide the score with supporting transaction summary
5. THE Credit_Scoring_Engine SHALL update scores daily at minimum, even without new transactions

### Requirement 7: Smart Inventory Prediction

**User Story:** As a kirana shop owner, I want to receive alerts when I need to restock items, so that I never run out of popular products.

#### Acceptance Criteria

1. WHEN transaction history reaches 30 days, THE Inventory_Predictor SHALL begin generating stock predictions
2. THE Inventory_Predictor SHALL analyze sales patterns and predict when items will run out
3. WHEN predicted stock depletion is within 3 days, THE Zuno_System SHALL send a stock alert notification
4. THE Inventory_Predictor SHALL learn from User restocking behavior to improve predictions
5. THE Zuno_System SHALL display top 10 fast-moving items in the dashboard

### Requirement 8: Automated Udhaar Recovery

**User Story:** As a kirana shop owner, I want automatic reminders sent to customers with outstanding credit, so that I can recover payments without awkward conversations.

#### Acceptance Criteria

1. WHEN a credit transaction is recorded, THE Recovery_Module SHALL track the outstanding amount and customer identifier
2. WHEN credit remains unpaid for 7 days, THE Recovery_Module SHALL send a polite reminder message via SMS
3. WHEN credit remains unpaid for 15 days, THE Recovery_Module SHALL send a second reminder message
4. WHEN a payment is recorded, THE Recovery_Module SHALL match it to outstanding credit and update the balance
5. THE Recovery_Module SHALL support manual triggering of reminder messages by the User

### Requirement 9: Face-First Biometric Authentication

**User Story:** As a low-literacy vendor, I want to log in using my face instead of passwords, so that I can access the app easily.

#### Acceptance Criteria

1. WHEN the User first registers, THE Biometric_Auth SHALL capture and store facial biometric data securely
2. WHEN the User opens the app, THE Biometric_Auth SHALL authenticate using facial recognition within 3 seconds
3. IF facial recognition fails after 3 attempts, THEN THE Biometric_Auth SHALL fall back to PIN authentication
4. THE Biometric_Auth SHALL store biometric templates encrypted using AWS KMS
5. THE Biometric_Auth SHALL work in varying lighting conditions typical of shop environments

### Requirement 10: Digital Wallet Integration

**User Story:** As a vendor, I want to accept and track digital payments, so that I can serve customers who prefer UPI and digital wallets.

#### Acceptance Criteria

1. WHEN a digital payment is received, THE Digital_Wallet SHALL automatically create a ledger entry
2. THE Digital_Wallet SHALL support UPI payment links and QR codes
3. WHEN the User requests payment history, THE Digital_Wallet SHALL display all digital transactions with timestamps
4. THE Digital_Wallet SHALL reconcile digital payments with voice-captured transactions to avoid duplicates
5. THE Zuno_System SHALL display combined cash and digital payment totals in the dashboard

### Requirement 11: Offline-First Operation

**User Story:** As a vendor in an area with poor connectivity, I want the app to work offline, so that I can continue recording transactions without internet.

#### Acceptance Criteria

1. WHEN network connectivity is lost, THE Zuno_System SHALL continue capturing audio and storing it locally
2. WHEN network connectivity is restored, THE Zuno_System SHALL automatically sync all pending audio files and transactions
3. THE Zuno_System SHALL display offline mode indicator in the UI when disconnected
4. WHEN operating offline, THE Zuno_System SHALL allow viewing of previously synced ledger entries
5. THE Zuno_System SHALL prioritize sync of transaction data over audio files when bandwidth is limited

### Requirement 12: Low Bandwidth Optimization

**User Story:** As a vendor with limited mobile data, I want the app to use minimal bandwidth, so that I can afford to use it regularly.

#### Acceptance Criteria

1. THE Zuno_System SHALL compress audio files before upload to reduce bandwidth usage by at least 50%
2. THE Zuno_System SHALL use delta sync to transmit only changed ledger data
3. WHEN on mobile data, THE Zuno_System SHALL defer non-critical uploads until WiFi is available
4. THE Zuno_System SHALL provide data usage statistics in the settings menu
5. THE Zuno_System SHALL allow the User to configure sync frequency and data usage limits

### Requirement 13: Multi-Language Support

**User Story:** As a vendor who speaks regional languages, I want the UI in my preferred language, so that I can understand and use the app easily.

#### Acceptance Criteria

1. THE Zuno_System SHALL support UI languages including Hindi, English, Tamil, Telugu, and Marathi
2. WHEN the User selects a language, THE Zuno_System SHALL persist the preference and apply it across all screens
3. THE Zuno_System SHALL use simple icons and visual indicators to minimize text dependency
4. THE Zuno_System SHALL support voice commands in the User's selected language
5. THE Zuno_System SHALL provide audio tutorials in regional languages for first-time users

### Requirement 14: Dashboard and Analytics

**User Story:** As a vendor, I want to see my daily sales, expenses, and profit at a glance, so that I understand my business performance.

#### Acceptance Criteria

1. WHEN the User opens the dashboard, THE Zuno_System SHALL display today's total sales, expenses, and net profit
2. THE Zuno_System SHALL display weekly and monthly trends with simple bar charts
3. THE Zuno_System SHALL show total outstanding credit (udhaar) prominently
4. THE Zuno_System SHALL display the current Zuno_Score with visual indicator (good/fair/poor)
5. THE Zuno_System SHALL provide export functionality to download ledger as PDF or CSV

### Requirement 15: Security and Compliance

**User Story:** As a system administrator, I want the platform to meet security and regulatory standards, so that user data is protected and compliance is maintained.

#### Acceptance Criteria

1. THE Zuno_System SHALL implement role-based access control for all API endpoints
2. THE Zuno_System SHALL log all authentication attempts and flag suspicious activity
3. THE Zuno_System SHALL comply with RBI guidelines for digital lending and data storage
4. THE Zuno_System SHALL implement rate limiting on all API endpoints to prevent abuse
5. THE Zuno_System SHALL conduct automated security scans on all Lambda functions before deployment

### Requirement 16: Scalability and Performance

**User Story:** As a platform operator, I want the system to handle growing user base efficiently, so that performance remains consistent as we scale.

#### Acceptance Criteria

1. THE Zuno_System SHALL process transcription requests with average latency under 10 seconds for 95th percentile
2. THE Zuno_System SHALL auto-scale Lambda functions based on request volume
3. THE Zuno_System SHALL handle at least 10,000 concurrent users without degradation
4. THE Zuno_System SHALL use DynamoDB on-demand pricing to scale read/write capacity automatically
5. THE Zuno_System SHALL implement caching for frequently accessed ledger data to reduce database load

### Requirement 17: Alert and Notification System

**User Story:** As a vendor, I want to receive timely alerts about important events, so that I can take action when needed.

#### Acceptance Criteria

1. WHEN a stock alert is triggered, THE Zuno_System SHALL send a push notification to the User's mobile device
2. WHEN the Zuno_Score increases significantly, THE Zuno_System SHALL notify the User with congratulatory message
3. WHEN a large credit transaction is recorded, THE Zuno_System SHALL send confirmation notification
4. THE Zuno_System SHALL allow the User to configure notification preferences for each alert type
5. THE Zuno_System SHALL use Amazon SNS to deliver notifications reliably

### Requirement 18: Financial Institution Integration

**User Story:** As a financial institution, I want to access verified transaction data and credit scores via API, so that I can offer loans to qualified vendors.

#### Acceptance Criteria

1. THE Zuno_System SHALL provide REST API endpoints for Financial_Institutions to query Zuno_Scores
2. WHEN a Financial_Institution requests data, THE Zuno_System SHALL require User consent before sharing
3. THE Zuno_System SHALL provide transaction summary reports including volume, frequency, and repayment history
4. THE Zuno_System SHALL implement OAuth 2.0 authentication for Financial_Institution API access
5. THE Zuno_System SHALL log all data access requests for audit purposes

### Requirement 19: Onboarding and User Education

**User Story:** As a first-time user with low digital literacy, I want simple guided setup, so that I can start using the app without confusion.

#### Acceptance Criteria

1. WHEN the User first installs the app, THE Zuno_System SHALL provide a 3-step visual onboarding flow
2. THE Zuno_System SHALL use voice narration to explain each feature during onboarding
3. THE Zuno_System SHALL demonstrate voice capture with a sample transaction during setup
4. THE Zuno_System SHALL allow skipping onboarding for experienced users
5. THE Zuno_System SHALL provide in-app help videos accessible from the settings menu

### Requirement 20: Error Handling and Recovery

**User Story:** As a system, I need to handle errors gracefully, so that users experience minimal disruption and data is not lost.

#### Acceptance Criteria

1. WHEN transcription fails, THE Zuno_System SHALL retry automatically and notify the User only after 3 failed attempts
2. WHEN intent extraction produces low-confidence results, THE Zuno_System SHALL flag the transaction for User review
3. IF a ledger entry fails to save, THEN THE Zuno_System SHALL queue it for retry and alert the User
4. THE Zuno_System SHALL maintain error logs in CloudWatch for debugging and monitoring
5. WHEN a critical error occurs, THE Zuno_System SHALL display user-friendly error messages in the User's selected language

## Success Metrics

- 80% reduction in manual data entry time for vendors
- 90% transaction capture accuracy from voice
- 50,000 active users within 6 months
- 70% of users achieve Zuno Score above 600 within 3 months
- 30% of users access formal credit within 6 months
- Average app session time under 2 minutes (indicating passive usage)
- 95% user retention after 30 days
- Average cost per user under ₹10 per month

## Constraints

- Must operate on low-end Android devices (Android 8.0+)
- Must function with 2G/3G network speeds
- Must support devices with 2GB RAM minimum
- Audio processing must complete within 15 seconds end-to-end
- Total AWS infrastructure cost must remain under $0.10 per user per month at scale
- Must comply with RBI digital lending guidelines
- Must support offline operation for at least 24 hours
- Must handle Hinglish with at least 85% transcription accuracy
