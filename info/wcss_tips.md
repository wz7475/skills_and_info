

# WCSS

## Cursor/VSCODE + PWR:

- Problem: login node on pwr allows for running simultaneously 100 processes at max. Thus, common IDEs and installed extensions will block other processes (such as connecting via ssh).
- Solution: use Cursor/VSCode locally with SSH FS extension:

[https://man.e-science.pl/pl/kdm/oprogramowanie/vscode-ssh-remote-alternative](https://man.e-science.pl/pl/kdm/oprogramowanie/vscode-ssh-remote-alternative)

## For newcomers:

0. If you have plgrid account just go directly to point 3 and send Kamil your email address connected to plgrid account
1. Go to [https://man.e-science.pl/pl/home](https://man.e-science.pl/pl/home)
2. Register account: [https://man.e-science.pl/pl/home](https://man.e-science.pl/pl/home)
    - Use PW email
    - Choose registration via edugain ( [Jonas Kneifl](mailto:jonas.kneifl@ideas.edu.pl): I just used classic registration, worked as well, IDEAS nip 5253042617)
3. Send Kamil your email address connected to the account
4. Wait for email with invite (probably will be in spam), or just wait for invite to appear in the system.
5. Login to the portal, accept invitation
6. Go to [https://users.e-science.pl/zespoly/](https://users.e-science.pl/zespoly/). Check you see the team and that inside the team the services subpage is not empty and has the resources you expected
    - If not then ping Kamil
7. To access WCSS login via ssh to the server:
    - `ssh <USERNAME>@ui.wcss.pl`
    - Username, password as in the man.e-science.pl account

## Wiki

### Storage

#### Home

* 50gb

#### Project data

* Single storage for all who use the service/project/team
* Example path `/lustre/pd03/hpc-kamildeja-1773916679/`
    * We have 2TB here
* Check how much and where:

    ```bash
    PD-info
    ```

#### TMPDIR

* Docs: [https://man.e-science.pl/pl/kdm/tymczasowa-przestrzen-dyskowa-tmp](https://man.e-science.pl/pl/kdm/tymczasowa-przestrzen-dyskowa-tmp)
* To use add this to slurm:

    ```bash
    export SCRATCH=$TMPDIR
    export YOUR_PATH_TO_TMPDIR=$TMPDIR
    --gres=storage:lustre:1
    ```

* Max 7TB, available for 14 days after job run
* Path should look like this: `/lustre/tmp/slurm/${SLURM_JOB_ID}`

### Partitions/account

There are actually quite a few of them. Usually named like so:

```bash
<SUPERCOMPUTER_NAME>-<DEVICE>-<PARTITION_TYPE>
# examples:
#   lem-gpu-short
#   lem-cpu-interactive
```

#### Basic info:

Automatic partition choice based on the job duration
To automatically assign a job to the appropriate partition based on the declared job time:

lem-gpu-short or lem-gpu-normal - use option --partition lem-gpu
This is an additional requeuing mechanism and lem-gpu is not formally a SLURM partition


* **SUPERCOMPUTER_NAME** - for now we use `lem` only
* **DEVICE** - cpu/gpu, self explainatory
* **PARTITION_TYPE** - different partition type for different job types.
    * **short** - Long timelimits (3 days), you do what you want, longer wait times
    * **long** - Same as short, but longer timelimits (7 days).
    * **interactive** - Short timelimits (6h), restrictions on resources, monitored resouce usage, short wait times.
        * Restrictions of resources:
            * 2 runs per user
            * 6h
            * 24 cpu
            * 2 nodes
            * 45 gb ram
        * WARNINGS:
            * they say they monitor the usage of resources, and if you take a lot more than you need then they lower your prio on this partition
            * DO NOT run sbatch on this partition - aparently it will be detected and punished according to docs
            * dunno why but I had some issue with runs allocating, starting, but staying in configuration phase, so they were just unusable.

#### Useful commands

* check available partitions and timelimits:

    ```bash
    check-partitions --hide
    ```

* check accounts available/used resources:

    ```bash
    service-balance
    ```

### Running stuff (SLURM)

#### Interactive (srun)

For quick runs probably interactive partitions are better, but there are some restrictions (see Partitions/accounts).

Example srun:

```bash
srun --cpus-per-task=2 -t 1:00:00 --mem=10GB --gres=gpu:hopper:1 -N 1 --mail-type=none -J interactive-wcss: -p lem-gpu-interactive --pty /usr/bin/env bash
```

INFO - dunno why but I had some issue with runs allocating, starting, but staying in configuration phase, so they were just unusable.

You can run interactive on standard partitions, but wait times may be longer. Do whatever you want there (nothing other than billing to worry about).

Example srun:

```bash
srun --nodes=1 --gres=gpu:hopper:1 --mem=400G --cpus-per-task=60 --job-name=test_run --account=hpc-kamildeja-1773916679 -t 72:00:00 -p lem-gpu-short --pty /usr/bin/env bash
```

#### WSAD runs (sbatch)

Some example sbatch scripts

Make env script:

```bash
#!/bin/bash -l
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=10G
#SBATCH --time=2:00:00
#SBATCH --account=hpc-kamildeja-1773916679
#SBATCH --partition=lem-gpu-short
#SBATCH --gres=gpu:hopper:1
#SBATCH --output=/lustre/pd03/hpc-kamildeja-1773916679/pawel/diffusers/examples/trm_diffusion/slurm_outputs/stdout/output_%j.out
#SBATCH --error=/lustre/pd03/hpc-kamildeja-1773916679/pawel/diffusers/examples/trm_diffusion/slurm_outputs/stderr/error_%j.err
source /usr/local/sbin/modules.sh
module load Python/3.10.4-GCCcore-11.3.0
cd /lustre/pd03/hpc-kamildeja-1773916679/pawel/diffusers
virtualenv env
source env/bin/activate
module load CUDA/12.4.0
pip install .
pip install torch==2.4.1 torchvision==0.19.1 --index-url https://download.pytorch.org/whl/cu124
pip install https://github.com/Dao-AILab/flash-attention/releases/download/v2.8.3/flash_attn-2.8.3+cu12torch2.4cxx11abiFALSE-cp310-cp310-linux_x86_64.whl
cd examples/trm_diffusion
pip install -r requirements.txt
```

Run script with created env:

```bash
#!/bin/bash -l
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=40
#SBATCH --mem=50G
#SBATCH --time=24:00:00
#SBATCH --account=hpc-kamildeja-1773916679
#SBATCH --partition=lem-gpu-short
#SBATCH --gres=gpu:hopper:1
#SBATCH --output=/lustre/pd03/hpc-kamildeja-1773916679/pawel/diffusers/examples/trm_diffusion/slurm_outputs/stdout/output_%j.out
#SBATCH --error=/lustre/pd03/hpc-kamildeja-1773916679/pawel/diffusers/examples/trm_diffusion/slurm_outputs/stderr/error_%j.err
source /usr/local/sbin/modules.sh
module load Python/3.10.4-GCCcore-11.3.0
module load CUDA/12.4.0
source /lustre/pd03/hpc-kamildeja-1773916679/pawel/diffusers/env/bin/activate
cd /lustre/pd03/hpc-kamildeja-1773916679/pawel/diffusers/examples/trm_diffusion
accelerate launch --mixed_precision="bf16" --num_processes=1 train.py \
  mixed_precision=bf16 \
  experiment=cond_cifar100_trm \
  model=cifar100_vit_trm_v2 \
  ~model.core_model.num_class_embeds \
  output_dir="cifar_vit_trm_v2" \
  resume_from_checkpoint="latest"
```

### Useful info

#### Important/different flags for sbatch

```bash
#SBATCH --account=hpc-kamildeja-1773916679
#SBATCH --partition=lem-gpu-short
#SBATCH --gres=gpu:hopper:1
```

#### Loading modules available to be loaded

```bash
source /usr/local/sbin/modules.sh
```

#### Check available modules

```bash
module av  # all modules
module av python  # all modules with 'python' in name
```

#### Loading python

```bash
module load Python/<version>
module load Python/3.10.4-GCCcore-11.3.0
```

#### Install/load pytorch

```bash
module load CUDA/12.4.0  # load cuda that you want
pip install torch==2.4.1 torchvision==0.19.1 --index-url https://download.pytorch.org/whl/cu124  # install with the selected cuda version
```

#### Environment managers

* **virtualenv/venv** - tested, works fine I think, virtualenv loaded automatically with python
* **mamba (conda)** - only mamba, for paid users (might includes us since there is such module available), didn't test
* **apptainer (docker-like)** - is available, didn't test

#### Other notes

* no need to export SSL_CERT_FILE for wandb to work
* haven't tested the tmp filesystem

# Setting up LEM project as SSH dir in other server

[https://hackmd.io/@lukxst/Hkj6RHM7Gx](https://hackmd.io/@lukxst/Hkj6RHM7Gx)

