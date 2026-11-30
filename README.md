# Molecular Dynamics of Glycoproteins

![Amber](https://img.shields.io/badge/Amber-20-1f6feb)
![Level](https://img.shields.io/badge/level-beginner-2da44e)
![Topic](https://img.shields.io/badge/topic-molecular%20dynamics-0f7b6c)

A hands-on, beginner-friendly tutorial on running a **molecular dynamics (MD)
simulation of a glycoprotein**. You will take a crystal structure from the
Protein Data Bank, attach an N-glycan to it with [GLYCAM-Web](http://glycam.org/),
put the glycoprotein in a box of water, equilibrate it, run a short production
simulation with [Amber](https://ambermd.org/), and finally look at the result in
VMD.

The system used throughout is the sheep signalling glycoprotein **SPS-40**,
PDB ID [2PI6](https://www.rcsb.org/structure/2PI6).

> Sushil Mishra, 04/25/2021 — last updated 05/04/2021 — **Version 1.0**

---

## Contents

| | Section | |
| --- | --- | --- |
| | [Before you start](#before-you-start) | Who this is for, software, prior knowledge |
| | [What is in this repository](#what-is-in-this-repository) | The `practice.zip` archive |
| 1 | [Log in to the Fucose workstation](#1-log-in-to-the-fucose-workstation) | Getting onto the training server |
| 2 | [Download the PDB structure](#2-download-the-pdb-structure) | Fetching 2PI6 |
| 3 | [Add the N-glycan and solvate the system](#3-add-the-n-glycan-and-solvate-the-system) | GLYCAM-Web Glycoprotein Builder |
| 4 | [Equilibrate the solvated glycoprotein](#4-equilibrate-the-solvated-glycoprotein) | The 10-step equilibration protocol |
| 5 | [Run the production MD simulation](#5-run-the-production-md-simulation) | 1 ns NPT run with `pmemd.cuda` |
| 6 | [Verify that your job is running](#6-verify-that-your-job-is-running) | `nvidia-smi`, `top`, killing a job |
| 7 | [Monitor the progress of the MD run](#7-monitor-the-progress-of-the-md-run) | `mdinfo` and `nohup.out` |
| 8 | [Post-process and copy back the trajectory](#8-post-process-and-copy-back-the-trajectory) | `cpptraj` and `scp` |
| 9 | [Visualise the trajectory in VMD](#9-visualise-the-trajectory-in-vmd) | Loading a trajectory, SNFG glycan icons |
| | [List of software](#list-of-software) | Links to every program used |
| | [Other useful tutorials](#other-useful-tutorials) | Where to go next |
| | [Acknowledgements](#acknowledgements) | Credits and funding |
| | [Author](#author) | Contact |

---

## Before you start

### Who this is for

Anyone interested in learning MD simulations for their research, in particular
for studying glycoproteins or protein/glycan complexes. The training workshop
introduces non-specialists to the use of MD simulations for modeling
glycoproteins or protein/glycan complexes. Concepts and techniques of MD
simulations are explained through hands-on exercises: during the tutorial each
participant performs an MD simulation of the sheep signaling glycoprotein
(SPS-40), PDB ID [2PI6](https://www.rcsb.org/structure/2PI6).

### Assumed prior knowledge

Basic knowledge of the Linux command line and the basics of the theory behind
molecular dynamics simulations.

> [!NOTE]
> A few terms are used constantly below. **Solvation** means surrounding the
> molecule with explicit water molecules so that it behaves as it would in
> solution. **Equilibration** is the series of short preparatory simulations
> that gently relax that freshly built system — heating it and letting the
> water settle — before any data are collected. **NPT** describes a simulation
> in which the number of particles (N), the pressure (P) and the temperature
> (T) are all held constant. **Periodic boundary conditions** repeat the
> simulation box infinitely in all directions, so a molecule that leaves one
> side re-enters from the opposite side and the system has no artificial
> surface. A **force field** is the set of parameters and equations that
> defines the energy of every bond, angle and non-bonded contact in the system.

### Software used

| Software | Used for | Link |
| --- | --- | --- |
| Amber 20 / AmberTools | Running and analysing the MD simulation (`sander`, `pmemd`, `pmemd.cuda`, `cpptraj`) | [ambermd.org](https://ambermd.org/) |
| GLYCAM-Web | Building the glycoprotein and solvating it (runs in a browser, nothing to install) | [glycam.org](http://glycam.org/) |
| VMD | Visualising the trajectory on your own machine | [VMD download](https://www.ks.uiuc.edu/Development/Download/download.cgi?PackageName=VMD) |

Both `sander` and `pmemd` are capable of doing the MD simulations required.
Amber can accelerate molecular dynamics simulations using GPUs from NVIDIA. In
this tutorial you will use the program `pmemd.cuda` to perform MD on the NVIDIA
RTX 3080 GPU cards installed in the Fucose computer. You can further use VMD to
visualise the simulations on your local machine, after downloading the final
files.

### The training server

The tutorial workshop consists of a series of scripts to run the simulations
and analysis of the outputs, accompanied by an informal lecture. The scripts
can be run using the CCBRC training server, **fucose**.

Once you are logged in to the fucose workstation, open a Terminal (click "New"
at the top right of the item list, and choose "Terminal" from the list). You
will find the scripts and all other required workshop files there.

> [!IMPORTANT]
> Once you are finished, please copy all the data back to your own machine (see
> [section 8](#8-post-process-and-copy-back-the-trajectory)) and then log out
> from the server by pressing <kbd>Ctrl</kbd>+<kbd>D</kbd>.

---

## What is in this repository

This repository contains two files:

| File | Contents |
| --- | --- |
| `README.md` | This tutorial. |
| `practice.zip` | A copy of the workshop directories — `01.PREP` (contains `glycam.tar.gz`), `02.EQUIL` (the `equil01`–`equil10` input directories plus `run-eq-CGpu.sh` and `process_mdout.perl`) and `03.PROD` (`prod.in`, `run_MD.sh`, `run_cpptraj-sh`, and the equilibrated `structure.parm7` / `equil10.rst7`). |

> [!TIP]
> `practice.zip` is about 15 MB, so cloning this repository takes a moment. If
> you are following the workshop on the fucose workstation the same files are
> already waiting for you in your home directory and you do not need to
> download the archive.

---

## 1. Log in to the Fucose workstation

All of the simulation work happens on the training computer, which has the
Amber software and the NVIDIA GPUs installed. Use the account information
provided during the hands-on session to log in to the fucose computer.

---

## 2. Download the PDB structure

MD starts from an experimental structure. Download the PDB structure of SPS-40
from the Protein Data Bank, [2PI6](https://www.rcsb.org/structure/2PI6).

This structure contains protein, an N-glycan attached to it, crystal waters,
and some heteroatoms. We only require the coordinates of the protein atoms to
create our system for MD simulation. You can use `grep` to extract the protein
part and create a file `protein.pdb`.

> [!NOTE]
> GLYCAM-Web can read the PDB file directly and will remove all the hetero
> atoms itself, so this clean-up step is optional.

---

## 3. Add the N-glycan and solvate the system

The crystal structure does not carry a complete, well-defined glycan, so we
rebuild one. The GLYCAM-Web **Glycoprotein Builder** attaches an N-glycan to a
chosen asparagine, assigns the GLYCAM/Amber force-field parameters, and (if you
ask it to) puts the whole thing in a water box. The output is a pair of Amber
files that the simulation engine can read directly.

![The GLYCAM-Web Glycoprotein Builder](https://user-images.githubusercontent.com/10772897/116744150-8a5b0280-a9bf-11eb-8be6-2aefd40aa756.png)

1. Open [GLYCAM-Web](http://glycam.org/).
2. Select **Glycoprotein Builder**.
3. Choose file `2pi6.pdb`, then click **Continue**.
4. Change **Disulfide Bonds**, **Histidine Protonation**, and other options if
   needed.
5. To attach a glycan, select the oligosaccharide library → **High Mannose
   Oligosaccharides** → select the appropriate N-glycan.
6. Click on **Add glycan to glycosylation sites** — select residue number 39,
   N-linking section → **Continue**.
7. Click on **Options**; choose **Solvate Structures: Yes**, choose the shape
   of the solvent box (Rectangular/Cubic) and the size of the solvent buffer
   (11 Angstrom) → **Save and Continue**.
8. Download the current structure. It will take a couple of minutes to build
   the requested structure.
9. Download `glycam.tar.gz` onto your local computer.
10. Unzip `glycam.tar.gz` on your local computer and visualise the
    `structure_AMBER.pdb` file in VMD or PyMOL. Make sure the glycan is
    attached to the appropriate Asn and that no bonds are missing.
11. Finally, you can copy the `glycam.tar.gz` file to the `~/tutorial/01.PREP`
    directory on the fucose computer.

> [!TIP]
> For your convenience, `glycam.tar.gz` has already been copied to
> `~/tutorial/01.PREP` on the workshop machine, so you can continue even if the
> GLYCAM-Web build is still running.

---

## 4. Equilibrate the solvated glycoprotein

A freshly built, solvated system is strained: the water is placed on a grid,
atoms may be too close together, and the temperature is zero. Equilibration
relaxes it in small, controlled steps — minimising the energy, heating the
system, and gradually releasing positional restraints — so that the production
simulation starts from a physically sensible state.

**4.1 Connect to the fucose computer.** The `-X` flag forwards graphics, so
that windows opened on the server can be displayed on your screen.

```bash
ssh -X guestXX@fucose.pharmacy.olemiss.edu
```

Use the login credentials provided to you.

**4.2 Unpack the prepared system.** Once connected, go to the
`~/tutorial/01.PREP` directory, unzip the `glycam.tar.gz` archive and copy the
`structure.parm7` and `structure.rst7` files to the `~/tutorial/02.EQUIL`
directory. These two files are all that is needed to run the MD simulation:
`structure.parm7` is the **topology** (which atoms exist, how they are bonded
and which force-field parameters apply) and `structure.rst7` holds the starting
**coordinates**. Use the following commands to do these tasks.

```bash
cd ~/tutorial/01.PREP
tar -xvf glycam.tar.gz
cp structure.parm7 ../02.EQUIL/
cp structure.rst7 ../02.EQUIL/
cd ../02.EQUIL/
```

Now you are inside the equilibration directory, which contains the following
files:

```text
equil01 equil03 equil05 equil07 equil09 run-eq-CGpu.sh  structure.rst7
equil02 equil04 equil06 equil08 equil10 structure.parm7
```

The directories `equil01` to `equil10` contain input files for a 10-step MD
equilibration protocol. The file `run-eq-CGpu.sh` has the commands to run these
10 steps.

**4.3 Choose a GPU.** If your guest ID is an even number, use
`CUDA_VISIBLE_DEVICES=0`, and if it is an odd number use
`CUDA_VISIBLE_DEVICES=0`.

**4.4 Run the equilibration.** The first command picks the GPU, the second
makes the Amber programs available in your shell, and the third launches the
10-step protocol in the background (`&`), so that your terminal stays usable.

```bash
export CUDA_VISIBLE_DEVICES=0
module load amber/20
./run-eq-CGpu.sh &
```

> [!NOTE]
> This calculation may take 20–30 minutes. It writes one `equilNN.out`,
> `equilNN.rst7` and (from step 2 onwards) `equilNN.nc` file into each
> `equilNN` directory. The restart file you need afterwards is
> `equil10/equil10.rst7`.

While you wait, try to understand the content of `run-eq-CGpu.sh`. Each block
does the same thing: it substitutes the number of solute residues into the
template input file (`.tin` → `.in`), then runs one equilibration step, taking
the coordinates from the previous step and writing out a new restart file.

```bash
export pmemd_bin="mpirun -np 12 pmemd.MPI"
export amber_bin=pmemd.cuda


#----exicution part----#
NUM_OF_SOLUTE_RESIDUES=`tail -3 ../01.PREP/structure.pdb | head -1 | awk '{print $5}'`
PEQUI_TOP=structure.parm7
PEQUI_CRD=structure.rst7


#--------- Exicution Part ------#
cd equil01
sed -e "s/NSOLRES/$NUM_OF_SOLUTE_RESIDUES/g" < equil01.tin > equil01.in || exit 1
$pmemd_bin -O -i equil01.in -p ../$PEQUI_TOP -c ../$PEQUI_CRD -ref ../$PEQUI_CRD -o equil01.out -r equil01.rst7

cd ../equil02
sed -e "s/NSOLRES/$NUM_OF_SOLUTE_RESIDUES/g" < equil02.tin > equil02.in || exit 1
$amber_bin -O -i equil02.in -p ../$PEQUI_TOP -c ../equil01/equil01.rst7 -ref ../$PEQUI_CRD -o equil02.out -r equil02.rst7 -x equil02.nc

cd ../equil03
sed -e "s/NSOLRES/$NUM_OF_SOLUTE_RESIDUES/g" < equil03.tin > equil03.in || exit 1
$amber_bin -O -i equil03.in -p ../$PEQUI_TOP -c ../equil02/equil02.rst7 -ref ../$PEQUI_CRD -o equil03.out -r equil03.rst7 -x equil03.nc

cd ../equil04
sed -e "s/NSOLRES/$NUM_OF_SOLUTE_RESIDUES/g" < equil04.tin > equil04.in || exit 1
$amber_bin -O -i equil04.in -p ../$PEQUI_TOP -c ../equil03/equil03.rst7 -ref ../equil03/equil03.rst7 -o equil04.out -r equil04.rst7 -x equil04.nc

cd ../equil05
sed -e "s/NSOLRES/$NUM_OF_SOLUTE_RESIDUES/g" < equil05.tin > equil05.in || exit 1
$amber_bin -O -i equil05.in -p ../$PEQUI_TOP -c ../equil04/equil04.rst7 -ref ../equil04/equil04.rst7 -o equil05.out -r equil05.rst7 -x equil05.nc

cd ../equil06
sed -e "s/NSOLRES/$NUM_OF_SOLUTE_RESIDUES/g" < equil06.tin > equil06.in || exit 1
$amber_bin -O -i equil06.in -p ../$PEQUI_TOP -c ../equil05/equil05.rst7 -ref ../equil05/equil05.rst7 -o equil06.out -r equil06.rst7 -x equil06.nc

cd ../equil07
sed -e "s/NSOLRES/$NUM_OF_SOLUTE_RESIDUES/g" < equil07.tin > equil07.in || exit 1
$amber_bin -O -i equil07.in -p ../$PEQUI_TOP -c ../equil06/equil06.rst7 -ref ../equil06/equil06.rst7 -o equil07.out -r equil07.rst7 -x equil07.nc

cd ../equil08
sed -e "s/NSOLRES/$NUM_OF_SOLUTE_RESIDUES/g" < equil08.tin > equil08.in || exit 1
$amber_bin -O -i equil08.in -p ../$PEQUI_TOP -c ../equil07/equil07.rst7 -ref ../equil07/equil07.rst7 -o equil08.out -r equil08.rst7 -x equil08.nc

cd ../equil09
sed -e "s/NSOLRES/$NUM_OF_SOLUTE_RESIDUES/g" < equil09.tin > equil09.in || exit 1
$amber_bin -O -i equil09.in -p ../$PEQUI_TOP -c ../equil08/equil08.rst7 -ref ../equil08/equil08.rst7 -o equil09.out -r equil09.rst7 -x equil09.nc

cd ../equil10
$amber_bin -O  -i equil10.in -p ../$PEQUI_TOP -c ../equil09/equil09.rst7 -o equil10.out -r equil10.rst7 -x equil10.nc

```

**4.5 Move to the production directory.** Once the equilibration is completed,
change the directory to `03.PROD`:

```bash
cd ../03.PROD
```

---

## 5. Run the production MD simulation

Now we will use the last frame from the equilibration to start the MD
simulation. This is the **production run**: the part of the simulation you
actually analyse.

**5.1 Collect the input files.** The equilibrated structure file is inside
`equil10` and is named `equil10.rst7`. This file will be used as the starting
frame of the MD simulation. Copy `equil10.rst7` and `structure.parm7` to the
`03.PROD` directory for running MD.

```bash
cp ../02.EQUIL/equil10/equil10.rst7 .
cp ../01.PREP/structure.parm7 .
```

**5.2 Look at the MD input file.** For this tutorial we will be running a short
1-nanosecond MD simulation at NPT (constant number of particles, pressure and
temperature). These values have been placed in the `prod.in` file, which is the
MD parameter input file. The production run input file has the following
values:

```text
# prod.in
# prod at 300 K, constant pressure- 1ns
#

&cntrl
 imin=0,  nstlim=500000, dt=0.002, 
 irest=1,  ntx=5, iwrap=0,
 ntpr=5000, ntwx=5000, ntwr=5000,
 ioutfm=0,
 ntf=1, ntb=2, cut=9.0, ntc=2,
 temp0=300.0, ntt=3, gamma_ln=2.0,
 ntp=1, pres0=1.0, taup=1.2,
 &end
```

What each setting means:

| Setting | Meaning |
| --- | --- |
| `imin=0` | No minimization |
| `nstlim=500000`, `dt=0.002` | Run 500000 steps with a 2 fs time step |
| `ntpr=5000`, `ntwx=5000`, `ntwr=5000` | Write energies, trajectory and restart file every 5000 steps |
| `ioutfm=0` | Write trajectory in Amber trajectory format. Use `1` for binary format |
| `ntf=1` | Force calculation, complete interaction is calculated (default) |
| `ntb=2` | Periodic boundaries are imposed, constant pressure |
| `cut=9.0` | Non-bonded interaction cutoff distance |
| `ntc=2` | Bonds involving hydrogen are constrained |
| `temp0=300.0`, `ntt=3`, `gamma_ln=2.0` | Langevin thermostat to maintain a temperature of 300 K |
| `ntp=1`, `pres0=1.0`, `taup=1.2` | Pressure control |

**5.3 Pick a free GPU.** The `export CUDA_VISIBLE_DEVICES=0` line tells the
computer to run on the GPU designated 0. You will likely have to change this to
run on a GPU that is open on your computer. You can see which GPUs are open
with this command:

```bash
nvidia-smi 
```

Which will output this information.

```text
Fri Apr 30 15:55:31 2021       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 455.23.04    Driver Version: 455.23.04    CUDA Version: 11.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  GeForce RTX 3080    Off  | 00000000:01:00.0  On |                  N/A |
| 48%   70C    P2   258W / 320W |    850MiB / 10012MiB |     95%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
|   1  GeForce RTX 3080    Off  | 00000000:21:00.0 Off |                  N/A |
|  0%   36C    P8    30W / 320W |      1MiB / 10018MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|    0   N/A  N/A      3159      G   /usr/bin/X                        268MiB |
|    0   N/A  N/A     70607      G   /usr/bin/gnome-shell              109MiB |
|    0   N/A  N/A     81874      C   pmemd.cuda                        467MiB |
|    1   N/A  N/A      3159      G   /usr/bin/X                          0MiB |
|    1   N/A  N/A     70607      G   /usr/bin/gnome-shell                0MiB |
+-----------------------------------------------------------------------------+

```

On this computer, there are two RTX 3080 GPUs (0, 1). Their respective
availability is shown on the right (GPU-Util). Here, GPU 0 is 95% utilized,
hence unavailable, but GPU 1 is free. So, we want to tell the computer to run
our job on GPU 1 by setting the `CUDA_VISIBLE_DEVICES` variable as follows:

```bash
export CUDA_VISIBLE_DEVICES=1
```

This will make the job run on the open GPU 1.

**5.4 Start the simulation.** `nohup` keeps the job alive even if your
connection drops, and `&` sends it to the background.

```bash
nohup ./run_MD.sh &
```

The last line of `run_MD.sh` is what runs the simulation using `pmemd.cuda`
(the GPU version):

```bash
pmemd.cuda -O -i prod.in -p structure.parm7 -c equil10.rst7 -o prod01.out -r prod01.rst7 -x prod01.traj
```

The following flags are used:

| Flag | Meaning |
| --- | --- |
| `-O` | Overwrite output files |
| `-i` | MD input file (`prod.in`) |
| `-p` | Topology file (`structure.parm7`) |
| `-c` | The starting coordinate file (`equil10.rst7`) |
| `-o` | Output file (`prod01.out`), which is where all the thermodynamic information for the production run will be output |
| `-r` | Restart file that outputs coordinates after each `ntwr` step of the simulation |
| `-x` | File with positions of all atoms over the course of a simulation saved in a trajectory file (`prod01.nc`) |

---

## 6. Verify that your job is running

A simulation that silently failed to start looks exactly like one that is
running, so always check. First look at the GPU:

```bash
nvidia-smi
```

You should see that the percentage of the GPU you specified increased to a
percentage near 100%. You can also see information on your job by using the
`top` command:

```bash
top
```

This will show you the PID (first column), who is running the job (second
column), and what kind of job it is (last column), which should be
`pmemd.cuda` for you. The `top` screen will be automatically updated in real
time. To exit back to the command line, type the <kbd>q</kbd> key on your
keyboard.

If you need to kill your job for some reason (like you ran it on a busy GPU),
then you can kill the job by typing:

```bash
kill -9 PID
```

If you don't know which PID corresponds to which job you need to kill, you can
get the path of the directory that the job was run in by using this command:

```bash
pwdx PID
```

> [!WARNING]
> You should only run one MD job in a directory at a time. Otherwise, things
> could get messy and you might overwrite some files.

---

## 7. Monitor the progress of the MD run

Running the script will make a file called `mdinfo`. This is where you get
information on how many steps have been completed, how many nanoseconds you can
run per day with this system, and how much time is left before your specific
job is finished.

```text
 NSTEP =    85000   TIME(PS) =    3060.000  TEMP(K) =   301.27  PRESS =   223.6
 Etot   =   -116937.4902  EKtot   =     30819.1191  EPtot      =   -147756.6094
 BOND   =      1753.2873  ANGLE   =      2992.6234  DIHED      =      4584.2756
 1-4 NB =      2802.0438  1-4 EEL =     14983.5433  VDWAALS    =     17397.1077
 EELEC  =   -192269.4905  EHBOND  =         0.0000  RESTRAINT  =         0.0000
 EKCMT  =     13291.6373  VIRIAL  =     10885.8482  VOLUME     =    498424.5945
                                                    Density    =         1.0230
 ------------------------------------------------------------------------------
| Current Timing Info
| -------------------
| Total steps:    500000 | Completed:     85000 ( 17.0%) | Remaining:    415000
|
| Average timings for last   80000 steps:
|     Elapsed(s) =      63.52 Per Step(ms) =       0.79
|         ns/day =     217.64   seconds/ns =     396.98
|
| Average timings for all steps:
|     Elapsed(s) =      67.42 Per Step(ms) =       0.79
|         ns/day =     217.84   seconds/ns =     396.62
|
|
| Estimated time remaining:       5.5 minutes.
 ------------------------------------------------------------------------------
```

Running this script will also make a file called `nohup.out`. This is where all
of the errors are output. So, if you run a script and the job dies right away,
you can check `nohup.out` for information on the error that occurred. Usually,
these are syntax errors. With every `nohup` job that is run, `nohup.out` is
written to with any errors for that job.

```text
[sushil@idose 03.PROD]$ cat nohup.out 
Note: The following floating-point exceptions are signaling: IEEE_UNDERFLOW_FLAG IEEE_DENORMAL
```

> [!NOTE]
> This warning is expected and should not itself be of concern. Underflows of
> `IEEE_UNDERFLOW_FLAG IEEE_DENORMAL` are the result of an expression that
> exceeds the precision of the variable being assigned the value. The underflow
> error is typically inconsequential and should have no impact on the results
> of the simulation. It can be ignored if the `pmemd.cuda` tests did not show
> anything of concern about the GPUs.

Wait for the job to finish. It should take around 30 minutes or an hour (see
the `mdinfo` file to find out how much time it needs to complete).

---

## 8. Post-process and copy back the trajectory

The raw trajectory is not yet convenient to look at: because of the periodic
boundary conditions, molecules can appear to jump from one side of the box to
the other. Post-processing re-wraps and re-centres the frames before analysis.

Run `cpptraj` to post-process the trajectory file (`prod01.traj`).

> [!TIP]
> A ready-made `cpptraj` script, `run_cpptraj-sh`, ships in the `03.PROD`
> directory of `practice.zip`; open it to see the commands that are used.

Now copy all the data back to your local machine using `ssh` (following) or
WinSCP. If you have a Mac or Linux, open the terminal and run the following
command to copy the data from the source
(`guestXX@fucose.pharmacy.olemiss.edu:~/*`) to your desktop.

```bash
scp -r guestXX@fucose.pharmacy.olemiss.edu:~/* ~/Desktop/

```

---

## 9. Visualise the trajectory in VMD

Finally, watch the simulation. VMD runs on your own computer, so do this after
the files have been copied back.

1. Download and install VMD on your local computer:
   [VMD](https://www.ks.uiuc.edu/Development/Download/download.cgi?PackageName=VMD).
2. Download the Symbol Nomenclature For Glycans (SNFG) representation for
   glycans:
   [SNFG](http://glycam.org/docs/othertoolsservice/2016/06/03/3d-symbol-nomenclature-for-glycans-3d-snfg/).
3. Move the file to either your home directory, or the location where the VMD
   software is installed, and unzip the file.
4. Now, open VMD.
5. Load a file containing a glycan into VMD (`structure.parm7`).
6. Load the trajectory file (`prod01.traj`) by selecting "Amber trajectory file
   with periodic box".
7. Go to **Graphics → Representation** and change the representation of the
   molecule as you wish to.
8. Play the MD and visualise the trajectory.

> [!TIP]
> Ask for help — an instructor can help you in doing all this in VMD.

### SNFG visualisation

The SNFG plugin draws each monosaccharide as its standard coloured symbol,
which makes a branched glycan far easier to read than sticks. With the molecule
loaded, use the following shortcut keys on your keyboard:

| Key | Action |
| --- | --- |
| <kbd>i</kbd> | Apply the SNFG-Icons representation |
| <kbd>g</kbd> | Apply the 3D-SNFG representation |
| <kbd>b</kbd> | Apply the 3D-SNFG representation and label the reducing terminus |
| <kbd>d</kbd> | Delete the drawn objects |

---

## List of software

- [Amber/AmberTools](https://ambermd.org/)
- [GLYCAM-Web](http://glycam.org/)
- [VMD](http://www.ks.uiuc.edu/Research/vmd/)
- [PyMOL](https://github.com/schrodinger/pymol-open-source)
- [NAMD](http://www.ks.uiuc.edu/Research/namd/)

---

## Other useful tutorials

- [VMD: Images for Publication](https://www.youtube.com/watch?v=ip7lmmD7Z2k)
- [Chimera MD Tutorial](https://www.cgl.ucsf.edu/chimera/docs/ContributedSoftware/md/md.html)
- [Amber Tutorial](https://ambermd.org/tutorials/)

---

## Acknowledgements

3D implementation of the Symbol Nomenclature for Graphical Representation of
Glycans. *Glycobiology*, **26**(8), 786–787.
DOI: [10.1093/glycob/cww076](https://doi.org/10.1093/glycob/cww076)

This workshop is supported by an Institutional Development Award (IDeA) from
the National Institute of General Medical Sciences of the US National
Institutes of Health under award number **P20GM130460**.

---

## Author

**Sushil Mishra, PhD**  
Assistant Professor of Biomedical Engineering  
Biomolecular Simulation Group, The University of Mississippi  
University, MS 38677, USA

[Group website](https://glycodynamics.github.io) ·
[X / @glycodynamics](https://x.com/glycodynamics) ·
[GitHub](https://github.com/glycodynamics)
