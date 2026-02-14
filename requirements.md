# Product Requirements Document: Label Compliance Engine

## 1. Executive Summary

### Vision
Transform food label compliance from a 7-10 day manual bottleneck into a 45-second AI-driven validation system that provides explainable compliance scoring with regulatory citations.

### Problem Statement
India's food industry faces critical compliance challenges:
- Manual validation creates 7-10 day onboarding cycles per SKU
- Stakeholders (brands, manufacturers, distributors, retailers) perform redundant checks
- Regulatory updates propagate slowly through static checklists
- 30-40% rejection rates at marketplace gates due to interpretation variance
- Zero scalability for portfolio-scale compliance management

### Solution Approach
Hybrid AI system using:
- **Gemini** for intelligent label image extraction
- **OpenAI** for license parsing and compliance reasoning
- **OpenSearch** for dynamic regulation retrieval via RAG
- **Django + PostgreSQL** for robust backend
- **Bootstrap + jQuery** for interactive frontend

### Key Differentiators
- **Not just OCR**: Semantic understanding with regulatory context
- **Not static rules**: Dynamic regulation retrieval via vector search
- **Not black-box**: Citation-backed reasoning with audit trails
- **Not manual**: Automated extraction → retrieval → reasoning → scoring

---

## 2. MVP Scope

### In Scope
- Product management (create, version, track)
- Label upload and Gemini-powered extraction
- License upload and OpenAI-powered parsing of documents
- OpenSearch-based regulation retrieval (20-30 core FSSAI rules)
- OpenAI RAG-based compliance validation
- Risk classification (Low/Moderate/High)
- Interactive image overlay with compliance markers
- Reviewer override mechanism with rationale
- PDF compliance report generation
- Immutable audit logging
- Bulk processing

### Out of Scope (Post-MVP)
- Multi-category support (drugs, cosmetics, electronics)
- State-level regulations
- Automated regulation scraping/ingestion
- Marketplace API integrations
- Mobile application
- Real-time FSSAI license verification API
- Multi-language UI (English only for MVP)


### Assumptions
- Users have basic regulatory knowledge
- Label images are reasonably high quality (readable text)
- FSSAI license numbers are valid
- Regulatory data is manually curated initially
- Internet connectivity available for LLM API calls
- Hackathon timeline: 2-3 days for MVP

### Constraints
- LLM API latency: 5-15 seconds per call
- Total validation time: <45 seconds per product
- Regulatory coverage: 20-30 core FSSAI rules for MVP
- Budget: Optimize for minimal LLM API costs (~$0.012 per validation)
- Concurrent users: 50 in MVP
- Products: 10,000 in MVP

---

## 3. User Roles & Permissions

### Admin
- Manage regulatory rules in OpenSearch
- Configure system settings
- View all audit logs
- Manage user accounts
- Full CRUD on all entities

### Reviewer
- Create and manage products
- Upload labels and licenses
- Review compliance results
- Override AI decisions with rationale
- Generate and download reports

### Viewer (Read-Only)
- View products and compliance results
- Download reports
- No create, update, or override permissions

---

## 4. Functional Requirements

### FR-1: Product Creation & Versioning
**Description**: Users can create products and upload multiple label versions.

**Acceptance Criteria**:
- System generates unique product UUID on creation
- Each label upload creates new immutable ProductVersion
- Version history maintained with timestamps and uploader metadata
- Versions cannot be deleted (audit trail preservation)
- Support JPG/PNG images up to 10MB

**Inputs**: Product name, brand name, category (FOOD), label image file
**Outputs**: Product record, ProductVersion record with PENDING status
**Edge Cases**: Duplicate product names allowed, invalid file format rejected with 400 error

---

### FR-2: Label Extraction (Gemini)
**Description**: Gemini extracts structured data from label images.

**Acceptance Criteria**:
- Gemini API called with structured prompt
- Returns JSON with: ingredients, claims, nutrition_table, net_quantity, mrp, manufacturer_name, manufacturer_address, allergens, fssai_license_on_label
- Each field includes confidence score (0-1)
- Low confidence (<0.7) on critical fields flags for manual review
- Extraction completes in <10 seconds (95th percentile)

**Inputs**: Label image URL, product category
**Outputs**: ExtractedLabelData record (JSONField)
**Edge Cases**: Blurry images return low confidence, multi-language labels handled natively, missing fields set to null

---

### FR-3: License Parsing (OpenAI)
**Description**: OpenAI parses FSSAI license documents into structured data.

**Acceptance Criteria**:
- Text extracted from PDF (PyPDF2) or image (Tesseract)
- OpenAI API called with parsing prompt
- Returns JSON with: license_number, business_name, valid_from, valid_until, business_address
- Validates 14-digit license format
- Flags licenses expiring within 90 days
- Parsing completes in <5 seconds (95th percentile)

**Inputs**: License document (PDF/image)
**Outputs**: License record with extracted data
**Edge Cases**: Invalid format flagged, expired licenses blocked from evaluation, low confidence (<0.7) requires manual verification

---

### FR-4: Regulation Retrieval (OpenSearch)
**Description**: Semantic search retrieves relevant FSSAI regulations.

**Acceptance Criteria**:
- Regulations stored as embeddings in OpenSearch (3072 dimensions)
- Query generated from extracted label data
- Top-5 relevant regulations retrieved with similarity scores
- Results filtered by category (FOOD)
- Retrieval completes in <2 seconds (95th percentile)

**Inputs**: Label data summary, product category
**Outputs**: Array of RegulationChunk objects with citations
**Edge Cases**: No results returns fallback core regulations, low similarity (<0.5) included anyway

---

### FR-5: Compliance Validation (OpenAI RAG)
**Description**: OpenAI validates label data against retrieved regulations using RAG.

**Acceptance Criteria**:
- RAG prompt includes: label data, license data, retrieved regulations
- OpenAI returns structured JSON with compliance items
- Each item has: regulation_reference, status (PASS/FAIL), severity (CRITICAL/MAJOR/MINOR), reasoning, corrective_advisory
- All citations validated against retrieved regulations
- Hallucinated citations rejected and flagged for manual review
- Validation completes in <30 seconds (95th percentile)

**Inputs**: ExtractedLabelData, License, retrieved regulations
**Outputs**: Array of ComplianceItem records
**Edge Cases**: Invalid citations trigger MANUAL_REVIEW status, missing license generates CRITICAL failure

---

### FR-6: Risk Scoring & Classification
**Description**: Aggregate compliance items into risk score and classification.

**Acceptance Criteria**:
- Risk score = (critical_failures × 10) + (major_failures × 5) + (minor_failures × 1)
- Classification rules:
  - HIGH: risk_score ≥ 20 OR any critical failure
  - MODERATE: 10 ≤ risk_score < 20 AND no critical failures
  - LOW: risk_score < 10 AND no critical failures
- RiskSummary includes: risk_score, risk_classification, critical_count, major_count, minor_count
- ProductVersion updated with risk_classification

**Inputs**: Array of ComplianceItem objects
**Outputs**: RiskSummary record
**Edge Cases**: No failures results in LOW risk with score 0

---

### FR-7: Interactive Compliance Visualization
**Description**: Display label image with interactive compliance markers.

**Acceptance Criteria**:
- Label image rendered on HTML5 Canvas
- Compliance markers overlaid at extracted element positions
- Color-coded by severity: red (CRITICAL), orange (MAJOR), yellow (MINOR), green (PASS)
- Click marker to view compliance details in modal
- Modal shows: regulation reference, status, severity, reasoning, corrective advisory
- Zoom and pan controls available

**Inputs**: ProductVersion ID, label image URL, ComplianceItem array
**Outputs**: Interactive canvas with clickable markers
**Edge Cases**: Missing bounding boxes display list view instead, overlapping markers stacked with z-index

---

### FR-8: Override Mechanism
**Description**: Reviewers can override AI compliance decisions with rationale.

**Acceptance Criteria**:
- Only REVIEWER and ADMIN roles can override
- Override requires rationale (text, required field)
- Original AI decision preserved in audit log
- Risk score recalculated after override
- ProductVersion.risk_classification updated
- AuditLog entry created with: original_status, new_status, rationale, reviewer_id

**Inputs**: ComplianceItem ID, new status (PASS/FAIL), rationale
**Outputs**: Updated ComplianceItem, updated RiskSummary, AuditLog entry
**Edge Cases**: Empty rationale rejected with 400 error, unauthorized users get 403 error

---



### FR-9: PDF Report Generation
**Description**: Generate downloadable compliance reports.

**Acceptance Criteria**:
- PDF includes: product details, label image, extracted data summary, license info, compliance items with citations, risk summary, corrective advisories, timestamp, generator identity
- Generated using ReportLab or WeasyPrint
- Report generation completes in <10 seconds
- PDF stored and download URL returned

**Inputs**: ProductVersion ID
**Outputs**: PDF file URL, metadata (size, page count)
**Edge Cases**: Large images resized to fit page, many compliance items paginated

---

### FR-10: Audit Logging
**Description**: Immutable audit trail for all compliance decisions.

**Acceptance Criteria**:
- All validation events logged with: event_type, entity_type, entity_id, user_id, event_data, timestamp
- Audit logs cannot be updated or deleted (enforced at model level)
- Logs indexed for fast querying
- Export to CSV supported
- Logs include: VALIDATION, OVERRIDE, RULE_CHANGE, USER_ACTION events

**Inputs**: Event type, entity details, user ID, event data
**Outputs**: AuditLog record
**Edge Cases**: Database write failure retries 3 times, critical failures logged to file

---

## 5. Non-Functional Requirements

### Performance
- Label extraction (Gemini): <10 seconds (95th percentile)
- License parsing (OpenAI): <5 seconds (95th percentile)
- Regulation retrieval (OpenSearch): <2 seconds (95th percentile)
- Compliance reasoning (OpenAI): <15 seconds (95th percentile)
- Total validation time: <45 seconds (95th percentile)
- PDF generation: <10 seconds

### Scalability
- Support 10,000 products in MVP
- Support 100,000 compliance items
- Support 500 regulations in OpenSearch
- Support 50 concurrent users
- Database query optimization for large datasets

### Security
- Authentication required for all endpoints (Django session-based)
- Role-based access control (Admin/Reviewer/Viewer)
- HTTPS/TLS for all API calls
- API keys stored in environment variables, never in code
- Sensitive data (license numbers) encrypted at rest
- Input validation and sanitization on all user inputs
- CSRF protection enabled (Django middleware)

### Cost Management
- Gemini usage: ~$0.002 per image
- OpenAI usage: ~$0.01 per validation
- Total estimated cost: ~$0.012 per product validation
- Cache extraction results (24-hour TTL)
- Cache compliance results (7-day TTL)
- Use gpt-4o-mini for simpler tasks (license parsing)
- Monitor API usage, set budget alerts

### Auditability
- All compliance decisions logged with timestamp, user, reasoning
- Audit logs immutable (no updates/deletes)
- Audit log export to CSV for external review
- Regulatory rule changes tracked with effective dates
- Override rationale required and logged

### Explainability
- Every ComplianceItem includes regulatory citation
- OpenAI reasoning stored and displayed
- Confidence scores shown for all AI outputs
- Override rationale required and displayed
- Corrective advisories provided for all failures

### Reliability
- Retry logic for LLM API calls (3 attempts with exponential backoff)
- Graceful degradation on API failures (flag for manual review)
- Database transaction handling for data consistency
- Error logging with Sentry integration
- Health check endpoints for monitoring

---

## 6. Acceptance Criteria Summary

### Critical Success Criteria
1. **Validation Time**: Complete validation in <45 seconds (95th percentile)
2. **Accuracy**: >85% agreement with manual review on compliance decisions
3. **Explainability**: 100% of compliance items include regulatory citations
4. **Auditability**: 100% of decisions logged immutably
5. **Usability**: Interactive UI with clickable compliance markers

### Quality Metrics
- Gemini extraction confidence: >0.8 average
- OpenAI reasoning confidence: >0.85 average
- OpenSearch retrieval relevance: >0.7 average similarity score
- Override rate: <20% (indicates AI accuracy)
- User adoption: 10+ products validated in first week

---

## 7. Risk Assessment

### Technical Risks
- **LLM Variance**: Non-deterministic outputs (Mitigation: Cache results, temperature=0)
- **API Rate Limits**: Gemini/OpenAI rate limits (Mitigation: Retry logic, queue system)
- **OCR Quality**: Poor quality images (Mitigation: Flag low confidence for re-upload)
- **Vector Retrieval Gaps**: Missed relevant regulations (Mitigation: Fallback core regulations)

### Business Risks
- **Regulatory Completeness**: Only 20-30 rules in MVP (Mitigation: Focus on most common violations)
- **Manual Review Dependency**: 20-30% flagged for review (Mitigation: Prioritize by risk level)
- **Cost at Scale**: $12K per 1M validations (Mitigation: Aggressive caching, model optimization)

---

## 8. Success Metrics

### Primary Metrics
- Validation time: <45 seconds (vs. 7-10 days manual)
- Compliance accuracy: >85% agreement with manual review
- User adoption: 10+ products validated in first week

### Secondary Metrics
- Override rate: <20%
- Dashboard engagement: 5+ views per user per week
- Report generation: 3+ reports per product
- API cost per validation: <$0.015

---

## 9. Dependencies

### External Services
- Google Gemini API (gemini-2.5-flash)
- OpenAI API (gpt-4o-mini, gpt-5-nano)
- OpenSearch 2.x (Docker container for MVP)
- PostgreSQL 8+

### Internal Dependencies
- Django 5.0+ with DRF
- sentence-transformers for embeddings
- Tesseract OCR for license documents
- PyPDF2 for PDF text extraction
- ReportLab for PDF generation

---

## 10. Glossary

- **Product**: A food item with a unique label
- **ProductVersion**: Immutable snapshot of a product label at a point in time
- **ExtractedLabelData**: Structured JSON output from Gemini label extraction
- **License**: FSSAI license information for a product
- **RegulationChunk**: Semantic chunk of FSSAI regulation stored in OpenSearch
- **ComplianceItem**: Single validation result (pass/fail) for one regulatory requirement
- **RiskSummary**: Aggregated risk score and classification for a ProductVersion
- **AuditLog**: Immutable record of all system events and decisions
- **RAG**: Retrieval-Augmented Generation (retrieve regulations, then reason with LLM)
- **Override**: Human reviewer decision to change AI validation result with rationale
- **Severity**: Classification of compliance violation impact (CRITICAL/MAJOR/MINOR)

---

## 11. Future Enhancements (Post-MVP)

- Multi-category expnasion (drugs, cosmetics, electronics)
- State-level regulations
- Automated regulation scraping and ingestion
- Marketplace API integrations (Amazon, Flipkart, BigBasket)
- Fine-tuned compliance LLM for consistency and cost reduction
- Consumer-facing compliance scores and trust badges
- Collaborative workflows with multi-user approval
- Advanced analytics and predictive risk modeling
- Mobile application
- Real-time FSSAI license verification API integration
