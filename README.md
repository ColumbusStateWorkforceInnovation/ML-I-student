# Machine-Learning-I

Jupyter Notebooks and other code for the Introduction to Artificial Intelligence course


## Getting Started

1. Create a new folder in your user folder (so that it doesn't get replicated by OneDrive):
   from the command line: `mkdir C:\Users\<UserId>\workspace`
   or from within File Explorer: navigate to C:\Users\<UserId>\ and then create a new folder named `workspace`

3. Open a git bash window.

4. At the command prompt, enter the command:
   `git clone https://github.com/ColumbusStateWorkforceInnovation/Machine-Learning-I.git`

5. A new folder, "Machine-Learning-I" will be created within the workspace/ folder created in step (1).

6. From the Windows Start menu, open an Anaconda3 Prompt CLI in Administrator mode (right-click on 'Anaconda3 Prompt' application icon > More > Run as administrator).

7. Run following command in the Anaconda3 Prompt CLI, where you should replace your CSCC Single-Signon User ID in the below command in the place of <UserId>:
    `cd \Users\<UserId>\workspace\Machine-Learning-I`

8. run following command in Anaconda3 Prompt CLI:
	`conda env create -f environment.yml` - This command will create the `cscc_ai` environment in Windows 10 which can then be activated as shown in step 9, below.

    `conda create --name cscc_ai --file spec-file.txt` - The `spec-file.txt` is different from the `environment.yml` file in that it is intended to allow someone to rebuild an entire Python environment with Anaconda on a similarly configured Windows 10 system. It may not work well in other OS combinations, which is why it is recommended to use the `environment.yml` approach first.   

   Wait for the operation to complete (should only take a few minutes on a 1G network connection and a reasonably fast computer).

9. to activate the newly created environment, run the following in the Anaconda3 Prompt CLI:
    `conda activate cscc_ai`

10. Now, run Jupyter Lab to begin working! (run `jupyter lab` from the CLI)
    NOTE: You may need to copy the http://localhost... line from the CLI to Firefox (recommended) or Chrome in order to access the Jupyter Lab server on your computer.


## Lesson Plans
[Week 1 - Intro to ML Process](Week_1/7820_01_Lesson_Plan.md)

[Week 2 - Explratory Data Analysis](Week_2/7820_02_Lesson_Plan.md)

[Week 3 - Math Behind ML](Week_3/7820_03_Lesson_Plan.md)

[Week 4 - Supervised Learning 1](Week_4/7820_04_Lesson_Plan.md)

[Week 5 - Supervised Learning 2](Week_5/7820_05_Lesson_Plan.md)

[Week 6 - Unsupervised Learning](Week_6/7820_06_Lesson_Plan.md)
