# General usage 

The program is layed out as follows: a general pure virtual template class `Lattice` containing the most generic methods allows the derived classes for different lattices. Down below, the pure virtual $Lattice model$ class posseses all the general methods needed for Monte Carlo simulations for models on lattices. From that class, the $HubbardModel$ class derives its method, while keeping the pure virtual character for the next models - $HubbardQR$ and $HubbardST$ to be derived. In `main.cpp` tests are performed via inclusion of the general user_interface and you can simply use the already created functions for this task.

The usage of the interface for parameters set is made to be easily generalized to more complicated spin models. The Hubbard User Interface is described below:

## Hubbard User Interface
Usage: name of executable [options] outputDirectory - in the command line or in the input file

The input can be both introduced with [options] described below or with giving the input directory(which also is the flag in the options)
	[options]:
* -f input file for all of the options : (default none)
* -m monte carlo steps : bigger than 0 (default 300)
* -d dimension : set dimension (default 2)
   * 1 --> 1D
   * 2 --> 2D 
   * 3 --> 3D - NOT IMPLEMENTED YET 🌵 

* -l lattice type : (default square) -> CHANGE NOT IMPLEMENTED YET 🌵 
* -t exchange constant : set hopping (default 1) \n"
   * is numeric? - constant value
   * 'r' - uniform random on each (NOT IMPLEMENTED YET)


* -a averages number : set tolerance for statistics, bigger than 0 (default 50)
* -c correlation time : whether to wait to collect observables, bigger than 0 (default 1)

* -M0 all Trotter slices sections : this sets how many slices in division our Trotter times number has, bigger than 0 (default 10)
* -dt dtau : Trotter step (default 0.1)
* -dts dtau : Trotter step step (default 0)
* -dtn dtau : Trotter steps number(default 1)

For i = x,y,z
* -li i-length : bigger than 0(default 4[z=1])
* -lis i-length step : integer, bigger than 0 (default 1)
* -lin i-length steps number : integer bigger than 0 (default 1)

* -b inversed temperature :bigger than 0 (default 6)
* -bs inversed temperature step : bigger than 0 (default 1)
* -bn inversed temperature number : integer bigger than 0 (default 1)

* -u interaction U : (default 2) -> CURRENTLY ONLY U>0
* -us interaction step : bigger than 0, start from smaller (default 1)
* -un interaction number : integer bigger than 0 (default 1)

* -mu chemical potential mu : (default 0 -> half filling)
* -mus chemical potential mu step : bigger than 0, start from smaller (default 1)
* -mun chemical potential mu number : integer bigger than 0(default 1)

* -bc boundary conditions : bigger than 0 (default 0 - PBC) -> NOT IMPLEMENTED YET
   * 0 -- PBC
   * 1 -- OBC
   * 2 -- ABC (to be added in the future)

* -th outer threads : number of outer threads (default 1)
* -ti inner threads : number of inner threads (default 1)
* -q : 0 or 1 -> quiet mode (no outputs) (default false)
* -cg save-config : for machine learning -> we will save all Trotter times at the same time(default false)
* -ct collect time averages - slower 

* -h quit with help

The parser will be later extended to choose the calculated quantities _ad hoc_, while now all of them are calculated due to their marginal abundance. See [![f105] User interface](https://github.com/makskliczkowski/DQMC/wiki/User-interface)


### [HOME](https://github.com/makskliczkowski/DQMC/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Basis creation](https://github.com/makskliczkowski/DQMC/wiki/Introduction)
### [![f103] List of model variables](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Main-elements-of-the-code)
### [![f103] User Interface](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/User-interface)
### [![f103] Random Numbers](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Random-number-generator)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow
[f105]: http://chart.apis.google.com/chart?cht=tx&chl=\cdot
