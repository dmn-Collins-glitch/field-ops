# Field Ops

A local-first field visit reporting app for service crews. Single HTML file, no backend,
no accounts. Works offline after the first load and installs to the iPhone Home Screen.

This app ships with **no site data**. Each device loads its own site list from a private
config file (Management → Site configuration). Reports are stored on the device and leave
it only as JSON exports the user downloads.

Site config format:

```json
{"format": "FIELD_OPS_SITES", "version": 1, "org": "DEMO",
 "sites": [{"id": "SITE-A", "label": "Site A"}]}
```
