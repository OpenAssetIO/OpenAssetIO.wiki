This page covers details of the various scenarios in which we foresee OpenAssetIO being used within other projects.

## A: Integration into `C++` `Qt` desktop application

- Existing Qt application based around a `QApplication`.
- Built to some variation of the [VFX Reference Platform](https://vfxplatform.com) (CY20 onwards).
- No integrated Python interpreter.
- May have existing dependencies on `boost`, `tbb` or other VFX Reference Platform libs.
- Build and dependency management tooling unknown.


## B: Integration in to `C++`/`Python` `Qt` desktop application

- As [A] but with an integrated Python interpreter that binds application-native SDK objects.
- Python may still be `2.x`.


## C: Standalone `Python` pipeline script

- Light-weight pipeline script/tool written in pure `Python`.


## D: Invocation by another library/framework

- Other frameworks may wish to support the resolution of indirect internal references (eg: Asset Resolver in USD, OpenTimelineIO).


## E: Invocation from other languages (eg: JavaScript)

- Extension of tools not traditionally designed around the M&E toolchain, eg: Photoshop's [UXP API](https://www.adobe.io/photoshop/uxp/2022/uxp/reference-js/).

## F: Project CI

## G*: Managers with SDKs in languages other than `C++`/`Python`

- Managers may already be abstracted over some service-based interface, but already have SDKs in other languages.
- Being able to bridge to these would avoid the need to recreate these in `C++` or `Python`.


> \* Speculative