# Basque Speaker Diarization Challenge

Basque (Euskara) remains a low-resource language in the field of speaker diarization. Speaker diarization research has historically been dominated by English-centric corpora and evaluation benchmarks, with comparatively limited resources available for low-resource languages such as Basque. Furthermore, many existing benchmarks focus on relatively controlled acoustic conditions, motivating more challenging evaluations under realistic scenarios. This challenge aims to promote robust diarization research for Basque under realistic broadcast conditions, including overlapping speech, noisy environments, changing acoustic scenarios and spontaneous conversations.
This challenge aims to reach the following goals:
- Encourage research on Basque speaker diarization.
- Provide a realistic benchmark for low-resource diarization.
- Promote robust systems capable of handling challenging broadcast environments.

The dataset includes real acoustic variability such as overlapping speech, spontaneous interactions, noise, music and rapidly changing speaker turns.

In this challenge, participants will develop systems capable of performing Basque speaker diarization on complex real-world audio, including TV shows, interviews and spontaneous conversations. Given audio recordings containing multiple speakers, systems must predict time-stamped speaker segments indicating when each speaker is active.

I. Evaluation toolkit for the Basque Speaker Diarization Challenge
==========
Evaluation of participant systems will be performed using this diarization scoring toolkit.
This repository is derived from the original dscore diarization scoring framework:
<https://github.com/nryant/dscore>


The toolkit is intended for evaluating diarization systems under real Basque broadcast conditions, including:
- overlapping speech,
- spontaneous conversations,
- noisy acoustic environments,
- music and background sounds,
- rapidly changing speaker turns.

Both reference and system diarizations must be provided in [Rich Transcription Time Marked (RTTM)](#rttm) format.


II. Dependencies
==========
According to the original framework, the following Python packages are required to run this software:

- Python >= 2.7.1* (https://www.python.org/)
- NumPy >= 1.6.1 (https://github.com/numpy/numpy)
- SciPy >= 0.17.0 (https://github.com/scipy/scipy)
- intervaltree >= 3.0.0 (https://pypi.python.org/pypi/intervaltree)
- tabulate >= 0.5.0 (https://pypi.python.org/pypi/tabulate)

This dependencies are tested with Python 2.7.X, 3.6.X, and 3.7.X. Install them by running:

```
pip install -r requirements.txt
```

Main scripts rely on external tools (e.g., NIST `md-eval.pl`) that are not compatible with native Windows environments. Running it directly on Windows may result in errors. Thus, **it is highly recommended** to use Linux / WSL based environments.


III. Metrics
==========

Diarization Error Rate (DER)
----------------------------

The main evaluation metric used in the challenge is Diarization Error Rate (DER).

DER measures the proportion of speaker time that is incorrectly attributed by the diarization system and is computed as:

$$
DER = \frac{FA + MISS + ERROR}{TOTAL}
$$

where:

- `TOTAL` is the total duration of the reference speech used for evaluation.
- `FA` (False Alarm) refers to non-speech regions incorrectly detected as speech.
- `MISS` (Missed Speech) refers to speech regions present in the reference annotation but not detected by the system.
- `ERROR` (Speaker Confusion) refers to speech correctly detected as speech but assigned to the wrong speaker identity.

A DER of `0%` indicates perfect diarization performance, while higher values correspond to poorer system performance. Depending on the amount of speaker confusion and false alarms, DER may exceed `100%`.

DER is computed using the NIST `md-eval-22.pl` scoring tool.

Configuration:

- collar = ``0.25 s``
- overlapping speech is included in scoring


Jaccard Error Rate (JER)
----------------------------

Submissions are also evaluated using Jaccard Error Rate (JER), a complementary (secondary) metric introduced for DIHARD II and based on the Jaccard index.

JER evaluates speaker assignment quality by comparing the similarity between reference and system speaker segments after computing an optimal mapping between speakers using the Hungarian algorithm.

Speaker-specific JER is computed as:

$$
JER_{ref} = \frac{FA + MISS}{TOTAL}
$$

where:

- `TOTAL` is the duration of the union of reference and system speaker segments.
- `FA` is the total system speaker time not attributed to the reference speaker.
- `MISS` is the total reference speaker time not attributed to the system speaker.

The overall JER corresponds to the average speaker-specific JER across all reference speakers:

$$
JER = \frac{1}{N}\sum_{ref} JER_{ref}
$$

where `N` is the total number of reference speakers.

JER values range from `0%` to `100%`, where lower values indicate better diarization performance.

Compared to DER, JER is generally more sensitive to speaker assignment quality and is often more stable in recordings containing dominant speakers or unbalanced speaker distributions.



IV. Scoring
======
The evaluation will calculate and report the mentioned two metrics, both overall and on a per-file basis:

- ``DER`` -- Diarization Error Rate (in percent)
- ``JER`` -- Jaccard Error Rate (in percent)

DER will serve as the primary evaluation metric and will be used for the official system ranking, while JER will be reported as a secondary metric to provide additional insight into system performance.

For training and validating partitions, participants will be provided with:

- A folder with audio recordings in WAV format
- A folder with reference RTTM files
- An ``all.uem`` file containing the official evaluation regions for the corresponding recordings

For the testing partition, participants will be provided with:

- A folder with audio recordings in WAV format
- An ``all.uem`` file containing the official evaluation regions for the corresponding recordings

The reference and system RTTM files via script files of paths (one per line) can be specified using the ``-R`` and ``-S`` flags. In addition, scoring will be performed using the provided UEM regions:

    python score.py -u all.uem --collar 0.25 -R ref.scp -S sys.scp

DER is computed with a 0.25 s collar and with overlapping speech regions included. This follows the evaluation protocol introduced in the NIST RT evaluations.

The official evaluation setup therefore uses ``--collar 0.25`` and does not use ``--ignore_overlaps``.



The overall and per-file results will be printed to STDOUT as a table; for
instance:

| File              | DER  | JER  |
|-------------------|------|------|
| audio1            | 4.03 | 14.36 |
| audio2            | 1.72 | 2.52 |
| **OVERALL**       | 2.89 | 6.87 |



V. File formats
========
RTTM
-------
Rich Transcription Time Marked (RTTM) files are space-delimited text files commonly used to represent speaker diarization annotations. Each line in an RTTM file corresponds to a single speaker segment and contains ten fields:

- ``Type`` -- segment type; always set to ``SPEAKER``
- ``File ID`` -- recording identifier corresponding to the audio filename without extension (e.g., ``audio1``)
- ``Channel ID`` -- audio channel identifier; set to ``1``
- ``Turn Onset`` -- start time of the speaker segment in seconds from the beginning of the recording
- ``Turn Duration`` -- duration of the speaker segment in seconds
- ``Orthography Field`` -- unused field; always set to ``<NA>``
- ``Speaker Type`` -- unused field; always set to ``<NA>``
- ``Speaker Name`` -- speaker label assigned to the segment; speaker identities are local to each recording and must be used consistently within the same file
- ``Confidence Score`` -- unused field; always set to ``<NA>``
- ``Signal Lookahead Time`` -- unused field; always set to ``<NA>``

For instance:

    SPEAKER audio1 1 0.000000 10.710000 <NA> <NA> speaker_1 <NA> <NA>
    SPEAKER audio1 1 10.710000 12.136000 <NA> <NA> speaker_2 <NA> <NA>
    SPEAKER audio1 1 22.846000 15.797000 <NA> <NA> speaker_3 <NA> <NA>

or use ``scorelib/tests/ref.rttm`` and ``scorelib/tests/sys.rttm`` files as example.

If you would like to confirm that a set of RTTM files are valid, use the
included ``validate_rttm.py`` script. For instance, if you have RTTMs
``audio1.rttm``, ``audio2.rttm``, ..., then

     python validate_rttm.py audio1.rttm audio2.rttm ...

will iterate over each line of each file and warn on any that do not match the
spec.

UEM
------
Un-partitioned Evaluation Map (UEM) files define the temporal regions of each recording to be considered during evaluation. Each line in a UEM file describes a scoring region using four space-delimited fields:

- ``File ID`` -- recording identifier corresponding to the audio filename without extension (e.g., ``audio1``)
- ``Channel ID`` -- audio channel identifier; set to ``1``
- ``Onset`` -- start time of the evaluation region in seconds from the beginning of the recording
- ``Offset`` -- end time of the evaluation region in seconds from the beginning of the recording

For instance:

    audio1 1 0.000000 5957.449312
    audio2 1 0.000000 5895.241313

or use ``scorelib/tests/test_write.uem`` file as example.

VI. References
=========
- Bagga, A. and Baldwin, B. (1998). "Algorithms for scoring coreference
  chains." Proceedings of LREC 1998.
- Cover, T.M. and Thomas, J.A. (1991). Elements of Information Theory.
- Goodman, L.A. and Kruskal, W.H. (1954). "Measures of association for
  cross classifications." Journal of the American Statistical Association.
- NIST. (2009). The 2009 (RT-09) Rich Transcription Meeting Recognition
  Evaluation Plan. https://web.archive.org/web/20100606041157if_/http://www.itl.nist.gov/iad/mig/tests/rt/2009/docs/rt09-meeting-eval-plan-v2.pdf
- Nguyen, X.V., Epps, J., and Bailey, J. (2010). "Information theoretic
  measures for clustering comparison: Variants, properties, normalization
  and correction for chance." Journal of Machine Learning Research.
- Pearson, R. (2016). GoodmanKruskal: Association Analysis for Categorical
  Variables. https://CRAN.R-project.org/package=GoodmanKruskal.
- Rosenberg, A. and Hirschberg, J. (2007). "V-Measure: A conditional
  entropy-based external cluster evaluation measure." Proceedings of
  EMNLP 2007.
- Strehl, A. and Ghosh, J. (2002). "Cluster ensembles  --  A knowledge
  reuse framework for combining multiple partitions." Journal of Machine
  Learning Research.
- Park, T. J., Kanda, N., Dimitriadis, D., Han, K. J., Watanabe, S., & Narayanan, S. (2022). A review of speaker diarization: Recent advances with deep learning.    Computer Speech & Language, 72, 101317. https://doi.org/10.1016/j.csl.2021.101317 .
- Ryant, N., Church, K., Cieri, C., Cristia, A., Du, J., Ganapathy, S., & Liberman, M. (2018). First DIHARD challenge evaluation plan. In tech. Rep.. Linguistic     Data Consortium, University of Pennsylvania.
- Fiscus, J. G., Ajot, J., Michel, M., & Garofolo, J. S. (2006, May). The rich transcription 2006 spring meeting recognition evaluation. In International Workshop   on Machine Learning for Multimodal Interaction (pp. 309-322). Berlin, Heidelberg: Springer Berlin Heidelberg.

