Wayfire and wlroots development has been quite rapid, resulting sometimes in breaking changes for plugins like wstroke. While the latest version of wstroke aims to support the latest available Wayfire version, you can use previous versions to compile against older Wayfire releases.

## wstroke releases

The following table lists the correspondence between wstroke, Wayfire and wlroots releases:

| wstroke version | Wayfire version | wlroots version |
| --------------- | --------------- | --------------- |
| 2.2.1           | 0.8.0 - 0.9.0   | 0.16 - 0.18     |
| 2.4.0           | 0.10.0          | 0.19            |
| 2.5.0           | unreleased      | 0.20            |

Each release has a corresponding git tag, in the format of `vx.y.z`, so you can use `git checkout` to use it.

## Additional supported configurations

Development versions of Wayfire are supported to some extend according to the following:
 - For Wayfire version 0.7.0, use the [wayfire-0.7 branch](https://github.com/dkondor/wstroke/tree/wayfire-0.7) (run `git checkout wayfire-0.7` before building).
 - For older Wayfire versions of the 0.8.0 series (between commits [3cca6c9](https://github.com/WayfireWM/wayfire/commit/3cca6c9fee35ea8671da2b1c3f56ca61045ea693) and [d1f33e5](https://github.com/WayfireWM/wayfire/commit/d1f33e58326175f6437d0345ac78b0bb9f03b889)), use [this state](https://github.com/dkondor/wstroke/tree/4f2e8f00e4c734ac6fc3698bc4cfc504fe47a311) (run `git checkout 4f2e8f0` before building). If using multiple monitors, you can separately apply the fix to [issue #5](https://github.com/dkondor/wstroke/issues/5): `git cherry-pick 1c02905a4e`
 - For newer development versions of the 0.8.0 series (between commits [d1f33e5](https://github.com/WayfireWM/wayfire/commit/d1f33e58326175f6437d0345ac78b0bb9f03b889) and
 [3ac0284](https://github.com/WayfireWM/wayfire/commit/3ac028406cc3697dd40c128721fb6e681b00c337)), use [this state](https://github.com/dkondor/wstroke/tree/0401b4f608c7d265a10fa2e7f4ce2dafb9caca4b)  (run `git checkout 0401b4f` before building). If using multiple monitors, you can separately apply the fix to [issue #5](https://github.com/dkondor/wstroke/issues/5): `git cherry-pick 1c02905a4e`
 - For version [0.8.0](https://github.com/WayfireWM/wayfire/tree/v0.8.0),  [0.9.0](https://github.com/WayfireWM/wayfire/tree/v0.9.0), or the development version in the 0.10.0 series up to commit [448ce8b](https://github.com/WayfireWM/wayfire/commit/448ce8b5be341f91b9f3b10ee9d4f3ea8cd57819), use releases of the 2.2 series, the latest available one is [2.2.1](https://github.com/dkondor/wstroke/tree/v2.2.1) (run `git checkout v2.2.1` before building). This version supports building against wlroots versions 0.16-0.18. However, the version of wlroots should be the same that was used for building Wayfire (this should be detected during compilation).
 - For older versions in the 0.10.0 series (between commits [fe33cfa](https://github.com/WayfireWM/wayfire/commit/fe33cfa5b03f11cb9749694929cc33583464bda0) and [544427d](https://github.com/WayfireWM/wayfire/commit/544427d617c9f643af2e2f3dbcbff5513c7d55f1), use releases of the 2.3 series, the latest available one is [2.3.0](https://github.com/dkondor/wstroke/tree/v2.3.0) (run `git checkout v2.3.0` before building). This requires wlroots version 0.18.
 - For slightly old versions of Wayfire in the 0.10.0 series (between commits [544427d](https://github.com/WayfireWM/wayfire/commit/544427d617c9f643af2e2f3dbcbff5513c7d55f1) and [e7ae118](https://github.com/WayfireWM/wayfire/commit/e7ae118b2c21c15370f974e0c8faec37b56ec8ef)), use [this state](https://github.com/dkondor/wstroke/commit/453da331c1e12be7af493128404f994bf8ab1439) (use `git checkout 453da33` before building).
 - For recent versions of Wayfire (0.10.0 release, development version after commit [e7ae118](https://github.com/WayfireWM/wayfire/commit/e7ae118b2c21c15370f974e0c8faec37b56ec8ef) and before [0df0552](https://github.com/WayfireWM/wayfire/commit/0df0552391eaffb064c3fb23c43514e6f2081ea5)), use version [2.4.0](https://github.com/dkondor/wstroke/tree/v2.4.0) (run `git checkout v2.4.0` before building). This requires wlroots version 0.19.
 - For more recent development versions of Wayfire, after commit [0df0552](https://github.com/WayfireWM/wayfire/commit/0df0552391eaffb064c3fb23c43514e6f2081ea5) and before [d4835f2](https://github.com/WayfireWM/wayfire/commit/d4835f263b44ec67b2b05d4fe451a33e78176a4b), use commit [f684044](https://github.com/dkondor/wstroke/commit/f684044e1a617bc1b076ca5afd581807ed506d56) (run `git checkout f684044` before building)
 - For the latest development version of Wayfire, after commit [d4835f2](https://github.com/WayfireWM/wayfire/commit/d4835f263b44ec67b2b05d4fe451a33e78176a4b), use the master branch



