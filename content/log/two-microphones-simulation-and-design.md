---
title: "Two microphones and a delay: the whole chain, simulated, and a design panel (part 5)"
slug: two-microphones-simulation-and-design
summary: The four pieces of parts 1 to 4 put together and run on a simulated sound. Why the test signal is white Gaussian noise, why each microphone adds its own noise, what the height of the correlation peak says about whether the right delay wins, and an interactive panel for designing a two-microphone delay estimator.
type: post
project: acoustic-localization
series: learning-in-the-open
series_order: 5
tags: [statistical-signal-processing]
links: []
published: true
published_at: 2026-11-28T00:00:00.000Z
media: []
---

Parts 1 to 4 built a direction finder for two microphones one piece at a time. This part puts
the pieces together, runs them on a simulated sound whose delay is known, and turns the result
into a panel for designing such an estimator.

## The chain, put together

| Step | What it does | Part |
|---|---|---|
| delay | a delay of $k$ samples is a shift of the recording by $k$ | [1](/log/two-microphones-what-i-got-wrong-1/) |
| correlate | multiply the two channels at every shift and sum; one value per lag | [2](/log/two-microphones-what-i-got-wrong-2/) |
| find the peak | search only the lags a real delay can reach, $\pm d/c$ | [3](/log/two-microphones-what-i-got-wrong-3/) |
| lag to bearing | $c\,\tau = d \sin\theta$, solved for $\theta$ | [4](/log/two-microphones-what-i-got-wrong-4/) |

To test the chain, the input is simulated, so the true answer is known. Four lines make it:

```python
x = rng.normal(0, 1, n)
n1 = rng.normal(0, 0.1, n)
n0 = rng.normal(0, 0.1, n)
ch1 = x + n1
ch0 = delay(x, 3) + n0
```

One sound `x`, heard by both microphones. Microphone 0 hears it 3 samples later, and each
microphone adds its own noise. With a 20 ms burst at 48 kHz, $n = 960$ samples, and a spacing
$d = 3.34$ cm, one run of the whole chain gives:

| Quantity | Value |
|---|---|
| delay window | ±5 samples |
| lag found | 3 samples (the true delay) |
| delay | 62.50 µs |
| bearing | 39.96° |
| peak height | 968.1 |
| next-largest value in the window | −0.7 |

The chain recovers the delay exactly. Three choices in the simulation need a reason: a random
source, $\sigma = 1$ for it, and Gaussian noise with $\sigma = 0.1$ at each microphone. The
last two rows need one too: what the peak height means, and why the gap to the next value is
what matters.

## 1. Why the sound is random noise

A clap, a drone's hiss or a door slam is *broadband*: its energy is spread over many frequencies,
with no pattern that repeats. Samples drawn independently at random are the plainest signal with
that property. They are called *white noise*, because the power is flat across frequency, as
white light holds every colour.

What matters for a delay estimator is that the sound **never looks like a shifted copy of
itself**. Then its correlation with itself is large at one lag only, and the peak is unambiguous.

A pure tone fails this test. It repeats every period, so it matches itself again one period
later. A 10 kHz tone at 48 kHz repeats every 4.8 samples. For a laptop-sized pair of microphones
the delay can only fall within ±5 samples, and a second peak at lag −2, about 97% as tall as the
true one at lag 3, falls inside that window:

$$
\cos\!\left(2\pi \cdot \tfrac{5}{4.8}\right) \approx 0.97
$$

A little noise is then enough to make the wrong peak win. A 1 kHz tone repeats every 48 samples,
outside the window, so it is safe here; the same tone would trouble a wider spacing.

**Why Gaussian.** The pressure at a microphone is the sum of many small, independent pushes, and
the central limit theorem makes such a sum Gaussian. For the correlation peak the exact
distribution matters little. What matters is that the samples are independent (white) and how
much power they carry.

**Why σ = 1.** It is a choice of units. The standard deviation σ is the RMS size of a sample, so
$\sigma^2 = 1$ is the power. Only the ratio of sound power to noise power changes the answer, and
with the sound at 1 the noise σ reads directly as "noise relative to the sound".

The same ideas appear in radio. Sync and pilot sequences (a CDMA spreading code, the LTE primary
sync signal) are chosen so that their autocorrelation is a single sharp spike, for the same
reason.
And a bit-error-rate simulation normalises the symbol energy to 1 and sets the noise from
$E_s/N_0$, for the same reason as σ = 1 here.

## 2. Why each microphone adds Gaussian noise with σ = 0.1

**Where it comes from.** Each microphone has its own self-noise: the capsule, the preamplifier,
the converter, air molecules striking the membrane. Each is again the sum of many small
independent effects, so it is Gaussian and white over the band.

**Why it is independent between the two.** Two capsules and two preamplifiers share no
electronics, so their noises are unrelated. This is the assumption that matters most. A sound that
*both* microphones hear, such as a fan in the room, is not noise in this model. It is a second
source, with its own delay and its own correlation peak. An echo is the same thing: a delayed copy
of the wanted sound.

**Why 0.1.** The signal-to-noise ratio (SNR) is a power ratio:

$$
\text{SNR} = \frac{1^2}{0.1^2} = 100 \;\;(20\text{ dB})
$$

That is a clean, nearby sound. The value is chosen so the estimator can be checked; the SNR of a
real room comes from recordings.

In radio terms this is the AWGN channel (additive white Gaussian noise), with independent noise on
each receive branch, the property that diversity combining relies on.

## 3. The peak height

The correlation at lag $k$ multiplies the two channels sample by sample, one of them shifted by
$k$, and sums the $N$ products.

- **At the true lag** the sound lines up with itself, so each product is $x^2$: always positive,
  $\sigma_s^2 = 1$ on average. Positive terms add up, and the sum grows like $N$.
- **At any other lag** the products pair unrelated samples, positive and negative equally often.
  The signs partly cancel and the sum only wanders, by about $\sqrt{N}$, as a random walk of $N$
  steps ends about $\sqrt{N}$ steps from where it started.

With $\sigma_s$ the sound's σ and $\sigma_n$ the noise's:

$$
\text{peak} \approx (N - 3)\,\sigma_s^2
$$

$$
\text{spread} \approx \sqrt{N}\,(\sigma_s^2 + \sigma_n^2)
$$

The $N - 3$ is the overlap: a 3-sample shift leaves 957 of the 960 samples paired. One run of the
simulation gives a peak of 968.1, against the sound's energy $\sum x^2 = 979.9$. The peak is the
sound's energy, as both microphones saw it.

**The height alone means little.** Scale both channels by 10 and the peak grows a hundredfold, but
so does the spread. What decides whether the right lag wins is the ratio:

$$
\frac{\text{peak}}{\text{spread}} \approx \sqrt{N}\cdot\frac{\text{SNR}}{1 + \text{SNR}}
$$

Measured over 2000 simulated bursts per row, window ±5 lags:

| N | noise σ | SNR | ratio | wrong lag |
|---:|---:|---:|---:|---:|
| 960 | 0.1 | 20 dB | 30.4 | 0.0% |
| 960 | 1 | 0 dB | 15.5 | 0.0% |
| 960 | 3 | −9.5 dB | 3.1 | 7.7% |
| 960 | 10 | −20 dB | 0.31 | 85.9% |
| 96 | 3 | −9.5 dB | 0.95 | 69.6% |
| 9600 | 10 | −20 dB | 0.98 | 67.6% |

96, 960 and 9600 samples are 2, 20 and 200 ms at 48 kHz. The formula predicts the measured
peaks and spreads to within about 1%. With 11 lags in the window, a blind guess is wrong 10 times
in 11, or 91%.

Two things to read from the table:

1. **Below about 0 dB the ratio falls fast**, because the noise now enters both factors of every
   product. Once the ratio drops to a few units, a noise lag starts to win, and the error jumps
   from zero to anywhere in the window.
2. **Ten times more samples buys $\sqrt{10} = 3.16$ times the ratio.** Summing $N$ samples gives a
   gain of $10\log_{10}N$: 29.8 dB for 960 samples. That gain is why a delay can be found in noise
   louder than the sound itself.

Both have names in radio. The correlation is a matched filter, and the gain is the processing gain
of despreading: a spreading factor of $N$ gives $10\log_{10}N$ dB. The collapse below a few units
of ratio is the *threshold effect* of a maximum-likelihood estimator: above threshold the error is
small and follows the Cramér-Rao bound; below it, a noise peak wins.

## A design panel

The panel below runs the same simulation with the parameters a designer actually sets. Array and
sampling: sample rate, microphone spacing $d$ and the source bearing. Source and noise: noise of
bandwidth $B$ or a tone, the SNR per microphone, and the integration time $T$. It reports the
design numbers: the delay window $\pm d/c$, the bearing step one sample is worth, the gain
$10\log_{10}(2BT)$, and, over many simulated bursts, the outlier rate and the RMS bearing error.
For a white source, $2BT$ with $B = f_s/2$ is just $N$.

Four experiments worth running:

1. **Time against SNR.** At −10 dB and 20 ms, about one burst in eight picks a wrong lag. At
   200 ms none do: ten times the time, $\sqrt{10}$ times the ratio.
2. **Spacing and sample rate set the resolution.** At 3.34 cm and 48 kHz one sample is worth
   12.36° near broadside. Widen the spacing or raise the sample rate and the step shrinks; switch
   on the sub-sample refinement and the error drops below a sample.
3. **Bandwidth sets the gain and the sharpness.** Narrow $B$ and the time-bandwidth product
   $2BT$ falls, and the peak widens to several lags, so it is located less precisely.
4. **A tone is the worst source.** At 0 dB a 10 kHz tone picks lag −2 in about a quarter of the
   runs, where noise of the same power never misses.

<iframe src="/noisefloor-site/media/widgets/delay-estimator-designer.html" title="Interactive design panel for a two-microphone delay estimator: sample rate, spacing, bearing, source bandwidth or tone, SNR and integration time, with the correlation plot and the outlier rate" loading="lazy" style="width:100%;height:1240px;border:0;"></iframe>

## Where the peak matters next

- **Detection.** Comparing the peak with the spread against a threshold answers "is there a sound
  at all?", with a false-alarm rate, as in radar.
- **Coverage.** The SNR falls with distance, so the ratio falls with distance. The distance where
  it crosses the threshold is the edge of a sensor's coverage, and that sets how many sensors a
  site needs. The level side of that chain is in
  [how far a microphone can hear a drone](/log/how-far-can-a-microphone-hear-a-drone/).
- **Echoes.** A reflection is a delayed copy of the sound: a second real peak, smaller than the
  direct one, which can win when the direct path is blocked.
- **Whitening.** GCC-PHAT whitens the sound before correlating, so even a tonal sound gives one
  sharp peak. The cost is that weak, noisy frequencies get as much weight as strong ones.
- **Real sources.** A drone's sound is mostly harmonics, closer to the tone than to white noise,
  so repeated peaks are to be expected unless the processing handles them.
