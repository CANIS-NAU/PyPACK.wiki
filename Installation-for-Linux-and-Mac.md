1. The first step is to download Python 3.7 Anaconda from: https://www.anaconda.com/distribution/#download-section
2. Download Docker from https://www.docker.com/get-started
   #### NOTE: Windows 10 Home does not work as of now, you need at least Windows 10 Pro.
3. Open a Terminal (Linux) or Command Prompt (Mac)
4. Run the commands:
```
conda config --add channels conda-forge
conda create -n pypack
conda activate pypack
conda install -c canis-lab pypack
pip install shapely docker pyqtgraph mordecai
```
5. After packages are installed, run the final command:
```
conda activate pypack
```
6. Once installed you can now run PyPACK's Code and GUI!

More Information on Anaconda can be found here: https://docs.anaconda.com/anaconda-cloud/user-guide/howto/#use-packages