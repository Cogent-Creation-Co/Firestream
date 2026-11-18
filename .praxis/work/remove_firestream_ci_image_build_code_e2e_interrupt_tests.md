---
id: FIRE-066
title: "Remove firestream-ci image build code + e2e interrupt tests"
type: feature
status: done
priority: medium
tags: [del]
affects: []
depends-on: []
---

# Remove firestream-ci image build code + e2e interrupt tests

Minted by `praxis commit` to carry changes that no ticket claimed.

## Files (22)

- `src/lib/rust/firestream-e2e-core/src/interrupt.rs`
- `src/lib/rust/firestream-e2e-core/src/test_child.rs`
- `src/lib/rust/firestream-e2e-k8s/tests/e2e_k8s.rs`
- `src/lib/rust/firestream-e2e-k8s/tests/e2e_k8s_interrupt.rs`
- `src/lib/rust/firestream/tests/e2e.rs`
- `src/lib/rust/firestream/tests/e2e/harness.rs`
- `src/lib/rust/firestream/tests/e2e_interrupt.rs`
- `src/lib/rust/nix-container-builder/src/strategy/docker.rs`
- `src/util/Cargo.lock`
- `src/util/Cargo.toml`
- `src/util/firestream-ci/Cargo.toml`
- `src/util/firestream-ci/README.md`
- `src/util/firestream-ci/src/bin/firestream-ci.rs`
- `src/util/firestream-ci/src/error.rs`
- `src/util/firestream-ci/src/exec/mod.rs`
- `src/util/firestream-ci/src/imagebuild/mod.rs`
- `src/util/firestream-ci/src/imagebuild/tests.rs`
- `src/util/firestream-ci/src/lib.rs`
- `src/util/firestream-ci/src/limits/mod.rs`
- `src/util/firestream-ci/src/nix/mod.rs`
- `src/util/firestream-ci/tests/lift-fixture/Cargo.lock`
- `src/util/firestream-nix-build/src/options.rs`
