Dielectron Invariant Mass Spectrum

Exploratory data analysis on 100,000 simulated electron-pair collision events from CERN. The idea was simple: take the raw energy and momentum of two electrons per event, reconstruct the invariant mass by hand using the relativistic formula, and see if any known particles showed up in the resulting spectrum.

I'm a Physics student, so instead of treating this as just another Pandas exercise, I wanted to actually use what I know about particle physics to interpret the data and check the results against real, known values.

Dataset

CERN Electron Collision Data from Kaggle (fedesoriano). 100,000 events, 19 columns: energy and momentum (px, py, pz) for two electrons per event, plus pt, eta, phi, charge, and a precomputed mass column.

What I did

Cleaning. One of the column names (px1) had a trailing space, which threw a KeyError the first time I tried to use it. Also found 85 missing values in the original mass column.

Calculating the mass myself. Instead of just using the mass column that came with the dataset, I recalculated it from the four-momenta:

M = √((E₁+E₂)² − (px₁+px₂)² − (py₁+py₂)² − (pz₁+pz₂)²)

This threw a bunch of RuntimeWarning: invalid value encountered in sqrt errors. Turns out that for electron pairs traveling in almost the same direction, the term inside the square root should be a tiny positive number, but floating-point rounding sometimes pushes it just below zero (catastrophic cancellation). Fixed it by clipping those near-zero negative values to zero before taking the square root. After that, my calculated mass matched the original column closely (average difference of about 0.0006 GeV), so I'm fairly confident the reconstruction is correct.

Plotting the spectrum. Histogrammed the mass values, first on a linear scale and then on a log scale, which made the structure much easier to see. Two bumps stood out: one around 3 GeV and a clear peak around 91 GeV. The first matches the J/ψ meson, and the second is the Z boson — both showing up naturally just from the kinematics, without any machine learning involved.



Tools

Python, Pandas, NumPy, Matplotlib, SciPy, Google Colab.

Things I'd like to try next
Zoom in and fit the J/ψ peak separately, with finer binning.
Try a Breit-Wigner fit instead of a Gaussian for the Z peak, since that's the physically correct shape.
Check the electron charge pairs (Q1, Q2) — physically most pairs should have opposite charge, so it'd be a good sanity check on the data.

Luca — Physics student (Licenciatura en Física), Universidad Nacional de Mar del Plata.
