# [1.1.0](https://github.com/kora-desktop/cosmic-idle/compare/v1.0.0...v1.1.0) (2026-11-30)


### Bug Fixes

* **idle:** set the idle hint after five minutes without input ([d22a487](https://github.com/kora-desktop/cosmic-idle/commit/d22a487dff2d6686bf8720a7f9235e703e7bf7a0))


### Features

* **idle:** set logind's IdleHint while the screen is off for inactivity ([978b188](https://github.com/kora-desktop/cosmic-idle/commit/978b188fc0813ede8d13ece9343197b694745e77))

# 1.0.0 (2026-10-29)


### Bug Fixes

* use `loginctl lock-session` as fallback in case system_actions was not readable ([267bb83](https://github.com/playtron-os/cosmic-idle/commit/267bb837f127eb805a17250ebcad02db57eb72cb))


### Features

* report the session lock on org.freedesktop.ScreenSaver ([da92a96](https://github.com/playtron-os/cosmic-idle/commit/da92a964ce29b5f17c3eedac016d0daea1d9c988))
