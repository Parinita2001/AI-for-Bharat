# Technical Design Document: Label Compliance Engine

## 1. System Overview

The Label Compliance Engine automates food label compliance validation using a hybrid AI architecture:
- **Gemini (gemini-2.5-flash)**: Image-based label extraction (vision optimized)
- **OpenAI (gpt-4o-mini, gpt-5-nano)**: License parsing + compliance reasoning (reasoning optimized)
- **OpenSearch**: Vector DB for RAG over FSSAI regulations (3072-dimensional embeddings)
- **Django + PostgreSQL 8+**: Backend and structured storage
- **Bootstrap + jQuery**: Interactive frontend

**Key Principle**: Separation of concerns - vision (Gemini) vs. reasoning (OpenAI) vs. retrieval (OpenSearch).

---

## 2. High-Level Architecture

```
User (Browser)
    ↓
Frontend (Django Templates + Bootstrap + jQuery)
    ↓
Django Web Layer (Views + DRF)
    ↓
    ├─→ Gemini API (Label Extraction)
    ├─→ OpenAI API (License Parsing + Compliance Reasoning)
    └─→ OpenSearch (Regulation Retrieval)
    ↓
Compliance Engine (Orchestration + Risk Scoring)
    ↓
PostgreSQL Database
```

**Layer Responsibilities**:
- **Frontend**: Product management, label upload, interactive compliance visualization, bulk processing
- **Django**: Request handling, authentication, business logic orchestration
- **Gemini (gemini-2.5-flash)**: Extract structured JSON from label images
- **OpenAI (gpt-4o-mini for license parsing, gpt-5-nano for compliance)**: Parse license documents, perform compliance reasoning with RAG
- **OpenSearch**: Semantic search for relevant regulations (3072-dimensional embeddings)
- **Compliance Engine**: Orchestrate extraction → retrieval → reasoning → scoring
- **PostgreSQL 8+**: Store products, versions, extracted data, compliance results

---

## 3. Data Flow

**Complete Validation Pipeline**:

1. User uploads label image → Django creates ProductVersion
2. Gemini API called with image + extraction prompt
3. Gemini returns structured JSON (ingredients, nutrition, claims, etc.)
4. ExtractedLabelData stored in PostgreSQL
5. User uploads license document (optional)
6. Text extracted from PDF/image (PyPDF2/Tesseract)
7. OpenAI API called with text + parsing prompt
8. OpenAI returns structured license JSON
9. ExtractedLicenseData stored in PostgreSQL
10. System generates embedding query from label data
11. OpenSearch performs semantic search
12. Top-5 relevant regulations retrieved with citations
13. RAG prompt constructed (label + license + regulations)
14. OpenAI API called with RAG prompt
15. OpenAI returns structured compliance results with citations
16. ComplianceItems stored in PostgreSQL
17. Risk score calculated and aggregated
18. RiskSummary stored, ProductVersion updated
19. UI displays interactive compliance markers on label image

---

## 4. Gemini Label Extraction

**Purpose**: Extract structured data from label images.

**Prompt Template**:
```
You are an expert food label analyst for FSSAI compliance in India.

Extract ALL information in strict JSON format:
1. ingredients: Array of ingredient names in order
2. claims: Array of health/nutritional claims
3. nutrition_table: Object with energy_kcal, protein_g, carbohydrates_g, total_fat_g, sugar_g, sodium_mg
4. net_quantity: String with number and unit (e.g., "500g")
5. mrp: String with price
6. manufacturer_name: String
7. manufacturer_address: Complete address
8. allergens: Array of allergen declarations
9. fssai_license_on_label: 14-digit number if visible, else null

Return ONLY valid JSON with confidence_scores for each field.
If a field cannot be extracted, set it to null.
Do not hallucinate.
```

**JSON Schema**:
```python
{
  "ingredients": ["ingredient1", "ingredient2"],
  "claims": ["High in Protein"],
  "nutrition_table": {
    "energy_kcal": 450,
    "protein_g": 12.5,
    "carbohydrates_g": 60.0,
    "total_fat_g": 15.0,
    "sugar_g": 8.0,
    "sodium_mg": 200
  },
  "net_quantity": "500g",
  "mrp": "Rs. 150",
  "manufacturer_name": "ABC Foods Pvt Ltd",
  "manufacturer_address": "123 Industrial Area, Mumbai 400001",
  "allergens": ["Contains milk"],
  "fssai_license_on_label": "12345678901234",
  "confidence_scores": {
    "ingredients": 0.95,
    "nutrition_table": 0.85,
    ...
  }
}
```

**Validation**:
- Validate against JSON schema
- Check confidence thresholds (>0.7 for critical fields)
- Validate FSSAI license format (14 digits)
- Flag low-confidence extractions for manual review

**Retry Logic**: 3 attempts with exponential backoff (1s, 2s, 4s)

---

## 5. OpenAI License Parsing

**Purpose**: Parse FSSAI license documents into structured JSON.

**Text Extraction**:
```python
def extract_text_from_license(file_path):
    if file_path.endswith('.pdf'):
        # Use PyPDF2
        return extract_pdf_text(file_path)
    else:
        # Use Tesseract OCR
        return pytesseract.image_to_string(Image.open(file_path))
```

**Prompt Template**:
```
Extract FSSAI license information from this text:

1. license_number: 14-digit FSSAI license number
2. business_name: Registered business name
3. valid_from: Start date (YYYY-MM-DD)
4. valid_until: Expiry date (YYYY-MM-DD)
5. business_address: Complete address
6. license_type: Type (e.g., "State License")

Return ONLY valid JSON with confidence score.
If a field cannot be extracted, set it to null.

LICENSE TEXT:
{license_text}
```

**Validation**:
- Validate license number format (14 digits)
- Check expiry date (flag if <90 days)
- Validate date logic (expiry > start)
- Flag low confidence (<0.7) for manual verification

---

## 6. OpenSearch Vector Index

**Purpose**: Store FSSAI regulations as embeddings for semantic search.

**Regulation Chunking**:
- Split regulations pdf page wise
- Keep chunks under 10000 tokens
- Overlap between chunks to preserve context

**Embedding Generation**:
```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer('all-mpnet-base-v2')  # 3072 dimensions (OpenAI text-embedding-3-large compatible)

def generate_embedding(text):
    return model.encode(text).tolist()
```

**Index Schema**:
```python
{
  "settings": {
    "index": {"knn": True}
  },
  "mappings": {
    "properties": {
      "regulation_id": {"type": "keyword"},
      "regulation_reference": {"type": "text"},
      "requirement_text": {"type": "text"},
      "category": {"type": "keyword"},
      "severity": {"type": "keyword"},
      "embedding": {
        "type": "knn_vector",
        "dimension": 3072,
        "method": {
          "name": "hnsw",
          "space_type": "cosinesimilarity"
        }
      }
    }
  }
}
```

**Search Strategy**:
```python
def search_regulations(query_text, category='FOOD', top_k=5):
    query_embedding = generate_embedding(query_text)
    
    return opensearch_client.search(
        index="fssai_regulations",
        body={
            "size": top_k,
            "query": {
                "bool": {
                    "must": [{"knn": {"embedding": {"vector": query_embedding, "k": top_k}}}],
                    "filter": [{"term": {"category": category}}]
                }
            }
        }
    )
```

---

## 7. OpenAI Compliance Reasoning (RAG)

**Purpose**: Validate label data against retrieved regulations using RAG.

**RAG Prompt Template**:
```
You are an expert FSSAI compliance auditor.

Validate the extracted label data against relevant FSSAI regulations.

EXTRACTED LABEL DATA:
{label_data_json}

EXTRACTED LICENSE DATA:
{license_data_json}

RELEVANT FSSAI REGULATIONS:
{retrieved_regulations}

INSTRUCTIONS:
1. For each regulation, determine PASS or FAIL
2. Assign severity: CRITICAL/MAJOR/MINOR
3. Provide reasoning citing the regulation
4. If failed, provide corrective advisory
5. ONLY cite regulations provided above

Return ONLY valid JSON:
{
  "compliance_items": [
    {
      "regulation_reference": "FSSAI Regulation 2.1.3",
      "status": "PASS" or "FAIL",
      "severity": "CRITICAL" or "MAJOR" or "MINOR",
      "reasoning": "Detailed explanation",
      "corrective_advisory": "How to fix (if failed)",
      "confidence": 0.95
    }
  ]
}
```

**Citation Enforcement**:
```python
def enforce_citations(response, retrieved_regulations):
    valid_citations = {reg['regulation_reference'] for reg in retrieved_regulations}
    
    for item in response['compliance_items']:
        if item['regulation_reference'] not in valid_citations:
            # Hallucinated citation - flag for review
            item['status'] = 'MANUAL_REVIEW'
    
    return response
```

**OpenAI Configuration**:
```python
{
    'model': 'gpt-5-nano',  # Use gpt-4o-mini for license parsing
    'temperature': 0.0,  # Deterministic
    'max_tokens': 2000,
    'response_format': {'type': 'json_object'}
}
```

---

## 8. Risk Scoring Engine

**Risk Classification Rules**:
```python
def calculate_risk(compliance_items):
    critical = sum(1 for i in compliance_items if i.status=='FAIL' and i.severity=='CRITICAL')
    major = sum(1 for i in compliance_items if i.status=='FAIL' and i.severity=='MAJOR')
    minor = sum(1 for i in compliance_items if i.status=='FAIL' and i.severity=='MINOR')
    
    risk_score = (critical * 10) + (major * 5) + (minor * 1)
    
    if critical > 0 or risk_score >= 20:
        classification = 'HIGH'
    elif risk_score >= 10:
        classification = 'MODERATE'
    else:
        classification = 'LOW'
    
    return {
        'risk_score': risk_score,
        'risk_classification': classification,
        'critical_count': critical,
        'major_count': major,
        'minor_count': minor
    }
```

**Severity Examples**:
- **CRITICAL**: Missing license, prohibited claims, missing allergen declaration
- **MAJOR**: Ingredients not in order, incomplete nutrition table
- **MINOR**: Low confidence extraction, formatting issues

---

## 9. Data Models (Django)

```python
class Product(models.Model):
    product_id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    product_name = models.CharField(max_length=255)
    brand_name = models.CharField(max_length=255, blank=True)
    category = models.CharField(max_length=50, choices=[('FOOD', 'Food')])
    created_at = models.DateTimeField(auto_now_add=True)
    created_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)

class ProductVersion(models.Model):
    version_id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    product = models.ForeignKey(Product, on_delete=models.CASCADE, related_name='versions')
    version_number = models.CharField(max_length=20)
    label_image_url = models.TextField()
    label_image_hash = models.CharField(max_length=64)
    status = models.CharField(max_length=20, choices=[
        ('PENDING', 'Pending'), ('EXTRACTING', 'Extracting'),
        ('EXTRACTED', 'Extracted'), ('VALIDATING', 'Validating'),
        ('COMPLETED', 'Completed'), ('FAILED', 'Failed')
    ])
    risk_classification = models.CharField(max_length=20, null=True)
    risk_score = models.IntegerField(null=True)
    uploaded_at = models.DateTimeField(auto_now_add=True)

class License(models.Model):
    license_id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    product = models.ForeignKey(Product, on_delete=models.CASCADE)
    license_number = models.CharField(max_length=20)
    business_name = models.CharField(max_length=255)
    valid_from = models.DateField(null=True)
    valid_until = models.DateField(null=True)
    extraction_confidence = models.FloatField(null=True)
    expiring_soon = models.BooleanField(default=False)
    expired = models.BooleanField(default=False)

class ExtractedLabelData(models.Model):
    extraction_id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    version = models.OneToOneField(ProductVersion, on_delete=models.CASCADE)
    data = models.JSONField()  # Gemini extraction output
    extracted_at = models.DateTimeField(auto_now_add=True)

class ComplianceItem(models.Model):
    item_id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    version = models.ForeignKey(ProductVersion, on_delete=models.CASCADE)
    regulation_reference = models.CharField(max_length=255)
    status = models.CharField(max_length=20, choices=[
        ('PASS', 'Pass'), ('FAIL', 'Fail'), ('MANUAL_REVIEW', 'Manual Review')
    ])
    severity = models.CharField(max_length=20, choices=[
        ('CRITICAL', 'Critical'), ('MAJOR', 'Major'), ('MINOR', 'Minor')
    ])
    reasoning = models.TextField()
    corrective_advisory = models.TextField(blank=True)
    confidence = models.FloatField(null=True)
    overridden = models.BooleanField(default=False)
    override_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    override_rationale = models.TextField(blank=True)
    validated_at = models.DateTimeField(auto_now_add=True)

class RiskSummary(models.Model):
    summary_id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    version = models.OneToOneField(ProductVersion, on_delete=models.CASCADE)
    risk_score = models.IntegerField()
    risk_classification = models.CharField(max_length=20)
    critical_count = models.IntegerField(default=0)
    major_count = models.IntegerField(default=0)
    minor_count = models.IntegerField(default=0)

class AuditLog(models.Model):
    log_id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    event_type = models.CharField(max_length=50)
    entity_type = models.CharField(max_length=50)
    entity_id = models.UUIDField()
    user = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    event_data = models.JSONField()
    timestamp = models.DateTimeField(auto_now_add=True)
```

**Relationships**:
- Product → ProductVersion (1:N)
- ProductVersion → ExtractedLabelData (1:1)
- ProductVersion → ComplianceItem (1:N)
- ProductVersion → RiskSummary (1:1)
- Product → License (1:N)

---

## 10. API Endpoints

### POST /api/products/
Create new product.
```json
Request: {"product_name": "Organic Peanut Butter", "brand_name": "HealthyFoods", "category": "FOOD"}
Response: {"product_id": "uuid", "product_name": "...", "created_at": "..."}
```

### POST /api/products/{id}/label/
Upload label image.
```
Request: multipart/form-data with label_image file
Response: {"version_id": "uuid", "status": "EXTRACTING", "uploaded_at": "..."}
```

### POST /api/products/{id}/license/
Upload license document.
```
Request: multipart/form-data with license_document file
Response: {"license_id": "uuid", "status": "PARSING", "uploaded_at": "..."}
```

### POST /api/products/{id}/evaluate/
Trigger compliance evaluation.
```json
Request: {"version_id": "uuid"}
Response: {"version_id": "uuid", "status": "VALIDATING"}
```

### GET /api/products/{id}/compliance/
Get compliance results.
```json
Response: {
  "product_id": "uuid",
  "latest_version": {"version_id": "uuid", "risk_classification": "MODERATE", "risk_score": 15},
  "compliance_items": [
    {
      "regulation_reference": "FSSAI Regulation 2.1.3",
      "status": "FAIL",
      "severity": "MAJOR",
      "reasoning": "Ingredients not in descending order",
      "corrective_advisory": "Reorder ingredients by weight"
    }
  ]
}
```

### POST /api/compliance/{item_id}/override/
Override compliance decision.
```json
Request: {"new_status": "PASS", "rationale": "AI misinterpreted layout"}
Response: {"item_id": "uuid", "status": "PASS", "overridden": true, "updated_risk": {...}}
```

### GET /api/products/{id}/report/
Generate PDF report.
```json
Response: {"report_url": "https://...", "generated_at": "..."}
```

---

## 11. Frontend Components

### Label Upload Form
- Drag-and-drop image upload
- File validation (JPG/PNG, max 10MB)
- Progress indicator during extraction

### Interactive Compliance View
- Label image displayed on HTML5 Canvas
- Compliance markers overlaid (color-coded by severity)
- Click marker to view compliance details modal
- Zoom/pan controls

### Compliance Detail Modal
- Regulation reference
- Pass/fail status with icon
- Severity badge
- OpenAI reasoning
- Corrective advisory (if failed)
- Override button (for reviewers)

### Override Form
- New status selection (PASS/FAIL)
- Rationale text area (required)
- Confirmation dialog
- Real-time risk recalculation

---

## 12. Technology Stack

**Backend**:
- Django 5.0+ (Python 3.11+)
- Django REST Framework
- PostgreSQL 8+
- OpenSearch 2.x
- Celery (optional for async)

**AI/LLM**:
- Google Gemini API (gemini-2.5-flash)
- OpenAI API (gpt-4o-mini, gpt-5-nano)
- sentence-transformers (all-mpnet-base-v2 for 3072-dimensional embeddings)
- Tesseract OCR, PyPDF2

**Frontend**:
- Django Templates
- Bootstrap 5
- jQuery 3.7+
- Chart.js
- HTML5 Canvas

**Key Packages**:
```
django==5.0.0
djangorestframework==3.14.0
psycopg2-binary==2.9.9
opensearch-py==2.4.0
google-generativeai==0.3.0
openai==1.6.0
sentence-transformers==2.2.2
pytesseract==0.3.10
PyPDF2==3.0.1
reportlab==4.0.7
```

---

## 13. Performance & Cost

**Performance Targets**:
- Gemini extraction: <10s
- OpenAI license parsing: <5s
- OpenSearch retrieval: <2s
- OpenAI compliance reasoning: <30s
- Total validation: <45s

**Cost Optimization**:
- Gemini: ~$0.002 per image
- OpenAI: ~$0.01 per validation
- Total: ~$0.012 per product
- Cache results (24h for extraction, 7d for compliance)

---

## 14. Security & Compliance

**Authentication**: Django session-based auth
**Authorization**: Role-based (Admin/Reviewer/Viewer)
**Data Encryption**: Sensitive data encrypted at rest
**API Keys**: Stored in environment variables
**Audit Logging**: Immutable logs for all decisions
**HTTPS**: All API calls over TLS

---

## 15. MVP Limitations

- **Regulatory Coverage**: 20-30 core rules (not comprehensive)
- **LLM Variance**: Non-deterministic outputs (cache to mitigate)
- **Manual Review**: 20-30% of cases flagged for review
- **OCR Quality**: May fail on low-quality images
- **Cost at Scale**: $12K per 1M validations
- **No Real-Time Updates**: Regulations manually curated

---

## 17. Future Roadmap

- Multi-category expansion (drugs, cosmetics, electronics)
- State-level regulations
- Automated regulation scraping
- Marketplace API integrations
- Fine-tuned compliance LLM
- Consumer-facing trust scores
- Collaborative workflows
- Advanced analytics

---

## 18. Conclusion

This design provides a complete, hackathon-ready architecture using:
- **Hybrid AI**: Gemini (vision) + OpenAI (reasoning) + OpenSearch (retrieval)
- **Clear Separation**: Vision, reasoning, and retrieval as distinct concerns
- **Explainability**: Every decision includes citations and reasoning
- **Auditability**: Immutable logs for compliance defensibility
- **Cost Optimization**: Strategic use of models minimizes API costs

The system is scoped for 2-3 day build while maintaining production-grade principles.
