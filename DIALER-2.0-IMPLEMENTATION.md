# Dialer 2.0 implementation notes

- Retained the supplied app's existing package ID and signing configuration.
- Bumped versionName to 2.0 and versionCode to 4.
- Renamed the main theme studio entry point and screen title to Customise Centre.
- Enforced the configured app-level SIM policy for outgoing calls: SIM 1, SIM 2, or Last Used cannot be overridden by a contact-specific SIM preference or stale UI selection.
- If the configured SIM is unavailable, the call is stopped with an explanatory error instead of silently falling back to SIM 1 or an Android calling account that was not mapped to the configured SIM.
- Ask Every Time continues to support deliberate SIM selection.
- Missed-call notification callbacks now route through the same policy and no longer use the incoming call's SIM as an override.
- Emergency calls remain delegated to Android's emergency-call routing.

Build workflow is included in the complete edited source ZIP. Local build verification is blocked because services.gradle.org could not be resolved from this environment.