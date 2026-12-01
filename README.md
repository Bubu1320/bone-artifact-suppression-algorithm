# A Preliminary Study of Osteoarthritis Evaluation Using Microwave-induced Thermoacoustic Imaging with Bone Artifact Suppression

Strong acoustic reflections at the bone-soft tissue interface generate projection misalignment artifacts, which degrade image quality. To address this, our proposed algorithm differentiates and weights the back-projected signals at each image point based on their likely origin. This approach effectively identifies and suppresses the interferences caused by strong bone reflections, thereby enhancing image quality for joint structural imaging and functional assessment.

The code provides a complete workflow, including the Delay-and-Sum (DAS) algorithm for initial image formation, bone mask generation, and the proposed weighted attenuation method. It is designed to process raw thermoacoustic data acquired from simulations, phantoms, and invivo human finger-joint experiments. To ensure reproducibility and transparency, sample datasets and a usage guide are provided in this repository

**Data & Workflow:**
- **Datasets:** Sample raw thermoacoustic data are provided for human finger-joint and phantom cases.
- **Reconstruction:** Run BoneArtifactSuppression.m in MATLAB.
- **Enhancement:** This main script sequentially performs the Delay-and-Sum (DAS) initial image formation, bone boundary delineation and mask generation, and finally produces the artifact-suppressed images.
- 
- This work is associated with the paper **"A Preliminary Study of Osteoarthritis Evaluation Using Microwave‑induced Thermoacoustic Imaging with Bone Artifact Suppression"** conducted at the **Chongqing University of Posts and Telecommunications (CQUPT)**.

THIS CODE IS PROVIDED FOR ACADEMIC RESEARCH PURPOSES ONLY, ON AN "AS IS" BASIS. THE AUTHOR MAKES NO REPRESENTATIONS OR WARRANTIES OF ANY KIND CONCERNING ITS COMPLETENESS, ACCURACY, OR FITNESS FOR A PARTICULAR PURPOSE. USERS ASSUME ALL RISKS ASSOCIATED WITH ITS USE. THE AUTHOR SHALL NOT BE LIABLE FOR ANY LOSS OR DAMAGE ARISING FROM THE USE OF THIS CODE.IF YOU ARE PUBLISHING ANY WORK WHERE THIS CODE OR A VARIANT OF IT HAS BEEN USED, PLEASE REMEMBER THAT IT WAS OBTAINED FREE OF CHARGE. WE KINDLY ASK THAT YOU REFERENCE OUR PAPER IN THE PUBLICATION.
