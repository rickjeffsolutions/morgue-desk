# MorgueDesk
> Chain of custody starts the moment they arrive. We handle the paperwork.

MorgueDesk is an early-stage operations platform for hospital and medical examiner morgues. It is designed to replace the tangle of clipboards, whiteboards, and phone calls that most facilities currently rely on by centralizing body intake, refrigeration tracking, autopsy scheduling, and chain-of-custody documentation in one place. The target users are pathology and medicolegal staff in hospital morgues and county/OCME offices.

## Features
- Body intake logging with intake timestamp and case identifier assignment
- Refrigeration unit allocation and occupancy tracking
- Autopsy scheduling and case queue management
- Specimen and evidence chain-of-custody recordkeeping
- OCME-compliant documentation generation for each case
- EHR case data import to reduce manual data entry

## Integrations
None wired up yet. The concept calls for direct EHR connectivity (HL7/FHIR), but no integration layer has been implemented in the current prototype.

## Architecture
The project is a single-application prototype at this stage. No production database, message queue, or external service connections are in place. Code organization follows a straightforward client/server split intended to be extended as the concept matures.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT