# Duck Creek Design: Address Verification with Type-Ahead

## Requirement Summary
Implement **address verification with type-ahead** so users can search/select valid addresses while typing, reduce keystroke errors, and improve straight-through processing.

---

## Recommended Solution Pattern in Duck Creek

Use a **hybrid approach**:
1. **Configuration-first UI + orchestration** in Product Studio / Author (forms, rules, state behavior).
2. **Integration layer** for address lookup/verification provider (e.g., USPS, Melissa, Loqate, Smarty, Google Places).
3. **Manuscript expressions/rules** to normalize values, control validation severity, and route exceptions.

---

## Configuration Steps by Duck Creek Area

## 1) Product Studio / Author (Configuration)

### A. Data model additions
Configure address-related fields for each insurable party/location:
- `AddressLine1`
- `AddressLine2`
- `City`
- `StateProvince`
- `PostalCode`
- `County` (optional)
- `Country`
- `AddressVerifiedInd` (Boolean)
- `AddressVerificationStatus` (enum: `NotChecked`, `Suggested`, `Verified`, `OverrideAccepted`, `Failed`)
- `AddressVerificationScore` (numeric/text)
- `AddressSource` (e.g., `TypeAheadProvider`, `ManualEntry`)

### B. UI behavior (type-ahead entry)
Configure form behavior so:
- User types in Address Line 1 or dedicated “Search Address” field.
- After minimum characters (often 3+), the UI requests suggestions.
- Suggestions are displayed in a dropdown.
- On select, mapped fields auto-populate (line1/city/state/postal).
- `AddressVerificationStatus` updates to `Suggested` or `Verified` based on provider response.

### C. Rules and edit checks
Use configurable rules/edit checks for:
- Required fields when quote/bind is attempted.
- State/postal format consistency checks.
- Referral or blocking behavior when status is `Failed`.
- UW warning when user overrides a verified/suggested address.

### D. Workflow / status transitions
Configure progression rules such as:
- At quote: allow `Verified` and `OverrideAccepted`; warn on `NotChecked`.
- At bind: block `Failed` unless privileged override role.
- On address field change: reset status to `NotChecked`.

---

## 2) Integration Configuration (Configuration + light implementation)

### A. Service endpoint setup
Configure an integration endpoint for:
- **Type-ahead lookup** (query string -> suggestion list)
- **Full verification** (selected address -> standardized/DPV-like response)

### B. Mapping / transformation
Configure request/response mappings:
- Input from Duck Creek fields to provider schema.
- Output from provider to Duck Creek fields and status fields.

### C. Performance and resiliency settings
Prefer configurable controls for:
- Timeout thresholds
- Retry policy
- Circuit breaker/fallback mode
- Caching TTL for repeated lookups

### D. Environment management
Use environment-specific configuration for API keys/URLs and avoid hardcoding.

---

## 3) Manuscript Usage

Use Manuscript primarily for business logic expressions and final decisioning, such as:
- Determining pass/warn/fail thresholds from provider score.
- Setting referral flags based on mismatch or missing unit/apartment details.
- Normalizing display text (uppercase state, ZIP+4 formatting if required).

Keep Manuscript logic declarative and avoid embedding vendor-specific parsing that belongs in the integration layer.

---

## What is Configuration vs. Code?

## Achievable via Configuration (preferred first)
- Data fields and enums for verification state.
- Screen layout and field visibility/editability.
- Rule triggers (when to validate, when to warn/block).
- Basic request/response field mapping.
- Workflow controls (quote/bind gating).
- Environment-level endpoint and credential references.

## Usually Requires Code / Customization
- Real-time async type-ahead service call behavior if not available natively in your deployed UI pattern.
- Custom connector/adaptor for provider-specific auth/signature scheme.
- Advanced parsing when provider response is nested/complex and cannot be mapped cleanly.
- Custom client-side UX enhancements (debouncing, keyboard navigation, high-volume suggestion rendering).
- Observability hooks beyond standard logs (custom telemetry/events).

---

## Practical Implementation Sequence

1. Configure data fields/status model.
2. Configure UI fields and validation lifecycle.
3. Configure integration endpoint + mappings.
4. Add Manuscript rules for final pass/warn/fail decision.
5. Implement minimal code only where configuration limits are reached (connector/UI extension).
6. Test with scenarios:
   - Perfect match
   - Near match with suggestion
   - Invalid/non-deliverable
   - User override
   - Provider timeout/fallback

---

## Governance / Best Practices

- Treat provider output as **assistive** unless regulation requires strict validation.
- Log selected/suggested/original address for auditability.
- Version rules separately from endpoint credentials.
- Keep UX forgiving at quote, stricter at bind/issue.
- Add feature toggle for phased rollout by state/product.

---

## Example Decision Matrix

- `Verified` + high confidence -> allow progression.
- `Suggested` but not accepted -> warning, allow quote, block bind (configurable).
- `Failed` or timeout -> referral or block based on channel/role.
- `OverrideAccepted` -> allow with reason capture + audit trail.

---

## Notes for Duck Creek Teams

Because Duck Creek implementations vary by version (Policy, OnDemand, distribution channel, and front-end pattern), aim for:
- **Maximum configuration in Product Studio/Author and rules**,
- **Thin integration code**,
- **Minimal UI customization only for type-ahead UX gaps**.

This gives maintainability and faster change cycles when provider/API behavior changes.
