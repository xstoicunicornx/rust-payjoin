- Release with the other bindings from the shared payjoin-ffi tag, at
  its version, shipping the Android and iOS libraries that release
  builds twice and attests. Earlier versions, up to 0.1.4, were
  published on their own.
- **Breaking:** drop the x86 Android ABI and the Intel iOS simulator,
  which the release does not build. Android supports arm64, armv7 and
  x86_64; iOS supports devices and arm64 simulators.
