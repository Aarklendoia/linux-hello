# Changelog

## [1.12.5](https://github.com/Aarklendoia/linux-hello/compare/v1.12.4...v1.12.5) (2026-12-20)


### Bug Fixes

* **ppa:** vendor dependencies the target series' rustc can build ([#260](https://github.com/Aarklendoia/linux-hello/issues/260)) ([3eaeda9](https://github.com/Aarklendoia/linux-hello/commit/3eaeda930ffa5a0be97802faad967b6c11f045b5))

## [1.12.4](https://github.com/Aarklendoia/linux-hello/compare/v1.12.3...v1.12.4) (2026-12-20)


### Bug Fixes

* **screenlock:** unlock the user's graphical session, not the manager's ([#258](https://github.com/Aarklendoia/linux-hello/issues/258)) ([5478598](https://github.com/Aarklendoia/linux-hello/commit/547859866cfe332e9cbcaa7f155cf519ac28e41e))

## [1.12.3](https://github.com/Aarklendoia/linux-hello/compare/v1.12.2...v1.12.3) (2026-10-27)


### Bug Fixes

* **camera:** rescan when a USB camera resets or re-enumerates ([#245](https://github.com/Aarklendoia/linux-hello/issues/245)) ([5172edf](https://github.com/Aarklendoia/linux-hello/commit/5172edfd3cfaad49c93064334646a312e494959e))
* **pam:** say how to install missing face models instead of "face not recognized" ([#242](https://github.com/Aarklendoia/linux-hello/issues/242)) ([f529113](https://github.com/Aarklendoia/linux-hello/commit/f529113c8fc3d5b33e54633a481ec7748017eecb))
* **screenlock:** don't lose the lock screen control server to the greeter's daemon ([#250](https://github.com/Aarklendoia/linux-hello/issues/250)) ([086a146](https://github.com/Aarklendoia/linux-hello/commit/086a146cf2daa040ba42f7c7e66e4a51c8048335))
* **tests:** keep unit tests away from the real embedding-relay socket ([#252](https://github.com/Aarklendoia/linux-hello/issues/252)) ([3b532b5](https://github.com/Aarklendoia/linux-hello/commit/3b532b5a687725c69d6400cd9315751af7c24ec2))


### Performance Improvements

* add a per-stage latency benchmark for the face pipeline ([#246](https://github.com/Aarklendoia/linux-hello/issues/246)) ([e6e7f34](https://github.com/Aarklendoia/linux-hello/commit/e6e7f34ea0d3dc49f132d488ad74c3a1d21f4579))
* **daemon:** log where a real verification's time goes ([#255](https://github.com/Aarklendoia/linux-hello/issues/255)) ([e840659](https://github.com/Aarklendoia/linux-hello/commit/e840659a55bc8e4e903da09f21ba6435ddfc2e13))

## [1.12.2](https://github.com/Aarklendoia/linux-hello/compare/v1.12.1...v1.12.2) (2026-10-26)


### Bug Fixes

* **pam:** point out PAM conffiles left on a stale distro version ([#232](https://github.com/Aarklendoia/linux-hello/issues/232)) ([9d9720f](https://github.com/Aarklendoia/linux-hello/commit/9d9720fe5b45774a510f9a13ec3027ed9458ce42))

## [1.12.1](https://github.com/Aarklendoia/linux-hello/compare/v1.12.0...v1.12.1) (2026-10-26)


### Bug Fixes

* **deps:** update ort to 2.0.0-rc.15 for its memory-safety fixes ([#221](https://github.com/Aarklendoia/linux-hello/issues/221)) ([b181796](https://github.com/Aarklendoia/linux-hello/commit/b181796ad5bdb9090164013563024c3fff160dd3))
* **packaging:** keep hello-daemon-system running across package upgrades ([#228](https://github.com/Aarklendoia/linux-hello/issues/228)) ([3c88dbd](https://github.com/Aarklendoia/linux-hello/commit/3c88dbdd1e18ffcf08564184e8ad568db40ec6af))
* **pam:** stop pam_kwallet5 prompting for a password after a face match ([#230](https://github.com/Aarklendoia/linux-hello/issues/230)) ([07edd92](https://github.com/Aarklendoia/linux-hello/commit/07edd920f31dc7676bb98febb97401ef39a40f6c))

## [1.12.0](https://github.com/Aarklendoia/linux-hello/compare/v1.11.0...v1.12.0) (2026-10-16)


### Features

* **models:** stop shipping the InsightFace models; install them on request after showing their terms ([#217](https://github.com/Aarklendoia/linux-hello/issues/217)) ([c92ffb9](https://github.com/Aarklendoia/linux-hello/commit/c92ffb9661894da173a3e65af59ca90753c0c696))


### Bug Fixes

* **pam:** wire face auth through a pam-auth-update profile instead of editing distro conffiles ([#216](https://github.com/Aarklendoia/linux-hello/issues/216)) ([dc0e2d2](https://github.com/Aarklendoia/linux-hello/commit/dc0e2d2a86cc7667e2bd9b2324a1b4fa70063963))

## [1.11.0](https://github.com/Aarklendoia/linux-hello/compare/v1.10.0...v1.11.0) (2026-10-15)


### Features

* **packaging:** build RPMs for openSUSE Tumbleweed and Fedora 45 ([#202](https://github.com/Aarklendoia/linux-hello/issues/202)) ([5fb73f1](https://github.com/Aarklendoia/linux-hello/commit/5fb73f1e62c19ad28f026eedea871b2c54f8fdaa))
* **packaging:** Gentoo overlay, built in CI and published on release ([#212](https://github.com/Aarklendoia/linux-hello/issues/212)) ([7ed4a27](https://github.com/Aarklendoia/linux-hello/commit/7ed4a279b96c68313c3778658088bab21992b8a5))

## [1.10.0](https://github.com/Aarklendoia/linux-hello/compare/v1.9.0...v1.10.0) (2026-10-14)


### Features

* **pam:** route cross-session polkit prompts to hello-daemon-system ([#208](https://github.com/Aarklendoia/linux-hello/issues/208)) ([df64918](https://github.com/Aarklendoia/linux-hello/commit/df64918f1d9c0b3fffb1e2ec2a341b17f8a4fb7a))


### Bug Fixes

* **deb:** drop literal debhelper marker from postinst comment ([#206](https://github.com/Aarklendoia/linux-hello/issues/206)) ([7b9bd69](https://github.com/Aarklendoia/linux-hello/commit/7b9bd69844381d014f07180f457ba7411afba128))

## [1.9.0](https://github.com/Aarklendoia/linux-hello/compare/v1.8.5...v1.9.0) (2026-10-13)


### Features

* **packaging:** build Arch packages in CI and attach them to releases ([#195](https://github.com/Aarklendoia/linux-hello/issues/195)) ([6463657](https://github.com/Aarklendoia/linux-hello/commit/646365726834fa07a4dd1d8aec8fbb73dd213e91))


### Bug Fixes

* **core:** find onnxruntime in /usr/lib64 on Fedora and openSUSE ([#200](https://github.com/Aarklendoia/linux-hello/issues/200)) ([f856fc2](https://github.com/Aarklendoia/linux-hello/commit/f856fc296f82141069ec733793634f48d1803f37))
* **core:** port to ort 2.0.0-rc.14 ([#205](https://github.com/Aarklendoia/linux-hello/issues/205)) ([359667f](https://github.com/Aarklendoia/linux-hello/commit/359667f8733f06e0fef18ea08683d07e51bb5a8e))
* **gui:** find Qt's QML runtime instead of hardcoding qml6 ([#197](https://github.com/Aarklendoia/linux-hello/issues/197)) ([7e61f45](https://github.com/Aarklendoia/linux-hello/commit/7e61f458c8e0871299c2c92c7bf066686613fc5f))

## [1.8.5](https://github.com/Aarklendoia/linux-hello/compare/v1.8.4...v1.8.5) (2026-10-12)


### Bug Fixes

* **build:** re-run hello_face_core's build.rs when the models are missing ([#189](https://github.com/Aarklendoia/linux-hello/issues/189)) ([e8502dd](https://github.com/Aarklendoia/linux-hello/commit/e8502dd8f9a00233d269fa72ca57f8c1cbf9272b))

## [1.8.4](https://github.com/Aarklendoia/linux-hello/compare/v1.8.3...v1.8.4) (2026-10-12)


### Bug Fixes

* **daemon:** create the data dir before starting so a new user's daemon can start ([#185](https://github.com/Aarklendoia/linux-hello/issues/185)) ([79e6d80](https://github.com/Aarklendoia/linux-hello/commit/79e6d808d80abb57675efd97abe7c36c2c7aaaa3)), closes [#183](https://github.com/Aarklendoia/linux-hello/issues/183)
* **daemon:** move StartLimit* keys to [Unit] so systemd applies them ([#186](https://github.com/Aarklendoia/linux-hello/issues/186)) ([8d352b9](https://github.com/Aarklendoia/linux-hello/commit/8d352b9cbed1ad5a17b169fb726484da8b4a266f)), closes [#184](https://github.com/Aarklendoia/linux-hello/issues/184)

## [1.8.3](https://github.com/Aarklendoia/linux-hello/compare/v1.8.2...v1.8.3) (2026-09-18)


### Bug Fixes

* **daemon:** distinguish a squatted PAM socket from an ordinary stale one ([#166](https://github.com/Aarklendoia/linux-hello/issues/166)) ([0cab250](https://github.com/Aarklendoia/linux-hello/commit/0cab25095e06433db8f4a72955549f65fb598661)), closes [#165](https://github.com/Aarklendoia/linux-hello/issues/165)
* **daemon:** make a contended camera lock diagnosable, not silent ([#168](https://github.com/Aarklendoia/linux-hello/issues/168)) ([8566679](https://github.com/Aarklendoia/linux-hello/commit/85666796ce0ff68a954da49e28121516dfd3482d)), closes [#167](https://github.com/Aarklendoia/linux-hello/issues/167)
* **daemon:** seal embedding + password-cache keys to PCR7 only ([#182](https://github.com/Aarklendoia/linux-hello/issues/182)) ([29d8455](https://github.com/Aarklendoia/linux-hello/commit/29d84554f8662dcb2e0e9f6111c96f7a721aa7d5)), closes [#181](https://github.com/Aarklendoia/linux-hello/issues/181)
* **daemon:** stop a failed MJPEG preview bind from killing the whole daemon ([#164](https://github.com/Aarklendoia/linux-hello/issues/164)) ([6a9de96](https://github.com/Aarklendoia/linux-hello/commit/6a9de9672ea8378496e1c9069ff4903a55173832))
* **deb:** correct operator-precedence bug in postinst's tmpfiles fallback ([#175](https://github.com/Aarklendoia/linux-hello/issues/175)) ([20dca75](https://github.com/Aarklendoia/linux-hello/commit/20dca7520e2c69b780e84e11fd510f45cd1bae5c)), closes [#174](https://github.com/Aarklendoia/linux-hello/issues/174)
* **deb:** make hello-daemon-system.service's no-auto-enable explicit ([#171](https://github.com/Aarklendoia/linux-hello/issues/171)) ([5804c6b](https://github.com/Aarklendoia/linux-hello/commit/5804c6b9bbd14448b2a3da579574c487c7a7f81e)), closes [#170](https://github.com/Aarklendoia/linux-hello/issues/170)
* **docs:** replace stale developer path in the shipped sudo PAM example ([#177](https://github.com/Aarklendoia/linux-hello/issues/177)) ([498c8b2](https://github.com/Aarklendoia/linux-hello/commit/498c8b21189bf13322ddad6ee97f32212569a0fe)), closes [#176](https://github.com/Aarklendoia/linux-hello/issues/176)

## [1.8.2](https://github.com/Aarklendoia/linux-hello/compare/v1.8.1...v1.8.2) (2026-09-18)


### Bug Fixes

* **daemon:** stop embedding-key TPM policy failures from failing silently, narrow their PCR scope ([#161](https://github.com/Aarklendoia/linux-hello/issues/161)) ([c5d5288](https://github.com/Aarklendoia/linux-hello/commit/c5d528862a359cdf2cc48346ed87ff2e8c9a6df5))

## [1.8.1](https://github.com/Aarklendoia/linux-hello/compare/v1.8.0...v1.8.1) (2026-09-17)


### Bug Fixes

* **deb:** stop libpam-linux-hello.postinst self-corrupting on every install ([#158](https://github.com/Aarklendoia/linux-hello/issues/158)) ([bb76d0f](https://github.com/Aarklendoia/linux-hello/commit/bb76d0f9f3473913f409fd19147095c357cc25ff))

## [1.8.0](https://github.com/Aarklendoia/linux-hello/compare/v1.7.1...v1.8.0) (2026-09-16)


### Features

* encrypt face embeddings at rest with per-principal TPM-sealed keys ([#155](https://github.com/Aarklendoia/linux-hello/issues/155)) ([a3b4dc7](https://github.com/Aarklendoia/linux-hello/commit/a3b4dc7a3e6b6d8d431e9596b6e6d45b5a1abd12))


### Bug Fixes

* real-hardware fixes for encrypted face embeddings ([#152](https://github.com/Aarklendoia/linux-hello/issues/152)) ([#157](https://github.com/Aarklendoia/linux-hello/issues/157)) ([e1b39ba](https://github.com/Aarklendoia/linux-hello/commit/e1b39ba596a2ea0fd2516ab4daee08af56f44974))

## [1.7.1](https://github.com/Aarklendoia/linux-hello/compare/v1.7.0...v1.7.1) (2026-09-16)


### Bug Fixes

* **gui:** stop reporting a working SDDM config as disabled ([#153](https://github.com/Aarklendoia/linux-hello/issues/153)) ([43b9472](https://github.com/Aarklendoia/linux-hello/commit/43b9472790079d144c893206fbcf7f74a5306703))

## [1.7.0](https://github.com/Aarklendoia/linux-hello/compare/v1.6.3...v1.7.0) (2026-09-16)


### Features

* **gui:** add AppStream MetaInfo for linux-hello-gui ([1d93f91](https://github.com/Aarklendoia/linux-hello/commit/1d93f91598d53bfc5dde8ac2138c3eaf89c260d3))
* KWallet auto-unlock after face-only SDDM login (TPM-sealed password cache) ([#150](https://github.com/Aarklendoia/linux-hello/issues/150)) ([b79f85d](https://github.com/Aarklendoia/linux-hello/commit/b79f85d5bc6b770fe5eceb77918247895a0b2ca2))

## [1.6.3](https://github.com/Aarklendoia/linux-hello/compare/v1.6.2...v1.6.3) (2026-08-25)


### Bug Fixes

* **daemon,gui:** arm screenlock facial auth on user activity, not on lock ([8e644b5](https://github.com/Aarklendoia/linux-hello/commit/8e644b561bad190f46e7ceacdc100e2eee549208))
* **hello_face_core:** use as_chunks instead of chunks_exact in rgb_to_gray ([28de580](https://github.com/Aarklendoia/linux-hello/commit/28de5808531b7d56bdeaaf90b0ab6ed855e07f2a))

## [1.6.2](https://github.com/Aarklendoia/linux-hello/compare/v1.6.1...v1.6.2) (2026-08-04)


### Bug Fixes

* **daemon:** refresh verify()'s IR liveness score periodically, not once ([05fca9e](https://github.com/Aarklendoia/linux-hello/commit/05fca9e5f8468dbdb04d8a8b7061b0ddbb950e29))

## [1.6.1](https://github.com/Aarklendoia/linux-hello/compare/v1.6.0...v1.6.1) (2026-08-04)


### Bug Fixes

* **daemon,gui:** GUI face enrollment silently failing to complete ([8360287](https://github.com/Aarklendoia/linux-hello/commit/8360287f7f0c5846676d184d8f4d78836f93fe74))
* **daemon,gui:** stop the enrollment preview and register_face's own capture from racing the same camera ([ca39c43](https://github.com/Aarklendoia/linux-hello/commit/ca39c433e93ed6a606cb2d75eb0ff8a4e9869e12))
* **daemon:** bound V4L2 frame-dequeue timeouts in enrollment capture ([776b390](https://github.com/Aarklendoia/linux-hello/commit/776b390c594ad41871978251956accd3840c6183))
* **daemon:** reuse the enrollment preview's own stream for register_face ([2298732](https://github.com/Aarklendoia/linux-hello/commit/2298732543c5fc93566056cdd4dfa5febc9bf69d))
* **daemon:** stop crashing polkitd's CheckAuthorization with a unix-session subject ([0d14099](https://github.com/Aarklendoia/linux-hello/commit/0d14099d0e2e5efb105e82683a1f3142a029600a))
* **gui:** show live face-detection feedback during the enrollment preview ([2aa5801](https://github.com/Aarklendoia/linux-hello/commit/2aa5801395506a4fb6eb1215801b7edd7bd4cdf1))
* **gui:** tell the user to keep looking at the camera during the final enrollment capture ([5142da0](https://github.com/Aarklendoia/linux-hello/commit/5142da027c313ef7f7f167d029f621012fa7b855))

## [1.6.0](https://github.com/Aarklendoia/linux-hello/compare/v1.5.3...v1.6.0) (2026-08-02)


### Features

* **packaging:** add Arch/AUR PKGBUILD ([061cf95](https://github.com/Aarklendoia/linux-hello/commit/061cf958b9037e9777cda8070626015de4006532))


### Bug Fixes

* **camera:** retry V4L2 open on PermissionDenied to survive the uaccess ACL race ([277be96](https://github.com/Aarklendoia/linux-hello/commit/277be965a9d4c41dab9b0b91ac007014955b3f77))
* **camera:** retry V4L2 open on PermissionDenied to survive the uaccess ACL race ([f103416](https://github.com/Aarklendoia/linux-hello/commit/f1034160774c25a71818d280e766935f33a7dd39))
* **face-core:** add version-agnostic ORT_DYLIB_PATH fallback candidates ([c312fba](https://github.com/Aarklendoia/linux-hello/commit/c312fba5e9b19cae2f3c902efa17207d2f700c74))
* **face-core:** add version-agnostic ORT_DYLIB_PATH fallback candidates ([2da6409](https://github.com/Aarklendoia/linux-hello/commit/2da6409781a0c50e5d1c30c3f0893a4c48cfe297))
* **face-core:** verify ORT_DYLIB_PATH actually exists before trusting it ([4a99ab0](https://github.com/Aarklendoia/linux-hello/commit/4a99ab0ecbd5c0f6b6673b63a649d186035e04ee))
* **face-core:** verify ORT_DYLIB_PATH actually exists before trusting it ([edce256](https://github.com/Aarklendoia/linux-hello/commit/edce256b8feb169012d5c0b5dce888d1d74064c1))
* **packaging:** depend on polkitd, not the obsolete policykit-1, in linux-hello-daemon ([b0a3bcf](https://github.com/Aarklendoia/linux-hello/commit/b0a3bcfee947f3848801e9348deb04948ba8026e))
* **packaging:** depend on polkitd, not the obsolete policykit-1, in linux-hello-daemon ([be63ad8](https://github.com/Aarklendoia/linux-hello/commit/be63ad842655fa4c825aa6ab066bdc2c7b1f37c7))
* **pam:** check the flat non-multiarch module path before guessing Debian's ([57f7a67](https://github.com/Aarklendoia/linux-hello/commit/57f7a6757a1198a7b3b428cae99c2d5eb44d7a10))
* **pam:** check the flat non-multiarch module path before guessing Debian's ([b292a08](https://github.com/Aarklendoia/linux-hello/commit/b292a080bf3d817de2adf8d11c14b8cd7d86cf54))


### Performance Improvements

* **daemon:** overlap IR liveness sampling with RGB capture in capture_until ([f72a904](https://github.com/Aarklendoia/linux-hello/commit/f72a904e330a7095fa4b49a0198265e788bddcdf))
* **daemon:** overlap IR liveness sampling with RGB capture in capture_until ([34f443c](https://github.com/Aarklendoia/linux-hello/commit/34f443c7b666d74170c579f8c56afd920ed16913))


### Code Refactoring

* **camera:** delete the unused V4L2Camera abstraction instead of fixing its stream reuse ([52bd82d](https://github.com/Aarklendoia/linux-hello/commit/52bd82dc8b90771c4c6fce076e853f03efb67968))
* **camera:** delete the unused V4L2Camera abstraction instead of fixing its stream reuse ([652c644](https://github.com/Aarklendoia/linux-hello/commit/652c6447cfbc71867c0e8a9efaf690693816781d))

## [1.5.3](https://github.com/Aarklendoia/linux-hello/compare/v1.5.2...v1.5.3) (2026-07-22)


### Bug Fixes

* **build:** verify the ONNX model pack's checksum before using it ([dad7551](https://github.com/Aarklendoia/linux-hello/commit/dad7551075e07bf66d0d487665666273c26e0de7))
* **build:** verify the ONNX model pack's checksum before using it ([93e5272](https://github.com/Aarklendoia/linux-hello/commit/93e527284f527eb636e3b8b1343a479def65412b))
* **daemon:** require interactive re-auth before enrollment changes ([369e279](https://github.com/Aarklendoia/linux-hello/commit/369e279c95c8b5acf23c513a42caa02261fad7a0))
* **daemon:** require interactive re-auth before enrollment changes ([488ceb3](https://github.com/Aarklendoia/linux-hello/commit/488ceb39a67f6d19ba1c622d648a2bdaf5c9c1ac))
* **daemon:** stop leaking the raw face embedding through FaceRecord ([6294a70](https://github.com/Aarklendoia/linux-hello/commit/6294a70a4dfa6aaf150b15f0a0305de65b4cc72c))
* **daemon:** stop leaking the raw face embedding through FaceRecord ([6d6cc22](https://github.com/Aarklendoia/linux-hello/commit/6d6cc22336f95f126a3895d60fab6e56f559c869))
* **gui:** move config-app lock file off /tmp to $XDG_RUNTIME_DIR ([6635be7](https://github.com/Aarklendoia/linux-hello/commit/6635be70a3bafc9ab6dc41b520ef8fd9cbeee5b1))
* **gui:** move config-app lock file off /tmp to $XDG_RUNTIME_DIR ([a9bdca6](https://github.com/Aarklendoia/linux-hello/commit/a9bdca6ee37849e4f6438fa207728ca5e5a40ec2))
* **pam:** close symlink attack window on /run/lock/linux-hello-pam.lock ([8bd56c7](https://github.com/Aarklendoia/linux-hello/commit/8bd56c7e53445456f64056a751edf91ce3bea30f))
* **pam:** close symlink attack window on /run/lock/linux-hello-pam.lock ([dc66f4e](https://github.com/Aarklendoia/linux-hello/commit/dc66f4ee16f2e75ddd64682e8ac79db222d7f89f))


### Performance Improvements

* cache/avoid repeated hot-path work found by a full-codebase audit ([a6dc4d2](https://github.com/Aarklendoia/linux-hello/commit/a6dc4d2ab77b124dc1e99058a96571ee4b967cab))
* cache/avoid repeated hot-path work found by a full-codebase audit ([0b11d01](https://github.com/Aarklendoia/linux-hello/commit/0b11d01db8ad2c6a3dc75f3fceacf456c41d4b55))
* **daemon:** parallelize independent startup steps and RGB/IR capture ([3b54d9b](https://github.com/Aarklendoia/linux-hello/commit/3b54d9bc6eab5354942cd98d573981278ab6ea92))
* **daemon:** parallelize independent startup steps and RGB/IR capture ([d1b0806](https://github.com/Aarklendoia/linux-hello/commit/d1b0806d0ca85e01c426f6a7dcc45e1f0117947f))
* **daemon:** use a read lock for D-Bus calls that don't mutate the daemon ([e7d5455](https://github.com/Aarklendoia/linux-hello/commit/e7d54550a4c80ba58331a9759ef898d1b4bc5e9f))
* **daemon:** use a read lock for D-Bus calls that don't mutate the daemon ([4946903](https://github.com/Aarklendoia/linux-hello/commit/4946903e4018694f36e0cc078e5a44369e65a14a))


### Code Refactoring

* dedupe security helpers and use the already-declared `dirs` crate ([6cebe6c](https://github.com/Aarklendoia/linux-hello/commit/6cebe6ce7dc2417522534113098b51f0968502f1))
* dedupe security helpers and use the already-declared dirs crate ([5380488](https://github.com/Aarklendoia/linux-hello/commit/538048858f8b3dbc19b780ef557392ea116e6a7c))
* remaining structural simplifications from a full-codebase audit ([43f831f](https://github.com/Aarklendoia/linux-hello/commit/43f831f5d429ac96199ab6c2ba41840cbc16853e))
* remaining structural simplifications from a full-codebase audit ([fd7a471](https://github.com/Aarklendoia/linux-hello/commit/fd7a4718932f6a22f3ff1768cd61f5381c2ae3d0))

## [1.5.2](https://github.com/Aarklendoia/linux-hello/compare/v1.5.1...v1.5.2) (2026-07-21)


### Bug Fixes

* **daemon:** sample 5 IR frames for liveness and keep the best score ([4988db6](https://github.com/Aarklendoia/linux-hello/commit/4988db6c13a78f845f5b9ccf0d9f1c19a7d4ac07))
* **daemon:** sample 5 IR frames for liveness and keep the best score ([067bfec](https://github.com/Aarklendoia/linux-hello/commit/067bfeca705bf374151387f90d3a8007326ca7b1))

## [1.5.1](https://github.com/Aarklendoia/linux-hello/compare/v1.5.0...v1.5.1) (2026-07-20)


### Bug Fixes

* **daemon:** restrict biometric storage to owner-only permissions ([#97](https://github.com/Aarklendoia/linux-hello/issues/97)) ([b034006](https://github.com/Aarklendoia/linux-hello/commit/b0340066a511dbae4b6afce7dadb687a43f61871))
* **liveness:** add an RGB-only fallback gate when there is no IR camera ([#100](https://github.com/Aarklendoia/linux-hello/issues/100)) ([49a9d35](https://github.com/Aarklendoia/linux-hello/commit/49a9d358233d3dbb6d013d94a00fac0ae69fa576))
* **pam:** floor SDDM system-listener responses to close a timing side-channel ([#98](https://github.com/Aarklendoia/linux-hello/issues/98)) ([6fb44e5](https://github.com/Aarklendoia/linux-hello/commit/6fb44e571766a45e38b6c4d64aa7802df783e1c4))

## [1.5.0](https://github.com/Aarklendoia/linux-hello/compare/v1.4.1...v1.5.0) (2026-07-18)


### Features

* **gui:** add an About screen with version, license, and author ([f35c25e](https://github.com/Aarklendoia/linux-hello/commit/f35c25ef1d0a067ae55d83eb78e7d9008e8e47b0))
* **gui:** add an About screen with version, license, and author ([6ba8e3b](https://github.com/Aarklendoia/linux-hello/commit/6ba8e3ba3516a1cbc64ed9e9a3dcf10821ae6cf7))


### Bug Fixes

* **enrollment:** tune the live face-detection box and warn on IR-less cameras ([0c7d817](https://github.com/Aarklendoia/linux-hello/commit/0c7d817bc006697ce24bdcfc6c4c64fff92c88d9))

## [1.4.1](https://github.com/Aarklendoia/linux-hello/compare/v1.4.0...v1.4.1) (2026-07-17)


### Bug Fixes

* **daemon:** reject path-traversal face_id in DeleteFace ([58d4af6](https://github.com/Aarklendoia/linux-hello/commit/58d4af683bb35a040365b6658ab2c4a94bbae3a9))
* **daemon:** reject path-traversal face_id in DeleteFace ([761cb7e](https://github.com/Aarklendoia/linux-hello/commit/761cb7e1a4eee7a4f4ecc9b10ae8a094eb29a86e))
* **daemon:** require a token for the MJPEG camera preview server ([b0b642c](https://github.com/Aarklendoia/linux-hello/commit/b0b642cb87475b21190ead05f843abeb54a04a5f))
* **daemon:** require a token for the MJPEG camera preview server ([31794f0](https://github.com/Aarklendoia/linux-hello/commit/31794f00b1eead98dfcbda839e026ad167804185))
* **daemon:** require a token for the screenlock control server ([75da2d5](https://github.com/Aarklendoia/linux-hello/commit/75da2d5e30b9e09cb70412c05dd7a41bdc62881e))
* **daemon:** require a token for the screenlock control server ([52931eb](https://github.com/Aarklendoia/linux-hello/commit/52931ebf60811796df1b815c7e77fada9cb6ff07))
* **face-core:** avoid ort dylib-load deadlock in scrfd tests ([f49cde5](https://github.com/Aarklendoia/linux-hello/commit/f49cde51f1bc4029fcfe244b0c1be48aca8c5212))
* **face-core:** reject truncated frame buffers instead of reading OOB ([80d2fb4](https://github.com/Aarklendoia/linux-hello/commit/80d2fb40afd9ce23a8fca7893e2009a707403e73))
* **face-core:** reject truncated frame buffers instead of reading OOB ([da8642c](https://github.com/Aarklendoia/linux-hello/commit/da8642cf8da76a4a771d7afb667680dd04642346))
* **gui:** close control-server auth bypass via OPTIONS substring match ([656e630](https://github.com/Aarklendoia/linux-hello/commit/656e630edbe81bca01a554ac6620e9b3af2c54d0))
* **gui:** close control-server auth bypass via OPTIONS substring match ([86021cd](https://github.com/Aarklendoia/linux-hello/commit/86021cdaabd339c775fe90cb63f471c31815e5a4))
* **gui:** close TOCTOU/planted-file window on control-server secrets ([b2e65d5](https://github.com/Aarklendoia/linux-hello/commit/b2e65d58af9046bf8c9e14a2170018caa2ece900))
* **gui:** close TOCTOU/planted-file window on control-server secrets ([3c1dd58](https://github.com/Aarklendoia/linux-hello/commit/3c1dd58d39bbb9c35c6abfae0ad3c71cb8e4b770))
* **gui:** compare the control-server auth token in constant time ([e11b433](https://github.com/Aarklendoia/linux-hello/commit/e11b433a6942ac319bf4aacb189069946b953bbe))
* **gui:** compare the control-server auth token in constant time ([c7c55a4](https://github.com/Aarklendoia/linux-hello/commit/c7c55a4c89834beddc8fdfa60b0731facd0d20a4))
* **gui:** localize toggleSddm()'s error messages instead of hardcoded French ([a0ebb95](https://github.com/Aarklendoia/linux-hello/commit/a0ebb953c97d382c11836425cdddfae2745e7520))
* **gui:** localize toggleSddm()'s error messages instead of hardcoded French ([9649919](https://github.com/Aarklendoia/linux-hello/commit/96499192812a47eb85b3e0b1833c6b80efe7579e))
* **gui:** move control-server port/token files off /tmp to $XDG_RUNTIME_DIR ([2fde11e](https://github.com/Aarklendoia/linux-hello/commit/2fde11ee2c18f4371005b308b97e3858a5f3355c))
* **gui:** move control-server port/token files off /tmp to $XDG_RUNTIME_DIR ([e31b41d](https://github.com/Aarklendoia/linux-hello/commit/e31b41dddcfcae11948984151f054fff0b13135a))
* **gui:** namespace control-server port/token files per UID ([9dbbc14](https://github.com/Aarklendoia/linux-hello/commit/9dbbc142ea81ef6f347ea6c7b1720dbcfe0f1d76))
* **gui:** namespace control-server port/token files per UID ([e9b5ea8](https://github.com/Aarklendoia/linux-hello/commit/e9b5ea8804552a3b191733d15db7ca04ba293197))
* **pam:** drop nullok from the generated polkit-1's password fallback ([1096c9b](https://github.com/Aarklendoia/linux-hello/commit/1096c9b1724b55dfc4211a78d851d561563db090))
* **pam:** drop nullok from the generated polkit-1's password fallback ([8f29da6](https://github.com/Aarklendoia/linux-hello/commit/8f29da6a059e5ea5cf7e72b15d8bb917067d6c9e))
* **pam:** log via syslog instead of a symlink-attackable /tmp path ([c98d89e](https://github.com/Aarklendoia/linux-hello/commit/c98d89ecc6951899cd01a24e951fb31ce3d1c2e5))
* **pam:** log via syslog instead of a symlink-attackable /tmp path ([71f2713](https://github.com/Aarklendoia/linux-hello/commit/71f27135528932fdcd368e56a44aa566be5db483))
* **pam:** remove the similarity_threshold PAM option, which never worked ([09d4d8f](https://github.com/Aarklendoia/linux-hello/commit/09d4d8f372eaabf12b731cf01901bf709018076b))
* **pam:** remove the similarity_threshold PAM option, which never worked ([a3f830c](https://github.com/Aarklendoia/linux-hello/commit/a3f830c95a06c1dad9a52640c78c8445b26b6102))
* **pam:** send install-pam.sh warnings/errors to stderr, not stdout ([ce68aa2](https://github.com/Aarklendoia/linux-hello/commit/ce68aa2f8e5eb4c86f78fb6979cbcc8bf4f369f4))
* **pam:** send install-pam.sh warnings/errors to stderr, not stdout ([5eafecf](https://github.com/Aarklendoia/linux-hello/commit/5eafecf53e55be602999c5ebd1ae18fe273a2a43))
* **pam:** verify the hello-daemon socket peer's UID before trusting it ([b1261e7](https://github.com/Aarklendoia/linux-hello/commit/b1261e71f2e9e66d9d341689391375f7f8ddf746))
* **pam:** verify the hello-daemon socket peer's UID before trusting it ([75827b7](https://github.com/Aarklendoia/linux-hello/commit/75827b77ca6fe74280d7ae0d14699e45887132f3))


### Performance Improvements

* **gui:** stop re-checking install-pam.sh's presence on every /sddm-status request ([ace8857](https://github.com/Aarklendoia/linux-hello/commit/ace88573f25eb9eebbc993116a34569e794c8256))
* **gui:** stop re-checking install-pam.sh's presence on every /sddm-status request ([a7f92e0](https://github.com/Aarklendoia/linux-hello/commit/a7f92e00f92e365596b958208a6887bbe576d4eb))


### Code Refactoring

* **gui:** drop I18n.qml's duplicate hardcoded English translations ([fdb6506](https://github.com/Aarklendoia/linux-hello/commit/fdb6506143bddc37587d736638768df81e792eb1))
* **gui:** drop I18n.qml's duplicate hardcoded English translations ([a1026be](https://github.com/Aarklendoia/linux-hello/commit/a1026be29a9b50f4357f6c750ea94a0c1f680aef))
* **gui:** extract shared ActionCard component from Home.qml ([b26b2d9](https://github.com/Aarklendoia/linux-hello/commit/b26b2d91077f42d60f73ec97dcfdb687a488b5b0))
* **gui:** extract shared ActionCard component from Home.qml ([a7df401](https://github.com/Aarklendoia/linux-hello/commit/a7df401c8c6afe6add5fc8433202205b653ac50f))

## [1.4.0](https://github.com/Aarklendoia/linux-hello/compare/v1.3.0...v1.4.0) (2026-07-16)


### Features

* **gui:** explain SDDM's press-Enter requirement when the toggle is active ([1aab086](https://github.com/Aarklendoia/linux-hello/commit/1aab08614b424e4490c6ea6ebd27922946a2b3e8))
* **gui:** one-click SDDM login-screen face auth from the home screen ([b597c80](https://github.com/Aarklendoia/linux-hello/commit/b597c8023a8752ffc7db94bf0475d747da13b6f1))
* **gui:** one-click SDDM login-screen face auth from the home screen ([7e94543](https://github.com/Aarklendoia/linux-hello/commit/7e94543ab59dddedf9dda40023e561eb5a19a7fb))


### Bug Fixes

* **gui:** authenticate the local control server ([68cb169](https://github.com/Aarklendoia/linux-hello/commit/68cb16985b4efcbffe2f7a5a56cc7b4e5d49c6a3))
* **gui:** depend on pkexec not obsolete policykit-1, add unit test, clarify README ([c2a0246](https://github.com/Aarklendoia/linux-hello/commit/c2a02468b1eaf715cc1ac7a28aa1742f03613964))
* **sddm:** drop the nonexistent errorMessage signal handler ([dca622f](https://github.com/Aarklendoia/linux-hello/commit/dca622fe3637442c2adf44d9cb45c57086ebb3cb))
* **sddm:** use sddm.informationMessage instead of curl-polling for the greeter status indicator ([7aa1abe](https://github.com/Aarklendoia/linux-hello/commit/7aa1abecc374843c99ac052ae8483b3456a5fc0c))
* **sddm:** wrap Connections in an Item, not a direct SessionManagementScreen child ([1da845e](https://github.com/Aarklendoia/linux-hello/commit/1da845e7a9f38a9ff4387957a5fd8d3ad72e795f))

## [1.3.0](https://github.com/Aarklendoia/linux-hello/compare/v1.2.1...v1.3.0) (2026-07-15)


### Features

* **gui:** redesign Home/Enrollment/ManageFaces + smoother camera preview ([36fb789](https://github.com/Aarklendoia/linux-hello/commit/36fb7895b104c84362e0d2a021c3a428929ca323))
* **gui:** redesign Home/Enrollment/ManageFaces with a friendlier Kirigami look ([35cd98b](https://github.com/Aarklendoia/linux-hello/commit/35cd98bf3ed97ab5d6d193759cc75c5af8045f7b))


### Bug Fixes

* **gui:** remove the fake Settings page ([8d058c9](https://github.com/Aarklendoia/linux-hello/commit/8d058c95de8957722b078136721dfb0be2218586))
* **gui:** derive camera preview color from the Plasma theme and drop mid-sentence capitals in fr/es/pt/ru/de translations ([19a401e](https://github.com/Aarklendoia/linux-hello/commit/19a401ec921306fedfc5b507c0302e13e98ee6e0))


### Performance Improvements

* **gui:** smooth out the enrollment camera preview ([2e9b347](https://github.com/Aarklendoia/linux-hello/commit/2e9b3470e02904e3a440419caf6a6b364432235d))

## [1.2.1](https://github.com/Aarklendoia/linux-hello/compare/v1.2.0...v1.2.1) (2026-07-10)


### Bug Fixes

* install debhelper (and fakeroot/quilt) in publish-ppa.yml ([26a2595](https://github.com/Aarklendoia/linux-hello/commit/26a2595dc5a1bcce90bdcbd675591e585e1e0d25))

## [1.2.0](https://github.com/Aarklendoia/linux-hello/compare/v1.1.1...v1.2.0) (2026-07-10)


### Features

* turn linux-hello into a real metapackage ([64bbe8c](https://github.com/Aarklendoia/linux-hello/commit/64bbe8c1f2a86f5327f26761e8cf90b5b38b55b0))


### Bug Fixes

* make libpam-linux-hello pull in a complete, working setup ([49727d3](https://github.com/Aarklendoia/linux-hello/commit/49727d30e3dadbb13abcc850b2306e1996df00fd))

## [1.1.1](https://github.com/Aarklendoia/linux-hello/compare/v1.1.0...v1.1.1) (2026-07-10)


### Bug Fixes

* add missing cargo/rustc Build-Depends ([ebbae9c](https://github.com/Aarklendoia/linux-hello/commit/ebbae9ca85f2415d2845abf231d43e815dcc9c8d))
* add missing libv4l-dev/libjpeg-dev/libclang-dev/clang Build-Depends ([3c816a4](https://github.com/Aarklendoia/linux-hello/commit/3c816a4f835df11dccbd192ac3ac6aa78558567e))
* disable per-file checksum verification for vendored crates ([d48d752](https://github.com/Aarklendoia/linux-hello/commit/d48d752835af485de476e371c06254919484ac58))
* downgrade sqlx to 0.8 to unblock Launchpad's rustc 1.93.1 ([3d915c7](https://github.com/Aarklendoia/linux-hello/commit/3d915c73127298352bdf10dc7847fd776f27267e))
* downgrade sqlx to 0.8 to unblock Launchpad's rustc 1.93.1 ([a1facd6](https://github.com/Aarklendoia/linux-hello/commit/a1facd6f7e0c8f90e275fedf51642ad5347f9141))
* exclude vendor/ from dh_clean's default cruft removal ([01dc891](https://github.com/Aarklendoia/linux-hello/commit/01dc891d96d67c4f50e59af89fd281835fcafb61))
* remove redundant borrow in pam_linux_hello log format string ([200b707](https://github.com/Aarklendoia/linux-hello/commit/200b7076952b22af10a9835dce9bc78e58769c1a))
* ship ONNX models in-tree instead of the packager's \$HOME ([904caa9](https://github.com/Aarklendoia/linux-hello/commit/904caa96cb12d8c959fd7b96b3b3aeeba69cfbe4))
* stop using tar-ignore for target/, remove it outright instead ([00c10e8](https://github.com/Aarklendoia/linux-hello/commit/00c10e8098efb65507b8d7aebacaf44419342c0e))
* use a valid Debian archive section in debian/control ([07320ec](https://github.com/Aarklendoia/linux-hello/commit/07320ecb6b082ec00221e886d3e4f638e6c2c4e6))
* vendor with the target series' exact cargo version, not local stable ([821ec8c](https://github.com/Aarklendoia/linux-hello/commit/821ec8cad5806431362c424432a4ac817e8bab18))

## [1.1.0](https://github.com/Aarklendoia/linux-hello/compare/v1.0.6...v1.1.0) (2026-07-08)


### Features

* Add comprehensive CI/CD pipeline and development tooling ([508aedc](https://github.com/Aarklendoia/linux-hello/commit/508aedc8df4effb9082c58301b0ce1578aaeb7a0))
* Add Debian source format 3.0 (quilt) and CI/CD pipeline ([81ac0e1](https://github.com/Aarklendoia/linux-hello/commit/81ac0e17786c8e8d3b2e4074287476bcc1f0c950))
* Add GUI package for Linux Hello with configuration tool and QML assets ([76cc8ff](https://github.com/Aarklendoia/linux-hello/commit/76cc8ff7d8a37eaf6f71de0000f67f9c35d46f32))
* Add internationalization support and language management ([e59700f](https://github.com/Aarklendoia/linux-hello/commit/e59700f4b13d6e2508273f7a5948f3ec76d0e443))
* add live screenlock status, manual retry, and password fallback ([1cabd53](https://github.com/Aarklendoia/linux-hello/commit/1cabd53e8bb73cb70f9f40cbde1c97d0de00870e))
* add live screenlock status, manual retry, and password fallback ([88735b0](https://github.com/Aarklendoia/linux-hello/commit/88735b0d23226e12c95551dabb5145e3068dea63))
* add live status indicator to the SDDM login greeter ([3f8feb5](https://github.com/Aarklendoia/linux-hello/commit/3f8feb5e4995f97310ad03e2fc6e11bfafd7fd27))
* add live status indicator to the SDDM login greeter ([479ee51](https://github.com/Aarklendoia/linux-hello/commit/479ee517147287f5c6af9fb86a0466d1731574ef))
* Add post-installation, pre-installation, and post-removal scripts for Linux Hello ([43f17b1](https://github.com/Aarklendoia/linux-hello/commit/43f17b17b18ccae693132a93c5cd9e8a06b2e299))
* Add Qt6 GUI launcher and update installation scripts ([77fc17b](https://github.com/Aarklendoia/linux-hello/commit/77fc17bbb4cd42f5213cc6f7c9abbdff55d3d1a6))
* add SDDM (login screen) biometric authentication support ([55d05fa](https://github.com/Aarklendoia/linux-hello/commit/55d05fa173b2a99ab8b6595bd4eb0a48bfd82eb5))
* add SDDM (login screen) biometric authentication support ([e8d152d](https://github.com/Aarklendoia/linux-hello/commit/e8d152d4bd48f76ff4403a061cbe3a0dbe40d9be))
* ajouter des dépendances pour le support de la vidéo dans les workflows CI ([629ef88](https://github.com/Aarklendoia/linux-hello/commit/629ef88f3332b1525797457d0d5147096a0fab83))
* Ajouter des fichiers d'installation pour pam_linux_hello et linux-hello-tools ([86af9ff](https://github.com/Aarklendoia/linux-hello/commit/86af9ffc96e453e9a276060016db96cc0792495c))
* Ajouter des fichiers de documentation pour le projet Linux Hello, y compris le rapport d'achèvement et les résultats des tests ([821bddf](https://github.com/Aarklendoia/linux-hello/commit/821bddf51ee0d1ff78fe5b5fd9b7a3c4a9c5dfe7))
* Ajouter l'implémentation du gestionnaire de caméra et du module de matching des visages ([5d30239](https://github.com/Aarklendoia/linux-hello/commit/5d30239062633da14911bc772abc49938ab7bea8))
* Ajouter l'infrastructure d'animation et les tests pour la barre de progression et les effets visuels ([c43a409](https://github.com/Aarklendoia/linux-hello/commit/c43a409b5b138c6b540553e560bf78b2e4f65ce3))
* Ajouter l'intégration du ticker d'animation et les effets de transition des boutons ([e55d7c8](https://github.com/Aarklendoia/linux-hello/commit/e55d7c8f7eab01ac918f2ade1534ebb900bdf093))
* Ajouter l'interface D-Bus pour le daemon d'authentification faciale ([f947912](https://github.com/Aarklendoia/linux-hello/commit/f9479129fb06804df9e49366cc0bb04fa8320660))
* Ajouter la fonction pam_sm_setcred pour la gestion des crédits PAM ([2cbd44c](https://github.com/Aarklendoia/linux-hello/commit/2cbd44c947e21e0c964adb467d3689e25d478f07))
* Ajouter la gestion des signaux D-Bus pour le streaming de capture et implémenter le client D-Bus pour la GUI ([9215b8d](https://github.com/Aarklendoia/linux-hello/commit/9215b8d8f8ce354bb1c65ea042554ca42192c574))
* ajouter la gestion des visages avec des appels à busctl pour lister et supprimer des visages ([11c9d04](https://github.com/Aarklendoia/linux-hello/commit/11c9d0498b4f4ec382d950de6d2da107c40166d9))
* ajouter la gestion du cache UID et améliorer l'affichage des utilisateurs dans la liste des visages ([1936c59](https://github.com/Aarklendoia/linux-hello/commit/1936c59502e6710a19fe0eb7067c3f378aa3e478))
* ajouter la surveillance du verrouillage d'écran avec authentification faciale automatique ([225946b](https://github.com/Aarklendoia/linux-hello/commit/225946b7bb60be25895bc9fae8051ddab78c0059))
* Ajouter le paquet linux-hello-models avec les modèles ONNX ([6590c82](https://github.com/Aarklendoia/linux-hello/commit/6590c824f7500361232b93b3daf5b1bb88cd3943))
* Ajouter le rapport de finalisation de la phase 3.4 avec des optimisations d'animation et de rendu ([e34b177](https://github.com/Aarklendoia/linux-hello/commit/e34b177c4fbfe3b19dfc9b7a7da0f0e81f82dd3f))
* Ajouter le rapport de validation des performances pour la phase 3.4 et les tests associés ([32c1f19](https://github.com/Aarklendoia/linux-hello/commit/32c1f197bfc8464c273f9795c0e61222c9fb1fae))
* ajouter libclang-dev et clang comme dépendances dans les workflows CI et tests ([dfecf7c](https://github.com/Aarklendoia/linux-hello/commit/dfecf7c83c14f5bbd6d4c0881356813e4369a304))
* Ajouter un client de test CLI pour le daemon avec des commandes d'enregistrement, de vérification, de liste et de suppression des visages ([c5dd808](https://github.com/Aarklendoia/linux-hello/commit/c5dd808ec159f0153ae7c246bbc807e3b87aa65e))
* ajouter un contrôleur d'application singleton et intégrer la gestion des visages dans l'interface QML ([17c0fce](https://github.com/Aarklendoia/linux-hello/commit/17c0fce73ea63e60320b465cf3f7344aef3bd99c))
* ajouter un overlay QML pour le verrouillage d'écran KDE et gérer son installation et restauration ([bd85ab3](https://github.com/Aarklendoia/linux-hello/commit/bd85ab30d20617e7e31346811c67d475e2e3e366))
* ajouter un serveur MJPEG pour l'aperçu vidéo et améliorer la gestion des frames ([69ff6b8](https://github.com/Aarklendoia/linux-hello/commit/69ff6b8aab95cd359c547184eb3b1bde40c4ed68))
* Ajouter un système d'aperçu vidéo avec exportation de frames et intégration dans la GUI ([b384368](https://github.com/Aarklendoia/linux-hello/commit/b3843689ac0fd57c020853652215175971a542d0))
* Ajouter une implémentation simple de détection et d'extraction d'embeddings pour le moteur de reconnaissance faciale ([efe5600](https://github.com/Aarklendoia/linux-hello/commit/efe56006c4d733f2c377c392fe541ffaf0482e8b))
* Améliorer la gestion des captures de frames et ajouter des tests pour le fallback ([15c1c52](https://github.com/Aarklendoia/linux-hello/commit/15c1c522f06c9eb9b77be8fe12ac19da11d6ca09))
* automatically activate PAM biometric auth for sudo/screenlock ([62238a0](https://github.com/Aarklendoia/linux-hello/commit/62238a08ebd6fb9cf66f2982dec1f1aff0ef6b4f))
* automatically activate PAM biometric auth for sudo/screenlock ([ac61a50](https://github.com/Aarklendoia/linux-hello/commit/ac61a505c65326ab7d9b06009a25806351832adc))
* Configure environment variables for Qt/QML runtime in launcher ([89c1577](https://github.com/Aarklendoia/linux-hello/commit/89c1577d6e0f5b9c8cb2ba7a7fa59c8710c19dfe))
* enhance camera preview functionality and improve user experience ([b2de952](https://github.com/Aarklendoia/linux-hello/commit/b2de9524c2bad4b0ac20c68e5c9fd1c2e656fb42))
* i18n des messages PAM console (10 langues: en/fr/de/es/pt/ru/ja/zh/ar/hi) ([b715dbf](https://github.com/Aarklendoia/linux-hello/commit/b715dbf80c25d0b24ad4ef2b17d90ad00e7fb19a))
* Implement complete GUI infrastructure for KDE/Wayland ([65b2fdb](https://github.com/Aarklendoia/linux-hello/commit/65b2fdb75aca07110f82102c2f3d586aa54c06f6))
* Implement facial authentication daemon with D-Bus interface ([da48175](https://github.com/Aarklendoia/linux-hello/commit/da48175b70ff802767f19640f469ed83318011f7))
* Implement PAM Helper Daemon for D-Bus Access Workaround ([59faa73](https://github.com/Aarklendoia/linux-hello/commit/59faa7346889209d559f9cec9ee404ef364aa5a5))
* Implement Phase 3.3 - Live Preview Rendering with Bounding Box and Progress Bar ([6a7ae0d](https://github.com/Aarklendoia/linux-hello/commit/6a7ae0d938831cfe590033ef3f8f2c82ebdd57cb))
* Implement SCRFD-500M face detection and authentication test feature ([cfb74f7](https://github.com/Aarklendoia/linux-hello/commit/cfb74f7561d656bf2169e41663ad5ab173482da1))
* Implement testing scripts for PAM integration ([53b9943](https://github.com/Aarklendoia/linux-hello/commit/53b99431685bc494f7c0819d4a3f70a5b70deb57))
* Implémenter l'infrastructure du ticker d'animation pour des mises à jour fluides à ~60fps ([31ac3ee](https://github.com/Aarklendoia/linux-hello/commit/31ac3ee4ad3054d02f4e9435842332f4deb91001))
* Implémenter la capture de frames en streaming avec D-Bus et ajout de tests ([986cfb8](https://github.com/Aarklendoia/linux-hello/commit/986cfb8cc42c62b39b60865ec19dc6ab0adcd517))
* Implémenter un backend V4L2 réel avec accès direct aux devices et gestion améliorée des captures ([299b1a5](https://github.com/Aarklendoia/linux-hello/commit/299b1a5dd3f929fea53af76ea25d230f6dd938b1))
* Introduce PAM configuration files for sudo and KDE screenlock ([53b9943](https://github.com/Aarklendoia/linux-hello/commit/53b99431685bc494f7c0819d4a3f70a5b70deb57))
* keep the camera continuously engaged for the whole verify window ([1733a4f](https://github.com/Aarklendoia/linux-hello/commit/1733a4f5f1987870107632eeb156b5822ff824d5))
* keep the camera continuously engaged for the whole verify window ([a1a35e3](https://github.com/Aarklendoia/linux-hello/commit/a1a35e3ccc151d40ff89afa169f647ba0ff94295))
* Mettre à jour la dépendance sqlx pour utiliser les nouvelles fonctionnalités de runtime et de TLS ([412f966](https://github.com/Aarklendoia/linux-hello/commit/412f966bc5da1feba2b862bce7315baa3e6a2c7f))
* Mettre à jour les dépendances et améliorer la documentation dans les fichiers changelog et control ([9138a7f](https://github.com/Aarklendoia/linux-hello/commit/9138a7f2ce5db0ab0492ec80ba2d7c19f88967f1))
* Refactor Linux Hello configuration GUI: transition from Iced to QML with Kirigami, streamline application structure, and enhance user interface for face enrollment and management. ([d54b36c](https://github.com/Aarklendoia/linux-hello/commit/d54b36c5de916f81cf70790ef07d5bc2dd7458b8))
* require explicit confirmation before granting sudo via face match ([08b6415](https://github.com/Aarklendoia/linux-hello/commit/08b641523a8bf793d8e87032c5985a429db27e05))
* require explicit confirmation before granting sudo via face match ([0c0d3f9](https://github.com/Aarklendoia/linux-hello/commit/0c0d3f998daea917b6d57647a05e5eafda8a2a15))
* retry face recognition automatically on mouse activity, not just keypresses ([e8ef848](https://github.com/Aarklendoia/linux-hello/commit/e8ef848c57dafa2230124b92b971fcb5671a072b))
* Traduire l'interface utilisateur en anglais pour les pages d'inscription, de gestion des visages et de paramètres ([8510314](https://github.com/Aarklendoia/linux-hello/commit/851031497b4e7dd2796b96ce636b624585a06e62))
* Update QUICKSTART guide for Linux Hello with new testing and installation steps ([53b9943](https://github.com/Aarklendoia/linux-hello/commit/53b99431685bc494f7c0819d4a3f70a5b70deb57))
* Update to Qt 6.5 / Kirigami 2.20 with qml6 launcher ([4d9aa67](https://github.com/Aarklendoia/linux-hello/commit/4d9aa67ecbd4cd0791eb7aaa898ac04abcb25a50))
* wire the linux-hello CLI's enroll/verify/list/delete to the daemon ([8feccff](https://github.com/Aarklendoia/linux-hello/commit/8feccff92aed78a651be02c0d8d7a459fe9ba90b))
* wire the linux-hello CLI's enroll/verify/list/delete to the daemon ([4e7fcf9](https://github.com/Aarklendoia/linux-hello/commit/4e7fcf9837dbae5821c4f94dbfabc83ee0038315))


### Bug Fixes

* Add CMake and Qt6 dev tools to GitHub Actions build dependencies ([9712cf6](https://github.com/Aarklendoia/linux-hello/commit/9712cf6f00601f832831ff5d470ab68b5ab1e8da))
* ajouter la configuration des fichiers temporaires systemd pour le socket PAM ([42a0727](https://github.com/Aarklendoia/linux-hello/commit/42a07279c83732b5d3ca761153da33aef1a3e048))
* ajouter linux-hello-models au fichier .gitignore ([f7438db](https://github.com/Aarklendoia/linux-hello/commit/f7438dbb27a13164bcc415d4ee168df7f571ad0c))
* ajouter un seuil de contexte pour polkit et améliorer la sécurité du socket PAM ([192c34c](https://github.com/Aarklendoia/linux-hello/commit/192c34c6dbc0ffe437eb83e37a4ae956682368ce))
* ajuster les seuils de contexte pour le matching des visages ([d25c34c](https://github.com/Aarklendoia/linux-hello/commit/d25c34ce7154321cae6bcf5d3c3206775f123a1f))
* amélioration de la lisibilité du code dans l'implémentation de FaceAuthDaemon ([f56914b](https://github.com/Aarklendoia/linux-hello/commit/f56914b8607f607fe44b669013f869235a87a072))
* améliorer la gestion des erreurs et la sécurité dans le module PAM, normaliser les scores de vivacité IR ([308d35c](https://github.com/Aarklendoia/linux-hello/commit/308d35c72b4f66301c81803950768c9abcf100c7))
* améliorer la lisibilité des logs en formatant les messages d'information ([2cf7d78](https://github.com/Aarklendoia/linux-hello/commit/2cf7d785525a7825ba89482e02492889e71d6338))
* améliorer la lisibilité du code en formatant les appels de fonction ([4c45418](https://github.com/Aarklendoia/linux-hello/commit/4c45418ad93766302d3ba3c6a1bca8ed911ac2d9))
* améliorer la normalisation des embeddings et ajuster les seuils de similarité pour les contextes sensibles ([506ed74](https://github.com/Aarklendoia/linux-hello/commit/506ed74470dc70689f7ebf7016b31f7427378422))
* Améliorer la restauration des sauvegardes PAM et supprimer le flag silence ([623d42f](https://github.com/Aarklendoia/linux-hello/commit/623d42ff47d7c95414f080919c47412f1da85673))
* augmenter le délai d'attente à 30 secondes dans les options PAM ([844a6c8](https://github.com/Aarklendoia/linux-hello/commit/844a6c85ab29f750a4179789e4c17fcea51a2e16))
* compilation ([5c25f44](https://github.com/Aarklendoia/linux-hello/commit/5c25f44cac9c06351326eccfc2b1bd3f4b082df3))
* Copy Debian artifacts to workspace directory for upload ([a0b51a2](https://github.com/Aarklendoia/linux-hello/commit/a0b51a2da974ca989a2e429f634cde459c736c6a))
* Correct GitHub Actions workflows ([444faa1](https://github.com/Aarklendoia/linux-hello/commit/444faa11a862130f5a79c19e551339abad6ef37a))
* Correct GUI binary name (underscores not hyphens) ([90b0564](https://github.com/Aarklendoia/linux-hello/commit/90b05643ed57124b294f337ad151443450950898))
* correction suite màj tract 0.23 ([cc55479](https://github.com/Aarklendoia/linux-hello/commit/cc55479ec33cdafd277e793809bfd13ddb841e43))
* Corriger dh_missing et formatage rustfmt ([2841b41](https://github.com/Aarklendoia/linux-hello/commit/2841b41b199edb3a85d3c795e142296a29a56bca))
* Corriger l'exportation de la frame de prévisualisation en supprimant l'async ([b4b4551](https://github.com/Aarklendoia/linux-hello/commit/b4b45519a9016b0f5f45da7d36fdfcd042f04c09))
* corriger l'installation de l'icône de l'application pour éviter les problèmes de renommage ([91280f1](https://github.com/Aarklendoia/linux-hello/commit/91280f124e65820073e2b04b6eab2c6092972311))
* Corriger la syntaxe debian/control et exclure du linter Markdown ([c2f64cb](https://github.com/Aarklendoia/linux-hello/commit/c2f64cb292e81819b77e99741e5a7a553f2fc563))
* Corriger les workflows CI et le format source Debian ([9fba9e9](https://github.com/Aarklendoia/linux-hello/commit/9fba9e9c0d725a910171b59a757fcf6d911af3ae))
* Enhance error handling and logging in PAM module ([53b9943](https://github.com/Aarklendoia/linux-hello/commit/53b99431685bc494f7c0819d4a3f70a5b70deb57))
* formatage ([34c5e1a](https://github.com/Aarklendoia/linux-hello/commit/34c5e1a3ecc580f71d6d9c3340492bbd4294193f))
* formatage ([2b3a5e9](https://github.com/Aarklendoia/linux-hello/commit/2b3a5e92c5df3d3b4e4c854fe616a8948ec4afa4))
* Icon installation path and daemon autostart ([55443a7](https://github.com/Aarklendoia/linux-hello/commit/55443a7fe4bceb11662beba643ec9b2a7a410ef4))
* Intégration PAM biométrique complète via socket Unix ([13e498f](https://github.com/Aarklendoia/linux-hello/commit/13e498f5bf8e127c05c59485c523eddae1265229))
* IR not used ([2c1e153](https://github.com/Aarklendoia/linux-hello/commit/2c1e153e2998d8ce206c6430aa3d7a2fab9574c7))
* mettre à jour la version de rand et modifier la dépendance image pour le traitement d'images ([f769e8b](https://github.com/Aarklendoia/linux-hello/commit/f769e8bec9c27a7005dca435cb4fd91e9bfca250))
* Prevent duplicate taskbar icons in QML/KDE ([cfecad4](https://github.com/Aarklendoia/linux-hello/commit/cfecad4fc086b3384039ee2f4a2bc8d805bd91b9))
* prevent NaN-confidence panics from crashing hello-daemon during screenlock ([954a7ce](https://github.com/Aarklendoia/linux-hello/commit/954a7ce8d3c4199d7470880ef26720f1252286c7))
* Refactor QML layouts and improve translation handling ([017f86a](https://github.com/Aarklendoia/linux-hello/commit/017f86a8a08fffb5e455f6432d677a08be4db6fe))
* Remove daemon activation from GUI wrapper script ([8e4e8eb](https://github.com/Aarklendoia/linux-hello/commit/8e4e8eb7c702d371ef8bf17336da493a7c2c8157))
* Remove debian build artifacts and PNG icon ([70c0204](https://github.com/Aarklendoia/linux-hello/commit/70c02049f3632a33091d6c0b998902bbbcf4f062))
* Remove deprecated doc-markdown field from clippy.toml ([9a59d86](https://github.com/Aarklendoia/linux-hello/commit/9a59d86fe8b8d7e7f534e9d95f633e882fccd6a1))
* Remove Kirigami packages not in Debian Bookworm repos ([36bdfc2](https://github.com/Aarklendoia/linux-hello/commit/36bdfc2fd43ed4cd31f5a1a765c698ec9d66196b))
* Remove non-existent qt6-qml-private-dev and qt-labs-folderlistmodel packages ([d825c14](https://github.com/Aarklendoia/linux-hello/commit/d825c149d3d2a4f7ae28482ab6e6a8881a84ceac))
* Remplacer tract par ort pour SCRFD-500M, corriger le décodage des sorties ([cb2358f](https://github.com/Aarklendoia/linux-hello/commit/cb2358ffdb3692c561e2d19bc9ff1260847242c1))
* repair biometric auth flows broken by live installation testing ([2552275](https://github.com/Aarklendoia/linux-hello/commit/255227541179e65412df84cfd3e3a58f3477cd60))
* repair biometric auth flows broken by live installation testing ([ddecdf0](https://github.com/Aarklendoia/linux-hello/commit/ddecdf0ba929934de3a0498f363f1b655f318b17))
* réparer le téléchargement des modèles ONNX (URLs mortes) ([444a53b](https://github.com/Aarklendoia/linux-hello/commit/444a53b710a1e1100617e69ba0342b77a1398da3))
* Resolve Debian package build dependencies ([cb99b6c](https://github.com/Aarklendoia/linux-hello/commit/cb99b6c65f1de90df009a04e261c9aa1459c379f))
* Resolve dpkg-checkbuilddeps dependency check failure ([d63bb2f](https://github.com/Aarklendoia/linux-hello/commit/d63bb2f54829deac20718d09f43ceb9512b5b3f1))
* Resolve GitHub Actions workflow failures ([6c8b3d4](https://github.com/Aarklendoia/linux-hello/commit/6c8b3d4972944be69e7f996487ae6842d5da45eb))
* Resolve recursive PATH variable in debian/rules ([ef1b33b](https://github.com/Aarklendoia/linux-hello/commit/ef1b33b1f27ce2d67acb2757aeaedfa576d76007))
* Resolve workflow failures in CI/CD ([a3c696d](https://github.com/Aarklendoia/linux-hello/commit/a3c696d0f2b6af5e7ad1ef910c02e1c8babb0474))
* restreindre les branches de déclenchement aux push sur la branche principale ([e381848](https://github.com/Aarklendoia/linux-hello/commit/e3818481905636401dcb9ce0a163a6db4144f4f8))
* review ([ba0d3bb](https://github.com/Aarklendoia/linux-hello/commit/ba0d3bbea7b888e145a789e49f6ed14c7e5dc390))
* stop ONNX Runtime loading from hanging when ORT_DYLIB_PATH is unset ([89fd02d](https://github.com/Aarklendoia/linux-hello/commit/89fd02db16b7819ad09be370f6273f0e2870b8aa))
* stop ONNX Runtime loading from hanging when ORT_DYLIB_PATH is unset ([a9c6810](https://github.com/Aarklendoia/linux-hello/commit/a9c6810278c13c8c69ae75c7c3dddc5350292e29))
* Supprimer le fallback stub et corriger la navigation TestAuth ([1d42881](https://github.com/Aarklendoia/linux-hello/commit/1d428817dad4d0ab7b3fe7467acb518687d1093c))
* supprimer le paquet vide linux-hello-daemon et ajouter libonnxruntime1.23 comme dépendance ([389429a](https://github.com/Aarklendoia/linux-hello/commit/389429adbe245a52b827de763d6f63934453b8f6))
* sync workspace version with debian changelog, fix GUI camera preview ([d9cf330](https://github.com/Aarklendoia/linux-hello/commit/d9cf33069bffc6ebcf65cf963e8b90dda618d791))
* sync workspace version with debian changelog, fix GUI camera preview ([8ccf4a6](https://github.com/Aarklendoia/linux-hello/commit/8ccf4a62ad996be6799cdbfbfccd2d8a91228435))
* tests bloquants ([9b17338](https://github.com/Aarklendoia/linux-hello/commit/9b1733800ce95ea4de192fc19bc20b53bd29cf69))
* Update daemon binary path and increase startup wait time ([c043efd](https://github.com/Aarklendoia/linux-hello/commit/c043efd83376ec6a4ab88911ce66f7f76b6bceb3))
* update dependencies ([ec975fd](https://github.com/Aarklendoia/linux-hello/commit/ec975fdf7f47e798af62be30af2ce20e6ad6365c))
* Update QML dependencies and paths for Qt6 compatibility ([3286de8](https://github.com/Aarklendoia/linux-hello/commit/3286de816122c241f9d0d3be21ea01b335724580))
* Use Qt 5.15 / Kirigami 2.13 for QML compatibility ([57ae5fb](https://github.com/Aarklendoia/linux-hello/commit/57ae5fb61995240e8e42e31a3959cf17e392da98))
* Use rustup for Rust in Debian container to support 2024 edition ([b7c1b07](https://github.com/Aarklendoia/linux-hello/commit/b7c1b073fe625b9b9e506a65e1b163124b84473a))


### Code Refactoring

* Améliorer la gestion des entrées utilisateur et des sauvegardes PAM dans les scripts de configuration ([959f8d8](https://github.com/Aarklendoia/linux-hello/commit/959f8d88ca642a5139bc5f7e824b427887ce5338))
* Améliorer la gestion des logs et nettoyer le code dans lib.rs ([1ed27af](https://github.com/Aarklendoia/linux-hello/commit/1ed27af79881226ffe62a16de8f9faf51e84b92d))
* mettre à jour le module storage dans lib.rs ([dfecf7c](https://github.com/Aarklendoia/linux-hello/commit/dfecf7c83c14f5bbd6d4c0881356813e4369a304))
* mise à jour de l'icône de l'application et des fichiers de configuration pour une meilleure intégration ([e75b950](https://github.com/Aarklendoia/linux-hello/commit/e75b950da29a3b289e41f96ebe24c13a17eee34d))
* Nettoyer le code et améliorer la gestion des imports dans plusieurs fichiers ([16dd77d](https://github.com/Aarklendoia/linux-hello/commit/16dd77dff7798d798575094c67e2d68235c8cc40))
* Nettoyer les imports et supprimer les lignes inutilisées dans lib.rs ([583b081](https://github.com/Aarklendoia/linux-hello/commit/583b081c1411916758656d5d6cebfb0a3704c42c))
* remove the misleading GUI test-auth screen ([922f930](https://github.com/Aarklendoia/linux-hello/commit/922f930a9eab61fb5b72fdf045c7859299d60095))
* remove the misleading GUI test-auth screen ([a25d034](https://github.com/Aarklendoia/linux-hello/commit/a25d034420bdd8d2413651bb519361be4b353efa))
* Simplifier la création de CameraManager et améliorer la lisibilité des logs ([b0f5dd9](https://github.com/Aarklendoia/linux-hello/commit/b0f5dd90cb692f7108684b27cf2fd926fd72d783))
