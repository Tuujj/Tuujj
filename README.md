# Hi, I'm Tuur

I studied physics and now do a master's in Statistical Data Analysis at Ghent University.
I like building things where physics, data and music meet.

Most of my code is private for now. I plan to open source many of these projects once they are on point. Until then, here is a look at what I'm working on.

## A synthesizer made of physics

![The plugin playing a steady tone: controls on the left, the row of rotating arrows and their motion over time on the right](img/synth.gif)

An audio plugin that makes sound by simulating a row of rotating arrows, each pulling on its neighbours.
Send audio in and it works as an effect; play notes and it becomes an instrument.
Here it holds one steady tone: the arrows turn at the top right, and the stripes below show their motion over time.

## Teaching a computer how techno is arranged

![Generated techno arrangement: ten instrument rows over 168 bars, from intro to outro](img/arrangement.png)

A statistical model that learned from 248 tracks when the kick drops out, how long a breakdown lasts and what comes back first.
It also takes filter sweeps, fades, drum fills and changes in density and pattern into account.
It then writes new arrangements. This one is straight from the model: each row is an instrument, faded blocks are partly active.

`Python` `hidden semi-Markov model`

## Master's thesis: predicting when feedback takes over

Put a microphone too close to a speaker and at some point it starts to howl.
I test whether machine learning models can predict that point in a simulated physical system, and what happens after it, when they have only seen the quiet side.
I compare a simple linear model with neural networks, some of which have physics built in.

`Python` `neural ODEs` `port-Hamiltonian neural networks` · in progress

---

**Also:** Ableton, Max/MSP, SuperCollider, TouchDesigner.
