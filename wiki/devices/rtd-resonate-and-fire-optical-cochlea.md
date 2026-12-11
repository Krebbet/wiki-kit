# RTD Resonate-and-Fire Optical Cochlea

A light-sensitive resonant tunnelling diode (RTD) was shown on a bench to act as a resonate-and-fire spiking neuron with a circuit-tunable resonant frequency of 5-20 MHz. The same paper proposes, in simulation only, a 25-channel 1-25 GHz RTD "cochlea" that scores 80% on a Heidelberg spoken-digit decode. No array has been built; the GHz and ~1 pJ figures are simulation parameter choices, not measurements.

## Device primer

- **RTD:** a semiconductor double-barrier quantum well (barrier/well width on the order of 10 nm). Its I-V curve is N-shaped, with a negative-differential-resistance (NDR) region where current falls as voltage rises. Material system, node, foundry and CMOS/BEOL path are not stated in the source.
- **Resonate-and-fire (RaF) neuron:** a neuron with damped-oscillator sub-threshold dynamics (Izhikevich 2001). It fires preferentially for input near its resonant frequency, so each unit acts as a nonlinear band-pass filter that emits spikes.
- **Here:** the RTD is biased in the I-V valley near the NDR edge, so the surrounding circuit behaves as a damped harmonic oscillator. The resonant frequency is set by circuit L and C (omega = 1/sqrt(LC)). Input is a 1550 nm optical pulse through an integrated photodetecting window.

## Evidenced (bench, one RTD chip, GSG-probed, off-chip laser, Mach-Zehnder modulator, AWG, oscilloscope)

- **Tuning by parasitic reactance:** adding 1-4 lengths of 1 m SMA cable between bias-tee and probe gives impulse-response resonances of approx. 20, 10, 6.7 and 5 MHz (100 ps, 500 uW average-power 1550 nm pulse). The progression is inverse-proportional. The same device is rewired in every configuration.
- **Spike duration:** ~200 ns in the bench setup.
- **Optical drive:** 500 uW average power at the RTD, 3 dB estimated coupling loss. Photocurrent rises ~1 mA at 0.75 V bias.
- **Bias sensitivity:** the NDR upper edge spans ~30 mV (0.68-0.71 V). The operating bias moves from 0.696 V (1 cable) to 0.718 V (4 cables). Fig. 5 lists biases of 0.701-0.730 V. The device must sit within millivolts of an unstable edge.
- **Chirp test:** a 3.5 to 33.5 MHz chirp over 10 us (3 MHz/us). Each device spikes near its resonance. Impulse-derived resonance marks fall slightly ahead of the burst centres, which the source attributes to nonlinearity.
- **Frequency selectivity:** 2 us sinusoidal bursts at 5, 6.7, 10 and 20 MHz. Each configuration spikes only for its target frequency, including in dual-frequency bursts. This is qualitative: no Q-factor or rejection figure is given.
- **Not reported:** endurance, retention, device-to-device or cycle-to-cycle variability.

## Simulated only (not evidence of hardware performance)

- **Single-pulse model:** a Schulman-style RTD conductance model (R 10 ohm, L 126 nH, C 0.002 pF, kappa 0.1 A/W; Table 1). A 25 ps, 500 uW optical pulse at 0.75 V bias gives a <300 ps voltage spike. The text says the parameters were "purposely chosen to highlight" high-speed operation.
- **25-channel cochlea:** resonances of 1-25 GHz in 1 GHz steps, with L/C ratio held constant. Input is resampled at 1 ps per sample, with dominant content at 5-20 GHz. Spikes are detected by thresholding V > 1 V, giving a 25 x 43000 binary array.
- **Task and decoder:** Heidelberg spoken digits, time-compressed to GHz rates. Class "keys" are the mean of 10 spike arrays per digit, inspired by hyperdimensional computing. Classification is by cosine similarity on flattened arrays, off-chip, with no training.
- **Result:** 80% correct (Fig. 9e). The set is 200 samples in total (20 per digit): 10 per digit for keys and 10 per digit for test. There is no confidence interval and no repeated splits. The source says the result "exceeds" a feedforward SNN, is "on par with" recurrent SNNs and is "less than" more complex SNNs. It gives no baseline numbers.
- **Energy:** "~1 pJ" per operation and "sub-pJ/spike" are targets of the parameter choice, citing the group's earlier work. They are not measured, no derivation is shown, and the boundary (device, array or system; laser, modulator and readout included or not) is unstated.

## Claimed

- GHz operation on hardware "may be possible" with reduced reactance. The bench is limited by cable parasitics.
- Compatibility with 1.3 um and 1.55 um telecom wavelengths. Only 1550 nm is demonstrated.
- Linear channel spacing is flagged as sub-optimal against logarithmic spacing.

## Honesty problems in the source

- **MHz vs GHz:** the bench device runs 5-20 MHz with ~200 ns spikes, roughly three orders of magnitude below the simulated GHz target. The Conclusion says tuning was "between 5-20 GHz in our experiments", which contradicts Sections 2 and 3.1 (5-20 MHz). Treat it as a typo or overclaim.
- **Tuning range:** "over an order of magnitude" is a factor of 4 (5 to 20 MHz) across four discrete cable configurations.
- **No array exists:** 25 devices have never been built or measured together. The bench result is one RTD rewired four times.
- **Time compression:** resampling audio to 1 ps per sample is a data transformation. It does not show that real speech can be handled at GHz.
- **Missing costs:** no ADC, DAC, laser, modulator or readout power is counted. There is no energy or latency comparison against an FFT or analog filter bank, although the Introduction frames the work against STFT and ADC.

## Maturity and novelty

- **Maturity:** a single bench device plus a numerical model. No fabricated array, integrated chip, foundry or node. No commercial signal: academic funding only (UKRI982, EU Pathfinder SpikePro 101129904, FCT, Fraunhofer Centre for Applied Photonics), with no companies, customers or dates.
- **Novelty:** an extension of the same group's RTD resonate-and-fire neuron (Adair et al., Commun. Physics 2026). New are resonance tuning via circuit reactance, a multi-tone filtering demo and the simulated array. The filter-bank concept descends from the Lyon and Mead analog cochlea (1988). What changed is optical input and the GHz target.
- **Reproducibility:** data are deposited in the Strathclyde Pure repository (DOI 10.15129/6c137809-fbee-41ef-ba07-25bd1bcc7100) and Table 1 gives the model parameters. No code release is mentioned. No independent reproduction exists.

## (synthesis)

- This is the first resonant-tunnelling entry in the wiki. It is a device-physics demonstration, not a viability signal. The only measured result is one RTD tuned over a factor of 4 in the MHz range.
- The sub-pJ/spike figure is a parameter-choice target, so it is non-evidence on either side of [[conflicts/snn-energy-payoff]]. It does not meet the system-boundary standard of [[benchmarks/neurobench]].
- Open blockers: peripheral optical cost, array-scale parameter matching across 25 channels, yield, and bias margins of millivolts against an unstable NDR edge. No source addresses any of them.

## Source

- raw/research/weekly-2026-12-10/05-rtd-optical-cochlea.md (summary: raw/research/weekly-2026-12-10/.ingest/05-rtd-optical-cochlea.summary.md)
- "Neuromorphic Optical Cochlea with Photonic-Electronic Spiking Neurons for High-Speed Signal Frequency Analysis", Strathclyde/Lisbon/Glasgow/INL, arXiv 2612.15185 (https://arxiv.org/abs/2612.15185)

## Related

- [[optoelectronic-rram-photonic-programming]] — another light-coupled neuromorphic device, academic-only, no endurance or retention data.
- [[optoelectronic-reservoir-computing-si3n4-ttd]] — photonic bench system, single device, not integrated. The mechanism differs (reservoir vs spiking RaF).
- [[../conflicts/snn-energy-payoff]] — the unmeasured sub-pJ/spike claim here is not evidence either way.
- [[../chips/hyvox-xylo-speaker-id]] — contrast: measured audio SNN on real silicon vs simulated GHz-compressed audio here.
- [[../snn/spike-encoding-iot-sensing]] — frequency-selective spike encoding of sensor signals.
- [[../benchmarks/neurobench]] — the measurement-boundary standard this source does not meet.
- [[../weekly-briefs/2026-12-10]] — brought in by the 2026-12-10 weekly sweep
