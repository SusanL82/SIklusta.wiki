# Installing spikeinterface with klustakwik
I’m not sure if the order of installation for step 1-3 matters, but after a long struggle this is what works and I’m superstitious in that klustakwik should precede spikeinterface. 

## 1. Create a conda environment with Python 3.7
I just used the navigator for this


## 2. Install klustakwik
`pip install Cython h5py tqdm`
`pip install click klusta klustakwik2`

## 3. Install spikeinterface  (version must be <0.96 for klustakwik to work)
`pip install spikeinterface[full]==0.95.1`

## 4. Install spyder 
I did this via the anaconda navigator, this automatically set to Spyder 5.3.3

## 5. (optional?) in spyder
when running `import spikeinterface.full as si` in Spyder, I got the following warning
`C:\Users\susan\anaconda3\envs\klusta\lib\site-packages\tqdm\auto.py:21: TqdmWarning: IProgress not found. Please update jupyter and ipywidgets. See https://ipywidgets.readthedocs.io/en/stable/user_install.html`
  `from .autonotebook import tqdm as notebook_tqdm`
It looks like this prevents spikeinterface from detecting klusta somehow. 
Solved by running `pip install ipywidgets`

