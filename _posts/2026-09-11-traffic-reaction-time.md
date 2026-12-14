---
layout: distill
title: Traffic, Reaction Time, and Green Lights
date: 2026-9-11 05:40:16
description: How driver reaction time changes the number of cars that clear a green light.
tags: math physics
categories:
related_posts: false
---

Having grown up in the Bay Area, I have spent an unfortunate amount of time stuck in traffic. This has shaped my current views on cars, driving, and city planning. I might talk about this further in another post, but for now I will leave you with the trailer for the YouTube channel Not Just Bikes: [link](https://www.youtube.com/watch?v=OQE_5MFCekg). It should go without saying that I do not agree with everything he says, though there is certainly a lot I do agree with.

The origin story of the problem I am sharing in this post is that there is a specific, notorious stoplight<d-footnote>Coordinates <a href="https://maps.app.goo.gl/jZYrSzp8RjLZfWwWA">here</a>. Turning left on to E Capitol Expy from Silver Creek Road is a pain. At least it gave me this problem to think about.</d-footnote> that pushed me to think of this on one of my trips back home to San Jose from New York. I had the following question:
<div class="post-outline" style="border: 2px solid black; padding: 10px; width: 100%; max-width: 700px; margin: 20px auto; text-align: center; box-sizing: border-box;">
    How does reaction time affect the number of cars that get through during a green light?
</div>

At some point (while not driving) I got around to formulating this mathematically and found a clean, simple formula, which is what this post is about. Here is the setup to our problem:

1. We observe one lane of traffic with an indefinite number of cars waiting in line.
1. Each car is identical and of length $L$ meters.
1. The light stays green for $T$ seconds.
1. There is no space between cars.
1. Each driver has a reaction time of $\tau$ seconds. The driver at the front reacts to the light turning green and each subsequent driver reacts to the car in front of them starting to move.
1. Each car moves at constant acceleration $a$ meters/second^2.
1. Let $x_0$ denote the initial position of the first car's front bumper. We say that car $n$ has made the light if its rear bumper reaches $x_0$. Since there are no gaps between cars, this requires the car in the $n$th position to travel a distance of $nL$ meters within the $T$ seconds that the light is green.

Throughout this post, by throughput we mean the maximum number of cars that can pass through the intersection during one green light interval under the assumptions above. We want to derive $N(\tau)$, this throughput as a function of reaction time.

## The model in motion

Before deriving anything, here is the full speed-capped model in motion, where $v_{\max}$ denotes the maximum speed of each car. We will first solve a simpler version in which the cars continue accelerating, then introduce the speed cap and derive the equations governing the animation below.

<link rel="stylesheet" href="/assets/css/traffic-model-explorer.css?v={{ site.time | date: '%s' }}">
<div id="traffic-animation-preview" class="traffic-model-widget">
<div class="traffic-animation-section">
    <div class="traffic-animation-local-layout">
        <div class="traffic-controls traffic-animation-parameter-controls" aria-label="Animation parameters">
            <label class="traffic-control" for="traffic-animation-green-time">
                <span class="traffic-control-heading">
                    <span>Green light duration <em>T</em></span>
                    <output data-animation-value="green-time" for="traffic-animation-green-time">40 s</output>
                </span>
                <input id="traffic-animation-green-time" data-animation-parameter="green-time" type="range" min="10" max="60" step="1" value="40">
            </label>
            <label class="traffic-control" for="traffic-animation-acceleration">
                <span class="traffic-control-heading">
                    <span>Acceleration <em>a</em></span>
                    <output data-animation-value="acceleration" for="traffic-animation-acceleration">2.0 m/s²</output>
                </span>
                <input id="traffic-animation-acceleration" data-animation-parameter="acceleration" type="range" min="0.5" max="4" step="0.1" value="2">
            </label>
            <label class="traffic-control" for="traffic-animation-car-length">
                <span class="traffic-control-heading">
                    <span>Car length <em>L</em></span>
                    <output data-animation-value="car-length" for="traffic-animation-car-length">5.0 m</output>
                </span>
                <input id="traffic-animation-car-length" data-animation-parameter="car-length" type="range" min="3" max="8" step="0.1" value="5">
            </label>
            <label class="traffic-control" for="traffic-animation-maximum-speed">
                <span class="traffic-control-heading">
                    <span>Maximum speed <em>v</em><sub>max</sub></span>
                    <output data-animation-value="maximum-speed" for="traffic-animation-maximum-speed">15 m/s</output>
                </span>
                <input id="traffic-animation-maximum-speed" data-animation-parameter="maximum-speed" type="range" min="5" max="35" step="1" value="15">
            </label>
            <label class="traffic-control" for="traffic-animation-selected-tau">
                <span class="traffic-control-heading">
                    <span>Selected reaction time <em>τ</em></span>
                    <output data-animation-value="selected-tau" for="traffic-animation-selected-tau">1.00 s</output>
                </span>
                <input id="traffic-animation-selected-tau" data-animation-parameter="selected-tau" type="range" min="0" max="2" step="0.05" value="1">
            </label>
        </div>
        <div class="traffic-animation-visual-column">
            <div class="traffic-animation-heading-row">
                <div class="traffic-chart-title">Capped-speed traffic animation</div>
                <div class="traffic-animation-view-switch" role="group" aria-label="Animation camera view">
                    <button type="button" class="traffic-animation-view-button is-active" data-traffic-animation-view="close" aria-pressed="true">Close view</button>
                    <button type="button" class="traffic-animation-view-button" data-traffic-animation-view="wide" aria-pressed="false">Wide view</button>
                </div>
            </div>
            <div class="traffic-chart traffic-animation-chart" data-traffic-chart="animation"></div>
            <div class="traffic-animation-controls" aria-label="Animation controls">
                <button type="button" class="traffic-animation-button traffic-animation-play" data-traffic-animation-play>Play</button>
                <button type="button" class="traffic-animation-button" data-traffic-animation-restart>Restart</button>
                <label class="traffic-animation-speed">
                    <span>Playback speed</span>
                    <select data-traffic-animation-speed>
                        <option value="0.5">0.5×</option>
                        <option value="1">1×</option>
                        <option value="2" selected>2×</option>
                        <option value="4">4×</option>
                    </select>
                </label>
                <output class="traffic-animation-time" data-traffic-animation-time>t = 0.00 s</output>
            </div>
            <label class="traffic-animation-scrubber-label" for="traffic-animation-time-slider">Animation time</label>
            <input id="traffic-animation-time-slider" class="traffic-animation-scrubber" data-traffic-animation-scrubber type="range" min="0" max="40" step="0.01" value="0">
            <p class="traffic-readout" data-traffic-readout="animation" aria-live="polite">
                The cars begin bumper-to-bumper. Car <strong>1</strong> will react at <strong>t = 1.00 s</strong>.
            </p>
        </div>
    </div>
</div>
    <noscript>This interactive figure requires JavaScript.</noscript>
</div>

## Baseline model

### The train benchmark

Let's first consider the idealized scenario where each driver has a perfect reaction time, i.e., $\tau = 0$. Then the cars essentially form a train, accelerating synchronously as soon as the light turns green. How many cars will pass through in this case? It will simply be how far the train travels in $T$ seconds at constant acceleration $a$ divided by the length of each car, rounded down to the nearest integer:
<div class="post-outline" style="border: 2px solid black; padding: 10px; width: fit-content; max-width: 100%; margin: 20px auto; text-align: center; box-sizing: border-box;">
\begin{equation}
    N_{\mathrm{train}} = \left\lfloor \frac{a T^2}{2L}\right\rfloor
\end{equation}
</div>
where we obtained the distance traveled via kinematics. This gives us the upper bound on how many cars will pass through and it will be interesting to compare with the nonzero $\tau$ case which we derive now.

### Including reaction time

Observe that car $n$ gets through if the following condition is met: [total reaction time delay caused by the $(n-1)$ cars in front of car $n$ and its own reaction time delay] + [time $t$ it takes car $n$ to travel distance $nL$] $\leq T$. The first term is simply $(n-1)\tau + \tau = n\tau$. The second term is found via kinematics. We have
\begin{align}
nL &= \frac{1}{2}a t^2\newline
\implies t &= \sqrt{\frac{2nL}{a}}.
\end{align}
Putting things together, the mathematical condition for the $n$th car to pass through is given by
\begin{equation}
n\tau + \sqrt{\frac{2nL}{a}} \leq T.
\end{equation}
Let $m = \sqrt{n}$. Then we have
\begin{equation}
    \tau m^2 + \sqrt{\frac{2L}{a}} m - T \leq 0.
\end{equation}
We want to find the maximal $m$ that satisfies this inequality because its square will give the continuous threshold for $n$. Denote this maximal $m$ by $M(\tau)$. For $\tau>0$, using the quadratic formula and discarding the negative root gives
\begin{align}
    M(\tau) &= \frac{\sqrt{\frac{2L}{a} +4\tau T} - \sqrt{\frac{2L}{a}}}{2\tau}.
\end{align}
Squaring $M(\tau)$ gives the continuous throughput threshold. The first two lines below define this continuous quantity, and the final line rounds it down to obtain the actual integer throughput:
<div class="post-outline" style="border: 2px solid black; padding: 10px; width: fit-content; max-width: 100%; margin: 20px auto; text-align: center; box-sizing: border-box;">
\begin{equation}
\begin{aligned}
    \widetilde{N}(\tau) &= M(\tau)^2\newline
    &= \left(\frac{\sqrt{\frac{2L}{a} +4\tau T} - \sqrt{\frac{2L}{a}}}{2\tau}\right)^2,\newline
    N(\tau) &= \left\lfloor \widetilde{N}(\tau) \right\rfloor.
\end{aligned}
\end{equation}
</div>
As a sanity check, we would want to verify that the expression before rounding reduces to the train result when $\tau \to 0$. By using L'Hôpital's rule, we do indeed find that
\begin{equation}
\lim_{\tau\to 0} \widetilde{N}(\tau) = \frac{a T^2}{2L}.
\end{equation}
Therefore, at exactly $\tau=0$, we recover $N(0)=N_{\mathrm{train}}$ after applying the floor function.

As another sanity check, we can observe what happens if we allow the acceleration to increase without bound. We have
\begin{equation}
    \lim_{a\to\infty} \widetilde{N}(\tau) = \frac{T}{\tau}.
\end{equation}
Thus, in the idealized infinite-acceleration model, the integer throughput is $\left\lfloor T/\tau \right\rfloor$. This makes sense because with infinite acceleration, the only bottleneck for the number of cars getting through would be the length of the green light and each driver's reaction time.

Further, as expected, we have
\begin{equation}
    \lim_{\tau \to \infty} N(\tau) = 0.
\end{equation}
The limit tells us that the integer throughput eventually vanishes, while the following asymptotic relation describes how quickly the expression before rounding approaches zero:
\begin{equation}
\widetilde{N}(\tau) \sim \frac{T}{\tau}, \quad \tau \to \infty,
\end{equation}
where $\sim$ means that the ratio of the left-hand side to the right-hand side approaches one.

### Visualizing the uncapped model

[Figure 1](#fig-uncapped-throughput) shows the integer throughput as a function of reaction time for three green light durations.

<div id="fig-uncapped-throughput" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/cars-through-light-vs-reaction-time.png?v=5" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Number of cars through the light versus driver reaction time for three green light durations">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 1.</strong> $N(\tau)$ for $T=20,30,$ and $40\,\mathrm{s}$, with $L=5\,\mathrm{m}$ and $a=2\,\mathrm{m/s^2}$.</span>
</div>

Subtracting each curve in [Figure 1](#fig-uncapped-throughput) from its train benchmark gives the train advantage shown in [Figure 2](#fig-uncapped-advantage).

<div id="fig-uncapped-advantage" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/train-advantage-vs-reaction-time.png?v=5" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Train advantage versus driver reaction time for three green light durations">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 2.</strong> The train advantage $N_{\mathrm{train}}-N(\tau)$ for $T=20,30,$ and $40\,\mathrm{s}$, with $L=5\,\mathrm{m}$ and $a=2\,\mathrm{m/s^2}$. The corresponding train throughputs are $80$, $180$, and $320$ cars.</span>
</div>

To factor out the different train throughputs, [Figure 3](#fig-uncapped-efficiency) shows the ratio $N(\tau)/N_{\mathrm{train}}$.

<div id="fig-uncapped-efficiency" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/relative-efficiency-vs-reaction-time.png?v=6" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Traffic throughput relative to train throughput versus driver reaction time">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 3.</strong> The relative efficiency $N(\tau)/N_{\mathrm{train}}$ for $L=5\,\mathrm{m}$, $a=2\,\mathrm{m/s^2}$, and $T=20\,\mathrm{s}$.</span>
</div>

Only the $T=20\,\mathrm{s}$ curve is shown in the relative efficiency plot because the curves for the other green light durations have the same overall shape and would make the staircase plot harder to read. Their similarity does not mean that the efficiency is exactly independent of $T$. Dividing by $N_{\mathrm{train}}$ removes much of the change in scale, so the relative efficiency varies less dramatically than the absolute throughput over the range plotted. For sufficiently large $T$, however, the uncapped train throughput grows like $T^2$, while $\widetilde{N}(\tau)$ grows approximately like $T/\tau$ at fixed positive $\tau$. The uncapped relative efficiency must therefore eventually decrease as $T$ increases.

Several features stand out. The throughput is particularly sensitive to small reaction times because the delay accumulates down the line: car $n$ loses $n\tau$ seconds. For $T=20\,\mathrm{s}$, increasing the reaction time from zero to one second reduces the number of cars from $80$ to $12$, only $15\%$ of the ideal train throughput. As $\tau$ increases further, the curve flattens because the system is already dominated by reaction delay.

[Figures 4](#fig-uncapped-heatmap) and [5](#fig-uncapped-spacetime) give two complementary views of the same model: the first varies both $\tau$ and $T$, while the second follows individual cars through time.

<div id="fig-uncapped-heatmap" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/throughput-heatmap.png?v=4" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Heat map of traffic throughput across reaction time and green light duration">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 4.</strong> The integer-valued throughput across reaction time $\tau$ and green light duration $T$, with $L=5\,\mathrm{m}$ and $a=2\,\mathrm{m/s^2}$.</span>
</div>

<div id="fig-uncapped-spacetime" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/car-space-time-diagram.png?v=4" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Space-time trajectories of cars approaching the crossing line">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 5.</strong> A space-time diagram for $L=5\,\mathrm{m}$, $a=2\,\mathrm{m/s^2}$, $T=20\,\mathrm{s}$, and $\tau=1\,\mathrm{s}$. Each curve is a car's rear-bumper position: it stays flat until that driver reacts, then bends upward as the car accelerates. A car passes if its curve reaches $x=x_0$ before the green light ends. Car $12$ is the last to pass, while car $13$ is the first to miss.</span>
</div>

[Figure 4](#fig-uncapped-heatmap) shows how longer green lights increase the absolute throughput, while [Figure 5](#fig-uncapped-spacetime) makes the mechanism behind the reaction-time penalty visible. Each successive car remains stationary longer than the one ahead of it, producing a wave of delayed motion that propagates backward through the line. At fixed positive $\tau$, the continuous threshold eventually grows approximately like $T/\tau$, whereas the train result grows like $T^2$. The resulting gap is dramatic, but its size should not be interpreted as a realistic traffic-engineering prediction: it depends heavily on our assumption that the cars can accelerate indefinitely. Real cars have a maximum speed, so we turn to that extension next.

## Adding a maximum speed

### Motion of a speed-capped car

So far, each car has been allowed to accelerate forever. We now make the model more realistic by introducing a maximum speed $v_{\max}$. Let $t$ denote the time elapsed since a particular car begins moving. The car accelerates from rest at the constant acceleration $a$ until it reaches $v_{\max}$, then continues at that speed. The time required to reach the speed cap is
\begin{equation}
t_a = \frac{v_{\max}}{a}.
\end{equation}
The car's speed is therefore
\begin{equation}
v(t) =
\begin{cases}
at, & 0 \leq t \leq t_a,\newline
v_{\max}, & t > t_a.
\end{cases}
\end{equation}
Integrating the speed gives the distance traveled. Before the car reaches its maximum speed, we recover the usual constant-acceleration result. Afterward, we add the distance traveled during the acceleration phase to the distance traveled while cruising:
\begin{align}
d(t)
&=
\begin{cases}
\dfrac{1}{2}at^2, & 0 \leq t \leq t_a,\newline
\dfrac{1}{2}at_a^2 + v_{\max}(t-t_a), & t > t_a
\end{cases}\newline
&=
\begin{cases}
\dfrac{1}{2}at^2, & 0 \leq t \leq \dfrac{v_{\max}}{a},\newline
v_{\max}t-\dfrac{v_{\max}^2}{2a}, & t > \dfrac{v_{\max}}{a}.
\end{cases}
\end{align}
Car $n$ begins moving at time $n\tau$, so it has $T-n\tau$ seconds to move before the light changes. Its rear bumper must travel $nL$, giving the condition
\begin{equation}
d(T-n\tau) \geq nL.
\end{equation}

### Throughput with a speed cap

To derive the capped-speed throughput, we need to find the largest car index $n$ that satisfies this condition. We begin by finding how long car $n$ must spend moving for its rear bumper to reach $x_0$. Let this time be $t_n$, so $d(t_n)=nL$. The distance traveled by the time the car first reaches $v_{\max}$ is
\begin{equation}
d_a = \frac{v_{\max}^2}{2a}.
\end{equation}
If $nL \leq d_a$, the car reaches $x_0$ while it is still accelerating, so
\begin{equation}
t_n = \sqrt{\frac{2nL}{a}}.
\end{equation}
If $nL>d_a$, the car first accelerates for $t_a$ seconds and then travels the remaining distance $nL-d_a$ at $v_{\max}$. Therefore,
\begin{align}
t_n
&=t_a+\frac{nL-d_a}{v_{\max}}\newline
&=\frac{nL}{v_{\max}}+\frac{v_{\max}}{2a}.
\end{align}
Combining the two regimes gives
\begin{equation}
t_n =
\begin{cases}
\sqrt{\dfrac{2nL}{a}}, & nL \leq \dfrac{v_{\max}^2}{2a},\newline
\dfrac{nL}{v_{\max}}+\dfrac{v_{\max}}{2a}, & nL > \dfrac{v_{\max}^2}{2a}.
\end{cases}
\end{equation}
Since the accumulated reaction delay is $n\tau$, car $n$ clears the light precisely when
\begin{equation}
n\tau+t_n \leq T.
\end{equation}

We can now solve for the largest car index. Define
\begin{equation}
n_a = \frac{d_a}{L} = \frac{v_{\max}^2}{2aL}.
\end{equation}
Here $n_a$ is the continuous car index whose required travel distance $n_aL$ is exactly the acceleration distance $d_a$. It need not be an integer. The cutoff between the two regimes occurs when this car has exactly enough time to clear the light. Since it begins moving at time $n_a\tau$ and reaches $x_0$ after accelerating for $t_a$ seconds, the corresponding green light duration is
\begin{equation}
T_c = n_a\tau+t_a
= \frac{\tau v_{\max}^2}{2aL}+\frac{v_{\max}}{a}.
\end{equation}

Let $\widetilde{N}_{\mathrm{cap}}(\tau)$ denote the continuous throughput threshold that satisfies the crossing condition, before applying the floor function. We obtain

<div class="post-outline" style="border: 2px solid black; padding: 10px; width: fit-content; max-width: 100%; margin: 20px auto; text-align: center; box-sizing: border-box;">
\begin{equation}
\begin{aligned}
\widetilde{N}_{\mathrm{cap}}(\tau)&=
\begin{cases}
\left(\dfrac{\sqrt{\frac{2L}{a}+4\tau T}-\sqrt{\frac{2L}{a}}}{2\tau}\right)^2,
& T \leq T_c,\newline
\dfrac{T-\frac{v_{\max}}{2a}}{\tau+\frac{L}{v_{\max}}},
& T>T_c.
\end{cases}\newline
N_{\mathrm{cap}}(\tau)
&=\left\lfloor \widetilde{N}_{\mathrm{cap}}(\tau)\right\rfloor.
\end{aligned}
\end{equation}
</div>

When $\tau=0$ and the first branch applies, its expression is understood through its limit. The final line applies the floor function to obtain the maximum speed throughput.

The first branch is exactly our original answer. In this regime, the final car to clear the light reaches $x_0$ before reaching $v_{\max}$, so the speed cap never affects the motion relevant to the count. In the second regime, car $n$ reaches $x_0$ at time
\begin{equation}
C_n=n\tau+t_n
=n\left(\tau+\frac{L}{v_{\max}}\right)+\frac{v_{\max}}{2a}.
\end{equation}
The crossing times of two consecutive cars therefore differ by
\begin{equation}
C_{n+1}-C_n=\tau+\frac{L}{v_{\max}}.
\end{equation}
The next car begins moving $\tau$ seconds later and starts one additional car length from $x_0$, requiring another $L/v_{\max}$ seconds of cruising. The acceleration term is the same for both cars and cancels in the difference.

### The capped train benchmark

For the train, every car begins moving at the same time. If $T\leq t_a=v_{\max}/a$, the train accelerates throughout the green light and travels $aT^2/2$, as before. If $T>t_a$, it first travels
\begin{equation}
d_a=\frac{1}{2}at_a^2=\frac{v_{\max}^2}{2a}
\end{equation}
while accelerating. It then cruises at $v_{\max}$ for the remaining $T-t_a$ seconds. Its total distance in the second regime is therefore
\begin{align}
d_{\mathrm{train}}(T)
&=d_a+v_{\max}(T-t_a)\newline
&=\frac{v_{\max}^2}{2a}
+v_{\max}\left(T-\frac{v_{\max}}{a}\right)\newline
&=v_{\max}T-\frac{v_{\max}^2}{2a}.
\end{align}
Dividing the distance traveled by $L$ and rounding down gives
<div class="post-outline" style="border: 2px solid black; padding: 10px; width: fit-content; max-width: 100%; margin: 20px auto; text-align: center; box-sizing: border-box;">
\begin{equation}
N_{\mathrm{train,cap}}
=
\begin{cases}
\left\lfloor\dfrac{aT^2}{2L}\right\rfloor,
& T \leq \dfrac{v_{\max}}{a},\newline
\left\lfloor\dfrac{v_{\max}T-\frac{v_{\max}^2}{2a}}{L}\right\rfloor,
& T>\dfrac{v_{\max}}{a}.
\end{cases}
\end{equation}
</div>
Setting $\tau=0$ in the car model therefore reproduces the capped-speed train result, just as it did in the original model.

<a id="explore-the-model"></a>

### Interactive throughput and space-time diagrams

The controls below update both interactive views in real time. In the throughput view, the reaction time slider and the dashed $\tau$ guide control the same value. Use the tabs to move between the throughput and space-time views.

<div id="traffic-model-explorer" class="traffic-model-widget">
    <div class="traffic-explorer-layout">
        <div class="traffic-controls" aria-label="Traffic model parameters">
            <div class="traffic-presets" aria-label="Preset parameter sets">
                <span class="traffic-presets-label">Presets</span>
                <div class="traffic-preset-buttons">
                    <button type="button" class="traffic-preset-button is-active" data-traffic-preset="reaction-dominated" aria-pressed="true">Reaction dominated</button>
                    <button type="button" class="traffic-preset-button" data-traffic-preset="speed-cap-dominated" aria-pressed="false">Speed cap dominated</button>
                </div>
            </div>
            <label class="traffic-control" for="traffic-green-time">
                <span class="traffic-control-heading">
                    <span>Green light duration <em>T</em></span>
                    <output data-value="green-time" for="traffic-green-time">40 s</output>
                </span>
                <input id="traffic-green-time" data-parameter="green-time" type="range" min="10" max="60" step="1" value="40">
            </label>
            <label class="traffic-control" for="traffic-acceleration">
                <span class="traffic-control-heading">
                    <span>Acceleration <em>a</em></span>
                    <output data-value="acceleration" for="traffic-acceleration">2.0 m/s²</output>
                </span>
                <input id="traffic-acceleration" data-parameter="acceleration" type="range" min="0.5" max="4" step="0.1" value="2">
            </label>
            <label class="traffic-control" for="traffic-car-length">
                <span class="traffic-control-heading">
                    <span>Car length <em>L</em></span>
                    <output data-value="car-length" for="traffic-car-length">5.0 m</output>
                </span>
                <input id="traffic-car-length" data-parameter="car-length" type="range" min="3" max="8" step="0.1" value="5">
            </label>
            <label class="traffic-control" for="traffic-maximum-speed">
                <span class="traffic-control-heading">
                    <span>Maximum speed <em>v</em><sub>max</sub></span>
                    <output data-value="maximum-speed" for="traffic-maximum-speed">15 m/s</output>
                </span>
                <input id="traffic-maximum-speed" data-parameter="maximum-speed" type="range" min="5" max="35" step="1" value="15">
            </label>
            <label class="traffic-control" for="traffic-selected-tau">
                <span class="traffic-control-heading">
                    <span>Selected reaction time <em>τ</em></span>
                    <output data-value="selected-tau" for="traffic-selected-tau">1.00 s</output>
                </span>
                <input id="traffic-selected-tau" data-parameter="selected-tau" type="range" min="0" max="2" step="0.05" value="1">
            </label>
        </div>

        <div class="traffic-visual-column">
            <div class="traffic-view-switch" role="group" aria-label="Interactive figure view">
                <button type="button" class="traffic-view-button is-active" data-traffic-view="throughput" aria-pressed="true">Throughput</button>
                <button type="button" class="traffic-view-button" data-traffic-view="space-time" aria-pressed="false">Space-time</button>
            </div>

            <div data-traffic-panel="throughput">
                <div class="traffic-chart-title">Capped and uncapped throughput</div>
                <div class="traffic-legend" aria-label="Throughput curve legend">
                    <span class="traffic-legend-item traffic-legend-uncapped">
                        <span class="traffic-legend-line" aria-hidden="true"></span>
                        <span class="traffic-legend-text">No speed cap: <em>N</em>(<em>τ</em>)</span>
                    </span>
                    <span class="traffic-legend-item traffic-legend-capped">
                        <span class="traffic-legend-line" aria-hidden="true"></span>
                        <span class="traffic-legend-text">With speed cap: <em>N</em><sub>cap</sub>(<em>τ</em>)</span>
                    </span>
                </div>
                <div class="traffic-chart" data-traffic-chart="throughput"></div>
                <p class="traffic-readout" data-traffic-readout="throughput" aria-live="polite">
                    At <strong>τ = 1.00 s</strong>, <strong>28</strong> cars clear without a speed cap and <strong>27</strong> clear with the cap. The unrounded throughput threshold is in the <strong>cruising</strong> branch; the speed cap reduces the selected throughput by <strong>1</strong> car (<strong>3.6%</strong> relative to the uncapped count).
                </p>
            </div>

            <div data-traffic-panel="space-time" hidden>
                <div class="traffic-chart-title">Capped-speed space-time diagram</div>
                <div class="traffic-legend" aria-label="Space-time trajectory legend">
                    <span class="traffic-legend-item traffic-legend-earlier">
                        <span class="traffic-legend-line" aria-hidden="true"></span>
                        <span class="traffic-legend-text">Earlier cars</span>
                    </span>
                    <span class="traffic-legend-item traffic-legend-last">
                        <span class="traffic-legend-line" aria-hidden="true"></span>
                        <span class="traffic-legend-text">Last to pass</span>
                    </span>
                    <span class="traffic-legend-item traffic-legend-miss">
                        <span class="traffic-legend-line" aria-hidden="true"></span>
                        <span class="traffic-legend-text">First to miss</span>
                    </span>
                </div>
                <div class="traffic-chart traffic-space-time-chart" data-traffic-chart="space-time"></div>
                <p class="traffic-readout" data-traffic-readout="space-time" aria-live="polite">
                    Car <strong>27</strong> is the last to pass, and car <strong>28</strong> is the first to miss.
                </p>
            </div>

        </div>
    </div>
    <p class="traffic-preset-explanation">Once the cars are cruising at the maximum speed, one car crosses the line every $\tau+L/v_{\max}$ seconds: $\tau$ seconds because the next driver starts later, plus $L/v_{\max}$ seconds because that car begins one car length farther back. Both presets use $T=40\,\mathrm{s}$, $a=2\,\mathrm{m/s^2}$, $L=5\,\mathrm{m}$, and $v_{\max}=15\,\mathrm{m/s}$, so only $\tau$ changes. Since $L/v_{\max}=1/3\,\mathrm{s}$, the reaction time is larger when $\tau=1\,\mathrm{s}$ in the <em>Reaction dominated</em> preset, while the one-car-length travel time is larger when $\tau=0.25\,\mathrm{s}$ in the <em>Speed cap dominated</em> preset.</p>
    <div class="traffic-things-to-try">
        <p><strong>Things to try</strong></p>
        <ul>
            <li>Choose <em>Reaction dominated</em> and sweep $T$ across its range. Once cruising begins, each additional car costs $\tau+L/v_{\max}$ seconds. Here $\tau=1\,\mathrm{s}$ is three times as large as $L/v_{\max}=1/3\,\mathrm{s}$, so reaction delay accounts for most of that time. Since both models include the same reaction delay, imposing the speed cap changes only the smaller part of the calculation, and the two throughput curves remain close.</li>
            <li>Choose <em>Speed cap dominated</em>. Changing only the reaction time to $0.25\,\mathrm{s}$ increases the uncapped and capped throughputs to $80$ and $62$ cars, respectively, producing a much clearer separation between the curves.</li>
            <li>Switch to the space-time view and compare the two presets. Notice how the shorter reaction time allows many more trajectories to reach the crossing line before the green light ends.</li>
        </ul>
    </div>
    <noscript>This interactive figure requires JavaScript.</noscript>
</div>
<script src="/assets/js/traffic-model-explorer.js?v={{ site.time | date: '%s' }}" defer></script>

### Throughput comparisons

The resulting capped throughput is shown in [Figure 6](#fig-capped-throughput) for three green light durations.

<div id="fig-capped-throughput" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/capped-throughput-vs-reaction-time.png?v=2" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Speed-capped traffic throughput versus driver reaction time for three green light durations">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 6.</strong> $N_{\mathrm{cap}}(\tau)$ for $T=20,30,$ and $40\,\mathrm{s}$, with $L=5\,\mathrm{m}$, $a=2\,\mathrm{m/s^2}$, and $v_{\max}=15\,\mathrm{m/s}$.</span>
</div>

[Figure 7](#fig-capped-comparison) compares the capped result with the original unlimited-acceleration model.

<div id="fig-capped-comparison" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/capped-vs-uncapped-throughput.png?v=3" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Capped and uncapped traffic throughput versus driver reaction time">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 7.</strong> The integer-valued capped and uncapped throughputs for $L=5\,\mathrm{m}$, $a=2\,\mathrm{m/s^2}$, $v_{\max}=15\,\mathrm{m/s}$, and $T=20\,\mathrm{s}$. Once the curves coincide, the final car through the light never reaches the speed cap, so the original model applies unchanged.</span>
</div>

Subtracting the capped car count from the capped train benchmark gives the train advantage in [Figure 8](#fig-capped-advantage).

<div id="fig-capped-advantage" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/capped-train-advantage.png?v=4" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Capped-speed train advantage versus driver reaction time for three green light durations">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 8.</strong> The capped-speed train advantage $N_{\mathrm{train,cap}}-N_{\mathrm{cap}}(\tau)$ for $T=20,30,$ and $40\,\mathrm{s}$, with $L=5\,\mathrm{m}$, $a=2\,\mathrm{m/s^2}$, and $v_{\max}=15\,\mathrm{m/s}$. The corresponding capped train throughputs are $48$, $78$, and $108$ cars.</span>
</div>

[Figure 9](#fig-capped-efficiency) divides the car count by the capped train count to show the relative efficiency.

<div id="fig-capped-efficiency" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/capped-relative-efficiency.png?v=5" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Capped traffic throughput relative to capped train throughput versus driver reaction time">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 9.</strong> The relative efficiency $N_{\mathrm{cap}}(\tau)/N_{\mathrm{train,cap}}$ for $L=5\,\mathrm{m}$, $a=2\,\mathrm{m/s^2}$, $v_{\max}=15\,\mathrm{m/s}$, and $T=20\,\mathrm{s}$.</span>
</div>

Here too, only the $T=20\,\mathrm{s}$ efficiency curve is shown because the curves for $T=30$ and $40\,\mathrm{s}$ nearly overlap it. In the capped model, this overlap has a direct explanation. Once the cars and train spend most of the green light at $v_{\max}$, both throughputs grow linearly with $T$. Increasing the green light duration can then add many cars to the absolute count without changing their relative efficiency very much.

For example, when $T=20\,\mathrm{s}$ and $\tau=1\,\mathrm{s}$, $12$ cars clear the light compared with $48$ train cars. The speed cap lowers the ideal train benchmark from $80$ cars in the uncapped model to $48$, but the accumulated reaction delays still reduce the line to one quarter of that benchmark.

Finally, for a sufficiently long green light, both the car line and the train spend most of their time traveling at $v_{\max}$. Ignoring the negligible effect of the floor function on the leading-order behavior, their throughputs satisfy
\begin{align}
\widetilde{N}\_{\mathrm{cap}}(\tau) &\sim \frac{T}{\tau+L/v\_{\max}},\newline
N\_{\mathrm{train,cap}} &\sim \frac{v\_{\max}T}{L}.
\end{align}
Since the floor function changes each continuous count by less than one, it does not affect the limiting ratio. Consequently, the relative efficiency of the actual integer throughputs satisfies
<div class="post-outline" style="border: 2px solid black; padding: 10px; width: fit-content; max-width: 100%; margin: 20px auto; text-align: center; box-sizing: border-box;">
\begin{equation}
\lim_{T\to\infty}
\frac{N_{\mathrm{cap}}(\tau)}{N_{\mathrm{train,cap}}}
=\frac{L}{L+v_{\max}\tau}
\end{equation}
</div>
Unlike the unlimited-acceleration model, both throughputs now grow linearly with $T$.

### Heat map and space-time diagram

[Figures 10](#fig-capped-heatmap) and [11](#fig-capped-spacetime) show how the capped model changes across parameter values and along individual vehicle trajectories.

<div id="fig-capped-heatmap" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/capped-throughput-heatmap.png?v=5" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Heat map of capped traffic throughput across reaction time and green light duration">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 10.</strong> The integer-valued capped throughput across reaction time $\tau$ and green light duration $T$, with $L=5\,\mathrm{m}$, $a=2\,\mathrm{m/s^2}$, and $v_{\max}=15\,\mathrm{m/s}$.</span>
</div>

<div id="fig-capped-spacetime" class="row mt-3 justify-content-center">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center" style="max-width: 760px;">
        <img src="/assets/img/traffic-reaction-time/capped-space-time-diagram.png?v=3" class="rounded z-depth-1" style="width: 100%; height: auto;" alt="Space-time trajectories of speed-capped cars approaching the crossing line">
    </div>
</div>
<div class="caption">
    <span><strong>Figure 11.</strong> A capped-speed space-time diagram for $L=5\,\mathrm{m}$, $a=2\,\mathrm{m/s^2}$, $v_{\max}=15\,\mathrm{m/s}$, $T=30\,\mathrm{s}$, and $\tau=1\,\mathrm{s}$. Each trajectory is initially curved while the car accelerates and becomes straight after it reaches $v_{\max}$. Car $19$ is the last to pass, while car $20$ is the first to miss.</span>
</div>

The heat map in [Figure 10](#fig-capped-heatmap) shows that longer green lights produce much larger absolute gains when reaction times are small. As $\tau$ increases, accumulated reaction delay becomes the dominant bottleneck, so adding the same number of seconds to $T$ allows fewer additional cars through. The space-time diagram in [Figure 11](#fig-capped-spacetime) makes the transition to cruising visible car by car: unlike the parabolic trajectories in the uncapped model, each path eventually straightens once its slope reaches $v_{\max}$. The maximum speed extension therefore preserves the clean zero reaction time correspondence while giving the long green light behavior a more realistic interpretation.

## Conclusion

Reaction time accumulates down the queue, so the $n$th car loses $n\tau$ seconds before it begins moving. Treating the cars as a train removes this backward propagating delay, which explains both the train's throughput advantage and the exact correspondence obtained when $\tau=0$. The uncapped speed model makes this mechanism especially transparent, while the capped speed extension gives the long green light behavior a more realistic structure. In its cruising regime, each additional car effectively costs $\tau+L/v_{\max}$ seconds, and the relative efficiency approaches the finite limit $L/(L+v_{\max}\tau)$.

We have assumed that every driver has the same deterministic reaction time $\tau$. A natural stochastic extension would instead assign driver $k$ a random reaction time $R_k$. The accumulated reaction delay through car $n$ would then be the random sum

\begin{equation}
S_n=\sum_{k=1}^n R_k.
\end{equation}

The corresponding random time at which car $n$ clears the intersection would be

\begin{equation}
C_n=S_n+t_n,
\end{equation}

where $t_n$ is the time that car $n$ must spend moving to reach $x_0$. As $n$ increases, the sequence $C_n$ eventually crosses the fixed time boundary $T$. Define

\begin{equation}
J(T)=\min\left\lbrace n:C_n>T\right\rbrace.
\end{equation}

Then $J(T)$ is the first car that fails to clear the light, and the random throughput is $N(T)=J(T)-1$. This is a first-passage problem because $J(T)$ records the first car index at which the random crossing time $C_n$ passes the boundary $T$.

The reaction times $R_k$ need not be independent. Drivers in the same queue experience shared conditions---such as visibility, traffic density, or distractions---so several drivers may respond unusually quickly or slowly during the same cycle. This would produce positive correlation among their reaction times. Negative correlation is also possible: if one driver hesitates for a long time, a following driver may have more time to notice movement farther up the queue and prepare to move.

Since $S_n$ is a sum, the effect of this dependence appears directly in its variance:

\begin{equation}
\operatorname{Var}(S_n)
=
\sum_{k=1}^{n}\operatorname{Var}(R_k)
+
2\sum_{1\leq j<k\leq n}\operatorname{Cov}(R_j,R_k).
\end{equation}

Positive correlation makes the accumulated delay $S_n$ more variable, increasing the likelihood of cycles in which many drivers are collectively fast or collectively slow. Negative correlation has a stabilizing effect. The distribution of $N(T)$ could therefore reveal the variability of traffic throughput (variance, quantiles, skewness, tail probabilities, etc.) and show how statistical dependence among drivers' reaction times changes the probability of unusually high- or low-throughput cycles. In this setting, tail risk refers particularly to the lower-tail probability

\begin{equation}
P\left(N(T)\leq n_0\right),
\end{equation}

the probability that unusually few cars clear the light during a cycle. A rare sequence of long reaction times could produce precisely such an outcome.
