<!--img src='blob:https://drive.proton.me/d8ad66b1-f98e-4835-9e1a-7599af2c35c5' border='0' alt='New star' width='40%' -->
<h1><b>NB: </b>$\color{yellow}{\text{This page is live as the electron microscopy imaging and analysis evolve.}}$</h1><br><br>
<h1>$\color{lightyellow}{\text{A Unified, Deep-Learning Pipeline for Cross-Modality}}$</h1>
<h1>$\color{lightyellow}{\text{Electron-Microscopy Metrology of Nanoparticles}}$ </h1>

Electron microscopy is central to materials and soft-matter research, yet extracting quantitative, comparable information across instruments and imaging modalities remains a persistent bottleneck. SEM, TEM, S/TEM, and tomography each encode structure differently---different contrast mechanisms, resolutions, noise statistics, and detector responses---so measurements are rarely transferable between them. This fragmentation limits the scientific value of the vast, hard-won micrograph collections already available, and forces repeated, costly acquisition.

This project develops a unified, deep-learning pipeline that operates directly on raw micrographs and bridges these modalities. Rather than training separate models per instrument, we learn shared representations of microstructure that transfer across imaging conditions, enabling consistent metrology---segmentation, 
particle and pore statistics, and structure-property prediction---from heterogeneous data. The pipeline combines lightweight, EM-aware convolutional encoders with cross-modality alignment, self-supervised pretraining, and uncertainty-aware heads, so that scarce labelled data and differing acquisition settings are handled explicitly.

Our goals are threefold: 
(i) build modality-agnostic backbones that generalise with minimal retraining; 
(ii) align representations across modalities for cross-instrument comparability; and 
(iii) deliver calibrated, interpretable predictions linking microscopy to mechanical, chemical, optical, and rheological properties.
Grounding the models in materials physics and quantifying uncertainty keeps predictions trustworthy and actionable.

By unifying data across modalities, this work aims to turn isolated grayscale micrographs into a coherent, reusable metrology resource---accelerating materials discovery and enabling robust, reproducible analysis from laboratory to industrial scale.

<h2> $\square$ $\textbf{Collaborating Institutions}$: Seoul National University and SynchroLux </h2><br>

<b> EM-Net's Regression Plot Model and Classification Plot Model </b><br>
<!--img src='./emnet_classification.png' border='0' alt='emnet classification' width='80%' /-->
<img src='./emnet_tf_regression_plot_model.png' alt='emnet classification' width='20%' /> &nbsp; &nbsp; &nbsp; <img src='./emnet_tf_classification_plot_model.png' alt='emnet classification' width='20%' />

Micrographs obtained in secondary-electron (SE) mode using two different FE-SEM instruments. <br>
+ specimen: well-dispersed aq. silica nanoparticles (NPs) deposited via drop-casting onto a copper (Cu) grid. <br>
<img src='https://tinyurl.com/5n8pt39f' alt='silica_zeiss_sem_image_1' width='35%' /> &nbsp; <img src='blob:https://app.box.com/18cb1edc-56a6-43d7-9fc5-a26df6acaaa1' alt='silica_jeol_sem_image_1' width='32%' />  &nbsp; [View or Download High-Resolution TIFF Image on Box](https://app.box.com/s/r51jxg4ec593a3i9vs905e27futneea3)

<br><br>
<a href="https://box.com">
  <img src="blob:https://app.box.com/3165195f-8779-42e7-8f9a-4691ace2fb76" alt="Image Thumbnail" width="300">
</a>

