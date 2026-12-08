# Three.js animation seeking fixes

This branch combines two fixes tested in Claude Desktop for
[Three.js issue #35855](https://github.com/mrdoob/three.js/issues/35855).
It is based on upstream commit b0de39f.

- AnimationMixer.setTime() resets the loop counter before an absolute seek.
  This corrects backward ping-pong seeks and replays of finite repeats.
- AnimationAction invalidates cached interpolation intervals when the
  ending settings change. This refreshes smooth-track weights after the
  transition and prevents reuse of weights calculated for a different loop.

## Reproduce and test

1. Play a one-second position clip with LoopPingPong. Seek to 1.5 seconds,
   then to 0.25 seconds, then to zero. The expected positions are 0.5,
   0.25, and 0.
2. Play a two-repeat action with clampWhenFinished. After it finishes,
   unpause it and call setTime(0). It should run for two loops again.
3. Run the source unit suite with npm run test-unit. The regression tests
   for these cases and smooth interpolation live in AnimationMixer.tests.js.

The combined branch is for local verification. The upstream discussion
treats the loop counter and smooth interpolation cache as separate changes.
Claude and Codex assisted with implementation and verification.
