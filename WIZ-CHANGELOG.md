<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the OpenColorIO Project. -->

# Wizard fork changes

## `wiz/RB-2.6`

This branch starts at upstream [v2.6.0](https://github.com/AcademySoftwareFoundation/OpenColorIO/releases/tag/v2.6.0)
(`10a43ec1`). Wizard clean-room pins a specific commit and builds from source.
Remove each change when an upstream release includes its equivalent.

### Inverse logarithmic exposure on the CPU

[Original change](https://github.com/story-wizard/OpenColorIO/commit/ea725b4c3d7270d84aa7cab262d485bdcaccd1e3)

The inverse CPU renderer uses the authored `logExposureStep` just as the forward
CPU and GPU renderers do. Compared with stock 2.6.0, this changes pixel values
for inverse logarithmic exposure with a non-default step, such as 0.057 for
ACEScct. The default step of 0.088 and all other styles are unaffected.
This preserves the behavior of Wizard's 2.5.2 fork.

The inverse logarithmic CPU renderer now clamps the product of contrast and
gamma to at least 0.001 before division, matching the GPU. This changes results
from the 2.5.2 fork for products below 0.001 or above 1000. Zero contrast now
produces finite results for ordinary finite inputs.

### Dynamic exposure/contrast pivot

[Original change](https://github.com/story-wizard/OpenColorIO/commit/bf067d71c92328247e00643253ebc04c23f41267)

`makePivotDynamic()` and `DYNAMIC_PROPERTY_PIVOT` let callers change the pivot
without rebuilding the processor or recompiling the shader. The default pivot
remains static. CTF has no dynamic pivot token, so a serialized pivot reads
back as static. The C++ and Python APIs both expose this extension.

The added virtual methods change the ABI of `ExposureContrastTransform`.
Build the library and its consumers together using the same fork headers.

### Display aliases in process overrides

When a config enables display aliases, the fork resolves names in
`OCIO_ACTIVE_DISPLAYS` before validating and filtering the active displays.
Multiple names for a display retain its first position. Unknown names still
fail validation. The config file's own active display list still requires
canonical names.

### Scoped file cache for temporary LUTs

The C++ function `WithScopedFileCache` gives a synchronous operation its own
parsed-file cache on the calling thread. Nested calls get independent caches.
Returning or throwing releases the entries and restores the previous cache.
Other threads and callers outside the operation keep their usual cache.

Use a fresh config for readback and keep the bytes at each path stable within
the operation. The scope does not reset path hashes or processor caches.
Existing processors remain usable. The same LUT bytes and interpolation
produce the same pixels.

### Retired since `wiz/RB-2.5`

Upstream 2.6.0 includes the [Metal curve optimization](https://github.com/AcademySoftwareFoundation/OpenColorIO/pull/2342).
The fork no longer carries the array uniform workaround.
