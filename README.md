# UPPAAL Model of the Landing Gear System: Progress and Modelling Assumptions

UPPAAL timed-automata model of the Landing Gear System case study (ABZ 2014, Boniol & Wiels). The same documentation is available as a PDF: [docs/documentation.pdf](docs/documentation.pdf).

## Introduction

This is part of the progress of my thesis: To verify and aircraft landing gear described by ABZ2014 case study. Using model checking techniques and tool UPPAAL as first step. Currently, the model aims to verify R11 stated by the case study: "If a handle is pushed DOWN and stay DOWN, the gear must be seen extended and door must be seen close at most 15 seconds". 

Since we narrow down to R11, we will only concern with outgoing sequences: Handle push down -> door open -> gear extend -> door close.

## Modelling conventions

In total, I broke the system down into 11 independent templates (models) in UPPAAL: Handle, two independent computing modules, analogic switch, general EV and 4 maneuvering EV, a door, a gear.

There is only one channel is used in this modelling version, i.e. handle, since analogical switch must synchronize with handle actions. Other than that, I try to avoid synchronization, as the case study has clearly stated that electrical orders are not seen as separated events.

The assumptions will be stated along the description of each templates.

## Model

The figures below are generated from `demo.xml` with
`tools/uppaal2tikz.py`, using the layout stored in the model.
Colours follow the UPPAAL editor: location names in dark red,
invariants in purple, guards in green, synchronisations in teal,
updates in blue and selections in olive. A double circle marks the
initial location and a C marks a committed location.

### Template `Handle`

![Handle](docs/figures/png/Handle.png)

Assume initially, the handle is UP. Since there is no retraction sequence in R11, I deliberately ignore movement of handle from DOWN to UP. Consequently, some edges in analogical switch templates will not be fired.

### Template `Module1`

![Module1](docs/figures/png/Module1.png)

**Local declarations**

```c
//note that some clock will be useless later, thus implement modeling pattern to reduce states, i.e. variable reduction
clock p; //cycle rate
//the clocks below track time constraint stated by the case study
clock tsti; //time between stimulation of gen_EV and maneuvering_EV
clock tstop; //time between stimulation of stop order of the gen_EV and maneuvering_EV
clock tdoor; //time between two contrary order of door
clock tgear; //time between two contrary order of gear

//local variable
bool lhandle; 
```

**Comments in the model**

- before t0, input arrive. at t0 scan input and perform computation and write at the end of t0.<br>=> to model [P, 2P], we read input, but compute and write  at the next tick.
- each order is perform in separated cycle
- we must test of which c, where tsti < c, does the test fail. It comes down to parameterized verification later in this thesis.
- the comparison p <= 10 is trivial here iff c is divisible by p.
- assume scanning is instant

### Template `Analogical_switch`

![Analogical_switch](docs/figures/png/Analogical_switch.png)

**Local declarations**

```c
clock x;
```

### Template `Gen_valve`

![Gen_valve](docs/figures/png/Gen_valve.png)

**Local declarations**

```c
clock tpressure;
```

**Comments in the model**

- Nothing is said that if analogical_switch is switched off automatically, then we should stop the stimulation of gen_EV
- Notice that we do use variable reduction pattern throughout the templates.

### Template `Open_valve`

![Open_valve](docs/figures/png/Open_valve.png)

**Local declarations**

```c
clock tpressure;
```

**Comments in the model**

- Haven't taken into account reverse electrical ordering midway

### Template `Door`

![Door](docs/figures/png/Door.png)

**Local declarations**

```c
clock t;
```

**Comments in the model**

- Assume only when hout is full, the door start opening/closing
- Assume the durations are exact, that is no failure in mechanical components.

### Template `Close_vale`

![Close_vale](docs/figures/png/Close_vale.png)

**Local declarations**

```c
clock tpressure;
```

### Template `Extend_valve`

![Extend_valve](docs/figures/png/Extend_valve.png)

**Local declarations**

```c
clock tpressure;
```

### Template `Retract_valve`

![Retract_valve](docs/figures/png/Retract_valve.png)

**Local declarations**

```c
clock tpressure;
```

### Template `Gear`

![Gear](docs/figures/png/Gear.png)

Here I take the exact value from temporal behaviors of the cyclinder (same goes with doors). I also assume that the duration will not deviated, since this is mechanical erros if it does. Finally, no retraction sequence is presented in this version.

### Template `Observer`

![Observer](docs/figures/png/Observer.png)

**Local declarations**

```c
clock t;
```

### Queries

**Queries**

```c
A[] (Observer.Wait && Observer.t >= 1500 imply (gear_extended && door_close))

```

Currently, I am unable to verify the queries, as I do not have enough time to run the verification. The next step is to find a way to optimize the model, make valid abstractions that will not hide critical errors. 

So far, I have been doing the work based solely on my idea, and some small practices I found through researches. My next step is to rigogously review other works on the same problems, examine technique using observer, optimizing model to reduce state space, find better approach for period clock modelling of the computing module.


## Repository contents

- `demo.xml`: the current UPPAAL model. Open it with UPPAAL 5.
- `docs/documentation.tex` and `docs/documentation.pdf`: this documentation in LaTeX, and the compiled PDF.
- `docs/figures/`: one figure per template (`.tex` and `.pdf`), and `png/` versions used in this README.
- `docs/tools/uppaal2tikz.py`: script that draws the template figures from `demo.xml`.

### Updating the figures after changing the model

The script also rewrites `docs/figures/declarations.tex`, which now contains hand-written text, so write its output to a separate folder and copy back only the figures:

```sh
mkdir -p /tmp/figs && cd /tmp/figs
python3 <repo>/docs/tools/uppaal2tikz.py <repo>/demo.xml .
for f in [A-Z]*.tex; do pdflatex "$f"; done
cp [A-Z]*.pdf [A-Z]*.tex <repo>/docs/figures/
cd <repo>/docs/figures && for f in *.pdf; do pdftoppm -png -r 130 -singlefile "$f" "png/${f%.pdf}"; done
cd <repo>/docs && pdflatex documentation.tex && pdflatex documentation.tex
```
