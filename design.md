# Design Document: Vani-Jan Sahayak (वाणी-जन सहायक)

## Overview

Vani-Jan Sahayak is a serverless, voice-first AI assistant that enables rural Indian citizens to access government welfare services through WhatsApp using natural voice conversations in regional dialects. The system architecture is built entirely on AWS serverless services to achieve zero idle costs and automatic scaling while maintaining a target cost of ₹6.50 per user per month.

The design follows an event-driven architecture where WhatsApp messages trigger Lambda functions that orchestrate speech processing, natural language understanding, document verification, and response generation. All components are stateless and communicate through managed AWS services, ensuring high availability and cost efficiency.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User via WhatsApp] --> WA[WhatsApp Business API]
    WA --> APIGW[API Gateway + Cognito Auth]
    APIGW --> Lambda1[Message Router Lambda]
    
    Lambda1 --> S3[S3: Voice Notes & Documents]
    Lambda1 --> DDB[DynamoDB: Sessions]
    Lambda1 --> SQS[SQS: Processing Queue]
    
    SQS --> Lambda2[Voice Processing Lambda]
    Lambda2 --> Transcribe[Amazon Transcribe + Custom Vocab]
    Lambda2 --> Lambda3[NLU Lambda]
    
    Lambda3 --> Bedrock[Amazon Bedrock: Claude/Llama]
    Lambda3 --> VectorDB[Vector DB: Pinecone/OpenSearch]
    Lambda3 --> Lambda4[Document Processing Lambda]
    
    Lambda4 --> Textract[Amazon Textract]
    Lambda4 --> GovAPI[Government APIs: DigiLocker]
    
    Lambda3 --> Lambda5[Response Generation Lambda]
    Lambda5 --> Polly[Amazon Polly TTS]
    Lambda5 --> WA
    
    Admin[Admin] --> Lambda6[Document Indexing Lambda]
    Lambda6 --> S3Gov[S3: Government PDFs]
    Lambda6 --> VectorDB
```

### Component Interaction Flow

1. **Inbound Message Flow**: WhatsApp → API Gateway → Message Router → S3/DynamoDB → SQS
2. **Voice Processing Flow**: SQS → Voice Processor → Transcribe → NLU → RAG Engine
3. **Document Flow**: Document Processor → Textract → Government APIs → DynamoDB
4. **Response Flow**: Response Generator → Bedrock (Simplification) → Polly → WhatsApp

### Serverless Event-Driven Design

All processing is triggered by events:
- WhatsApp webhook triggers Message Router
- S3 upload triggers Voice Processing
- SQS messages trigger NLU processing
- DynamoDB streams trigger analytics
- CloudWatch Events trigger cleanup jobs

This ensures zero idle costs and automatic scaling based on demand.

## Components and Interfaces

### 1. Message Router Lambda

**Responsibility**: Receives WhatsApp webhooks, classifies message type, stores media, and routes to appropriate processors.

**Interface**:
```typescript
interface MessageRouterInput {
  webhookEvent: WhatsAppWebhookEvent;
  messageType: 'voice' | 'text' | 'image' | 'document';
  userId: string;
  timestamp: number;
}

interface MessageRouterOutput {
  sessionId: string;
  s3Key?: string;  // For media files
  processingQueueUrl: string;
  status: 'queued' | 'error';
}
```

**Key Operations**:
- Authenticate webhook signature
- Extract message content and metadata
- Store voice notes/images to S3
- Create or retrieve session from DynamoDB
- Enqueue processing message to SQS

### 2. Voice Processing Lambda

**Responsibility**: Transcribes voice notes using Amazon Transcribe with custom vocabulary for regional dialects.

**Interface**:
```typescript
interface VoiceProcessingInput {
  s3Bucket: string;
  s3Key: string;
  sessionId: string;
  detectedLanguage?: string;
}

interface VoiceProcessingOutput {
  transcription: string;
  confidence: number;
  language: string;
  alternativeTranscriptions?: string[];
}
```

**Key Operations**:
- Start Transcribe job with custom vocabulary
- Poll for completion or use EventBridge notification
- Extract transcription with confidence scores
- Handle low-confidence scenarios
- Pass transcription to NLU Lambda

**Custom Vocabulary Management**:
- Maintain phonetic mappings for Bhojpuri, Mysore Kannada, etc.
- Store vocabulary files in S3
- Update based on transcription patterns

### 3. NLU (Natural Language Understanding) Lambda

**Responsibility**: Extracts intent and entities from transcribed text, maintains conversation context.

**Interface**:
```typescript
interface NLUInput {
  transcription: string;
  sessionId: string;
  conversationHistory: Message[];
}

interface NLUOutput {
  intent: Intent;
  entities: Entity[];
  requiresClarification: boolean;
  nextAction: 'rag_query' | 'document_request' | 'application_assist' | 'clarify';
}

interface Intent {
  type: 'scheme_inquiry' | 'document_verification' | 'application_help' | 'general_query';
  confidence: number;
}

interface Entity {
  type: 'scheme_name' | 'document_type' | 'location' | 'date' | 'person_name';
  value: string;
  confidence: number;
}
```

**Key Operations**:
- Use Bedrock (Claude) for intent classification
- Extract entities using NER
- Retrieve session context from DynamoDB
- Determine next processing step
- Update session with new information

### 4. RAG Engine Lambda

**Responsibility**: Retrieves relevant government document chunks and generates factually grounded responses.

**Interface**:
```typescript
interface RAGInput {
  query: string;
  intent: Intent;
  entities: Entity[];
  sessionContext: SessionContext;
}

interface RAGOutput {
  answer: string;
  sourceDocuments: DocumentReference[];
  confidence: number;
  requiresHumanEscalation: boolean;
}

interface DocumentReference {
  documentId: string;
  documentTitle: string;
  pageNumber: number;
  relevanceScore: number;
  excerpt: string;
}
```

**Key Operations**:
- Generate query embedding using Bedrock
- Search Vector Database for top-k relevant chunks
- Retrieve full context for top chunks
- Use Bedrock with RAG prompt to generate grounded answer
- Cite source documents
- Detect when information is unavailable

**Vector Database Schema**:
```typescript
interface VectorDocument {
  id: string;
  embedding: number[];  // 1536-dim for Bedrock embeddings
  metadata: {
    sourceFile: string;
    schemeName: string;
    documentType: string;
    publishDate: string;
    language: string;
    chunkIndex: number;
  };
  text: string;
}
```

### 5. Document Processing Lambda

**Responsibility**: Extracts text from uploaded documents, validates against government APIs, stores structured data.

**Interface**:
```typescript
interface DocumentProcessingInput {
  s3Bucket: string;
  s3Key: string;
  documentType: 'aadhaar' | 'pan' | 'ration_card' | 'income_certificate' | 'other';
  sessionId: string;
}

interface DocumentProcessingOutput {
  extractedData: Record<string, string>;
  validationStatus: 'verified' | 'unverified' | 'invalid';
  missingFields: string[];
  governmentApiResponse?: any;
}
```

**Key Operations**:
- Call Amazon Textract for OCR
- Parse extracted text into structured fields
- Validate document type and required fields
- Call DigiLocker or other Government APIs for verification
- Store verified data in DynamoDB
- Return validation results

### 6. Application Assistance Lambda

**Responsibility**: Guides users through application forms, pre-fills data, submits to government portals.

**Interface**:
```typescript
interface ApplicationAssistanceInput {
  schemeName: string;
  sessionId: string;
  verifiedDocuments: DocumentData[];
  conversationHistory: Message[];
}

interface ApplicationAssistanceOutput {
  currentStep: number;
  totalSteps: number;
  questionForUser?: string;
  prefilledData: Record<string, any>;
  readyToSubmit: boolean;
  submissionResult?: SubmissionResult;
}

interface SubmissionResult {
  success: boolean;
  referenceNumber?: string;
  errorMessage?: string;
}
```

**Key Operations**:
- Load application form template for scheme
- Pre-fill fields from verified documents and session data
- Identify missing required fields
- Generate voice questions for missing data
- Validate collected data
- Submit application via Government API
- Return confirmation or error

### 7. Response Generation Lambda

**Responsibility**: Simplifies complex text, converts to speech, sends via WhatsApp.

**Interface**:
```typescript
interface ResponseGenerationInput {
  complexText: string;
  targetLanguage: string;
  targetDialect: string;
  sessionId: string;
  includeVoice: boolean;
}

interface ResponseGenerationOutput {
  simplifiedText: string;
  voiceS3Key?: string;
  whatsappMessageId: string;
  deliveryStatus: 'sent' | 'failed';
}
```

**Key Operations**:
- Use Bedrock (Claude) to simplify government jargon
- Maintain factual accuracy during simplification
- Convert simplified text to speech using Polly
- Select appropriate voice for dialect
- Upload voice file to S3
- Send message via WhatsApp Business API
- Track delivery status

### 8. Document Indexing Lambda

**Responsibility**: Processes government PDFs, creates embeddings, indexes in Vector Database.

**Interface**:
```typescript
interface DocumentIndexingInput {
  s3Bucket: string;
  s3Key: string;
  metadata: {
    schemeName: string;
    documentType: string;
    publishDate: string;
    language: string;
  };
}

interface DocumentIndexingOutput {
  documentId: string;
  chunksCreated: number;
  indexingStatus: 'success' | 'failed';
  errorMessage?: string;
}
```

**Key Operations**:
- Extract text from PDF
- Chunk document into semantic segments (500-1000 tokens)
- Generate embeddings for each chunk using Bedrock
- Store embeddings in Vector Database with metadata
- Create full-text search index
- Validate indexing success

## Data Models

### Session Model (DynamoDB)

```typescript
interface Session {
  sessionId: string;  // Partition key
  userId: string;     // GSI partition key
  createdAt: number;  // Sort key
  expiresAt: number;  // TTL
  language: string;
  dialect: string;
  conversationHistory: Message[];
  extractedEntities: Entity[];
  verifiedDocuments: DocumentReference[];
  currentIntent?: Intent;
  applicationState?: ApplicationState;
}

interface Message {
  timestamp: number;
  role: 'user' | 'assistant';
  content: string;
  messageType: 'voice' | 'text';
  s3Key?: string;
}

interface ApplicationState {
  schemeName: string;
  currentStep: number;
  collectedData: Record<string, any>;
  status: 'in_progress' | 'submitted' | 'abandoned';
}
```

### User Profile Model (DynamoDB)

```typescript
interface UserProfile {
  userId: string;  // Partition key (phone number)
  preferredLanguage: string;
  preferredDialect: string;
  registeredSchemes: string[];
  verifiedDocuments: DocumentMetadata[];
  interactionCount: number;
  lastInteractionAt: number;
  createdAt: number;
}

interface DocumentMetadata {
  documentType: string;
  documentId: string;
  verifiedAt: number;
  expiresAt?: number;
  s3Key: string;
}
```

### Cost Tracking Model (DynamoDB)

```typescript
interface CostTracking {
  userId: string;  // Partition key
  month: string;   // Sort key (YYYY-MM)
  transcribeMinutes: number;
  pollyCharacters: number;
  bedrockTokens: number;
  textractPages: number;
  s3StorageGB: number;
  lambdaInvocations: number;
  estimatedCost: number;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I identified several areas where properties can be consolidated:

**Consolidation 1**: Properties 1.1 (voice note storage), 1.5 (session maintenance), and 8.1 (session creation) can be combined into a comprehensive "message handling creates/updates session" property.

**Consolidation 2**: Properties 2.2 and 2.3 (custom vocabulary selection and language model configuration) are redundant - both test that the correct configuration is used for a dialect. These can be combined into one property.

**Consolidation 3**: Properties 3.1 (RAG retrieval) and 3.5 (ranking and top-3 selection) are related - retrieval always includes ranking. These can be combined into one comprehensive property.

**Consolidation 4**: Properties 8.2 and 8.3 (maintaining history and retrieving context) are redundant - if history is maintained, context retrieval will work. These can be combined.

**Consolidation 5**: Properties 13.1 and 13.2 (embedding creation and metadata storage) happen together - we can test both in one property about complete document indexing.

After reflection, we have 28 unique properties that provide comprehensive coverage without redundancy.

### Correctness Properties

Property 1: Voice note storage and session initialization
*For any* voice note received via WhatsApp, the system should store the audio file in S3 with correct metadata and either create a new session or update an existing session in DynamoDB with the message details.
**Validates: Requirements 1.1, 1.5, 8.1**

Property 2: Intent and entity extraction
*For any* transcribed text from a voice note, the NLU component should extract at least one intent and zero or more entities with confidence scores.
**Validates: Requirements 1.3**

Property 3: Dialect-appropriate transcription configuration
*For any* detected regional dialect, the transcription service should be configured with the corresponding custom vocabulary and language model.
**Validates: Requirements 2.2, 2.3**

Property 4: RAG retrieval with ranking
*For any* user query, the RAG engine should retrieve documents from the vector database, rank them by relevance score, and return the top 3 results for response generation.
**Validates: Requirements 3.1, 3.5**

Property 5: Source citation in responses
*For any* generated response from the RAG engine, the output should include references to the source documents used, including document IDs and relevance scores.
**Validates: Requirements 3.3**

Property 6: Document validation
*For any* extracted document data, the validation process should check for required fields based on document type and return a list of missing fields if incomplete.
**Validates: Requirements 4.2**

Property 7: Verified document persistence
*For any* document that passes verification, the extracted structured data should be stored in DynamoDB with the session ID and document type metadata.
**Validates: Requirements 4.5**

Property 8: Scheme identification
*For any* application assistance request, the system should identify the relevant government scheme name and corresponding application form template.
**Validates: Requirements 5.1**

Property 9: Application pre-filling
*For any* application form, the system should pre-fill all fields that have matching data in verified documents or session context, leaving only truly missing fields to collect from the user.
**Validates: Requirements 5.2**

Property 10: Dialect-matched questions
*For any* missing application field, the question generated for the user should be in the same regional dialect as the user's input language.
**Validates: Requirements 5.3**

Property 11: Submission confirmation
*For any* successful application submission, the system should return a confirmation reference number to the user.
**Validates: Requirements 5.5**

Property 12: Text simplification
*For any* complex government text, the simplified output should have a lower readability complexity score (e.g., Flesch-Kincaid grade level) while maintaining the same key information.
**Validates: Requirements 6.1**

Property 13: Sequential instruction formatting
*For any* multi-step process explanation, the output should be formatted as a numbered or ordered list of steps.
**Validates: Requirements 6.5**

Property 14: Dialect-matched TTS voice
*For any* text-to-speech request, the voice ID selected should correspond to the user's regional dialect as stored in the session.
**Validates: Requirements 7.2**

Property 15: Dual output format option
*For any* user with text preference enabled, responses should include both simplified text and a voice file S3 key.
**Validates: Requirements 7.5**

Property 16: Session context maintenance
*For any* active session, each new message should retrieve the existing conversation history and append the new interaction, maintaining chronological order.
**Validates: Requirements 8.2, 8.3**

Property 17: Session expiration timestamp
*For any* newly created session, the expiresAt field should be set to 24 hours from the creation timestamp.
**Validates: Requirements 8.4**

Property 18: WhatsApp message formatting
*For any* response sent via WhatsApp, the text should use proper formatting (line breaks, bullet points) according to WhatsApp's markdown-like syntax.
**Validates: Requirements 9.4**

Property 19: API authentication
*For any* incoming API request to the system, authentication should be verified using Cognito tokens before processing proceeds.
**Validates: Requirements 11.1**

Property 20: Document caching
*For any* government document accessed more than 10 times in an hour, the document should be cached in memory or a fast cache layer to reduce vector database queries.
**Validates: Requirements 12.4**

Property 21: Complete document indexing
*For any* government PDF uploaded for indexing, the system should extract text, create embeddings, and store them in the vector database with complete metadata (source file, scheme name, document type, publish date, language).
**Validates: Requirements 13.1, 13.2**

Property 22: Semantic chunking
*For any* document larger than 1000 tokens, the system should split it into chunks of 500-1000 tokens each, ensuring chunks break at sentence boundaries.
**Validates: Requirements 13.3**

Property 23: Incremental indexing
*For any* new document added to the indexing queue, it should be processed and indexed without affecting or re-processing existing documents in the vector database.
**Validates: Requirements 13.4**

Property 24: Document authenticity validation
*For any* document submitted for indexing, the system should verify it comes from an approved source (whitelist of government domains or S3 buckets) before creating embeddings.
**Validates: Requirements 13.5**

Property 25: Error logging
*For any* error or exception that occurs during processing, an error log entry should be written to CloudWatch with timestamp, error type, and context information.
**Validates: Requirements 14.5**

Property 26: Interaction logging
*For any* user interaction (message received or response sent), a log entry should be created with session ID, timestamp, message type, and processing duration.
**Validates: Requirements 15.3**

Property 27: Message type handling
*For any* WhatsApp message received, the system should correctly identify and route the message based on its type (voice, text, image, document).
**Validates: Requirements 9.3**

Property 28: Session archival on expiration
*For any* session that reaches its TTL expiration, the conversation history should be archived to a separate S3 bucket before the DynamoDB record is deleted.
**Validates: Requirements 8.5**

## Error Handling

### Error Categories and Responses

**1. Speech Processing Errors**
- Low transcription confidence (<70%): Request user to repeat message more clearly
- Transcription service failure: Ask user to send text message instead
- Unsupported dialect: Inform user of supported languages and suggest alternatives

**2. RAG and Information Retrieval Errors**
- No relevant documents found: Inform user that information is not available, provide helpline contact
- Vector database unavailable: Use cached responses for common queries, otherwise inform user of temporary unavailability
- Low confidence in generated answer: Include disclaimer and suggest human verification

**3. Document Processing Errors**
- OCR extraction failure: Request user to send clearer image with better lighting
- Missing required fields: List specific missing fields and ask user to provide them
- Government API unavailable: Store document for later verification, allow user to proceed with manual verification option
- Document verification failure: Inform user of specific validation issues and next steps

**4. Application Submission Errors**
- Incomplete application data: List missing required fields and collect from user
- Government portal API failure: Save application draft, inform user of retry schedule
- Submission timeout: Implement retry logic with exponential backoff, inform user of status

**5. WhatsApp Integration Errors**
- Message delivery failure: Retry up to 3 times with exponential backoff
- Webhook authentication failure: Log security event, reject request
- Rate limiting: Queue messages and process when rate limit resets

**6. System Errors**
- Lambda timeout: Break processing into smaller steps, use Step Functions for long workflows
- DynamoDB throttling: Implement exponential backoff retry logic
- S3 access errors: Retry with exponential backoff, alert operators if persistent

### Error Response Format

All error responses to users should follow this structure:
```typescript
interface ErrorResponse {
  success: false;
  errorType: 'transcription' | 'retrieval' | 'document' | 'submission' | 'system';
  userMessage: string;  // Simplified, dialect-appropriate explanation
  suggestedAction: string;  // What user should do next
  supportContact?: string;  // Helpline number if human assistance needed
  retryable: boolean;
}
```

### Fallback Mechanisms

1. **Voice to Text Fallback**: If TTS fails, send text response
2. **Text to Voice Fallback**: If STT fails, accept text input
3. **RAG to Template Fallback**: If RAG fails, use pre-written templates for common queries
4. **API to Manual Fallback**: If government APIs fail, provide manual verification instructions
5. **Synchronous to Asynchronous Fallback**: If processing takes >10 seconds, send acknowledgment and deliver answer later

## Testing Strategy

### Dual Testing Approach

The system will use both unit tests and property-based tests to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of message routing for each WhatsApp message type
- Edge cases like empty transcriptions, malformed documents, API timeouts
- Integration points between Lambda functions and AWS services
- Error handling scenarios with mocked service failures
- Specific dialect vocabulary configurations

**Property-Based Tests** focus on:
- Universal properties that hold across all inputs (see Correctness Properties above)
- Comprehensive input coverage through randomization
- Invariants that must be maintained regardless of data

Both testing approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Framework**: We will use `fast-check` for TypeScript/Node.js Lambda functions

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `// Feature: whatsapp-voice-assistant, Property {number}: {property_text}`

**Example Property Test Structure**:
```typescript
import fc from 'fast-check';

// Feature: whatsapp-voice-assistant, Property 1: Voice note storage and session initialization
test('voice note storage creates or updates session', async () => {
  await fc.assert(
    fc.asyncProperty(
      fc.record({
        userId: fc.string(),
        voiceNoteData: fc.uint8Array({ minLength: 100, maxLength: 10000 }),
        timestamp: fc.integer({ min: 1600000000, max: 2000000000 })
      }),
      async (input) => {
        const result = await handleVoiceNote(input);
        
        // Verify S3 storage
        expect(result.s3Key).toBeDefined();
        const s3Object = await getS3Object(result.s3Key);
        expect(s3Object).toBeDefined();
        
        // Verify session creation/update
        const session = await getSession(result.sessionId);
        expect(session).toBeDefined();
        expect(session.conversationHistory).toContainEqual(
          expect.objectContaining({
            role: 'user',
            messageType: 'voice',
            s3Key: result.s3Key
          })
        );
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Data Generation

**For Property Tests**, we need generators for:
- Random voice note audio data (various sizes, formats)
- Random transcribed text in different dialects
- Random document images with varying quality
- Random session states with different conversation histories
- Random government document chunks with embeddings
- Random user queries across different intents

**For Unit Tests**, we need fixtures for:
- Sample voice notes in each supported dialect
- Sample government PDFs for each major scheme
- Sample document images (Aadhaar, PAN, etc.)
- Sample API responses from government services
- Sample WhatsApp webhook payloads

### Integration Testing

While property and unit tests cover component logic, integration tests verify:
- End-to-end flow from WhatsApp message to response
- Actual AWS service integration (Transcribe, Polly, Textract, Bedrock)
- Government API integration with test credentials
- Performance under load (latency, throughput)
- Cost tracking accuracy

Integration tests will run in a staging environment with real AWS services but isolated test data.

### Testing Priorities

**High Priority** (must test before deployment):
1. Voice note processing and transcription accuracy
2. RAG retrieval and response generation
3. Document verification and data extraction
4. Session management and context maintenance
5. Error handling and fallback mechanisms

**Medium Priority** (test during development):
1. Application pre-filling and submission
2. Cost tracking and optimization
3. Caching behavior
4. Logging and monitoring

**Low Priority** (test periodically):
1. Analytics and reporting
2. Custom vocabulary updates
3. Performance optimization

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every pull request
- Run integration tests nightly in staging
- Run load tests weekly
- Monitor production metrics and compare against test baselines
