# Higgs Boson Reconstruction — Week 2
## Photon Selection and Cut-Flow Analysis

**Project:** Perihelion Winter Projects Initiative  
**Analysis channel:** Higgs boson to two photons (H → γγ)  
**Week:** 2 — Photon Selection and Cut-Flow Analysis  
**Tools used:** Python, Pandas, NumPy and Matplotlib

---

## 1. What I am trying to do this week

In Week 1, I looked at the Higgs-to-two-photon process and explored the ATLAS dataset. This week, I am moving on to selecting photon candidates that are suitable for the analysis.

Not every photon candidate recorded by the detector will be useful. Some candidates may have poor identification quality, low transverse momentum, or too much activity around them. I will apply a set of selection requirements (usually called *cuts*) and check how many events remain after each one.

The main things I want to complete in Week 2 are:

- Load the converted CSV data and check its columns and units.
- Apply photon trigger, identification, transverse-momentum, pseudorapidity and isolation requirements.
- Make a cut-flow table showing how many events remain after each cut.
- Compare the photon distributions before and after selection.
- Change a few cut values and check how much the selected event count changes.
- Make a first, rough diphoton invariant-mass plot. The detailed mass-spectrum and background study will be done in Week 3.

I will not choose cuts just because they make a bump near 125 GeV look larger. The cuts should have a detector or physics reason.

## 2. Dataset and CSV format

The project uses the ATLAS 13 TeV Gamma-Gamma educational dataset. I converted the ROOT data into CSV and am using Pandas to work with it.

The example input filename used in the notebook is:

```text
data_A_GamGam.csv
```

Change the filename if your CSV has a different name.

### How the CSV is expected to be organised

The code in this project assumes that:

- Each row represents one collision event.
- The two leading photon candidates are stored in separate columns, with suffixes `_0` and `_1`.
- Photon energy and momentum are in MeV.
- The angle variables are in radians.
- Trigger and photon-identification columns contain Boolean-like values (for example, `True`/`False` or `1`/`0`).

The notebook uses the following example column names:

| Notebook variable | Example CSV column | Meaning |
|---|---|---|
| Trigger | `trigP` | Whether the event passed the photon trigger |
| Photon 0 and 1 pT | `photon_pt_0`, `photon_pt_1` | Transverse momentum of the two photons |
| Photon 0 and 1 eta | `photon_eta_0`, `photon_eta_1` | Pseudorapidity of the two photons |
| Photon 0 and 1 phi | `photon_phi_0`, `photon_phi_1` | Azimuthal angle of the two photons |
| Photon 0 and 1 energy | `photon_E_0`, `photon_E_1` | Energy of the two photons |
| Tight ID flags | `photon_isTightID_0`, `photon_isTightID_1` | Whether each photon passes tight identification |
| Track isolation | `photon_ptcone30_0`, `photon_ptcone30_1` | Track activity around each photon |
| Calorimeter isolation | `photon_etcone20_0`, `photon_etcone20_1` | Calorimeter activity around each photon |

**Please check the actual CSV before running the full notebook.** These are the column names assumed by the code; a ROOT-to-CSV conversion can give different names. I use `df.columns.tolist()` to inspect the columns and update the `COL` dictionary if needed. I should not guess a column name if it is missing.

The Week 2 resource pack says that its starter extract stores the two leading photons in each event, along with `photon_n`. If my CSV has the same structure, this analysis uses those two stored candidates. It does not check every photon in events that contain more than two photons. I will mention this limitation in my progress report. The original ROOT files can be used with Uproot and Awkward Array if I need the full photon collection.

## 3. Software needed

I am using Python 3. The main libraries are:

- **Pandas:** to read the CSV, select rows and make the cut-flow table.
- **NumPy:** for calculations and Boolean masks.
- **Matplotlib:** to make histograms and comparison plots.
- **SciPy:** may be useful for curve fitting later, but it is not needed for the basic Week 2 cut-flow.

Install the libraries with:

```bash
pip install pandas numpy matplotlib scipy
```

The notebook can be run in Google Colab or Jupyter Notebook, as long as the CSV file is available in the working directory.

## 4. How to run the notebook

1. Put the CSV file in the notebook's working directory, or update the file path.
2. Open `Week2_Photon_Selection.ipynb`.
3. Import the libraries and load the CSV.
4. Check the shape, first few rows, column names, data types, missing values and duplicate rows.
5. Update the `COL` dictionary to match the actual column names.
6. Check the units before applying any momentum or energy cuts. The reference pT threshold below is `25000` only if the values are in MeV.
7. Run the photon-selection cells and make the cut-flow table.
8. Make the before-and-after plots and do the sensitivity checks.
9. Make the rough diphoton mass plot.
10. Restart the kernel and run all cells from the beginning. This checks that the notebook works without relying on old variables or manual fixes.

If a required column is missing, or if I am not sure about the units, I should stop and check the conversion or dataset documentation before continuing.

## 5. Photon selection cuts

The cuts below are reference working points to study. They are based on the ATLAS Higgs-to-two-photon tutorial and should be checked against the documentation for the sample I am using. They are not automatically the best cuts for every analysis.

| Requirement | Reference condition | Why it is used |
|---|---|---|
| Trigger | `trigP == True` | Keeps events that passed the photon trigger. |
| Photon identification | Both stored photons pass tight ID | Keeps photon candidates that satisfy the tight identification criteria. |
| Transverse momentum | Both photons have \(p_T > 25\,\mathrm{GeV}\) | Removes candidates with lower transverse momentum. If the CSV is in MeV, the condition is `pT > 25000`. |
| Pseudorapidity | Both photons have \(|\eta| < 2.37\) | Restricts photons to the chosen detector acceptance. |
| Transition region | Reject \(1.37 < |\eta| < 1.52\) | Avoids the barrel/end-cap transition region in this reference selection. |
| Track isolation | Both have \(p_{T,\mathrm{cone30}}/p_T < 0.065\) | Selects photons with less nearby track activity. |
| Calorimeter isolation | Both have \(E_{T,\mathrm{cone20}}/p_T < 0.065\) | Selects photons with less nearby calorimeter activity. |

In the Pandas notebook, each condition creates a Boolean mask. A mask contains `True` for rows that pass the condition and `False` for rows that fail it. The masks are combined to keep only the events that pass all the required cuts.

The current code assumes that both stored leading photons must pass each photon-level requirement. It does **not** mean that the event contains exactly two photons in total. For example, if the event has a third photon that is not stored in the CSV columns being used, this code does not check that third photon.

### Isolation variables

The isolation values are divided by the photon transverse momentum:

\[
I_{\mathrm{track}} = \frac{p_{T,\mathrm{cone30}}}{p_{T,\gamma}},
\qquad
I_{\mathrm{calo}} = \frac{E_{T,\mathrm{cone20}}}{p_{T,\gamma}}.
\]

The numerator and denominator must use compatible units. A zero or invalid photon pT cannot give a valid isolation ratio, so that photon should fail the isolation requirement. I also need to check how missing values are handled instead of silently treating them as good candidates.

## 6. Cut-flow table

A cut-flow table shows how the number of events changes as I apply the cuts one after another. It helps me see which requirements remove the most events.

The selection is cumulative. If an event fails one cut, it is not brought back by a later cut.

For cut \(k\), the number of events remaining is:

\[
N_k = \sum_i M_i^{(k)},
\]

where \(M_i^{(k)}=1\) if event \(i\) has passed all cuts up to step \(k\), and is 0 otherwise.

The step efficiency is:

\[
\epsilon_{\mathrm{step},k} = \frac{N_k}{N_{k-1}},
\]

and the cumulative efficiency is:

\[
\epsilon_{\mathrm{cumulative},k} = \frac{N_k}{N_0}.
\]

For real collision data, each event is counted once, so its weight is 1. For simulated samples, I should report the raw number of events and the sum of the event weights:

\[
W_k = \sum_i w_i M_i^{(k)}.
\]

The exact Monte Carlo weight formula and sample normalisation should come from the README supplied with the sample I am using. I should not assume that a weight formula from a different sample or tutorial applies automatically. Simulation weights may be negative, and the final expected yield can also need cross-section, integrated-luminosity and generated-weight normalisation. I do not apply Monte Carlo weights to real collision data.

Because the cuts are cumulative, the raw event count should stay the same or decrease after each cut. If it increases, I need to check the masks and make sure the Pandas indices match.

## 7. Plots and files produced

The notebook is intended to make the following outputs. The exact filenames can be changed in the code.

| Output file | What it contains |
|---|---|
| `Week2_Final_Cutflow.csv` | Event counts, weighted yields and efficiencies at each step |
| `Week2_Selected_Events.csv` | Events that pass the final selection |
| `Week2_Sensitivity.csv` | Selected yields for different cut values |
| `Week2_Selected_Events_With_Mass.csv` | Selected events with a preliminary diphoton mass, if that cell is run |
| `photon_pt.png` | pT comparison before and after selection |
| `photon_eta.png` | Eta comparison before and after selection |
| `track_isolation.png` | Track-isolation comparison |
| `calo_isolation.png` | Calorimeter-isolation comparison |
| `cutflow.png` | Number of events remaining after each cut |
| `diphoton_mass.png` | Preliminary diphoton invariant-mass distribution |

The plots should have clear axis labels, units, titles and legends. Before-and-after histograms should use the same binning and range so that the comparison is fair. If I use normalised histograms, they show the shapes of the distributions, not the total number of events. The event counts are recorded separately in the cut-flow table.

## 8. Preliminary diphoton invariant mass

For two photons, the invariant mass can be calculated from their transverse momenta, pseudorapidities and azimuthal angles:

\[
m_{\gamma\gamma}^2 = 2p_{T,1}p_{T,2}
\left[\cosh(\eta_1-\eta_2)-\cos(\phi_1-\phi_2)\right].
\]

I convert pT to GeV before using this equation, so the reconstructed mass is in GeV. The azimuthal-angle difference should be wrapped into the range \([-\pi,\pi]\).

The Week 2 mass plot is only a first check that the selection and mass calculation are working. I should not claim that it shows a Higgs signal. The more careful mass-spectrum, background-model and signal analysis is part of Week 3. I should also avoid changing the cuts just to make the region near 125 GeV look better.

## 9. Sensitivity check

I will change one or two cut values and check how the number of selected events changes. For example, I can compare a few pT thresholds or isolation thresholds and make a small table of the resulting yields.

This helps me understand whether the result depends strongly on the chosen cut values. In the progress report, I should write which values I tested and what happened to the event yield. The cuts should be chosen using physics reasoning, detector information, simulation or suitable sidebands—not by looking for the biggest bump in real data near 125 GeV.

## 10. Checks before I trust the results

Before using the cut-flow and plots in my report, I should check:

- [ ] The CSV has one row per event, as assumed by the notebook.
- [ ] The `_0` and `_1` columns really refer to the two leading photon candidates.
- [ ] All columns in the `COL` dictionary exist in the CSV.
- [ ] The photon momentum and energy units are confirmed. The reference pT threshold assumes MeV.
- [ ] The angular variables are in radians.
- [ ] Trigger and identification columns have been read as True/False correctly.
- [ ] Missing, infinite and non-numeric values have been counted and handled.
- [ ] Isolation sums and photon pT use compatible units.
- [ ] The same selection conditions are applied to real data and simulation.
- [ ] Monte Carlo weights are used only for simulation and follow the sample README.
- [ ] Raw event counts do not increase as more cuts are applied.
- [ ] Before-and-after plots use the same binning and range.
- [ ] The invariant-mass calculation uses GeV consistently and wraps the phi difference correctly.
- [ ] The notebook runs from a fresh kernel without manual changes between cells.
- [ ] I have not tuned the selection to make a bump near 125 GeV look larger.

## 11. Week 2 submission

For the Week 2 checkpoint, the project instructions ask for a notebook or code that runs from a fresh start and a short progress note of about 1–2 pages. My note should explain what I implemented, show the cut-flow table and at least three plots, mention any changes from my Week 1 plan, and describe what I am still unsure about.

I should also state where I used AI assistance and make sure I can explain the code and selection choices myself.

A possible folder structure is:

```text
Week2_Submission/
├── README_Week2.md
├── Week2_Photon_Selection.ipynb
├── data/                       # input CSV, if sharing it is allowed
├── outputs/
│   ├── Week2_Final_Cutflow.csv
│   ├── Week2_Selected_Events.csv
│   ├── Week2_Sensitivity.csv
│   └── plots/
└── Week2_Progress_Report.pdf
```

## 12. References

1. Perihelion Winter Projects Initiative, **Week 2 Resource Pack: Photon Selection and Cut-Flow Analysis** (project-provided module).
2. ATLAS Open Data, H → γγ documentation: http://opendata.atlas.cern/release/2020/documentation/physics/YY.html
3. ROOT tutorial, Higgs to two photons (`df104`): https://root.cern.ch/doc/master/df104__HiggsToTwoPhotons_8py.html
4. ATLAS Open Data video tutorials: https://opendata.atlas.cern/docs/videotutorials/overview
5. CERN video, “How to rediscover the Higgs boson”: https://videos.cern.ch/record/2745513
6. ATLAS HyyAnalysis notebook (Uproot example): https://colab.research.google.com/github/atlas-outreach-data-tools/notebooks-collection-opendata/blob/master/13-TeV-examples/uproot_python/HyyAnalysis.ipynb

I will cite the dataset version, sample, software, tutorials, papers and any code I use in the final report. This is an educational reconstruction exercise, so I will not describe the result as a new Higgs discovery or a new precision measurement.

---

**Note:** This README describes the planned Week 2 workflow and the assumptions used in the notebook. Before calling the analysis complete, I still need to check the actual CSV column names, units, sample type and Monte Carlo weight instructions against the files I received.

