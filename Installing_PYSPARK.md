Welcome to the pyspark_codes wiki!


To install pyspark has a direct dependency with Anaconda Python package so first of all we need to install the pyspark package and that will be a Linux file

http://spark.apache.org/downloads.html


sudo tar -zxvf spark-2.4.5-bin-hadoop2.7.tgz

download anaconda
https://wiki.math.ntnu.no/anaconda/start

Open https://www.anaconda.com/download in your web browser.
Download the Anaconda installer (Python 3 version) for Linux, make a note of the filename.
Open a Terminal window, and type bash followed by the name of the file you downloaded, for example:
bash ~/Downloads/Anaconda3-5.0.0.1-Linux-x86_64.sh
Refer to the detailed step-by-step instructions for Linux if needed.
location of anaconda++ >> home/san/anaconda3/

install spark 
> conda install -c conda-forge pyspark

on the .bashrc 
source /etc/environment

export SPARK_HOME=~/Downloads/spark-2.4.5-bin-hadoop2.7
export PATH=$PATH:$SPARK_HOME/bin
export PATH=$PATH:~/anaconda3/bin
export PYTHONPATH=$SPARK_HOME/python:$PYTHONPATH
export PYSPARK_DRIVER_PYTHON="jupyter"
export PYSPARK_DRIVER_PYTHON_OPTS="notebook"
export PYSPARK_PYTHON=python3.5
export PATH=$PATH:$JAVA_HOME/jre/bin
export ANACONDA_ROOT=/home/san/anaconda3/
export PYSPARK_DRIVER_PYTHON=$ANACONDA_ROOT/bin/ipython
export PYSPARK_PYTHON=$ANACONDA_ROOT/bin/python
