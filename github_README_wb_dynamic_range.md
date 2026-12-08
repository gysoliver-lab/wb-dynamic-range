# The Same Membrane Shot Three Times, Three Different Results: The Problem May Be "Dynamic Range"

**TL;DR** — If your quantitative results reproduce poorly, don't start by doubting your pipetting and washing — first confirm whether the three images were acquired under the *same signal conditions*. Every manual adjustment of exposure time shifts the baseline of your quantitative results. The physical reason: both ends of the grayscale-recording curve are non-linear — saturation at the top (information lost, unrecoverable) and threshold at the bottom (drowned in noise). Only the linear interval between them supports quantification, and narrow-dynamic-range devices make it hard for strong and weak bands on the same membrane to both fall inside it. This article gives a gradient-dilution test that diagnoses the problem with no new equipment, five free fixes to try before considering a device change — and the conditions under which the acquisition step has genuinely become your quantification ceiling.

*Intended readers: WB researchers doing quantitative comparisons (treatment vs control, dose response, time course); groups with reproducibility requirements. Keywords: WB quantification, dynamic range, signal saturation, exposure time, reproducibility.*

## 1. A very common scene

Same membrane, same samples, shot three times in a row — the band gray values differ across the three images. So either you re-expose and pick the one that "looks best," or you keep all three and feel uneasy when running statistics.

When this happens, most people suspect technique first: different washing times? Uneven substrate? These are indeed common causes. But there's a more basic, more easily overlooked one: **the three images were probably not acquired under the same conditions.**

## 2. Choosing exposure time is, at bottom, a human intervention

On film and on most lens-based imagers, exposure time is decided by a person — usually by "whether the bands look clear." That's a subjective standard, and it's simultaneously influenced by three things:

- the sample's absolute signal strength (varies by batch, by membrane);
- the operator's personal preference for what counts as "appropriate";
- that day's background noise level (substrate batch, temperature, ambient light leaks).

Stack the three, and the same person running the same samples on different days may pick different exposure times — and different exposure times produce systematic shifts in the gray values of the same membrane. That's before the uglier class of problems.

## 3. Saturation and threshold: the two sources of quantitative error

Converting light to gray values is non-linear at both ends:

**Saturation at the top:** once a pixel fills, the gray value locks at maximum — no matter how strong the true signal, the reading is the same. This is why "saturated images can't be used for quantification": not "doesn't look good," but information lost and unrecoverable.

**Threshold at the bottom:** when signal falls below the detector's resolvable floor, bands either don't appear at all or sit at such low gray values they drown in noise. Gray values in this range likewise cannot represent true protein amount.

The linear interval in between is the only range usable for quantification. A narrow-dynamic-range device makes that linear interval narrow — strong and weak bands on the same membrane struggle to both land inside it.

## 4. Why the "multiple exposures, stitched" path carries higher quantitative risk

When dynamic range falls short, the common workaround is several exposures stitched into a "wide dynamic range" image. It usually looks great — but for quantification, be careful:

- Stitching is by nature a composite of images taken under different exposure conditions — the final image is not one true acquisition;
- Sensor response is not strictly linear across exposure times, especially near saturation;
- The more exposures involved, the more variables participate — the worse the traceability of the result;
- If the image must be submitted for raw-data review, or must satisfy your group's raw-record standards, "how exactly was this image made" becomes a question you *must* answer.

This isn't to say the path is unusable — it's to know its cost, and decide whether it belongs in your quantitative data.

## 5. How to tell whether dynamic range is what's holding you back

No new equipment needed — one gradient-dilution membrane will tell you.

**Method:** run 2× or 3× serial dilutions of the same sample across 5–6 lanes; after normal WB development, shoot a set of fixed exposure times on the same device (e.g., 1 s / 5 s / 30 s).

**How to read it:**

| Observation | Meaning |
|---|---|
| Some exposure tier exists where the highest concentration isn't saturated and the lowest is still visible | Dynamic range is sufficient; your quantification problem is at the operating level — start with a unified exposure rule |
| At every exposure tier, you can only see either the high band or the low band — never both | Dynamic range is insufficient; one image cannot cover your concentration span |
| Gray-value gaps between adjacent dilution lanes deviate clearly from the dilution ratio (e.g., 2× dilution gives a 3×+ or 1.2× gray gap) | At least one end has fallen into a non-linear zone; data in that interval should not be used directly for quantification |
| Three consecutive shots of the same membrane show gray-value fluctuation beyond your expected statistical error | Acquisition conditions aren't fixed — unify the exposure rule before discussing reproducibility |

## 6. Fix the controllable parts first

Before considering a device change, several things cost nothing and often improve reproducibility immediately:

- **Fix the exposure rule:** set exposure by reference to a defined weak signal — not "looks clear" — and write the rule into the experiment record.
- **Keep the original images:** for any image used in quantification, keep the unadjusted raw acquisition data, annotated with exposure time.
- **Keep stitched images out of quantification:** if stitched images are used for display, quantification returns to the single-acquisition originals.
- **Image a batch in one session:** all membranes from one experiment on the same device, same settings — reduces cross-device variation.
- **Include housekeeping controls and normalize:** the old rule, and the only reliable anchor for cross-batch comparison.

If after all this weak signal still won't show and strong/weak still won't share a frame — the limit is the physics of the acquisition step, not your technique. Only then is it time to evaluate devices.

## 7. What conditions mean "time to switch"

Any of the following indicates the acquisition step has become the ceiling of your quantification capability:

- Your samples span a wide concentration range (e.g., housekeeping plus low-abundance phospho-proteins) and the current device cannot cover them in one acquisition;
- You must regularly use near-saturation exposure settings to bring up weak signal;
- Quantification images can only be obtained by stitching multiple exposures;
- Run-to-run consistency on the same membrane is already affecting your statistical conclusions.

Conversely, if your samples span a narrow concentration range, band intensities sit near the middle of the linear interval, and one acquisition always suffices — your quantification problem isn't the device, and standardizing operations buys more.

One verifiable public data point: contact chemiluminescence imaging (e-BLOT Touch Imager, first introduced globally in 2017) has vendor-comparison data showing quantitative range up roughly two orders of magnitude versus cooled CCD, with software supporting simultaneous analysis of 100 images and unified export. As selection reference, this capability matters most for "wide concentration span + batch quantification" scenarios; if your experiments involve neither, it is not a reason to buy.
