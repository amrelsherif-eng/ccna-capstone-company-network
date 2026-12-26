# Screenshots

One folder per phase, named after the phase it belongs to, and inside it one file per step that proves something:

```
screenshots/
  phase-03/
    3.4-etherchannel-po1-bundled.png
    3.9-portfast-on-sw-c2.png
  phase-07/
    7.12-dhcp-lease-on-pc-c4.png
```

Two rules:

- The name says what the picture proves, not when it was taken. A file named `3.4-etherchannel-po1-bundled.png` can be checked against step 3.4 in the build book without opening it.
- A picture is the command output or the screen the step says you should see. Nothing else, and no picture of a step that has not passed.

The build book marks each step that deserves a picture. What is here:

| File | What it proves |
|---|---|
| `phase-01/topology-complete.jpg` | The whole topology of Phase 1: 34 devices placed and named, with all 30 copper cables in place |
