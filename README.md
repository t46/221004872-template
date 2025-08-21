# Verification Certificate System

This directory contains verification certificates that control phase progression in the paper reproduction workflow.

## Certificate Types

### Phase Verification Certificates
- `phase1_verification_complete.json` - Phase 1 (Initial Assessment) completion
- `phase2_verification_complete.json` - Phase 2 (Implementation) completion  
- `phase2.5_verification_complete.json` - Phase 2.5 (Implementation Verification) completion
- `phase3_verification_complete.json` - Phase 3 (Execution) completion
- `phase4_verification_complete.json` - Phase 4 (Analysis) completion
- `phase5_verification_complete.json` - Phase 5 (Validation) completion

## Certificate Format

```json
{
  "phase": "2.5",
  "phase_name": "Implementation Verification",
  "status": "COMPLETE|INCOMPLETE|FAILED",
  "verifier": "phase-completion-verifier",
  "timestamp": "2025-01-XX",
  "requirements_met": {
    "requirement1": true,
    "requirement2": false,
    "requirement3": true
  },
  "blocking_issues": [
    "List of critical issues preventing progression"
  ],
  "recommendations": [
    "List of recommended improvements"
  ],
  "authorized_to_proceed": true,
  "verification_notes": "Detailed notes about verification process"
}
```

## Technical Enforcement

- Next phase agents MUST check for required certificates
- Missing certificates = automatic progression blocking
- `authorized_to_proceed: false` = hard stop
- Only phase-completion-verifier can generate valid certificates

## Usage

Agents automatically check for certificates at phase entry:
```
if (!certificate_exists(required_phase)) {
  halt_with_error("Required verification certificate missing");
}
```
