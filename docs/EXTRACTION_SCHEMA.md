# TraceAI Extraction Schema

## Purpose

This document defines the information TraceAI
must extract from internship listings.

## Fields

| Field | Data Type | Description |
|---|---|---|
| company_name | String | Company name |
| job_title | String | Internship role |
| duration | String | Internship duration |
| location | String | Work location |
| work_mode | String | Remote, hybrid or onsite |
| compensation_details | String | Exact payment information |
| fee_details | String | Any mentioned fees |
| responsibilities | Array | Internship responsibilities |
| eligibility | Array | Candidate requirements |
| required_skills | Array | Required skills |
| application_process | String | How to apply |
| other_conditions | Array | Additional conditions |

## Missing Information Rules

- Missing single-value fields: null
- Missing list fields: empty arrays
- Unclear information must not be guessed.
- Extracted information must be supported by
  the supplied internship listing.

## Important Rule

The LLM extracts information.

Python handles classification, warning detection
and preference matching.