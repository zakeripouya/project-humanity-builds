# How something gets released here

One rule: **nothing moves into this repository until its release decision is
recorded in the private repository**, at `ip/<id>/decision.md`, with the decision
set to `release`.

This is not bureaucracy. Publishing is a public disclosure, and a public
disclosure before filing forfeits patent rights outside the United States and
starts a clock inside it. Once something is here it cannot be taken back: it is
cloned, archived and indexed within hours. The decision is irreversible, so it
is made deliberately and in writing.

## The steps

1. The work passes its gates in the private repository.
2. A patent decision is made and recorded: `patent`, `release`, or `hold`.
3. For `release`: the build's folder is copied here with its design, maths, bill
   of materials and paper.
4. The licence headers go in: CERN-OHL-S on the design files, CC BY on the paper.
5. The build is added to the table in the README.
6. The paper is submitted, if it has not been already. Submitting first is
   better: it establishes the idea was yours before the design is public.

## What a build folder holds

```
builds/<id>/
  README.md      what it does, who it helps, what it beats or solves
  paper/         the paper, and the data behind every figure
  design/        CAD, schematics, solver inputs
  maths/         derivations and the scripts that check them
  bom.md         parts, with sources and prices
  LICENSE-NOTE   which licence covers which files
```

## A warning for anyone building one of these

These are research designs. Some involve high speed, stored energy, or
chemistry. The designs carry their safety analysis where one exists, but no
design here has been certified by anyone, and nothing here is medical advice or
a medical device. Read the safety notes, and do not skip them because the
numbers look convincing.
