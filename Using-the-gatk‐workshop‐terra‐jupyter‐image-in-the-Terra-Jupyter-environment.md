Here are step-by-step instructions for using the `gatk-workshop-terra-jupyter` image in the Terra Jupyter environment:

### 1. From the Analyses page for your Terra workspace, select the "Environment Configuration" button on the right:

<img width="595" alt="01" src="https://github.com/broadinstitute/gatk-workshop-terra-jupyter-image/assets/798637/961e5fb6-68d5-4b69-bb52-78459eaa2f02">

### 2. Under "Jupyter", click "Settings" to create a new environment:

<img width="390" alt="02" src="https://github.com/broadinstitute/gatk-workshop-terra-jupyter-image/assets/798637/ea6c1aa8-660a-4b27-86f2-50ad0ca04d42">

### 3. Select "Custom Environment" from the "Application Configuration" dropdown, enter the URL to your image in "Container Image", and increase "Creation timeout" to 20 minutes. As of 11/3/2023, the most up-to-date working image is: 

**`us.gcr.io/broad-dsde-methods/gatk-workshop-terra-jupyter-image:1.0rc11`**

<img width="654" alt="03" src="https://github.com/broadinstitute/gatk-workshop-terra-jupyter-image/assets/798637/fcf21793-ed7a-4c12-aa35-aba340a5a50a">

### 4. Wait approximately 8-10 minutes while Terra starts the image on a VM:

<img width="410" alt="04" src="https://github.com/broadinstitute/gatk-workshop-terra-jupyter-image/assets/798637/bbb2458f-804c-4659-bdaa-55207c59c825">

### 5. Once the image is running, select the "Terminal" button on the right to start a terminal:

<img width="176" alt="05" src="https://github.com/broadinstitute/gatk-workshop-terra-jupyter-image/assets/798637/0ed9d016-4839-4100-808f-8cb51bdac65b">

### 6. Type the command "setup_gatk_env" in the terminal, and hit enter:

<img width="835" alt="06" src="https://github.com/broadinstitute/gatk-workshop-terra-jupyter-image/assets/798637/919156c9-4c58-4e6c-9bac-4c0f8c50e3c6">

### 7. Wait approximately 3 minutes until the command completes:

<img width="1257" alt="07" src="https://github.com/broadinstitute/gatk-workshop-terra-jupyter-image/assets/798637/72448698-e84c-47d9-961a-d2acb6ac730d">

### 8. Close (if necessary) and restart your Jupyter notebook. From the menu, change the kernel to "Python [conda env:gatkconda]":

<img width="928" alt="08" src="https://github.com/broadinstitute/gatk-workshop-terra-jupyter-image/assets/798637/af204f08-bbef-4df4-8ce8-29114c340614">

### 9. Wait 20-30 seconds for the kernel to load. Once it's loaded, it should appear in the upper right:

<img width="428" alt="09" src="https://github.com/broadinstitute/gatk-workshop-terra-jupyter-image/assets/798637/45888940-6183-4ff7-951b-9f43442ece2c">

### 10. Run the GATK tool(s) of your choice in your notebook cells! You can launch a GATK command via:

`! gatk <rest of command>`