# Partner invite site deployment

Staging only. For Apple: verify the app actually contains the signed App Clip target, register the App Clip experience, publish the AASA file at the apex domain, and confirm no redirect and a correct Apple CDN fetch. The invite landing page neither reveals nor redeems an invite.

Before Android 1.1.2 App Link QA, publish `/.well-known/assetlinks.json` with relation `delegate_permission/common.handle_all_urls`, `target.namespace=android_app`, `target.package_name=com.venusdigital.eclipsebond` and the exact **Play app signing** SHA-256 certificate fingerprint. This staging branch intentionally has no placeholder fingerprint. The Google Play button passes the opaque token with the install referrer; manual fallback code stays in the invite text.

Use a separate web deployment approval/checkpoint and verify the main Venus Digital pages remain unchanged. The draft branch is not yet public hosting.
