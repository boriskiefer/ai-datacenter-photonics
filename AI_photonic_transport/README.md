# Electronic–Photonic Transmission Crossover V1.2

**Release status:** frozen transport reference • 15 December 2026

This small, independent Python/Jupyter simulator compares qualified electrical and optical direct-link candidates at the same aggregate service rate. It establishes the transport premise for studying computation within existing optical paths; it does not simulate a whole datacenter, optical computing, or measured end-to-end system energy.

## Quick start

Use Python 3 (3.10 or later recommended):

    python -m pip install -r requirements.txt
    jupyter lab

Open transmission_crossover_v1_2.ipynb. Edit **Cell 1 only**, restart the kernel, and run all five cells in order. Each cell has local unit tests. No later cell changes the configuration or catalog inputs. The notebook runs offline. Figure saving is configurable in Cell 1.

## Files

- transmission_crossover_v1_2.ipynb: self-contained simulator, executed default outputs and embedded figure.
- transmission_crossover_v1_2.png: extended scenario figure.
- transmission_crossover_v1_2_matched.png: original matched scenario figure.
- requirements.txt: runtime dependencies.
- README.md: this guide, release notes and interpretation.

## Scenarios

In Cell 1, choose:

- scenario="extended" (default): DAC, linear ACC, DSP AEC, conventional 100 m / 500 m / 2 km optics, and LPO.
- scenario="matched": original three-product same-vendor reference.

Both compare nominal 800 Gb/s per direction. Duplex is the default, and both duplex and one-direction energy conventions are printed. To retain both figures on rerunning, edit the output filename. Module power, reach, rate, utilization, payload fraction, counted directions, host-pair power, and optional affine distance-power coefficients are all adjustable in Cell 1. Changing load does not automatically change physical lane rate or catalog reach.

## Core results

| Scenario | Electronic–photonic transition | Classification |
|---|---|---|
| Matched | Immediately beyond 5 m | Reach-limited |
| Extended (catalog ceiling scenario) | Immediately beyond 5 m | Energy-driven catalog step |
| Extended, LPO +7 W host-pair | 5–7 m tie | No unique crossover within tie |
| Extended, LPO +8 W host-pair | Immediately beyond 7 m | Reach-limited |
| Extended, LPO disabled | Immediately beyond 7 m | Reach-limited |
| Extended, LPO disabled, conventional 16 W typical | Immediately beyond 7 m | Reach-limited |

The 5–7 m band describes the tested feasible scenarios at this rate and candidate set. It is not a universal crossover, and arbitrary input changes can move it. “Unavailable” means none of the modeled direct-link candidates is feasible, not that no real product exists.

At full 800 Gb/s per direction and full duplex, modeled module/cable energies are DAC 0.125, ACC 1.875, AEC ceiling 15, LPO maximum 10.625, conventional optics maximum 21.25 pJ per counted bit. The transition at 5 m in the extended scenario is a discrete change of the preferred medium, not a continuous energy-equality root.

## Scientific limitations

Catalog values (listed, maximum and strict upper-bound values) are not measured typical consumption. The AEC rating of less than 12 W/end is modeled conservatively at its 12 W ceiling; the LPO optic is modeled at its 8.5 W maximum. The difference in their ceilings cannot prove actual energy ordering. The modeled margin is 7 W per endpoint pair; unequal incremental host costs and actual operating powers can reverse the order. Host-SerDes, FEC, cooling and other system power differences are not measured here. Editable host-pair terms default to zero additional entered power. An affine distance-power term is optional and defaults to zero; no physical attenuation law is fitted.

The matched switch-to-switch twin-port 2×400G parts and the extended single-port 800G AEC/LPO are equal-service alternatives, **not** a single interchangeable bill of materials. LPO requires a compatible linear host. The cable slack convention permits an installed cable longer than the required separation; the LPO's qualified 2–500 m installed length is not a minimum endpoint separation. The right panel compares listed cable lengths and optical reach ratings as observations, not fitted continuous loss curves.

## V1.2 release corrections

- Verified conventional 100 m, 500 m and 2 km module ratings are all 17 W maximum, 16 W typical; all now use consistent open maximum markers.
- Independently verified the FS LPO datasheet, p. 2 recommended operating conditions, specifies minimum installed distance 2 m and maximum 500 m.
- Added explicit equal-service / not drop-in-compatible caveat.
- Added transition-band text when a persistent cross-medium tie separates unique preferred media.
- Preserved the V1.1 medium-level classifier, exact event envelope, five cells, and per-cell tests.
- Independently executed default extended, matched, +7 W LPO host (tie), +8 W LPO host, no LPO, no LPO with 16 W conventional optics, one-direction counting, and 900 Gb/s unavailable cases in fresh Python namespaces. Snapshots verified no post-Cell-1 configuration changes. All tests passed. Code executed headlessly, not through a live Jupyter frontend.

## Primary sources

- NVIDIA, *LinkX 400GbE+NDR Combo Main Portfolio (100G-PAM4)*, 7 Oct 2024, switch-to-switch section: https://docs.nvidia.com/linkx-400gbe-ndr-combo-main-portfolio-100g-pam4.pdf#page=37
- NVIDIA 100 m module MMS4X00-NS: https://docs.nvidia.com/networking/display/mms4x00-ns-800gbps-twin-port-osfp-2x400gb-s-single-mode-2xdr4-100m.pdf#page=17
- NVIDIA 500 m module MMS4X00-NM: https://docs.nvidia.com/mms4x00-nm-800gbps-twin-port-osfp-2x400gb-s-single-mode-dr8-500m.pdf#page=11
- NVIDIA 2 km module MMS4X50-NM: https://networking-docs.nvidia.com/mms4x50nm800g2kmpub/specifications
- Broadex 800G AEC: https://en.broadex-tech.com/products/active-products/active-electrical-cables-aec/800g-osfp-800g-osfp-aec
- FS 800G DR8 LPO, p. 2: https://resource.fs.com/mall/resource/osfp-dr8-800g-lpo-data-sheet.pdf#page=2
- Independent datacenter context: Benyahya et al., *MOSAIC*, SIGCOMM 2025, https://doi.org/10.1145/3718958.3750510

No external company ownership, endorsement, sponsorship or collaboration is implied by catalog citations.

## Next research step

Transport already pays the endpoint conversion cost on an independently justified optical link. Subsequent optical computation should be evaluated on its marginal cost, including any changed encoding, control, optical loss, receiver precision and additional conversion. An electronic destination-side calculation must not be charged fictitious O/E/O conversion. V1.2 stops at the transport premise; the independent operations study is the next work.
