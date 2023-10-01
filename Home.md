### Guidelines for running the BCI Speller

The main folder of this project is **hybrid**. There are two types of experiment conducted. Offline and Online.

1. First we conduct offline experiment with the participants to collect data. To conduct the offline experiment we run the file **offline_experiment_overlap.py** file.
2. **speller_config** file consists of all the configurations related to the speller. This file can be altered to change the speller configuration.
3. After conducting the offline experiment the data is saved inside record folder inside hybrid directory.
4. Once we have the recorded data. Run the **offline_nakanishi_TRCA.ipynb** file. The trained model will be saved with the name **nakanishi_TRCA.sav**.
5. Once the trained model is saved. We perform online experiment. For the online experiment, run the file **online_experiment.py**. Same speller config is used to configure the online speller.(this can be improved when optimizing the code)
6. Other folders like three_target, six_target, nine_target consists of code and record for the different target speller we had tried before reaching the hybrid system. 
7. To run a simple ssvep only experiment, you can go inside **simple_ssvep_v2** folder and run the ** nline_experiment.py**. This will give real time output. We used this first with the participant to train them to focus.
8. data_visualization folder consists of different attempt to understand, combine and visualize the collected brain signals. This can be refered to practice playing around with the EEG signal and try more.
