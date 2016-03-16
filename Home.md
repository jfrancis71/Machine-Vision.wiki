## Demonstration and installation instructions for Neural Network Face Recognition:

1. Pull the machine vision repository from github.

2. You need to setup Mathematica so it knows where to find the Neural Network Mathematica files:
      On my system I altered file: "C:\\Users\\Julian\\AppData\\Roaming\\Mathematica\\Kernel\\init.m"
      and added the following lines:

            (*
               Neural Network additions
            *)
            $Path=AppendTo[$Path,"C:\\users\\julian\\My Documents\\github\\Machine-Vision"];

            $NNModelDir="C:\\Users\\Julian\\Google Drive\\Personal\\Computer Science\\WebMonitor\\";

      The first line adds to the search path so Mathematica knows where to find the packages. You should alter this to
      the location where you pulled the repository. If this is installed succesfully you should see your folder in the
      $Path variable when you next restart Mathematica.

      The second line says which directory which should be used to store models. You will need to create this folder on
      your system. I like to use google drive so I can monitor progress on models that take days to train.

3. I suggest using the PlotFace command to demo the face recognition. This actually also attempts gender recognition, so
   there are actually two models to load, one to recognise faces, the other to recognise the gender of those faces.

      Please feel free to use the following two models which have been trained:

      https://drive.google.com/file/d/0Bzhe0pgVZtNUdHBDSGFEMTJseGM/view?usp=sharing
      https://drive.google.com/file/d/0Bzhe0pgVZtNUVGhrMW5BRW1palE/view?usp=sharing

   They should be labelled "FaceScrub.wdx" and "GenderNet.wdx" respectively and placed in a folder called "FaceScrub"
   underneath the folder specified by $NNModelDir in step 2.

4. Start Mathematica and load and run the FaceRecognition.m package in the NeuralNetworks folder.

5. Give it a whirl:

   You can try this photo (or try one of your own!):
      https://drive.google.com/file/d/0Bzhe0pgVZtNUZUNZbXp6RlJFajA/view?usp=sharing

![](https://13637330-a-62cb3a1a-s-sites.googlegroups.com/site/julianwfrancis/dummy/Demo.png?attachauth=ANoY7cpDX_yJ2eVltJhdxOLrdRjJE9_-D_2qosmC9_a_X94X2VYFGAR3ShEG6WKEczaLUoZEHlGPkkUE8VAFHx74bRu-zJ8RfjeqB6zqqT9X_HWjy1VlIjZtQhQywQnkHuvfFqNOPUmBsBkAPRvMOiL4F3Nv3DzSCH5ieNziH_4WaigZ21Y_5-12yKS9ozEQdc2-Fsmy-327atv5jmHQ5w0y9w9FIVwCQw%3D%3D&attredirects=0)