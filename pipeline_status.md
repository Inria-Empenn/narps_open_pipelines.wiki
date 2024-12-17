# Work progress status for each pipeline
The *status* column tells whether the work on the pipeline is :
<br>:red_circle: not started yet
<br>:orange_circle: in progress
<br>:green_circle: completed
<br><br>The *main software* column gives a simplified version of what can be found in the team descriptions under the `general.software` column.
<br><br>The *reproducibility* column rates the pipeline as follows:
 * default score is :star::star::star::star:;
 * -1 if the team did not use fmriprep data;
 * -1 if the team used several pieces of software (e.g.: FSL and AFNI);
 * -1 if the team used custom or marginal software (i.e.: something else than SPM, FSL, AFNI or nistats);
 * -1 if the team did not provided his source code.

| team_id | status | main software | fmriprep used ? | related issues | related pull requests | excluded from NARPS analysis | reproducibility |
| --- |:---:| --- | --- | --- | --- | --- | --- |
| O21U | :green_circle: | FSL | Yes |  |  | No | :star::star::star::black_small_square:<br /> |
| 3TR7 | :green_circle: | SPM | Yes |  |  | No | :star::star::star::black_small_square:<br /> |
| J7F9 | :green_circle: | SPM | Yes |  |  | No | :star::star::star::black_small_square:<br /> |
| L7J7 | :green_circle: | SPM | Yes |  |  | No | :star::star::star::black_small_square:<br /> |
| Q6O0 | :green_circle: | SPM | Yes |  |  | No | :star::star::star::black_small_square:<br /> |
| R9K3 | :green_circle: | SPM | Yes |  |  | No | :star::star::star::black_small_square:<br /> |
| U26C | :green_circle: | SPM | Yes |  |  | No | :star::star::star::star:<br />Link to shared analysis code : https://github.com/gladomat/narps |
| 27SS | :orange_circle: | AFNI | No | [156](https://github.com/Inria-Empenn/narps_open_pipelines/issues/156),  | [173](https://github.com/Inria-Empenn/narps_open_pipelines/pull/173),  | No | :star::star::black_small_square::black_small_square:<br /> |
| 6VV2 | :orange_circle: | AFNI | No  | [126](https://github.com/Inria-Empenn/narps_open_pipelines/issues/126), [36](https://github.com/Inria-Empenn/narps_open_pipelines/issues/36),  | [37](https://github.com/Inria-Empenn/narps_open_pipelines/pull/37),  | No | :star::star::black_small_square::black_small_square:<br /> |
| I9D6 | :orange_circle: | AFNI | No, we used AFNI's afni_proc.py tool (in conjunction with other AFNI software and FreeSurfer) to carry out the pre-processing and analysis (mostly) in the same analysis run for each subject. | [205](https://github.com/Inria-Empenn/narps_open_pipelines/issues/205),  | [207](https://github.com/Inria-Empenn/narps_open_pipelines/pull/207),  | No | :star::star::black_small_square::black_small_square:<br /> |
| 80GC | :orange_circle: | AFNI | Yes | [169](https://github.com/Inria-Empenn/narps_open_pipelines/issues/169),  | [185](https://github.com/Inria-Empenn/narps_open_pipelines/pull/185), [174](https://github.com/Inria-Empenn/narps_open_pipelines/pull/174),  | No | :star::star::star::black_small_square:<br /> |
| K9P0 | :orange_circle: | AFNI | Yes | [200](https://github.com/Inria-Empenn/narps_open_pipelines/issues/200),  |  | No | :star::star::star::black_small_square:<br /> |
| O03M | :orange_circle: | AFNI | Yes | [199](https://github.com/Inria-Empenn/narps_open_pipelines/issues/199),  |  | No | :star::star::star::black_small_square:<br /> |
| UI76 | :orange_circle: | AFNI | Yes | [198](https://github.com/Inria-Empenn/narps_open_pipelines/issues/198),  |  | No | :star::star::star::black_small_square:<br /> |
| 08MQ | :orange_circle: | FSL | No | [135](https://github.com/Inria-Empenn/narps_open_pipelines/issues/135), [120](https://github.com/Inria-Empenn/narps_open_pipelines/issues/120),  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| 1KB2 | :orange_circle: | FSL | No | [61](https://github.com/Inria-Empenn/narps_open_pipelines/issues/61), [53](https://github.com/Inria-Empenn/narps_open_pipelines/issues/53),  | [62](https://github.com/Inria-Empenn/narps_open_pipelines/pull/62),  | No | :star::star::black_small_square::black_small_square:<br /> |
| 43FJ | :orange_circle: | FSL | No | [172](https://github.com/Inria-Empenn/narps_open_pipelines/issues/172), [71](https://github.com/Inria-Empenn/narps_open_pipelines/issues/71), [53](https://github.com/Inria-Empenn/narps_open_pipelines/issues/53),  | [94](https://github.com/Inria-Empenn/narps_open_pipelines/pull/94),  | No | :star::star::black_small_square::black_small_square:<br /> |
| XU70 | :orange_circle: | FSL | No | [208](https://github.com/Inria-Empenn/narps_open_pipelines/issues/208),  |  | No | :star::black_small_square::black_small_square::black_small_square:<br />Uses custom software : FSL + 4drealign |
| 51PW | :orange_circle: | FSL | Yas | [133](https://github.com/Inria-Empenn/narps_open_pipelines/issues/133),  |  | No | :star::star::star::black_small_square:<br /> |
| 4SZ2 | :orange_circle: | FSL | Yes | [96](https://github.com/Inria-Empenn/narps_open_pipelines/issues/96),  | [99](https://github.com/Inria-Empenn/narps_open_pipelines/pull/99),  | No | :star::star::star::black_small_square:<br /> |
| 4TQ6 | :orange_circle: | FSL | Yes | [164](https://github.com/Inria-Empenn/narps_open_pipelines/issues/164), [53](https://github.com/Inria-Empenn/narps_open_pipelines/issues/53),  | [204](https://github.com/Inria-Empenn/narps_open_pipelines/pull/204),  | No | :star::star::star::black_small_square:<br /> |
| 50GV | :orange_circle: | FSL | Yes | [195](https://github.com/Inria-Empenn/narps_open_pipelines/issues/195),  |  | No | :star::star::star::black_small_square:<br />Uses custom software (Denoiser) |
| B5I6 | :orange_circle: | FSL | Yes | [95](https://github.com/Inria-Empenn/narps_open_pipelines/issues/95),  | [190](https://github.com/Inria-Empenn/narps_open_pipelines/pull/190), [102](https://github.com/Inria-Empenn/narps_open_pipelines/pull/102),  | No | :star::star::star::black_small_square:<br /> |
| O6R6 | :orange_circle: | FSL | Yes | [97](https://github.com/Inria-Empenn/narps_open_pipelines/issues/97),  |  | No | :star::star::star::black_small_square:<br /> |
| T54A | :orange_circle: | FSL | Yes | [76](https://github.com/Inria-Empenn/narps_open_pipelines/issues/76),  |  | No | :star::star::star::black_small_square:<br /> |
| X19V | :orange_circle: | FSL | Yes | [178](https://github.com/Inria-Empenn/narps_open_pipelines/issues/178), [152](https://github.com/Inria-Empenn/narps_open_pipelines/issues/152),  |  | No | :star::star::star::black_small_square:<br /> |
| B23O | :orange_circle: | FSL | Yes  | [197](https://github.com/Inria-Empenn/narps_open_pipelines/issues/197),  | [214](https://github.com/Inria-Empenn/narps_open_pipelines/pull/214),  | No | :star::star::star::black_small_square:<br /> |
| I07H | :orange_circle: | FSL, AFNI | Yes | [206](https://github.com/Inria-Empenn/narps_open_pipelines/issues/206),  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| X1Z4 | :orange_circle: | FSL, HCP Workbench | No | [147](https://github.com/Inria-Empenn/narps_open_pipelines/issues/147),  |  | Yes | :star::black_small_square::black_small_square::black_small_square:<br />Multiple software dependencies : FSL + fmriprep + ciftify + HCP workbench + Freesurfer + ANTs |
| 0ED6 | :orange_circle: | SPM | No | [51](https://github.com/Inria-Empenn/narps_open_pipelines/issues/51),  | [180](https://github.com/Inria-Empenn/narps_open_pipelines/pull/180),  | No | :star::star::black_small_square::black_small_square:<br /> |
| 0H5E | :orange_circle: | SPM | No | [223](https://github.com/Inria-Empenn/narps_open_pipelines/issues/223),  | [228](https://github.com/Inria-Empenn/narps_open_pipelines/pull/228),  | No | :star::star::black_small_square::black_small_square:<br /> |
| 0I4U | :orange_circle: | SPM | No | [165](https://github.com/Inria-Empenn/narps_open_pipelines/issues/165), [53](https://github.com/Inria-Empenn/narps_open_pipelines/issues/53),  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| 1P0Y | :orange_circle: | SPM | No | [222](https://github.com/Inria-Empenn/narps_open_pipelines/issues/222), [172](https://github.com/Inria-Empenn/narps_open_pipelines/issues/172),  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| 3C6G | :orange_circle: | SPM | No | [105](https://github.com/Inria-Empenn/narps_open_pipelines/issues/105),  | [106](https://github.com/Inria-Empenn/narps_open_pipelines/pull/106),  | No | :star::star::black_small_square::black_small_square:<br /> |
| 6FH5 | :orange_circle: | SPM | No | [221](https://github.com/Inria-Empenn/narps_open_pipelines/issues/221),  | [226](https://github.com/Inria-Empenn/narps_open_pipelines/pull/226),  | No | :star::star::black_small_square::black_small_square:<br /> |
| 94GU | :orange_circle: | SPM | No | [220](https://github.com/Inria-Empenn/narps_open_pipelines/issues/220),  |  | No | :star::black_small_square::black_small_square::black_small_square:<br />Multiple software dependencies : SPM + ART + TAPAS + Matlab. |
| 98BT | :orange_circle: | SPM | No | [118](https://github.com/Inria-Empenn/narps_open_pipelines/issues/118),  | [225](https://github.com/Inria-Empenn/narps_open_pipelines/pull/225),  | No | :star::star::black_small_square::black_small_square:<br /> |
| L1A8 | :orange_circle: | SPM | No | [172](https://github.com/Inria-Empenn/narps_open_pipelines/issues/172), [146](https://github.com/Inria-Empenn/narps_open_pipelines/issues/146),  |  | Yes | :star::star::black_small_square::black_small_square:<br /> |
| L3V8 | :orange_circle: | SPM | No | [210](https://github.com/Inria-Empenn/narps_open_pipelines/issues/210),  | [213](https://github.com/Inria-Empenn/narps_open_pipelines/pull/213),  | No | :star::star::black_small_square::black_small_square:<br /> |
| R5K7 | :orange_circle: | SPM | No | [168](https://github.com/Inria-Empenn/narps_open_pipelines/issues/168),  | [170](https://github.com/Inria-Empenn/narps_open_pipelines/pull/170),  | No | :star::star::black_small_square::black_small_square:<br /> |
| UK24 | :orange_circle: | SPM | No | [60](https://github.com/Inria-Empenn/narps_open_pipelines/issues/60),  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| V55J | :orange_circle: | SPM | No | [53](https://github.com/Inria-Empenn/narps_open_pipelines/issues/53),  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| 2T6S | :orange_circle: | SPM | Yes | [42](https://github.com/Inria-Empenn/narps_open_pipelines/issues/42),  | [211](https://github.com/Inria-Empenn/narps_open_pipelines/pull/211),  | No | :star::star::star::black_small_square:<br /> |
| 5G9K | :orange_circle: | SPM | Yes | [145](https://github.com/Inria-Empenn/narps_open_pipelines/issues/145),  |  | Yes | :star::star::star::black_small_square:<br /> |
| 9T8E | :orange_circle: | SPM | Yes | [49](https://github.com/Inria-Empenn/narps_open_pipelines/issues/49),  | [187](https://github.com/Inria-Empenn/narps_open_pipelines/pull/187),  | No | :star::star::star::black_small_square:<br /> |
| C88N | :orange_circle: | SPM | Yes | [135](https://github.com/Inria-Empenn/narps_open_pipelines/issues/135), [115](https://github.com/Inria-Empenn/narps_open_pipelines/issues/115),  |  | No | :star::star::star::black_small_square:<br /> |
| DC61 | :orange_circle: | SPM | Yes | [157](https://github.com/Inria-Empenn/narps_open_pipelines/issues/157),  | [188](https://github.com/Inria-Empenn/narps_open_pipelines/pull/188),  | No | :star::star::star::black_small_square:<br /> |
| E3B6 | :orange_circle: | SPM | Yes | [172](https://github.com/Inria-Empenn/narps_open_pipelines/issues/172), [158](https://github.com/Inria-Empenn/narps_open_pipelines/issues/158),  | [160](https://github.com/Inria-Empenn/narps_open_pipelines/pull/160),  | No | :star::star::star::star:<br />Link to shared analysis code : doi.org/10.5281/zenodo.3518407 |
| VG39 | :orange_circle: | SPM | Yes | [57](https://github.com/Inria-Empenn/narps_open_pipelines/issues/57),  | [59](https://github.com/Inria-Empenn/narps_open_pipelines/pull/59),  | Yes | :star::star::star::black_small_square:<br /> |
| 16IN | :orange_circle: | matlab; SPM; Microsoft R Open; TExPosition; neuroim | Yes | [143](https://github.com/Inria-Empenn/narps_open_pipelines/issues/143),  |  | Yes | :star::star::black_small_square::black_small_square:<br />Multiple software dependencies : matlab + SPM + FSL + R + TExPosition + neuroim. Link to shared analysis code : https://github.com/jennyrieck/NARPS |
| 9U7M | :orange_circle: | nistats | No | [172](https://github.com/Inria-Empenn/narps_open_pipelines/issues/172),  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| 0JO0 | :orange_circle: | nistats | Yes | [172](https://github.com/Inria-Empenn/narps_open_pipelines/issues/172),  |  | No | :star::star::star::black_small_square:<br /> |
| SM54 | :orange_circle: | nistats | Yes | [201](https://github.com/Inria-Empenn/narps_open_pipelines/issues/201),  |  | No | :star::star::star::black_small_square:<br /> |
| 1K0E | :orange_circle: | nistats, FSL, HCP Workbench | No, but we did use fmriprep 1.1.8 | [144](https://github.com/Inria-Empenn/narps_open_pipelines/issues/144),  |  | Yes | :star::black_small_square::black_small_square::black_small_square:<br /> |
| E6R3 | :red_circle: | AFNI, other | Yes |  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| 3PQ2 | :red_circle: | FSL | No |  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| 9Q6R | :red_circle: | FSL | No |  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| C22U | :red_circle: | FSL | No |  |  | No | :star::black_small_square::black_small_square::black_small_square:<br />Custom Matlab script for white matter PCA confounds |
| I52Y | :red_circle: | FSL | No |  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| L9G5 | :red_circle: | FSL | No |  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| P5F3 | :red_circle: | FSL | No |  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| Q58J | :red_circle: | FSL | No |  |  | No | :star::star::star::black_small_square:<br />Link to shared analysis code : https://github.com/amrka/NARPS_Q58J |
| 0C7Q | :red_circle: | FSL, AFNI | Yes |  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| R7D1 | :red_circle: | FSL, AFNI | Yes |  |  | No | :star::star::star::black_small_square:<br />Link to shared analysis code : https://github.com/IMTAltiStudiLucca/NARPS_R7D1 |
| X1Y5 | :red_circle: | FSL, AFNI | Yes |  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| R42Q | :red_circle: | FSL, SPM, AFNI, nistats | No |  |  | No | :star::star::black_small_square::black_small_square:<br />Uses fMRIflows, a custom software based on NiPype. Code available here : https://github.com/ilkayisik/narps_R42Q |
| AO86 | :red_circle: | FSL, nistats | Yes |  |  | No | :star::star::black_small_square::black_small_square:<br /> |
| 2T7P | :red_circle: | Other | No |  |  | No | :star::star::black_small_square::black_small_square:<br />Link to shared analysis code : https://osf.io/3b57r |
| 46CD | :red_circle: | SPM, AFNI | No |  |  | No | :star::black_small_square::black_small_square::black_small_square:<br /> |
| IZ20 | :red_circle: | SPM, AFNI | No |  |  | No | :star::black_small_square::black_small_square::black_small_square:<br /> |

