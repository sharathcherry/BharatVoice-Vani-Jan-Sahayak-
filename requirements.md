# Requirements Document: Vani-Jan Sahayak (वाणी-जन सहायक)

## Introduction

Vani-Jan Sahayak is a voice-first, "Zero-UI" multilingual AI assistant integrated with WhatsApp, designed to bridge the 65% exclusion gap in rural Bharat by providing access to government welfare for citizens with low digital literacy and language barriers. The system enables users to interact with government services through natural voice conversations in their regional dialects, eliminating the need for complex digital interfaces.

## Glossary

- **System**: The Vani-Jan Sahayak voice assistant platform
- **User**: A citizen of rural Bharat seeking government welfare information or assistance
- **Voice_Note**: An audio message sent by the User through WhatsApp
- **Regional_Dialect**: Local language variations including Bhojpuri, Mysore Kannada, and other Indian dialects
- **STT_Service**: Speech-to-Text service (Amazon Transcribe) that converts voice to text
- **TTS_Service**: Text-to-Speech service (Amazon Polly) that converts text to voice
- **RAG_Engine**: Retrieval-Augmented Generation system for factual information retrieval
- **Document_Processor**: Service that extracts and validates information from government documents
- **Government_API**: External APIs including DigiLocker and other government services
- **Session**: A conversation context maintained for a User across multiple interactions
- **Simplified_Text**: Government information converted from complex jargon to easy-to-understand language
- **Custom_Vocabulary**: Dialect-specific phonetic mappings for accurate speech recognition
- **Vector_Database**: Storage system for indexed government document embeddings
- **Orchestrator**: AWS Lambda-based serverless coordination layer

## Requirements

### Requirement 1: Voice Input Processing

**User Story:** As a User with low digital literacy, I want to send voice messages in my regional dialect, so that I can interact with government services without typing or reading complex text.

#### Acceptance Criteria

1. WHEN a User sends a Voice_Note through WhatsApp, THE System SHALL receive and store the audio file in S3
2. WHEN a Voice_Note is received, THE STT_Service SHALL transcribe the audio using Custom_Vocabulary for Regional_Dialect support
3. WHEN transcription completes, THE System SHALL extract the User's intent and key entities from the transcribed text
4. IF a Voice_Note contains unclear or corrupted audio, THEN THE System SHALL request the User to resend the message
5. WHEN processing a Voice_Note, THE System SHALL maintain the Session context to understand multi-turn conversations

### Requirement 2: Multilingual Speech Recognition

**User Story:** As a User speaking Bhojpuri or Mysore Kannada, I want the system to accurately understand my dialect, so that I can communicate naturally without learning standard Hindi or English.

#### Acceptance Criteria

1. THE STT_Service SHALL support phonetic mapping for Bhojpuri, Mysore Kannada, and other major Regional_Dialects
2. WHEN transcribing Regional_Dialect speech, THE STT_Service SHALL apply Custom_Vocabulary to improve accuracy
3. WHEN a Regional_Dialect is detected, THE System SHALL configure the STT_Service with the appropriate language model
4. WHEN transcription confidence is below 70%, THE System SHALL request clarification from the User
5. THE System SHALL continuously update Custom_Vocabulary based on common transcription patterns

### Requirement 3: Factual Information Retrieval

**User Story:** As a User seeking government welfare information, I want accurate and verified answers, so that I can trust the information provided and make informed decisions.

#### Acceptance Criteria

1. WHEN a User query is received, THE RAG_Engine SHALL retrieve relevant information from the Vector_Database
2. THE RAG_Engine SHALL only use verified government PDFs and official documents as information sources
3. WHEN generating responses, THE System SHALL ground all answers in retrieved documents and cite sources
4. IF no relevant information is found in the Vector_Database, THEN THE System SHALL inform the User that the information is not available
5. THE System SHALL rank retrieved documents by relevance score and use the top 3 results for response generation

### Requirement 4: Document Processing and Verification

**User Story:** As a User applying for government schemes, I want to submit my documents through WhatsApp, so that the system can verify my eligibility and help me complete applications.

#### Acceptance Criteria

1. WHEN a User sends a document image through WhatsApp, THE Document_Processor SHALL extract text using Amazon Textract
2. WHEN document text is extracted, THE System SHALL validate the document type and required fields
3. WHEN verification is needed, THE System SHALL call Government_API services like DigiLocker to authenticate documents
4. IF a document is missing required information, THEN THE System SHALL inform the User about the missing fields
5. WHEN documents are verified, THE System SHALL store extracted data in DynamoDB for application pre-filling

### Requirement 5: Application Assistance

**User Story:** As a User with limited literacy, I want the system to help me fill government application forms, so that I can apply for welfare schemes without visiting offices or hiring intermediaries.

#### Acceptance Criteria

1. WHEN a User requests application assistance, THE System SHALL identify the relevant government scheme and application form
2. WHEN pre-filling applications, THE System SHALL use verified data from Document_Processor and previous Session information
3. WHEN collecting information, THE System SHALL ask questions in the User's Regional_Dialect through voice interactions
4. WHEN an application is complete, THE System SHALL submit it through the appropriate Government_API
5. WHEN submission succeeds, THE System SHALL provide the User with a confirmation reference number via voice message

### Requirement 6: Simplified Output Generation

**User Story:** As a User unfamiliar with legal and government terminology, I want responses in simple language, so that I can understand my rights and the steps I need to take.

#### Acceptance Criteria

1. WHEN generating responses, THE System SHALL convert complex government jargon into Simplified_Text
2. THE System SHALL use Amazon Bedrock models (Claude and Llama) to simplify legal and technical language
3. WHEN creating Simplified_Text, THE System SHALL maintain factual accuracy while reducing complexity
4. THE System SHALL adapt the simplification level based on the User's comprehension (detected through follow-up questions)
5. WHEN explaining multi-step processes, THE System SHALL break them into clear, sequential instructions

### Requirement 7: Voice Output Generation

**User Story:** As a User who prefers listening over reading, I want to receive responses as voice messages in my dialect, so that I can understand information without reading text.

#### Acceptance Criteria

1. WHEN a response is generated, THE TTS_Service SHALL convert Simplified_Text to natural-sounding speech
2. THE TTS_Service SHALL use the appropriate Regional_Dialect voice matching the User's input language
3. WHEN generating voice output, THE System SHALL use prosody and pacing suitable for the target dialect
4. THE System SHALL send voice responses through WhatsApp as audio messages
5. WHERE a User prefers text output, THE System SHALL provide both text and voice options

### Requirement 8: Session Management

**User Story:** As a User having a multi-turn conversation, I want the system to remember our discussion context, so that I don't have to repeat information in every message.

#### Acceptance Criteria

1. WHEN a User initiates contact, THE System SHALL create a new Session in DynamoDB
2. WHILE a Session is active, THE System SHALL maintain conversation history and extracted entities
3. WHEN a User sends a follow-up message, THE System SHALL retrieve the Session context to understand references
4. THE System SHALL expire Sessions after 24 hours of inactivity
5. WHEN a Session expires, THE System SHALL archive the conversation history for analytics

### Requirement 9: WhatsApp Integration

**User Story:** As a User in rural Bharat, I want to use WhatsApp for government services, so that I can access help through a familiar platform without installing new apps.

#### Acceptance Criteria

1. THE System SHALL integrate with WhatsApp Business API through a Secure API Gateway
2. WHEN a User sends a message to the WhatsApp number, THE System SHALL receive and process it within 5 seconds
3. THE System SHALL support receiving text messages, voice notes, and image attachments from WhatsApp
4. WHEN sending responses, THE System SHALL use WhatsApp message formatting for clarity
5. THE System SHALL handle WhatsApp delivery status callbacks to confirm message delivery

### Requirement 10: Serverless Architecture

**User Story:** As a system operator, I want a serverless architecture, so that the system scales automatically and incurs zero idle costs.

#### Acceptance Criteria

1. THE Orchestrator SHALL use AWS Lambda functions for all processing logic
2. WHEN no Users are active, THE System SHALL incur zero compute costs
3. WHEN User load increases, THE System SHALL automatically scale Lambda functions to handle demand
4. THE System SHALL use event-driven triggers for all processing workflows
5. THE System SHALL complete 95% of requests within 10 seconds end-to-end latency

### Requirement 11: Data Security and Privacy

**User Story:** As a User sharing personal documents, I want my data to be secure, so that my sensitive information is protected from unauthorized access.

#### Acceptance Criteria

1. THE System SHALL authenticate all API requests using Amazon Cognito
2. WHEN storing Voice_Notes and documents, THE System SHALL encrypt data at rest in S3
3. WHEN transmitting data, THE System SHALL use TLS encryption for all communications
4. THE System SHALL implement role-based access control for all AWS resources
5. THE System SHALL comply with Indian data protection regulations and retain data only as required

### Requirement 12: Cost Optimization

**User Story:** As a program administrator, I want the system to operate at ₹6.50 per citizen per month, so that the service remains financially sustainable and can scale to millions of users.

#### Acceptance Criteria

1. THE System SHALL optimize AWS service usage to achieve ₹6.50 per User per month at initial scale
2. WHEN User base reaches 1 million, THE System SHALL reduce per-User cost to ₹3.00 through economies of scale
3. THE System SHALL use S3 lifecycle policies to archive old Voice_Notes and reduce storage costs
4. THE System SHALL cache frequently accessed government documents to minimize retrieval costs
5. THE System SHALL monitor and alert when per-User costs exceed target thresholds

### Requirement 13: Government Document Indexing

**User Story:** As a system administrator, I want to index government PDFs and documents, so that the RAG system can retrieve accurate information for User queries.

#### Acceptance Criteria

1. WHEN a government PDF is uploaded, THE System SHALL extract text and create embeddings using Amazon Bedrock
2. THE System SHALL store document embeddings in the Vector_Database with metadata (source, date, scheme name)
3. WHEN indexing documents, THE System SHALL chunk large PDFs into semantically meaningful segments
4. THE System SHALL support incremental updates when new government documents are published
5. THE System SHALL validate document authenticity before indexing to prevent misinformation

### Requirement 14: Error Handling and Fallback

**User Story:** As a User experiencing technical issues, I want clear error messages and alternative options, so that I can still access help when the system encounters problems.

#### Acceptance Criteria

1. IF the STT_Service fails, THEN THE System SHALL request the User to send a text message instead
2. IF the Government_API is unavailable, THEN THE System SHALL inform the User and suggest retry timing
3. WHEN the RAG_Engine cannot find relevant information, THE System SHALL provide contact information for human assistance
4. IF the TTS_Service fails, THEN THE System SHALL send text responses as a fallback
5. THE System SHALL log all errors to CloudWatch for monitoring and debugging

### Requirement 15: Performance Monitoring

**User Story:** As a system operator, I want to monitor system performance and user satisfaction, so that I can identify and resolve issues proactively.

#### Acceptance Criteria

1. THE System SHALL track key metrics including response latency, transcription accuracy, and user satisfaction
2. WHEN response latency exceeds 10 seconds, THE System SHALL trigger alerts to operators
3. THE System SHALL log all User interactions for analytics and continuous improvement
4. THE System SHALL measure transcription accuracy by Regional_Dialect and update Custom_Vocabulary accordingly
5. THE System SHALL generate daily reports on system usage, costs, and performance metrics
