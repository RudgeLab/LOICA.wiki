Welcome to the LOICA wiki!

### LOICA's python package installation

#### Install requirements: 
- Environment manager of your preference
- python >= 3.8
- pyFlapjack: For instructions on how to install this package, visit the [pyFlapjack's intallation instructions](https://github.com/RudgeLab/pyFlapjack/wiki/Installation). You will need a Flapjack account to run part of the examples, if you don't have one please register [Here](http://flapjack.rudge-lab.org/authentication?initialTab=signup).
- Git (for developers)

#### Installation
<pre>
<code>
$ conda create -n loica python=3
$ conda activate loica
$ pip install loica
</code>
</pre>

#### Installation for developers
<pre>
<code>
$ conda create -n loica python=3
$ conda activate loica
$ git clone https://github.com/RudgeLab/LOICA.git
$ cd loica
$ pip install -e .
</code>
</pre>

We encourage you to use this package and take full advantage of its features. Our [Jupyter notebook tutorials](https://github.com/RudgeLab/LOICA/tree/master/notebooks) are a good place to start.