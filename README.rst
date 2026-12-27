Split Capture
=============

**Synchronized desktop and camera recording to separate, recoverable files.**

Split Capture records your screen and your camera at the same time, each to its
own file, so you can crop, move or replace the camera picture when you edit.
The desktop app is a fork of `OBS Studio <https://obsproject.com>`_ that opens
in a small recorder window instead of the full OBS interface. The iPhone app in
``ios`` is a separate SwiftUI app.

It is published by GeorgeQLe at https://github.com/GeorgeQLe/split-capture. It is
not an official OBS Project product.

Status
------

Split Capture is in development. There are no downloads yet, so you have to
build it from source.

================  ==========================================================
Platform          State
================  ==========================================================
macOS             Main target. The full qualification run with real devices
                  is still open.
Windows x64       The build and Dual Capture tests passed on 2026-08-09.
                  CI is currently off. Recording remains unqualified.
Linux             Inherited OBS build files only; Dual Capture is untested.
iPhone            Builds for iOS 26 and later. The tests on physical devices
                  are still open.
================  ==========================================================

What a recording contains
-------------------------

Choose a display, a camera, a microphone and an output folder, then press
**Start dual capture**. Each recording gets its own folder::

    YYYY-MM-DD_HH-mm-ss/
    ├── desktop.mp4    native display resolution, 30 fps
    ├── camera.mp4     1920 × 1080, 30 fps
    └── session.json   duration, tracks, devices, dropped frames, errors

- The two files start together and share one time base.
- Both are H.264 in Hybrid MP4, a format that stays readable after a crash. In
  that case ``session.json`` still says ``completed: false``.
- If one file stops unexpectedly, the other one is stopped too and the session is
  marked as partial.
- The microphone can go to both files, to one of them, or to neither. Desktop
  audio is optional. Track 1 of ``desktop.mp4`` contains the mix. Each source
  routed to the desktop recording also gets its own track.

`docs/dual-capture.md <docs/dual-capture.md>`_ describes the audio tracks, the
manifest and the behavior on errors.

Limits
------

- The frame rate is 30 fps and the camera size is 1920 × 1080. Neither can be
  changed in the recorder window.
- One display and one camera are recorded per session.
- If no hardware encoder is available, x264 is used. Watch the CPU load and the
  dropped-frame counters in that case.
- Dual Capture does not run together with the standard OBS outputs (recording,
  streaming, replay buffer, virtual camera).

**Advanced OBS** opens the full OBS interface when Dual Capture is idle. Your
scene collections are not changed by the recorder.

Build the desktop app
---------------------

Clone with submodules::

    git clone --recursive https://github.com/GeorgeQLe/split-capture.git
    cd split-capture

The build downloads the prebuilt OBS dependencies and needs several gigabytes of
disk space.

macOS
~~~~~

You need CMake 3.28 or later and Xcode 26.5 or later with its macOS SDK. The
result runs on macOS 12 or later. ::

    cmake --preset macos
    cmake --build build_macos --config Debug
    open "build_macos/frontend/Debug/Split Capture.app"

macOS asks for Screen Recording, Camera and Microphone permission. This build is
signed ad hoc, so macOS may ask again after each rebuild. To keep the
permissions, create a local signing identity once and build with the helper::

    build-aux/split-capture-macos-dev.sh setup
    build-aux/split-capture-macos-dev.sh build

The `qualification runbook <docs/dual-capture-qualification.md>`_ explains what
``setup`` changes in your keychain.

Windows
~~~~~~~

The Windows preset uses the `Visual Studio 18 2026 generator
<https://cmake.org/cmake/help/latest/generator/Visual%20Studio%2018%202026.html>`_.
Install CMake 4.2 or later, Visual Studio 2026 with the C++ desktop tools and
Windows SDK 10.0.26100.0. ::

    cmake --preset windows-x64
    cmake --build --preset windows-x64

The OBS `build instructions
<https://github.com/obsproject/obs-studio/wiki/Install-Instructions>`_ cover the
toolchains in more detail. They apply here because the build system is inherited.

Tests
~~~~~

Add ``-DENABLE_DUAL_CAPTURE_TESTS=ON`` to the configure command and build again.
Run the command for your platform from the repository root.

macOS::

    ctest --test-dir build_macos -C Debug -R '^dual-capture-' --output-on-failure --no-tests=error

Windows (PowerShell)::

    ctest --test-dir build_x64 -C RelWithDebInfo -R '^dual-capture-' --output-on-failure --no-tests=error

Some of these tests need ``bash``, ``jq`` and ``ffprobe`` and are left out when
those are missing. To check a finished recording, run
``test/dual-capture/validate-session.sh /path/to/session``.

iPhone app
----------

The iPhone app imports a screen recording from Photos, records you with the front
camera while it plays, and exports one MP4 with the camera picture in the corner.
Unlike the desktop app, it delivers one combined file. See
`ios/README.md <ios/README.md>`_ for the build steps and for optional direct
screen recording on iOS 27.

Help and contributing
---------------------

- Report problems with Split Capture in `this repository's issues
  <https://github.com/GeorgeQLe/split-capture/issues>`_, not to the OBS Project.
- ``CONTRIBUTING.md``, ``CODESTYLE.md`` and ``COC.rst`` come from OBS Studio. The
  code and commit style in them applies here.
- Problems that also occur in an official OBS Studio release belong in the
  `OBS Studio tracker <https://github.com/obsproject/obs-studio/issues>`_.

License and credits
-------------------

Split Capture is based on OBS Studio and is licensed under the GNU General Public
License, version 2 or later. See ``COPYING``. Upstream copyright notices,
contributor credits (``AUTHORS``), APIs, plugin identifiers, internal targets and
compatibility data layouts are kept.

The recording, encoding and capture engine is the work of the OBS Project and its
contributors. If it is useful to you, consider `supporting them
<https://obsproject.com/contribute>`_.
