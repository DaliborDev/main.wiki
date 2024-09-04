# All things bazel


## Notes
### title: Whats up with stdlib rule?
### date: 04-09-2024

Rule is necessary because as of Go 1.20, precompiled packages are no longer distributed along with go, therefore they need to be compiled on spot.