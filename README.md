# Keeper — releases

Public releases-only repo for Keeper, the Android TV app-store app.
This repo holds releases and nothing else — no source.

Each release carries per-ABI APKs plus a version-<abi>.json per ABI
line ({versionCode, versionName, apk, sha256}), which is what
Keeper's built-in updater reads. Updates are anonymous and
token-free; every APK is signed with Keeper's dedicated permanent
keystore, so releases install in place over earlier ones.
